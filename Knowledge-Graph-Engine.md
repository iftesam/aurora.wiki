# Knowledge Graph Engine

Aurora answers multi-hop questions ("Who is the CEO of the company that makes the iPhone?") through `mh_run` in the backend. The design targets a specific failure of small local models, which the code calls the composition barrier: a small model can look up each single fact, then garbles the step where facts get combined. The module comment states the fix directly: the model only ever does single-hop lookups, and the chaining (placeholder substitution, set intersection, union, difference) happens deterministically in the harness.

Concretely, the model has two constrained jobs:

1. Fill a decomposition template: one seed entity plus an ordered list of relation labels (`_MH_SCHEMA`).
2. Extract one proper name from fetched web text when a fact is off the graph.

Everything else, entity linking, hop traversal, set logic, deduplication, and answer assembly, runs in Python against Wikidata triples. The engine is exposed at `POST /api/multihop` and invoked when the frontend planner flags a question as multi-hop. [[Request-Pipeline]] covers where that sits in a turn; [[API-Reference]] covers the payload.

```mermaid
flowchart TD
    Q["Question (plus planner rewrite)"] --> P{"Direct country/city superlative?"}
    P -- yes --> RL["Answer from the current Wikipedia ranked list"]
    P -- no --> SG{"Superlative entity plus volatile attributes?"}
    SG -- yes --> GB["Pin the entity, add Wikidata facts, return grounding"]
    SG -- no --> SD{"_struct_decompose: patterns A to E"}
    SD -- match --> TPL["Deterministic chain template"]
    SD -- no match --> LLM["mh_decompose: model fills _MH_SCHEMA"]
    TPL --> CH["Chain executor: resolve seed, hop the graph"]
    LLM -- chain --> CH
    LLM -- combine --> CO["kg_combine: Wikidata set logic"]
    LLM -- none --> NO["ok:false, the normal web path answers"]
    CH --> GI{"chain_kg or seed_grounded?"}
    GI -- yes --> ANS["final answer, steps, subgraph"]
    GI -- no --> NO
    CO -- triples found --> ANS
    CO -- graph miss --> CV["Web lists plus per-candidate verification"]
    CV --> ANS
```

![The knowledge-graph trace for "who is the CEO of the company that makes the iPhone", showing the iPhone, Apple, and Tim Cook nodes linked by manufacturer and CEO edges](images/multihop.png)
*The rendered trace for this exact question. Both edges are solid and marked EXACT because both hops came from real Wikidata triples (P176, then P169) rather than a web guess.*

`mh_run` accepts both the raw question and the planner's search-optimized rewrite. The rewrite strips articles, and the structural patterns need them ("the CEO of the company..."), so the clean original wins whenever it decomposes; the rewrite is used when only it decomposes (for example, after it resolved a pronoun from earlier turns).

## Decomposition

### Deterministic patterns first (`_struct_decompose`)

The small router model kept misclassifying unambiguous nested-relation questions: it returned `none` for "capital of the country that won the most recent World Cup" and a bogus `combine` for "the longest river ... which countries". So `mh_decompose` tries a regex-based structural decomposition first and calls the model only for the ambiguous remainder.

| Pattern | Shape | Example question | Template produced |
|---|---|---|---|
| A | "the REL of/to the INNER", nested up to 4 levels deep | Who is the CEO of the parent company of Instagram? | seed `Instagram`, relations `[parent company, ceo]` |
| B | who/which/what NOUN VERBed ENTITY (bare proper noun allowed) | Which company acquired LinkedIn? | seed `LinkedIn`, relations `[acquirer]` |
| C | superlative thing, then "which countries/cities/people" | What is the longest river in the world, and which countries does it flow through? | seed `the longest river in the world`, relations `[countries]` |
| D | "what language/currency/population/continent ... in PLACE" | What language is spoken in the country where the Eiffel Tower is located? | seed `the country where the Eiffel Tower is located`, relations `[official language]` |
| E | superlative country/city, then a follow-up about its capital | Which country has the largest population, and what is its capital's population? | seed `the country with the largest population`, relations `[capital, population]` |

Before and after the pattern match, several deterministic rewrites run:

