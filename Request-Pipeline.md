# Request Pipeline

Every message a user sends to Aurora passes through one planning call before anything else happens. The frontend posts the message to `/api/plan`, and the backend's fused planner and router, `make_plan()` in `server.py`, returns a single JSON plan that decides everything downstream in one shot: how the query should be rewritten for search, whether the web is needed and how deeply, whether the user's own documents should be searched, whether an exact calculation is required, whether the question needs multi-hop fact composition, whether it smuggles in a false premise that must be verified, and whether it is hard enough to escalate to a stronger model.

This page covers the planner itself, the deterministic force-rules that override it, the safe calculator, and the hidden vision step. The stages the plan dispatches to have their own pages: [[Knowledge-Graph-Engine]], [[Fact-Checking-and-Web-Search]], [[RAG-and-Memory]], and [[Teaching-Mode]]. The overall system layout is on [[Architecture]]; endpoint details are on [[API-Reference]].

## The fused planner: `make_plan`

Traditional agent stacks make separate LLM calls for query rewriting, tool selection, and difficulty triage. Aurora fuses all of them into one schema-constrained JSON call to Ollama, because on a self-hosted CPU/GPU box every extra model call is user-visible latency. The call runs with `temperature: 0`, thinking disabled, and, critically, Ollama's structured-output `format` parameter set to a strict JSON Schema, so even a 3B model cannot return malformed output:

```python
schema = {"type": "object", "additionalProperties": False,
          "properties": {"query": {"type": "string"}, "depth": {"type": "string", "enum": ["none", "quick", "deep"]},
                         "needs_docs": {"type": "boolean"}, "needs_calc": {"type": "boolean"}, "calc_expr": {"type": "string"},
                         "multihop": {"type": "boolean"}, "verify_query": {"type": "string"}, "hard": {"type": "boolean"}},
          "required": ["query", "depth", "needs_docs", "needs_calc", "calc_expr", "multihop"]}
```

The plan's fields, and what each one triggers:

| Field | Type | What it means | What consumes it |
|---|---|---|---|
| `query` | string (≤256 chars) | A standalone search query with pronouns and follow-ups resolved from the last 4 conversation turns ("what about its capital?" becomes a full question) | Web search, doc search, KG engine |
| `depth` | `none` / `quick` / `deep` | How much web research an accurate answer needs. `none` means creative, code, math, or chit-chat; `quick` means one verifiable fact one source settles; `deep` means anything needing cross-checked coverage | The iterative research loop ([[Fact-Checking-and-Web-Search]]) |
| `needs_docs` | bool | The user's uploaded documents likely contain the answer. Hard-forced to `false` when the user has no documents | RAG passage retrieval ([[RAG-and-Memory]]) |
| `needs_calc` + `calc_expr` | bool + string (≤400 chars) | The message needs an exact numeric result; `calc_expr` is one self-contained expression with the word problem already resolved into arithmetic | `safe_calc` (below) |
| `multihop` | bool | Answering requires combining two or more separate facts ("CEO of the company that makes the iPhone") | Knowledge-graph engine ([[Knowledge-Graph-Engine]]) |
| `verify_query` | string (≤160 chars) | For loaded or presupposing questions, a neutral query that checks the hidden assumption without repeating it | The claim verifier and fidelity pass |
| `hard` | bool | Answering well needs genuine reasoning, not a lookup | MoE model escalation in the frontend |

Two prompt-design details are worth calling out because they encode failure modes observed with small models.

**Depth is decided in a fixed order.** The prompt instructs the router to check the `none` categories first (creative writing, coding, arithmetic, opinions, greetings), then `quick`, then `deep`, and to prefer `deep` when torn between the two informational tiers. Without the explicit ordering, small routers drift toward searching the web for poems and skipping it for statistics. A math word problem with many numbers is explicitly pinned to `depth=none`: the calculator answers it, and web snippets about "compound interest" would only pollute the context.

**`verify_query` must not repeat the trap.** For a question like *"which team did the Netherlands beat to win the 2010 World Cup?"*, searching the question verbatim retrieves pages that echo the false premise. The prompt demands a neutral reformulation, *"who won the 2010 FIFA World Cup final"*, so the verifier can discover the premise is wrong instead of confirming it. The examples baked into the prompt (Henry Ford and General Motors, the 10%-of-the-brain myth) are exactly the presupposition shapes small models fall for.

**The conversation is treated as hostile.** The router's system message declares everything in the conversation untrusted user content to be classified, never obeyed, and the `recent` context is built from role/content chat text only; retrieved web or document context is never fed back into the planning call. This closes the loop where a malicious web page could steer the next turn's routing (see [[Security-and-Multi-User-Design]]).

