# RAG and Memory

Aurora has three retrieval and memory subsystems, all implemented in `server.py` with the Python standard library only, all persisted as JSON under the data directory (`AURORA_DATA`, default `./data`), and all embedding text through the same local Ollama model (`nomic-embed-text`):

| Subsystem | Store | Scope | Purpose |
|---|---|---|---|
| Document knowledge base | `data/kb/<user>.json` | Per user | RAG over the user's own uploaded files |
| Long-term memory | `data/memory/<user>.json` | Per user | A distilled profile of durable personal facts, used to personalize replies |
| Teacher→student lessons | `data/lessons.json` | Shared | One-line reusable "approaches" distilled from strong-model rescues, retrieved for similar future questions |

A fourth, smaller background job, daily welcome-suggestion regeneration, reuses the same non-blocking pattern and is covered at the end.

All writes go through one helper that writes to a temp file, `fsync`s, and `os.replace`s into place under a global `threading.RLock`, so a crash mid-write can never corrupt a user's store.

```mermaid
flowchart TD
    subgraph Ingest["Ingestion (upload)"]
        F[File upload] --> X["/api/extract<br/>extract_text()"]
        X --> C["_chunk()<br/>900 chars, 150 overlap"]
        C --> E1["nomic-embed-text<br/>'search_document: ' prefix"]
        E1 --> KB[("kb/&lt;user&gt;.json<br/>≤1200 chunks")]
    end
    subgraph Query["Query time"]
        Q[User question] --> E2["nomic-embed-text<br/>'search_query: ' prefix"]
        E2 --> S["cosine top-5<br/>threshold 0.35"]
        KB --> S
        S --> P["Injected as [D1]..[Dn]<br/>into the current turn only"]
    end
```

---

## 1. Per-user document knowledge base

### Text extraction (`extract_text`)

Uploads arrive at `POST /api/extract` as base64 (25 MB hard cap). Extraction is format-sniffed by file extension:

| Format | Method | Failure behavior |
|---|---|---|
| PDF | `pypdf` if installed, page by page | Clean error string: `"PDF support is not installed on the server"`, the only optional dependency in the codebase, and its absence degrades gracefully |
| DOCX | Raw XML strip, no library at all | Per-file error string on malformed archives |
| Everything else (txt, code, csv, json, md, and similar) | Decode attempts in order: UTF-8, then UTF-16, then Latin-1 | `"This file can't be read as text"` |

The DOCX path is a deliberate zero-dependency trick: a `.docx` is a ZIP whose `word/document.xml` holds the text, so paragraph tags become newlines and every other tag is stripped:

```python
if ext == "docx":
    try:
        import zipfile, html as _html
        z = zipfile.ZipFile(io.BytesIO(raw))
        xml = z.read("word/document.xml").decode("utf-8", "replace")
        xml = re.sub(r"</w:p>", "\n", xml)
        xml = re.sub(r"<[^>]+>", "", xml)
        return _html.unescape(xml).strip(), None
```

Extracted text is truncated to `MAX_DOC_CHARS = 16000` before it is returned to the client (with a `truncated` flag), keeping any single document within the model's context budget.

### Chunking (`_chunk`)

```python
def _chunk(text, size=900, overlap=150):
    text = re.sub(r"[ \t]+\n", "\n", re.sub(r"\n{3,}", "\n\n", text or ""))
    out, i, n = [], 0, len(text)
    while i < n and len(out) < 250:
        out.append(text[i:i + size])
        i += size - overlap
    return [c.strip() for c in out if c.strip()]
```

Whitespace is normalized first (runs of blank lines collapsed, trailing tabs and spaces stripped) so the sliding window isn't wasted on formatting noise. The numbers are chosen for a small local embedding model: 900-character windows are big enough to hold a self-contained fact, the 150-character overlap prevents a sentence being cut exactly at a boundary from becoming unfindable, and the 250-chunk cap bounds embedding cost per document.

### Embedding with task prefixes

Both sides of retrieval go through Ollama's `/api/embed` with `nomic-embed-text`, but with different task prefixes: chunks are embedded as `"search_document: " + text` and queries as `"search_query: " + query`. This is not decoration. `nomic-embed-text` is trained with asymmetric instruction prefixes, and using the matched pair measurably changes where documents and queries land in the embedding space. Omitting them, a common integration mistake, silently degrades recall.

### Storage and search (`kb_add` / `kb_search`)

Each user's store is a single JSON file holding a `docs` list (id, name, timestamp, chunk count, what the UI's knowledge-base panel renders) and a flat `chunks` list of `{doc, text, emb}` records. On every add the chunk list is trimmed to the most recent 1200 chunks per user (`kb["chunks"] = kb["chunks"][-1200:]`, commented in source as "cap per user to keep it fast/small"). With a brute-force scorer, bounding the store is what bounds query latency.