- **Set-combine guard.** A question containing "both", "either", "except", "but not", or "share a border" returns `None` here so the combine path handles it.
- **Date tails.** ", and when did they take office" is split off and answered after the chain by `_mh_date` against the final entity (the docstring example: "when did Charles III take office" resolves to "8 September 2022").
- **Compound tails** (`_compound_tail`). ", and what other companies has that person led" becomes one extra final relation with a `supp_tail` flag. The flag keeps the headline on the primary entity; a comment notes that Tim Cook's only company, Apple, already appeared earlier in the chain as the manufacturer, so the "other companies" list must exclude it.
- **Locative peeling** (`_peel_locative`). Relative-clause seeds are rewritten into exact graph hops because the web resolver kept returning a related entity of the wrong type ("Paris" when a country was asked for, the author when the source novel was asked for). "The country where the Eiffel Tower is located" becomes seed `Eiffel Tower` plus a `country` hop (P17). "The novel that X was based on" becomes seed `X` plus a `based on` hop (P144). "The company that makes X" becomes seed `X` plus a `manufacturer` hop. The pattern D example above passes through this rewrite and ends as seed `Eiffel Tower`, relations `[country, official language]`.
- **Direct superlatives.** "What is the tallest building in the US" is the superlative entity itself, no chain, so the function returns `{"type": "none"}` and the question is answered directly.

### The constrained model template (`mh_decompose`)

When no pattern matches, the utility model fills a JSON schema. A comment above it explains the shape: free-form ids and placeholders proved too fragile for a small router model to keep consistent, so the model only fills descriptive slots and the harness wires the dependencies.

```python
_MH_SCHEMA = {"type": "object", "additionalProperties": False,
    "properties": {
        "type": {"type": "string", "enum": ["chain", "combine", "none"]},
        "seed": {"type": "string"}, "relations": {"type": "array", "items": {"type": "string"}},
        "entity1": {"type": "string"}, "entity2": {"type": "string"},
        "relation": {"type": "string"}, "combine": {"type": "string", "enum": ["intersect", "union", "difference"]}},
    "required": ["type"]}
```

The prompt gives few-shot examples ("the film Inception" with relations `["director", "films directed by them"]`) and tells the model to copy superlative descriptions verbatim instead of substituting a name it remembers. The system message marks the question as untrusted text to classify, never to obey.

## Chain execution

### Seed resolution

The seed string routes to one of three resolvers. Only a ranked-list resolution counts as grounded.

| Seed shape | Resolver | Reason recorded in comments |
|---|---|---|
| Relative clause ("the country that won the most recent World Cup") | `_mh_resolve` (web) | routed through the ranked-list resolver, this seed once matched the article "FIFA Rankings" |
| Region- or year-scoped superlative ("largest country in South America", "tallest building completed in 2025") | `_mh_resolve` (web) | the global all-time list answers "Russia" and "Burj Khalifa" for these |
| Other superlative description ("the highest-grossing film of all time") | `_superlative_entity` off the current Wikipedia ranked list; on a miss, `_mh_resolve` | a fuzzy `wbsearch` guess once returned "Michael Jackson" and Spielberg, so that fallback is banned |
| Plain named entity ("the film Inception") | `_mh_seed_name` cleanup, then lazy relation-guided linking on hop 1 | article and type words are stripped so the graph search hits the right item |

### Relation-guided entity linking (`_wd_qid_rel`)

A bare name is ambiguous on Wikidata. The comment in the function gives the concrete case: "Inception" alone resolves to a "date of establishment" concept on `wbsearchentities`, and only the film has a director (P57). So the linker pulls the top 7 candidates and picks the first one that actually supports the relation about to be followed, checking forward claims for forward hops and a 1-result reverse search for reverse hops.

### Relation maps and property priority

Two dictionaries translate relation labels into Wikidata properties. `_CHAIN_FWD` follows a property from the previous entity; `_CHAIN_REV` finds items whose property points at the previous entity. A value may be a pipe-joined priority list, tried in order until one yields a value.

```python
# chain relations -> Wikidata property + direction. fwd = follow PREV's property; rev = find items whose property points AT prev.
# A relation may map to a PRIORITY LIST of properties (pipe-joined), tried in order until one yields a value.
# 'maker/makes/manufacturer' on a consumer product colloquially means the brand/developer (Apple), not the contract
# assembler (Foxconn), so brand(P1716) & developer(P178) are tried before manufacturer(P176).
_CHAIN_FWD = {"ceo": "P169", "chief executive": "P169", "director of": "P57", "director": "P57",
              "manufacturer": "P1716|P178|P176", "maker": "P1716|P178|P176", "makes": "P1716|P178|P176",
              "made by": "P1716|P178|P176", "brand": "P1716|P176", "author of": "P50", "author": "P50", "founder": "P112",
```

