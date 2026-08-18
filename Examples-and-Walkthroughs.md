# Examples and Walkthroughs

Six end-to-end traces through Aurora's backend, each tied to the exact code path that produces it. The multi-hop and calculator traces below were captured by running the real functions in `server.py` against live Wikidata and Wikipedia. Entity values (CEOs, rankings, borders) come from live data at request time, so they may differ when you run them. The JSON shapes are fixed by the code and shown exactly as the server builds them.

Background reading: [[Architecture]] for the system layout, [[Request-Pipeline]] for how the SPA orchestrates these calls per message, [[Knowledge-Graph-Engine]] for the multi-hop internals, and [[API-Reference]] for every endpoint's contract.

---

## 1. Compound multi-hop: "Who is the CEO of the company that makes the PlayStation?"

This question defeats small local models: it requires composing two facts, and a 1 to 3B model reliably garbles free-form multi-step reasoning. Aurora's answer is to never let the model chain anything. The model, or here a pure regex, only names a seed entity and an ordered list of relation labels, and the harness does the hopping on Wikidata triples in code.

### Step 1: Deterministic decomposition (no model call)

`make_plan` detects the chain structure and forces `multihop: true`; the SPA then POSTs to `/api/multihop`. Inside `mh_run`, `_struct_decompose` matches Pattern A (`the <REL> of the <INNER>`) and `_peel_locative` rewrites the relative clause "the company that makes X" into an exact graph hop instead of a fuzzy web description:

```python
# 'the company that makes/manufactures X' -> seed=X, hop 'manufacturer' -> the maker
m3 = re.match(r"^the\s+(?:company|firm|corporation|manufacturer|maker|business|brand)"
              r"\s+(?:that|which)\s+(?:makes?|manufactures?|produces?|builds?|develops?|owns?|sells?)\s+(.+)$", s, re.I)
if m3:
    return m3.group(1).strip(), ["manufacturer"] + list(rels)
```

Live output of `_struct_decompose` for this question:

```json
{"type": "chain", "seed": "the PlayStation", "relations": ["manufacturer", "ceo"]}
```

The LLM decomposer (`mh_decompose`, a schema-constrained JSON call) is only consulted when no deterministic pattern matches. The structure of this question is unambiguous, so handing it to a small model would only add a failure mode.

### Step 2: Relation-guided entity linking

"PlayStation" is ambiguous on Wikidata's `wbsearchentities`. `_wd_qid_rel` fetches the top 7 candidates and picks the first one that actually carries the needed property, the same trick that makes "Inception" resolve to the film (which has a director, P57) instead of the word:

```python
if pid:
    for qid in cands:
        for p in pid.split("|"):
            ok = _wd_reverse(p, qid, 1) if direction == "rev" else _wd_claims(qid, p)
            if ok:
                return qid
```

Live result: `Q10677` (the PlayStation brand).

### Step 3: The hops

Each relation maps to a Wikidata property through a curated table. "manufacturer" maps to a priority list `P1716|P178|P176` (brand, then developer, then manufacturer), because "the company that makes X" colloquially means the brand owner (Apple), not the contract assembler (Foxconn). `kg_step` tries each PID in order and the first one that yields a value wins.

| Hop | Relation | Properties tried | What happened (live) |
|---|---|---|---|
| 1 | `manufacturer` | P1716 → P178 → P176 | P1716 empty on Q10677; **P178 (developer)** → Q18594 "Sony Interactive Entertainment" |
| 2 | `ceo` | P169 | **P169** → Q89449105 "Hiroki Totoki" |

The CEO hop illustrates `_wd_claims`' currency filtering: Wikidata marks the sitting officeholder with `rank: preferred`, and statements with an end-time qualifier (P582) are former holders, so the code keeps preferred statements when present, otherwise drops ended ones. That is why the answer is the current CEO, not a list of every CEO ever.

```mermaid
graph LR
    A["PlayStation<br/>Q10677 · seed"] -- "manufacturer<br/>(P1716 → P178 → P176, hit on P178)" --> B["Sony Interactive Entertainment<br/>Q18594 · step"]
    B -- "ceo (P169, preferred rank)" --> C["Hiroki Totoki<br/>Q89449105 · answer"]
```

### Step 4: The response