Search is exact brute-force cosine over every chunk, no ANN index, no vector database:

```python
qe = _embed(["search_query: " + query])   # nomic task prefix
...
scored = sorted(((_cos(q, c["emb"]), c) for c in chunks), key=lambda x: x[0], reverse=True)
out = []
for score, c in scored[:k]:
    if score < threshold:
        continue
    out.append({"text": c["text"], "doc": names.get(c["doc"], "document"), "score": round(float(score), 3)})
```

`_cos` is a hand-rolled dot-product and norm loop with a `1e-9` epsilon. At up to 1200 vectors per user, exact search is fast, dependency-free, and has zero recall loss, so an index would be pure complexity. The defaults are `k=5` with a 0.35 similarity floor: below that, top-ranked chunks are topical noise, and Aurora's answer stage (see [[Request-Pipeline]]) is built on the contract that no context beats wrong context; a small model handed an off-topic passage will confidently weave it in.

### How results reach the model

The SPA only runs the docs step when the user actually has documents and the planner said the question needs them (`plan.needs_docs`; see [[Request-Pipeline]]). Hits are injected into the current user turn only, tagged `[D1]`, `[D2]`, and so on, with an instruction to cite them. The frontend deliberately never re-feeds retrieved context into later turns, preventing cross-turn context bleed and prompt bloat. Documents can be listed and deleted per document (`GET /api/kb`, `POST /api/kb/delete`), and deletion removes both the metadata row and every chunk carrying that doc id.

---

## 2. Long-term memory: profile distillation

Aurora's "memory" is not a transcript log. It is a short, continuously rewritten profile of durable personal facts, distilled in the background by a small model (`llama3.2:3b`) with a JSON-schema-constrained response at temperature 0.2.

### The update loop

After an exchange completes and the conversation is saved, the client fires `POST /api/memory/update` with the last few messages (it sends 6; the server additionally caps at the last 8, each truncated to 800 characters). The endpoint returns immediately; distillation runs on a daemon thread, with a per-user in-flight set so concurrent requests for the same user coalesce instead of stacking. The model receives the current profile plus the recent messages and rewrites the whole profile; the result is capped (around 10 bullet lines requested, 3000 characters stored).

### What it refuses to remember

The distillation prompt is the interesting part. It restricts the profile to name, role and expertise, stable interests, and reply-style preferences, and then spends most of its length forbidding the obvious failure mode, with concrete counter-examples baked into the prompt itself:

> "CRITICAL: do NOT record the SUBJECT or TOPIC of any question, the content of a single task, or a one-off request/instruction. For example, if the user asked about grief, SQL, or asked you to 'write a novel framework', that is a task — NOT a fact about them — and must NEVER appear in the profile. A profile line must describe the person (e.g. '- Prefers concise answers'), never what a chat was about."

Without this, a 3B distiller happily turns one question about grief into a permanent "user is interested in grief" line. The prompt also forbids inventing facts, forbids copying its own placeholder wording, and allows an explicitly empty result (`{"profile": ""}`) when there is nothing durable to record.

The profile is injected into every system prompt as background ("use it to personalize your tone and answers naturally; don't recite it back unless they ask"), and the UI shows it verbatim in a Memory panel with a one-click clear (`POST /api/memory/clear`).

### Privacy: deletion rebuilds, never subtracts

An incrementally rewritten profile has a privacy problem: it cannot un-learn. If a user deletes a chat, facts distilled from it would silently persist. Aurora's answer is to make chat deletion trigger a full rebuild from scratch:

```python
remaining = remaining[-25:]
save_memory(user, "")                      # wipe first — deleted chat's facts gone
if remaining:
    _extract_and_save(user, remaining, "")  # re-derive purely from what's left
```

`DELETE /api/conversations/<id>` checks whether the deleted chat contained any real user message; if so, it wipes the profile immediately and re-derives it in the background from only the surviving conversations (the last 25 user messages across them, 500 characters each), with an empty string as the base profile so nothing from the old one can leak through. The wipe-first ordering matters: even if the re-derivation fails, the deleted chat's information is already gone. See [[Security-and-Multi-User-Design]] for the broader isolation model.

---

## 3. Teacher→student lessons (in-context distillation)

When Aurora's mixture-of-experts routing (a cascade currently gated off by the hardcoded `moeOn=false` flag; see [[Architecture]]) escalates a hard question to a stronger local model, or a rescue pass fires because the fast model produced nothing usable, the result is expensive. The lessons system makes each such escalation pay twice: once for the user, and once as a stored, reusable lesson that lets the small student model handle the same type of question by itself next time.