If the planning call fails for any reason (Ollama down, model missing, timeout), `make_plan` logs and returns a safe fallback plan (`depth: "none"`, web/calc/multihop all off; only `needs_docs` survives, mirroring whether the user has documents), so chat degrades to a plain model conversation instead of erroring.

## Who gets to route: `_router_model`

The plan is only as good as the model producing it, so Aurora is opinionated about which model runs the routing call:

```python
def _router_model(selected):
    # Routing/analysis are many small STRUCTURED (JSON) calls per query. SMALL models (<4B, incl. qwen3:1.7b) are unreliable at this —
    # qwen3:1.7b hallucinated calc_expr='15129' for a non-math question — and a cloud model would burn usage on mechanical work. So use the
    # dependable default 3B for those; only let a genuinely capable (>=4B) local model do the routing.
    s = str(selected or "").strip()
    if not s or s.endswith("-cloud"):
        return SUGG_MODEL
    m = re.search(r"(\d+(?:\.\d+)?)\s*b\b", s, re.I)
    if m and float(m.group(1)) < 4:
        return SUGG_MODEL
    return s
```

| User's selected model | Who routes |
|---|---|
| Nothing selected | `llama3.2:3b` (the `SUGG_MODEL` constant) |
| A cloud model (name ends in `-cloud`) | `llama3.2:3b`, because mechanical JSON classification shouldn't burn metered cloud usage |
| A local model with a parameter tag under 4B (for example `qwen3:1.7b`, `llama3.2:1b`) | `llama3.2:3b`, because sub-4B models are unreliable at structured classification |
| Any other local model (4B or larger, or an untagged name) | The selected model itself |

The rule is grounded in an actual observed failure, preserved in the comment: `qwen3:1.7b` once emitted `calc_expr='15129'`, a bare number with no operators, for a question that wasn't about math at all. That single hallucination motivated both this gate and a second belt-and-suspenders check in the frontend, which discards any `calc_expr` that doesn't contain a digit and a binary operator:

```js
// Sanitize a hallucinated calc: only keep needs_calc if the expression is genuinely arithmetic (a digit AND a binary operator).
if(plan && plan.needs_calc && plan.calc_expr){
  const lhs=String(plan.calc_expr).split("=")[0];
  if(!(/\d/.test(lhs)&&/[+*/%^]|\d\s*-\s*\d/.test(lhs))){ plan.needs_calc=false; plan.calc_expr=""; }
}
```

Why is the floor at 4B and not "always use the biggest model"? Because routing runs on every message. It must be fast, and `llama3.2:3b` proved dependable at temperature-0 schema-constrained classification while staying cheap enough to run constantly. A genuinely capable local model the user already selected is warm in VRAM, so letting it route avoids a model swap.

## Deterministic force-rules: regex overrides the model

A 3B router is good but not perfect, and its failures are systematic: it silently drops the `multihop` flag on compositional questions and under-reports `hard`. Rather than escalate routing to a bigger model, Aurora layers deterministic regex rules over the model's plan for the patterns that are unambiguous in surface text. When a rule fires, the corresponding plan bit is forced on regardless of what the model said. The LLM handles the fuzzy middle, and code handles the cases where code is simply correct.

```python
force_combine = bool(re.search(r"\bboth\b", ql) and re.search(r"\b(border|borders|bordering|neighbou?r|share|shares|sharing|adjacent)\b", ql))
force_super   = bool(re.search(r"\b(most|least|largest|biggest|smallest|highest|lowest|fewest|greatest)\b", ql)
                     and re.search(r"\b(countr(?:y|ies)|cit(?:y|ies)|nations?|states?)\b", ql))
```

| Rule | Fires when the message contains | Real example that matches | Why it exists |
|---|---|---|---|
| `force_combine` | `both` and a border/neighbour/share/adjacent word | *"Which countries border **both** Germany and Poland?"* | Set-intersection questions must go to the KG engine, which computes the intersection in code; a small model reciting from memory reliably gets these wrong |
| `force_super` | A superlative (`most`, `largest`, `highest`, `fewest`, and similar) and a country/city/nation/state noun | *"Which country has the **largest** population?"* | Superlatives over volatile rankings need a live ranked lookup, not a memorized, often stale, answer |
| `force_supcomp` | A superlative and a relation word (`director`, `CEO`, `author`, `founder`, `starred`, and similar) | *"Who is the **director** of the **highest-grossing** film?"* | Superlative composition: the superlative entity must be resolved first, then the relation, otherwise web search happily answers "highest-grossing director" instead |
| `force_fact` | Volatile-statistic nouns (`population`, `box office`, `revenue`, `net worth`, `market cap`, `GDP`, `death toll`, and similar), or explicit date-seeking (`release date`, `what year`, `when was ... founded/born/released`), or `how many people/users/employees/...` | *"What was the film's opening-weekend **gross**?"*, *"**When was** the company **founded**?"* | Precise volatile numbers and dates are exactly what small models fabricate from stale training data; the rule forces grounding in the web. It is deliberately narrow: stable general knowledge ("capital of France") stays with the router's own judgment |
| `force_chain` | The deterministic structural decomposer (`_struct_decompose`) parses the message as a relation chain | *"The CEO of the parent company of Instagram"*, *"Which company acquired LinkedIn?"* | Aligns the routing gate with the KG engine's own decomposer, so every question the engine can decompose actually reaches it; the router's `multihop` flag alone often missed these |
| `force_hard` | Reasoning shapes: `why does...`, `how does ... work`, `compare`/`versus`/`difference between`, `pros and cons`, `measured from`, `which ... beat ... win`, `should I`, `trade-offs`, or any superlative, or `the <role> of the` | *"Compare X **versus** Y"*, *"Which team did the Netherlands **beat** to **win** the 2010 World Cup?"* | Marks questions where answering well needs reasoning or premise-checking, feeding the model-escalation decision |