Selected forward mappings:

| Relation phrase | Property (priority order) |
|---|---|
| ceo, chief executive | P169 |
| manufacturer, maker, makes, made by | P1716, then P178, then P176 |
| president, head of state, monarch, king, queen | P35 |
| prime minister | P6 |
| capital | P36 |
| based on, adapted from | P144 |
| winner, champion, winning team | P1346 |
| acquirer, acquired by, bought by | P749, then P127 |
| designer | P287, then P84 |
| countries, flows through | P205 (basin countries), then P17 |
| currency / official language / population / continent | P38 / P37 / P1082 / P30 |

Selected reverse mappings:

| Relation phrase | Property pointing at the previous entity |
|---|---|
| directed by, films directed, filmography | P57 |
| written by, books by, novels by | P50 |
| founded by, companies founded | P112 |
| composed by | P86 |
| designed by | P84, then P287 |
| buildings designed, architect of | P84 |
| companies led, led by | P169 |

The iPhone case explains the priority order: P176 (manufacturer) on a consumer product points at the contract assembler, while the questioner means the brand, so P1716 and P178 are consulted first.

### Typed reverse lookups (`_wd_reverse`)

Reverse hops use the `haswbstatement` search. On its own, that search returns any item listing the person, including items of the wrong kind; a comment records that a stray non-film item leaked "Alien" into James Cameron's filmography. So `_WD_REV_TYPE` adds an instance-of (P31) constraint per property, and multiple `haswbstatement` terms are ANDed:

```python
def _wd_reverse(pid, qid, limit=30):
    # Wikidata items whose <pid> = <qid> (e.g. films whose director P57 = Nolan) via the haswbstatement search
    try:
        srch = "haswbstatement:%s=%s" % (pid, qid)
        typ = _WD_REV_TYPE.get(pid)
        if typ:
            srch += " haswbstatement:P31=%s" % typ   # AND instance-of the expected type (multiple haswbstatement terms are ANDed)
```

| Reverse property | P31 constraint |
|---|---|
| P57 (director) | Q11424, film |
| P50 (author) | Q7725634, literary work |
| P86 (composer) | Q207628, musical composition |
| P58 (screenwriter) | Q11424, film |
| P112 (founder) | Q4830453, business |
| P170 (creator) | none |

If the typed search returns nothing (some works are not tagged Q11424), the code retries without the constraint, so the filter can never turn a findable answer into a miss.

### Frontier traversal for multi-valued hops

An intermediate hop can return several entities: the comment gives "based on", which can yield both the film itself and the source novel. Following only the first branch loses the answer, so the executor carries a frontier of `(name, qid)` pairs, capped at 5 branches per hop, and unions the next hop's results across all of them. Chains are capped at 4 relations. Per branch:

- If the branch has no QID yet, `_wd_qid_rel` links it with relation guidance.
- `kg_step` runs the hop on exact Wikidata triples. Results with no English label are dropped so a raw `Q12345` never leaks into an answer. These hops are tagged `extracted`.
- If the relation maps to a numeric property (population P1082, area, elevation, height, length), `_wd_quantity` fetches the amount directly, since quantity values are not Q-entities and `kg_step` skips them. A comment notes this replaced web-derived hallucinations ("23", "28,500") with the authoritative figure.
- On a graph miss, `_mh_resolve` answers the sub-question from the web. Those results are tagged `inferred`.
- A seed echoing itself on an intermediate hop (a film listed as its own "based on" value) is dropped.

`_wd_claims` itself filters for currency: a `preferred`-rank statement means the current value (the sitting CEO), and otherwise statements carrying an end-time qualifier (P582) are discarded. Wikidata requests retry up to 3 times with a short backoff because the API rate-limits datacenter IPs with 429/503.

Every hop is appended to a `steps` list and to a typed subgraph (`nodes`, `edges`, per-edge `extracted` or `inferred` confidence, QID provenance). The SPA renders both in the reasoning trace, and once `mh_run` succeeds the frontend switches the answering model to a single pass: the comment states that a deterministically computed answer must be stated, never re-derived, because re-derivation makes small models contradict it.

### Worked example