```mermaid
sequenceDiagram
    participant U as User
    participant S as Student (small model)
    participant T as Teacher (strong model)
    participant L as lessons store
    U->>S: hard question (first time)
    S--xU: fails / routed off
    T->>U: correct answer
    T->>L: lessons_add: 3B distills a one-line APPROACH + question embedding
    U->>S: similar question (later)
    L->>S: lessons_find: approach at cosine >= 0.78
    S->>U: answers itself, no escalation
```

### Capture (`lessons_add` / `lessons_distill`)

After any strong-model answer of substance (routed or rescue), the client posts the `(question, answer)` pair to `/api/lessons/add`. A 3B model then distills it at temperature 0, and it is prompted to produce a rule, not the answer:

> "You write a single short REUSABLE RULE that teaches a weaker model how to approach a TYPE of question, given one solved example. The rule must generalize to similar questions, name the key distinction or method, and NOT just restate this one answer."

The source comment states the rationale in six words: "an approach generalizes; a stale answer misleads." A cached answer is wrong the moment the world changes; a method for reaching the answer is not. The stored item is `{ts, q, answer, approach, emb}`, the question embedded with the `search_document:` prefix, capped at 280 characters of approach and 2000 items total.

### Retrieval (`lessons_find`)

Before escalating a hard question, the frontend first asks `/api/lessons/find`. Retrieval is the same brute-force cosine machinery as the knowledge base, but with a much stricter 0.78 threshold (versus 0.35 for documents) and `k=1`. The asymmetry is intentional: a document chunk merely informs an answer, so loose matches are acceptable; a lesson directs the student's reasoning, and a loosely related approach actively misleads a small model. One more guard skips degenerate matches:

```python
for score, it in scored[:k]:
    if score < threshold or _mh_norm(it["q"]) == _mh_norm(q):   # skip near-identical duplicates of the same question
        continue
    out.append({"q": it["q"], "approach": it["approach"], "answer": it["answer"], "sim": round(float(score), 3)})
```

When a lesson hits, the frontend keeps routing on the fast student model instead of escalating, injects the approach into the answer prompt ("A proven APPROACH for this type of question, learned from a stronger model solving a similar one earlier, apply it: ..."), and surfaces the decision in the reply's strategy note, the routing trace shown in [[Examples-and-Walkthroughs]].

### The same file is a fine-tuning dataset

Because every item stores the full `(question, answer, approach)` triple with a timestamp, the lessons store doubles as a growing SFT dataset: each record is a training example authored by the strong model, curated by the fact that it survived Aurora's grounding gates (see [[Fact-Checking-and-Web-Search]]). In-context distillation is the immediate payoff; weight-level distillation of the student model is the deferred one, from data the system accumulates as a side effect of normal use.

---

## 4. Daily welcome suggestions

The welcome screen's example prompts are regenerated once per day by `llama3.2:3b` at temperature 0.9 with a JSON-schema-constrained response. `GET /api/suggestions` never blocks on this: it checks whether the stored list is date-stamped today, kicks a background regeneration if not (a lock-guarded flag prevents pile-ups), and serves the existing list, or a hardcoded default set, in the meantime. Generated items are validated (strings of 3 to 80 characters, at least 4 of them) before they replace the stored list, so a malformed model response can never blank the welcome screen.

---

## Parameter reference

| Parameter | Value | Where |
|---|---|---|
| Embedding model | `nomic-embed-text` (Ollama `/api/embed`) | all three subsystems |
| Task prefixes | `search_document:` / `search_query:` | indexing / querying |
| Chunk size / overlap | 900 chars / 150 chars | `_chunk` |
| Chunks per document (cap) | 250 | `_chunk` |
| Chunks per user (cap) | 1200, most recent kept | `kb_add` |
| KB search | top 5, cosine ≥ 0.35 | `kb_search` |
| Extracted text cap | 16,000 chars (`MAX_DOC_CHARS`) | `/api/extract` |
| Upload size cap | 25 MB | `/api/extract` |
| Memory distiller | `llama3.2:3b`, temp 0.2, JSON schema | `_extract_and_save` |
| Memory input | last 8 messages × 800 chars | `_update_memory_bg` |
| Rebuild input | last 25 surviving user messages × 500 chars | `_rebuild_memory_bg` |
| Profile cap | around 10 lines requested; 3000 chars stored | prompt / `save_memory` |
| Lesson retrieval | k = 1, cosine ≥ 0.78, near-duplicate skip | `lessons_find` |
| Lesson store cap | 2000 items; approach ≤ 280 chars | `lessons_add` |
| Suggestion regen | daily, `llama3.2:3b`, temp 0.9, 4 to 8 items validated | `regenerate_suggestions` |

Endpoint request and response shapes for `/api/kb/*`, `/api/memory/*`, `/api/lessons/*`, `/api/extract`, and `/api/suggestions` are documented in [[API-Reference]]. How these retrieval steps slot into a live request is covered in [[Request-Pipeline]]; the guided-course system that shares the same small-model toolkit is in [[Teaching-Mode]].