`mh_run` returns (values live as of this capture; shape verbatim from the code):

```json
{
  "ok": true,
  "multihop": true,
  "context": "A step-by-step reasoning tool solved this by breaking it into single facts and combining them in code:\n- the PlayStation -> PlayStation\n- manufacturer of PlayStation -> Sony Interactive Entertainment\n- ceo of Sony Interactive Entertainment -> Hiroki Totoki\nFinal result: Hiroki Totoki",
  "final": "Hiroki Totoki",
  "steps": [
    {"op": "start", "q": "the PlayStation", "a": "PlayStation"},
    {"op": "knowledge graph — manufacturer", "q": "manufacturer of PlayStation", "a": "Sony Interactive Entertainment"},
    {"op": "knowledge graph — ceo", "q": "ceo of Sony Interactive Entertainment", "a": "Hiroki Totoki"}
  ],
  "sources": [],
  "graph": {
    "nodes": [
      {"id": "playstation", "label": "PlayStation", "qid": null, "role": "seed"},
      {"id": "sonyinteractiveentertainment", "label": "Sony Interactive Entertainment", "qid": "Q18594", "role": "step"},
      {"id": "hirokitotoki", "label": "Hiroki Totoki", "qid": "Q89449105", "role": "answer"}
    ],
    "edges": [
      {"source": "playstation", "target": "sonyinteractiveentertainment", "rel": "manufacturer", "pid": "P1716|P178|P176", "confidence": "extracted"},
      {"source": "sonyinteractiveentertainment", "target": "hirokitotoki", "rel": "ceo", "pid": "P169", "confidence": "extracted"}
    ]
  }
}
```

Details worth noticing, all deliberate:

- `sources` is empty because every hop resolved on the knowledge graph; no web search happened. A hop that misses the KG falls back to a self-consistent web lookup; its step gets `"op": ""` and its graph edge gets `"confidence": "inferred"` instead of `"extracted"`.
- The seed node's `qid` is `null`: the seed's QID is resolved lazily inside the hop loop, and the graph node was registered before that.
- The edge `pid` records the full priority list that backs the relation, not the single property that happened to hit.
- **Grounding invariant.** If no hop lands on the KG and the seed wasn't ranked-list-resolved, `mh_run` returns `{"ok": false, "multihop": true}` rather than presenting a chain of web guesses as fact. The SPA then falls through to plain web search plus the verifier ([[Fact-Checking-and-Web-Search]]).

The SPA injects `context` into the answering model's prompt as authoritative grounding and renders `graph` as the visual trace. See [[Knowledge-Graph-Engine]] for the beam ("frontier") traversal that handles multi-valued intermediate hops.

---

## 2. Superlative: "What is the most populous country?"

A cutoff-stale local model answers "China" (India overtook it in 2023). Aurora refuses to let the model answer this from weights: `mh_run` has a shortcut that fires when the question is a country or city superlative, and resolves it from the current Wikipedia ranked list.

`_mh_superlative` maps the dimension keyword to a list title (`populous` maps to `List of countries by population`), fetches the article's wikitext, and takes the first `{{flag|...}}` entry of the lead table, skipping non-country rows like `World`:

```python
for m in re.finditer(r"\{\{[Ff]lag\w*\s*\|\s*([A-Za-z][A-Za-z .'\-]{1,30})", wt):
    n = m.group(1).strip()
    if n.lower() not in _SUP_SKIP:
        names.append(n)
return names[-1] if last else names[0]
```

The list is sorted descending, so an ascending superlative ("least/smallest/fewest") takes the last row instead of the first. Both directions, run live: most populous resolves to `India`; least populous resolves to `Pitcairn Islands`.

Response from `/api/multihop` (note: this early-return shape has no `graph` key; there is no chain to draw):

```json
{
  "ok": true,
  "multihop": true,
  "context": "Resolved from the CURRENT Wikipedia ranked list (authoritative for recently-changed rankings):\n- What is the most populous country? -> India\nFinal result: India",
  "final": "India",
  "steps": [{"op": "current ranked list", "q": "What is the most populous country?", "a": "India"}],
  "sources": []
}
```