"What films did the director of Inception also direct?" decomposes to seed `the film Inception`, relations `[director, films directed by them]`.

```mermaid
flowchart TD
    Q["seed: the film Inception<br/>relations: director, films directed by them"] --> L["_wd_qid_rel('Inception', 'director')<br/>7 candidates; pick the first with a P57 claim (the film)"]
    L --> H1["kg_step forward on P57"]
    H1 --> N["Christopher Nolan (with QID)"]
    N --> H2["_wd_reverse: haswbstatement P57 = Nolan's QID<br/>AND haswbstatement P31 = Q11424"]
    H2 --> F["film QIDs -> _wd_labels -> names"]
    F --> C["_mh_clean_list: dedupe, drop re-releases<br/>('Titanic 3D' style variants when the original is present)"]
    C --> A["final list (both hops extracted, grounding invariant satisfied)"]
```

## Superlative resolution

Superlatives change out from under a model's training cutoff, so they are read from the current Wikipedia ranked list instead of from the model.

- `_wiki_ranked(title, last=False)` parses the wikitext of a "List of countries/cities by X" article and returns the first flag-template entry (or the last one for "smallest/least/fewest" questions, since the lists sort descending). Rows like `{{noflag|World}}` and continent aggregates are skipped via `_SUP_SKIP`.
- `_mh_superlative` maps dimension keywords to curated list titles (population, area, GDP nominal). The motivating case appears twice in comments: India overtook China in 2023, and a cutoff-stale model still answers "China" for "the most populous country". `mh_run` has a direct shortcut for this question shape that returns the ranked-list answer without any chain.
- `_superlative_entity` generalizes to films, companies, buildings, and other categories: `_wiki_list_article` searches for the best "List of ..." article dynamically (no hard-coded titles), and `_wiki_first_entity` extracts the first linked entity after the first `scope="row"` cell, with refs and disambiguators like "(2009 film)" stripped.
- A type guard requires "country/city with the most X" to resolve off a typed list; the comment records that the generic scraper once answered "Henry Dunant", the first laureate, for "country with the most Nobel Prize winners".
- Region scope (`_REGION_RE`) and time scope (`_TIME_RE`) both bail to the web resolver, because the global all-time list drops those qualifiers. Phrases like "of all time" or "in the world" carry no year and correctly stay on the list.

`mh_run` also has a grounding block for questions that name a resolvable superlative entity and then ask for volatile attributes or a comparison ("the highest-grossing film of all time" plus release date, gross, director's other films). It pins the film with `_superlative_entity`, adds the director and filmography from Wikidata, takes the release date from P577 (earliest year, because a web scrape once returned a sequel's date) and the worldwide gross from P2142, and returns it all as authoritative context with instructions that the film is fixed and must never be swapped for another title.

## The web resolver (`_mh_resolve`)

Facts that are off the graph resolve through an evidence-accumulating loop rather than a single search. Up to 4 rounds run; each round searches one phrasing of the question (`_reformulate` produces the alternatives), fetches the top result's page text (snippets often omit the answer, such as the "#1 India" row of a ranked table), and samples the extraction model 3 times. Votes pool across rounds:

```python
        for k in rk:
            if disp[k] and len(disp[k]) >= 3 and _mh_norm(disp[k]) in cn:
                gnd[k] += 1                                  # candidate appears verbatim in the fetched sources
        ranked = sorted(votes, key=_score, reverse=True)
        if ranked:
            top = ranked[0]; s1 = _score(top); s2 = _score(ranked[1]) if len(ranked) > 1 else 0
            if gnd[top] >= 1 and s1 >= 4 and s1 - s2 >= 2:   # a clearly-leading, source-grounded winner -> stop early (don't over-search)
                return disp[top], all_srcs[:8]
```

`_score(k)` is `votes[k] + 2 * gnd[k]`: a candidate that appears verbatim in fetched source text counts double a bare model vote. The loop stops early only when the leader is source-grounded, has a score of at least 4, and leads by at least 2.

Three guards shape the vote:

- **Canonicalization.** Country-name variants are folded together before counting, and the comment names the failure this fixed:

```python
# Canonicalize common country-name variants so they don't vote-split during resolution (Britain/UK/British Empire/England -> United Kingdom), which
# is what let a single 'Portugal' out-poll the collectively-dominant British answer for 'who colonized India'.
_CANON = {"british empire": "United Kingdom", "great britain": "United Kingdom", "britain": "United Kingdom", "england": "United Kingdom",
          "uk": "United Kingdom", "the uk": "United Kingdom", "u.k.": "United Kingdom", "the united kingdom": "United Kingdom",
```