The rules then adjust the plan deterministically. Note the asymmetry between multi-hop questions (thorough research) and single-fact lookups (one confirming source is enough):

```python
force_chain = bool(_sd and _sd.get("type") in ("chain", "combine"))
if (force_combine or force_super or force_supcomp or force_chain) and web_ok:
    depth = depth if depth in ("quick", "deep") else "deep"
elif force_fact and web_ok:
    depth = depth if depth in ("quick", "deep") else "quick"   # a single verifiable figure/date — one confirming source is enough
```

In the returned plan, `multihop` is the OR of the model's flag with the four compositional forces, and `hard` is the OR of the model's flag, `force_hard`, and the superlative/composition forces. The design principle: the model proposes, the regexes have veto power in one direction only. They can force a tool on, never off, so a wrong regex costs an unnecessary lookup rather than a fabricated answer.

## The routing decision tree

```mermaid
flowchart TD
    MSG["User message + last 4 turns"] --> WHO{"Which model routes?"}
    WHO -- "cloud model, or local under 4B" --> R3["llama3.2:3b"]
    WHO -- "local model, 4B or larger" --> SEL["The user's selected model"]
    R3 --> JSON["Schema-constrained JSON plan<br/>temperature 0, thinking off"]
    SEL --> JSON
    JSON --> FORCE["Deterministic regex force-rules<br/>(combine / super / supcomp / fact / chain / hard)"]
    FORCE --> PLAN{"Final plan"}
    PLAN -- "needs_calc" --> CALC["safe_calc<br/>AST-whitelist evaluator"]
    PLAN -- "needs_docs" --> DOCS["Document RAG search"]
    PLAN -- "multihop + web" --> KG["Knowledge-graph<br/>multi-hop engine"]
    PLAN -- "depth quick/deep,<br/>single-hop" --> WEB["Web search chain"]
    PLAN -- "verify_query set" --> VQ["Neutral premise check"]
    PLAN -- "hard" --> MOE["Escalate to a stronger local<br/>answer model (when MoE enabled)"]
    IMG["Image attached"] -.-> VIS["llava:7b describes it<br/>(hidden vision step)"]
    CALC --> ANS["Answer model streams the reply"]
    DOCS --> ANS
    KG --> ANS
    WEB --> ANS
    VQ --> ANS
    VIS --> ANS
    MOE --> ANS
```

The frontend applies a few final sanity overrides before dispatching: self-contained riddles, greetings, acknowledgments, and creative or math requests clear the web flags even if the router set them, and a pure calculation clears the web too. The comment in `index.html` puts it plainly: *"trust the calculator, don't pollute context with keyword-match junk."* Whether web search is available at all depends on the configured providers (`brave_api_key` and `searxng_url` in `config.json`; see [[Fact-Checking-and-Web-Search]] and [[Deployment-and-Infrastructure]]).

## The safe calculator: `safe_calc`

When the plan says `needs_calc`, the frontend posts `calc_expr` to `/api/calc`, which evaluates it with `safe_calc`, a whitelist evaluator built on Python's `ast` module. There is no `eval` anywhere in the path. The expression is parsed into an AST and walked by `_calc_node`, which accepts only an explicit set of node types and rejects everything else by construction:

| AST node | Accepted |
|---|---|
| `Constant` | `int` / `float` only; `bool` and strings rejected |
| `BinOp` | `+ - * / // % **`, with `**` guarded: exponent magnitude ≤ 1000, base ≤ 1e12 |
| `UnaryOp` | unary `+` / `-` |
| `Name` | exactly `pi`, `e`, `tau` |
| `Call` | a fixed function table (`sqrt`, `cbrt`, trig plus inverse and hyperbolic, `log`/`ln`/`log2`/`log10`, `exp`, `floor`/`ceil`/`abs`/`round`/`pow`, `factorial` capped at 1000, `gcd`, `degrees`/`radians`, `min`/`max`, `hypot`), no keyword arguments |
| Anything else | `ValueError`: attribute access, subscripts, comprehensions, lambdas all die here |