Two guards keep this shortcut honest: a region scope ("largest country in South America") or a time scope ("tallest building completed in 2025") cannot come off the global all-time list, so `_REGION_RE` and `_TIME_RE` bail to an adaptive, source-grounded web resolver instead. Otherwise the list would confidently return Russia or the Burj Khalifa.

---

## 3. Set-combine: "Which countries share a land border with both Germany and Switzerland?"

The word "both" makes this a set-intersection question, not a chain. `_struct_decompose` deliberately returns `None` for these and the schema-constrained LLM decomposer fills the combine template, but the intersect-versus-union decision is overridden deterministically, because the small model is unreliable at it while the English words are unambiguous:

```python
if re.search(r"\bbut not\b|\bexcept\b|\bwithout also\b", ql):
    comb = "difference"
elif re.search(r"\beither\b|\bany of\b", ql):
    comb = "union"
elif "both" in ql:
    comb = "intersect"
```

`kg_combine` then answers purely from Wikidata triples: resolve both entities to QIDs, map the relation phrase to a property by keyword (`border` maps to **P47**, "shares border with"), fetch both P47 claim sets, and intersect them in Python:

```python
na, nb = set(_wd_claims(qa, pid)), set(_wd_claims(qb, pid))
keys = (na & nb) if comb == "intersect" else (na | nb) if comb == "union" else (na - nb)
keys.discard(qa); keys.discard(qb)
```

Live run: `kg_combine("Germany", "Switzerland", "countries that share a land border with", "intersect")` returns `["Austria", "France"]` (set iteration order is not guaranteed; labels come from a batched `wbgetentities` call, and "People's Republic of " prefixes are stripped for readability).

Trace shape (steps and graph) as `mh_run` assembles it:

```json
{
  "ok": true, "multihop": true,
  "final": "Austria, France",
  "steps": [
    {"q": "Germany", "a": "Germany"},
    {"q": "Switzerland", "a": "Switzerland"},
    {"op": "knowledge graph — Wikidata intersect", "a": "Austria, France"}
  ],
  "graph": {
    "nodes": [
      {"id": "germany", "label": "Germany", "role": "seed"},
      {"id": "switzerland", "label": "Switzerland", "role": "seed"},
      {"id": "austria", "label": "Austria", "role": "answer"},
      {"id": "france", "label": "France", "role": "answer"}
    ],
    "edges": [
      {"source": "germany", "target": "austria", "rel": "countries that share a land border with", "confidence": "extracted"},
      {"source": "switzerland", "target": "austria", "rel": "countries that share a land border with", "confidence": "extracted"},
      {"source": "germany", "target": "france", "rel": "countries that share a land border with", "confidence": "extracted"},
      {"source": "switzerland", "target": "france", "rel": "countries that share a land border with", "confidence": "extracted"}
    ],
    "combine": "intersect"
  }
}
```

The first two steps show entity resolution: for concrete names they are identity, but for descriptive entities ("the world's most populous country") they record description to resolved name. If the KG cannot do the combine (unmapped relation, missing claims), the fallback takes the union of two web-scraped lists as candidates, robust to either list missing an item, then verifies each candidate against both conditions with grounded yes/no checks (Chain-of-Verification) before it may appear in the answer, and the graph edges are marked `"confidence": "inferred"`.

---

## 4. Word problem routed to the AST calculator

> "If I invest $4,500 at 6.5% compounded annually for 12 years, what will it be worth?"

LLMs are unreliable at arithmetic, so Aurora never lets the answering model compute. The planner (`make_plan`, one schema-constrained JSON call to the local router model; see [[Request-Pipeline]]) resolves the word problem itself into one numeric expression:

```json
{
  "query": "invest 4500 at 6.5 percent compounded annually for 12 years",
  "depth": "none", "needs_web": false, "needs_docs": false,
  "needs_calc": true, "calc_expr": "4500*(1+0.065)**12",
  "multihop": false, "verify_query": "", "hard": false, "model": "llama3.2:3b"
}
```

(`query` and `calc_expr` are model-generated per run; the field set is fixed by the schema.) A pure calculation also forces `depth: "none"`, since the web would only pollute the context. The SPA additionally sanitizes a hallucinated calc (a bare number with no operator clears the flag) before POSTing to `/api/calc`.