- **Object guard.** The answer to "the X that VERBed Y" must never be Y itself, so "the country that colonized the Congo" cannot resolve to "Congo".
- **Reformulation order.** Ambiguous historical and sales questions search the disambiguated phrasing first. "Colonized India" becomes "which country ruled India the longest as a colony" (Portugal arrived first, Britain dominated). "Best-selling smartphone" becomes a units-shipped query, because "best X" review pages once mis-resolved it to a Pixel. Freshness words pin the current year from the clock, never a hard-coded one.

## The grounding invariant

A chain that resolved entirely through web fallback is unreliable; the comment records that one such chain produced "Michael Jackson" for "director of the highest-grossing film". So a finished chain must contain at least one real knowledge-graph hop or a ranked-list-grounded seed, and otherwise it fails so the normal web-search path (with its own grounding gates, see [[Fact-Checking-and-Web-Search]]) answers instead. Failing is a designed outcome here: a wrong answer stated confidently is the thing the whole engine exists to prevent.

```python
        if not (chain_kg or seed_grounded):
            return {"ok": False, "multihop": True}
        # sanity guard: an entity chain that ends in a bare number/year (e.g. 'films by X' -> '2023') is web-fallback garbage.
        last_items = [x for x in last_items if not re.fullmatch(r"\d{1,4}", str(x).strip())]
        last_items = _mh_clean_list(last_items)   # dedupe + drop re-releases ('Titanic 3D' when 'Titanic' is already listed)
        if not last_items:
            return {"ok": False, "multihop": True}
```

## Set-combine questions (`kg_combine`)

"Which countries border both X and Y" runs as set algebra over triples. Both entities resolve through `_mh_resolve`, the relation maps to a property (`P47` for borders via the `_WD_PROPS` keyword table, with a Wikidata property search as fallback), and the two claim sets are intersected, unioned, or differenced. The operator comes from the question text itself ("but not" and "except" force difference, "either" forces union, "both" forces intersect) because the model proved unreliable at choosing it. The inputs are discarded from their own result, and a display rule trims the "People's Republic of " prefix.

When the graph lacks the triples, a verified web fallback runs: both membership lists are fetched, their union forms the candidate pool (capped at 14, tolerant of one list missing an item), and each candidate is confirmed with a grounded yes/no lookup. `_mh_verify_both` checks both conditions in one call, a pattern the comments label Chain-of-Verification. An empty verified set fails the run instead of answering.

## Decisions recorded in comments

The file keeps its reverted experiments as comments next to the code they would have touched.

| Decision | Recorded reason |
|---|---|
| P156 (sequel) mapped, then reverted | "Avatar" the film and the "Avatar: The Last Airbender" TV franchise both carry P156; the name-only entity linker picked the TV series and answered "The Legend of Korra". Until the QID is carried through decomposition, sequel questions stay on the web path instead of risking a confident wrong graph answer. |
| Brand (P1716) before manufacturer (P176) | P176 on a consumer product points at the contract assembler; the questioner means the brand or developer. |
| Release dates from P577, earliest year | a web scrape of a film's release date returned a sequel-contaminated year; the earliest P577 statement is the original release. |
| Relative-clause seeds skip the ranked-list resolver | "the country that won the most recent World Cup" once matched the article "FIFA Rankings". |
| No `wbsearch` fallback for unresolved superlative seeds | the fuzzy guess returned "Michael Jackson" and Spielberg; the evidence-accumulating web resolver or a clean failure is used instead. |
| Typed lists required for country/city superlatives | the generic list scraper answered "Henry Dunant" for "country with the most Nobel Prize winners". |
| Country-name canonicalization before vote counting | "Portugal" out-polled the split British variants for "who colonized India". |

## Related pages

- [[Architecture]] for how the engine fits into the stdlib-only backend.
- [[Request-Pipeline]] for the planner flag, the trace UI, and how the multi-hop context reaches the answering model.
- [[Fact-Checking-and-Web-Search]] for the search backends behind `web_search` and the grounding gates that take over when this engine declines.
- [[Examples-and-Walkthroughs]] for full transcripts of multi-hop runs.