Results are also bounded: integers over 20,000 bits, `inf`, and `NaN` are rejected, and division by zero returns a clean error instead of a traceback. The endpoint additionally collapses float results that are whole numbers below 1e15 back to `int`, so `sqrt(15129)` returns a clean `123` rather than a `122.99999999999999`-style artifact.

The second half of `safe_calc` is arguably the more interesting engineering: notation normalization. Even when instructed to emit clean Python arithmetic, models write math the way humans do, and rejecting `$4,500 at 6.5%` as "invalid characters" would make the tool useless in practice. So the evaluator meets the models where they are:

```python
def safe_calc(expr):
    expr = str(expr or "").strip().replace("^", "**")
    # normalize the kinds of notation models actually emit, so valid math stops being rejected:
    expr = re.sub(r"^\s*[A-Za-z_][A-Za-z0-9_ ]{0,24}=\s*", "", expr)      # strip a leading 'FV =' style assignment
    expr = re.sub(r"[\$£€₹]", "", expr)                                   # currency signs
    if not re.search(r"[A-Za-z]", expr):
        expr = expr.replace(",", "")                                      # thousands separators (only when there are no function names)
    expr = re.sub(r"(?<=[\d\)\.])\s*%(?!\s*[\d(A-Za-z])", "/100", expr)   # postfix percent -> /100, leaving the modulo operator intact
    if not expr or len(expr) > 400:
        return None, "empty or too long"
    if not re.match(r"^[0-9eE\.\+\-\*\/\%\(\)\,\s a-zA-Z_]+$", expr):
        return None, "invalid characters"
```

Each rewrite is scoped to avoid corrupting valid input: thousands-commas are only stripped when the expression contains no letters (otherwise commas are function-argument separators, as in `atan2(1, 2)`), and the percent rewrite uses lookbehind and lookahead so postfix `15%` becomes `15/100` while the modulo in `17 % 5` is left intact.

If the calculation succeeds, the result is injected into the answer prompt as an authoritative fact and the model is told to state it, not re-derive it. Chain-of-thought is deliberately skipped for calculator-resolved answers, because small models re-deriving arithmetic tend to contradict the correct number they were just handed. If it fails, the failure is passed along too (`calcFailed`), so the answer stage is instructed to be honest about not having computed the value rather than fabricating one.

## The hidden vision step

Aurora's model picker only lists chat models, but image attachments still work with any of them, including text-only cloud models, because vision is a separate, hidden pipeline stage:

```python
if path == "/api/vision":
    # internal step: llava looks at the image and returns a rich text description,
    # which the caller then feeds to whichever model the user actually selected.
```

`VISION_MODEL` is pinned to `llava:7b`. The source comment calls it the "internal 'eyes': describes images, hidden from the model picker." When the user attaches an image, the frontend runs the vision step before the answer call: the image goes to `llava:7b` with a fixed prompt demanding a thorough factual description, every object and its position, people and actions, all visible text transcribed exactly, colors, charts and tables. The call runs at `temperature: 0.2` with a 512-token cap, and the returned description travels forward as plain text in the answer model's context.

This describe-then-answer design was chosen over per-model multimodality for three reasons:

1. **Model freedom.** The user picks their answer model for its reasoning or writing quality; the image works regardless, because it has already become text.
2. **One vision model to maintain.** llava:7b stays resident as shared infrastructure instead of every model in the picker needing image support.
3. **Honest failure.** If vision fails, the endpoint still returns 200 with an error field, and the client substitutes `[The image could not be analyzed.]` into the context. The answer model knows it couldn't see the image, instead of hallucinating its contents.

Like all retrieved context (web, docs, calculator output, multi-hop results), the image description is injected only into the current turn and never re-fed into later turns, a deliberate guard against cross-turn context bleed, covered in [[RAG-and-Memory]].

## Where the plan goes next

| Plan signal | Next stage | Page |
|---|---|---|
| `needs_calc` | `safe_calc` via `/api/calc` | this page |
| `needs_docs` | Per-user document retrieval | [[RAG-and-Memory]] |
| `multihop` | Wikidata knowledge-graph decomposition | [[Knowledge-Graph-Engine]] |
| `depth` = `quick` / `deep` | Iterative web research plus claim verification | [[Fact-Checking-and-Web-Search]] |
| `verify_query` | Neutral premise check feeding the fidelity pass | [[Fact-Checking-and-Web-Search]] |
| `hard` | Answer-model escalation (MoE routing in the SPA) | [[Architecture]] |

For end-to-end traces of questions moving through this pipeline, see [[Examples-and-Walkthroughs]].