`safe_calc` parses the expression with Python's `ast` module in `eval` mode and walks the tree against an explicit whitelist: arithmetic operators, `math` functions (`sqrt`, `log`, `exp`, `factorial`, and similar) and the constants `pi`/`e`/`tau`. Anything else (`Name`, `Call` to an unknown function, attribute access, subscripts) raises. There is no `eval()` anywhere:

```python
if isinstance(node, ast.Call):
    if not isinstance(node.func, ast.Name) or node.func.id not in _CALC_FUNCS or node.keywords:
        raise ValueError("bad call")
    return _CALC_FUNCS[node.func.id](*[_calc_node(a) for a in node.args])
```

Before parsing, it normalizes the notation models actually emit: `^` becomes `**`, a leading `FV =` assignment is stripped, currency signs and thousands commas are removed, and a postfix percent becomes `/100` while the modulo operator is left intact. Guards cap expression length (400 chars), exponent size, and integer bit-length, and reject `inf`/`NaN`. A denial-of-service expression fails cleanly instead of hanging the server.

Live results through `/api/calc`:

| Request | Response |
|---|---|
| `{"expr": "4500*(1+0.065)**12"}` | `{"ok": true, "result": 9580.933086953124}` |
| `{"expr": "sqrt(15129)"}` | `{"ok": true, "result": 123}`, a whole-valued float coerced to `int` |
| `{"expr": "1/0"}` | `{"ok": false, "error": "division by zero"}` |

On failure the SPA marks the message so the answer stage says it couldn't compute. It never lets the model fabricate a number.

---

## 5. Teach-me: lesson plan and checkpoint quiz

> "Teach me machine learning"

The SPA routes teach-style requests to `POST /api/lessonplan` with `{topic, recent}` (the last few conversation turns, so "teach me this properly" resolves against what was just being discussed). `make_lesson_plan` makes one JSON-schema-constrained call to the local 3B and returns:

```json
{
  "is_course": true,
  "title": "Machine Learning",
  "lessons": [
    {"title": "What Learning From Data Means", "focus": "One sentence describing the lesson's focus."},
    {"title": "Supervised vs Unsupervised Learning", "focus": "..."},
    {"title": "Training, Loss and Optimization", "focus": "..."},
    {"title": "Evaluation and Overfitting", "focus": "..."}
  ]
}
```

Lesson titles and focus lines are model-generated each run; the shape is enforced by the schema the server passes to Ollama's `format` parameter. The interesting decision is the `is_course` rule:

```python
return {"is_course": len(lessons) >= 3,   # a topic is course-worthy iff it yielded >=3 lessons
        "title": str(p.get("title") or topic)[:80], "lessons": lessons}
```

The model classifies badly ("is this a course-worthy topic?") but writes lessons well, so the server asks it to write and derives the classification from the output. "What is a variable?" yields an empty `lessons` array, `is_course: false`, and the SPA answers it as a single explanation instead of padding fake lessons.

After the lessons are taught, the SPA calls `POST /api/quiz` with `{topic, lessons, taught}`, where `taught` is the actual lesson text delivered in this session (`[{title, content}, ...]`). When `taught` is present the prompt requires every question to be answerable strictly from that material; it tests what was taught, not trivia. The server validates each generated question (exactly 4 options, `correct` clamped to 0 to 3, max 5 questions):

```json
{
  "questions": [
    {
      "q": "...question text...",
      "options": ["...", "...", "...", "..."],
      "correct": 2,
      "explanation": "One sentence on why the correct option is right."
    }
  ]
}
```

The full teaching loop, lesson delivery, checkpointing, and the separate teacher→student distillation store (`/api/lessons/add`, `/api/lessons/find`), is covered in [[Teaching-Mode]].

---

## 6. Document upload to knowledge-base search

Aurora's RAG is per-user and stdlib-only: JSON files on disk, cosine similarity in pure Python, embeddings from Ollama's `nomic-embed-text`. Flow for uploading a PDF and asking about it:

```mermaid
sequenceDiagram
    participant B as Browser (SPA)
    participant S as server.py
    participant O as Ollama
    B->>S: POST /api/extract {name, content_b64}
    S-->>B: {name, text}  (PDF/DOCX/text extraction, 25 MB cap)
    B->>S: POST /api/kb/add {name, text}
    S->>S: chunk: 900 chars, 150 overlap, max 250 chunks
    S->>O: /api/embed  "search_document: <chunk>"
    S-->>B: {ok: true, chunks: N}
    B->>S: POST /api/kb/search {query}
    S->>O: /api/embed  "search_query: <query>"
    S-->>B: {results: [{text, doc, score}]}
```

The asymmetric task prefixes are the detail most homegrown RAG stacks miss. `nomic-embed-text` is trained with distinct document and query prefixes, and skipping them degrades retrieval:

```python
embs = _embed(["search_document: " + t for t in ch])   # nomic task prefix
...
qe = _embed(["search_query: " + query])   # nomic task prefix
```

Search scores every stored chunk by cosine similarity, keeps the top `k` (default 5), and drops anything under a 0.35 threshold. Returning nothing is better than returning noise the model will paraphrase as fact:

```json
{"results": [{"text": "...chunk text...", "doc": "paper.pdf", "score": 0.687}]}
```

The SPA formats each hit as `[D1] from "paper.pdf": ...` and injects it into the prompt, so answers can cite `[D1]`-style markers. Each user's KB is an isolated file keyed by username, capped at 1,200 chunks (oldest evicted) to keep the linear scan fast. Storage layout and the separate per-user memory profile are in [[RAG-and-Memory]]; the per-user isolation model is in [[Security-and-Multi-User-Design]].

---

## Try it yourself

Run a local instance (needs Python 3 and an [Ollama](https://ollama.com) daemon with the models pulled; see [[Deployment-and-Infrastructure]]):

```bash
export AURORA_OLLAMA=http://127.0.0.1:11434   # default
export AURORA_USERS=demo                      # comma-separated seed accounts, default "demo"
python server.py 8080                         # port = first CLI arg, default 8080
```

Accounts are seeded from `AURORA_USERS`; a seed user's initial password equals the username (`must_change` is set, and the UI forces a change on first login). Auth is an `aurora_session` HttpOnly cookie, so keep a cookie jar:

```bash
# 1. log in (use a username from AURORA_USERS; initial password = username)
curl -s -c aurora.jar -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"demo"}' \
  http://localhost:8080/api/login

# 2. multi-hop chain (example 1)
curl -s -b aurora.jar -H "Content-Type: application/json" \
  -d '{"question":"Who is the CEO of the company that makes the PlayStation?"}' \
  http://localhost:8080/api/multihop

# 3. superlative (example 2)
curl -s -b aurora.jar -H "Content-Type: application/json" \
  -d '{"question":"What is the most populous country?"}' \
  http://localhost:8080/api/multihop

# 4. safe calculator (example 4)
curl -s -b aurora.jar -H "Content-Type: application/json" \
  -d '{"expr":"4500*(1+0.065)**12"}' \
  http://localhost:8080/api/calc

# 5. lesson plan (example 5)
curl -s -b aurora.jar -H "Content-Type: application/json" \
  -d '{"topic":"teach me machine learning","recent":[]}' \
  http://localhost:8080/api/lessonplan

# 6. knowledge base (example 6)
curl -s -b aurora.jar -H "Content-Type: application/json" \
  -d '{"name":"notes.txt","text":"Aurora chunks documents into 900-character windows with 150 overlap."}' \
  http://localhost:8080/api/kb/add
curl -s -b aurora.jar -H "Content-Type: application/json" \
  -d '{"query":"how big are the chunks?"}' \
  http://localhost:8080/api/kb/search
```

Notes:

- `/api/multihop`, `/api/lessonplan`, and `/api/quiz` call the local models and Wikidata/Wikipedia, so responses take seconds, and entity answers reflect live data.
- `/api/multihop` also accepts a `rewritten` field, the planner's search-optimized rephrasing. The server prefers whichever form decomposes structurally (the clean original usually wins, because the rewrite strips the articles the pattern grammar needs).
- Every endpoint except `/api/login` and `/api/logout` returns `401` without a valid session cookie (`GET /api/me` is the probe the SPA uses to detect a dead session).
- The full endpoint catalogue, including the web-search, verifier, and research endpoints used by the deeper pipeline, is in [[API-Reference]]; worked traces of the verification chain are in [[Fact-Checking-and-Web-Search]].
