# API Reference

Aurora's backend is a single stdlib-only Python file exposing a JSON-over-HTTP API from one `BaseHTTPRequestHandler` subclass (`Handler`, served by `ThreadingHTTPServer` on port 8080 by default; the port is overridable as the first CLI argument). There is no web framework: routing is explicit `if path == ...` dispatch in `do_GET`, `do_POST`, and `do_DELETE`, which keeps the entire request surface auditable in one place. `do_PATCH` is literally `return self.do_POST()`, so `PATCH` and `POST` are interchangeable on every write endpoint.

This page documents every endpoint. For how the frontend chains them into a full answer, see [[Request-Pipeline]]; for the engines behind the heavier endpoints, see [[Knowledge-Graph-Engine]], [[Fact-Checking-and-Web-Search]], [[RAG-and-Memory]] and [[Teaching-Mode]].

## Table of contents

| Group | Endpoints |
|---|---|
| [Conventions](#conventions) | auth model, error shapes, content types |
| [Auth & session](#auth--session) | `POST /api/login` · `POST /api/logout` · `GET /api/me` · `POST /api/change-password` |
| [Conversations](#conversations) | `GET /api/conversations` · `POST /api/conversations` · `GET /api/conversations/{id}` · `POST|PATCH /api/conversations/{id}` · `DELETE /api/conversations/{id}` |
| [Models & platform](#models--platform) | `GET /api/tags` · `GET /api/version` · `GET /api/cloudmodels` · `GET /api/usage` · `GET /api/suggestions` |
| [Personal memory](#personal-memory) | `GET /api/memory` · `POST /api/memory/update` · `POST /api/memory/clear` |
| [Knowledge base (RAG)](#knowledge-base-rag) | `GET /api/kb` · `POST /api/kb/add` · `POST /api/kb/delete` · `POST /api/kb/search` |
| [Reasoning pipeline](#reasoning-pipeline) | `POST /api/plan` · `POST /api/research` · `POST /api/verify` · `POST /api/multihop` |
| [Teaching mode](#teaching-mode) | `POST /api/lessons/find` · `POST /api/lessons/add` · `POST /api/lessonplan` · `POST /api/quiz` |
| [Tool endpoints](#tool-endpoints) | `POST /api/calc` · `POST /api/websearch` · `POST /api/vision` · `POST /api/extract` |
| [Streaming inference](#streaming-inference) | `POST /api/chat` · `POST /api/generate` |

---

## Conventions

**Base URL.** All examples assume `http://localhost:8080` (in production this is the lab GPU VM; see [[Deployment-and-Infrastructure]]).

**Authentication.** Session-cookie auth. `POST /api/login` sets an `aurora_session` cookie (`HttpOnly; SameSite=Lax; Path=/`, 30-day TTL). Every endpoint except `/api/login`, `/api/logout`, and the SPA itself (`GET /`) requires that cookie; `GET /api/me` is the probe the frontend uses to decide whether to show the login screen. Sessions are random 32-byte URL-safe tokens (`secrets.token_urlsafe(32)`), validated server-side against a session store; nothing meaningful is stored in the cookie itself. Details in [[Security-and-Multi-User-Design]].

Seed accounts come from `AURORA_USERS`, a comma-separated environment variable (default just `demo`); each seeded account's initial password equals its username and is flagged `must_change`, which the frontend enforces on first login.

**Errors.** The conventions are deliberately simple:

| Situation | Response |
|---|---|
| No/expired session on a protected endpoint | `401` `{"error": "not logged in"}` |
| Bad credentials on login | `401` `{"error": "Invalid username or password"}` |
| Missing/invalid input (e.g. empty search query, bad base64) | `400` `{"error": "..."}` |
| Conversation id not found (or not yours) | `404` `{"error": "not found"}` |
| Uploaded file over 25 MB | `413` `{"error": "file too large (max 25 MB)"}` |
| Ollama backend unreachable | `502` `{"error": "Ollama unreachable: ..."}` / `{"error": "Model backend unreachable: ..."}` |
| Unknown route | plain `404` (`send_error`) |

**Fail-open pipeline stages.** A deliberate design decision: endpoints that are optional enhancement stages of an answer (`/api/verify`, `/api/vision`, `/api/websearch`, and the LLM-backed generators like `/api/plan`) return HTTP 200 with a degraded payload on internal failure rather than a 5xx. The claim verifier's exception path returns `{"verdict": "ok", ...}` and web search errors return `{"results": [], "error": "..."}`. The reasoning: a broken helper model must never blank out an otherwise good answer; the frontend treats a degraded payload as "skip this stage" and continues. Hard failures are reserved for things the caller genuinely cannot proceed without (auth, the model backend itself).

**Content types.** Request and response bodies are `application/json` (`Cache-Control: no-store`), except `/api/chat` and `/api/generate`, which stream `application/x-ndjson` with chunked transfer encoding. `OPTIONS` on any path returns `204`. Every request body is read exactly once and cached (`_read_body`) so early error replies still drain the socket; the handler instance is reused across HTTP/1.1 keep-alive requests, so a half-read body would corrupt the next request on the connection. The mechanism is dissected in [[Security-and-Multi-User-Design]] under "Streaming-proxy and keep-alive hygiene".

---

## Auth & session

### `POST /api/login`

Auth: none. Verifies the password with salted PBKDF2 (`verify_pw`) and mints a session.

Request:
```json
{"username": "demo", "password": "demo"}
```

Response `200` (sets the `aurora_session` cookie):
```json
{"username": "demo", "must_change": true, "web_search": true}
```

`401` `{"error": "Invalid username or password"}` on failure, the same message for unknown user and wrong password, so the endpoint doesn't leak which usernames exist.

```bash
curl -c cookies.txt -X POST http://localhost:8080/api/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo","password":"demo"}'
```

### `POST /api/logout`

Auth: none required (it just drops whatever session the cookie names). Response `200` `{"ok": true}` with a cookie-clearing `Set-Cookie` (`Max-Age=0`).

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/logout
```

### `GET /api/me`

Auth: cookie. The session probe. `200` with the same shape as login, or `401` `{"error": "not logged in"}`.

```bash
curl -b cookies.txt http://localhost:8080/api/me
```

### `POST /api/change-password`

Auth: cookie. Re-verifies the current password, rejects new passwords under 4 characters, then, the interesting part, revokes every other session belonging to this user while keeping the caller's, so changing a password actually locks out anyone else signed in on the account:

```python
# revoke this user's other sessions (keep the caller's) so changing the
# password actually locks out anyone else signed in as them
cur_tok = self._cookie_token()
sess = get_sessions()
for t in [t for t, r in sess.items() if r.get("user") == u and t != cur_tok]:
    sess.pop(t, None)
```

Request:
```json
{"current": "demo", "new": "s3cure-pass"}
```

Response `200` `{"ok": true}` · `400` `{"error": "Current password is incorrect"}` · `400` `{"error": "New password must be at least 4 characters"}`.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/change-password \
  -H 'Content-Type: application/json' \
  -d '{"current":"demo","new":"s3cure-pass"}'
```

---

## Conversations

Conversations are per-user JSON files keyed by a 16-hex-char id (`secrets.token_hex(8)`); the route regex `^/api/conversations/([a-f0-9]{16})$` doubles as input validation, so a malformed id can never reach the filesystem layer. A user can only ever see their own conversations; the username from the session is baked into every storage path.

### `GET /api/conversations`

Auth: cookie. Lists conversation metadata (never messages, so the list stays cheap), newest-updated first.

Response `200`:
```json
{"conversations": [
  {"id": "9f2c4a1b8e3d5f07", "title": "New chat", "created": 1755400000,
   "updated": 1755400120, "model": "llama3.2:3b"}
]}
```

```bash
curl -b cookies.txt http://localhost:8080/api/conversations
```

### `POST /api/conversations`

Auth: cookie. Empty body. Creates a conversation and returns the full object:

```json
{"id": "9f2c4a1b8e3d5f07", "title": "New chat", "created": 1755400000,
 "updated": 1755400000, "model": "", "messages": []}
```

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/conversations
```

### `GET /api/conversations/{id}`

Auth: cookie. Returns the full conversation object (as above, with `messages`), or `404` `{"error": "not found"}`.

```bash
curl -b cookies.txt http://localhost:8080/api/conversations/9f2c4a1b8e3d5f07
```

### `POST | PATCH /api/conversations/{id}`

Auth: cookie. Partial update, each of `title`, `messages`, `model` is applied only if present (`title` capped at 200 chars, `model` at 120). `updated` is bumped server-side. Returns the updated object, or `404`.

```bash
curl -b cookies.txt -X PATCH http://localhost:8080/api/conversations/9f2c4a1b8e3d5f07 \
  -H 'Content-Type: application/json' \
  -d '{"title":"Transformer questions","messages":[{"role":"user","content":"What is attention?"}]}'
```

### `DELETE /api/conversations/{id}`

Auth: cookie. Deletes the conversation file, and has a privacy side effect worth calling out: if the deleted chat contained any real user messages, the server kicks off `rebuild_memory(u)`, a background job that wipes the user's memory profile and re-derives it from only the surviving conversations. Deleting a chat therefore genuinely removes its facts from future personalization, instead of leaving them fossilized in the profile (see [[RAG-and-Memory]]).

```python
conv = get_convo(u, cid)
had = bool(conv and any(x.get("role") == "user" and x.get("content") for x in conv.get("messages", [])))
ok = delete_convo(u, cid)
if ok and had:
    rebuild_memory(u)   # scrub the deleted chat's info from memory
return self._send(200, {"ok": ok})
```

Response `200` `{"ok": true}` (or `{"ok": false}` if the id didn't exist).

```bash
curl -b cookies.txt -X DELETE http://localhost:8080/api/conversations/9f2c4a1b8e3d5f07
```

---

## Models & platform

### `GET /api/tags` · `GET /api/version`

Auth: cookie. Transparent read-only proxies to the local Ollama daemon (`AURORA_OLLAMA`, default `http://127.0.0.1:11434`), same paths, same JSON. Proxying instead of letting the browser hit Ollama directly means Ollama never needs to be network-exposed and every model-list request still goes through Aurora's auth. `502` `{"error": "Ollama unreachable: ..."}` if the daemon is down.

```bash
curl -b cookies.txt http://localhost:8080/api/tags
```

### `GET /api/cloudmodels`

Auth: cookie. Returns the hardcoded list of currently live Ollama cloud models only if an Ollama account key is configured (`ollama_api_key` in `config.json` or the `OLLAMA_API_KEY` env var); otherwise an empty list, so the frontend simply doesn't render cloud options.

```json
{"models": ["gpt-oss:120b-cloud", "gpt-oss:20b-cloud"]}
```

```bash
curl -b cookies.txt http://localhost:8080/api/cloudmodels
```

### `GET /api/usage`

Auth: cookie. Fetches the Ollama cloud account's rate-limit status (`https://ollama.com/api/usage`) and normalizes it for the UI's quota meter: percentages, seconds until the hourly session window and weekly window reset, and per-model request counts.

Response `200`:
```json
{"available": true, "session_pct": 12, "weekly_pct": 40,
 "session_reset_sec": 1740, "weekly_reset_sec": 512000,
 "models": [{"name": "gpt-oss:120b-cloud", "requests": 17}]}
```

(`{"available": false}` when no key is configured; `{"available": false, "error": "..."}` on upstream failure, fail-open, never a 5xx.)

```bash
curl -b cookies.txt http://localhost:8080/api/usage
```

### `GET /api/suggestions`

Auth: cookie. Returns the welcome-screen prompt suggestions. If today's list hasn't been generated yet, the call serves the existing list immediately and kicks a background thread to regenerate a fresh batch with the local model (structured-output JSON schema, temperature 0.9); the endpoint never blocks on an LLM call.

```json
{"suggestions": ["Explain how DNS works", "Write a haiku about rain"]}
```

```bash
curl -b cookies.txt http://localhost:8080/api/suggestions
```

---

## Personal memory

A per-user plain-text bullet profile (max 3000 chars) distilled from conversations by a small local model, used to personalize replies. Full design in [[RAG-and-Memory]].

### `GET /api/memory`

Auth: cookie. Response `200` `{"profile": "- Prefers concise answers\n- Works in bioinformatics"}` (empty string if none).

```bash
curl -b cookies.txt http://localhost:8080/api/memory
```

### `POST /api/memory/update`

Auth: cookie. Hands the last few messages to a background extraction thread (deduplicated per user; a second call while one is running is a no-op) and returns immediately. The extractor is prompted to record only durable personal facts, never the topic of a single chat.

Request: `{"messages": [{"role": "user", "content": "..."}]}`. Response `200` `{"ok": true}` (always, the work is async).

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/memory/update \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"I am a PhD student, keep answers short."}]}'
```

### `POST /api/memory/clear`

Auth: cookie. Empty body. Wipes the profile. Response `200` `{"ok": true}`.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/memory/clear
```

---

## Knowledge base (RAG)

Per-user document store: text is chunked (900 chars, 150 overlap, max 250 chunks per add), embedded through Ollama's `/api/embed` with the nomic task prefixes (`search_document:` / `search_query:`), and searched by cosine similarity with a 0.35 relevance threshold. Per-user corpus is capped at 1200 chunks. See [[RAG-and-Memory]].

### `GET /api/kb`

Auth: cookie. Response `200`:
```json
{"docs": [{"id": "a1b2c3d4e5f6", "name": "thesis.pdf", "added": 1755400000, "nchunks": 42}],
 "chunks": 42}
```

```bash
curl -b cookies.txt http://localhost:8080/api/kb
```

### `POST /api/kb/add`

Auth: cookie. Takes already-extracted text (pair it with `/api/extract` for binary files). Response reports how many chunks were embedded and stored; `{"ok": false, "chunks": 0}` if the text was empty or embedding failed.

Request: `{"name": "thesis.pdf", "text": "...full document text..."}` → `200` `{"ok": true, "chunks": 42}`.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/kb/add \
  -H 'Content-Type: application/json' \
  -d '{"name":"notes.txt","text":"The hippocampus consolidates episodic memory during sleep."}'
```

### `POST /api/kb/delete`

Auth: cookie. Removes a document and all its chunks. Request `{"id": "a1b2c3d4e5f6"}` → `200` `{"ok": true}`.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/kb/delete \
  -H 'Content-Type: application/json' -d '{"id":"a1b2c3d4e5f6"}'
```

### `POST /api/kb/search`

Auth: cookie. Embeds the query and returns the top-`k` chunks above the similarity threshold.

Request: `{"query": "memory consolidation", "k": 5}` → Response `200`:
```json
{"results": [{"text": "The hippocampus consolidates...", "doc": "notes.txt", "score": 0.71}]}
```

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/kb/search \
  -H 'Content-Type: application/json' -d '{"query":"memory consolidation","k":5}'
```

---

## Reasoning pipeline

These four endpoints are the server-side brains the frontend orchestrates per user message (the full loop is diagrammed in [[Request-Pipeline]]). All are LLM-backed with structured-output JSON schemas and temperature 0, and all fail open.

### `POST /api/plan`

Auth: cookie. The fused planner and router: one structured LLM call classifies the message and rewrites it into a standalone search query, then deterministic regex "force" rules override the model where small routers are known to under-trigger (multi-hop chains, superlatives, volatile statistics). Routing runs on the selected model only if it's a capable (4B or larger) local model; tiny and cloud models are swapped for the dependable local 3B, because routing is many cheap structured calls where small models hallucinate and cloud calls would burn quota.

Request:
```json
{"message": "Who is the CEO of the company that makes the iPhone?",
 "recent": [{"role": "user", "content": "..."}],
 "has_docs": false, "model": "llama3.2:3b"}
```

Response `200`:
```json
{"query": "CEO of the company that makes the iPhone", "depth": "deep",
 "needs_web": true, "needs_docs": false, "needs_calc": false, "calc_expr": "",
 "multihop": true, "verify_query": "", "hard": true, "model": "llama3.2:3b"}
```

`depth` is `"none" | "quick" | "deep"`; `verify_query` is a neutral query for checking a loaded question's presupposition; the exception path returns a safe do-nothing plan (`depth: "none"`, every flag false except `needs_docs`, which mirrors `has_docs`).

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/plan \
  -H 'Content-Type: application/json' \
  -d '{"message":"Who is the CEO of the company that makes the iPhone?","recent":[],"has_docs":false}'
```

### `POST /api/research`

Auth: cookie. The iterative research director: given the question and the snippet texts gathered so far, decides whether coverage is sufficient or emits up to 2 follow-up queries (with `verify: true` when a query's purpose is cross-checking a single-sourced claim rather than filling a gap). `mode: "quick"` relaxes the bar to "one consistent statement of the fact".

Request: `{"question": "...", "findings": ["snippet ...", "snippet ..."], "mode": "deep", "model": null}`

Response `200`: `{"sufficient": false, "verify": true, "queries": ["MICHAEL 2026 box office confirmed"]}`, or `{"sufficient": true, "verify": false, "queries": []}` (also the failure fallback, so a dead router model ends the loop instead of hanging it).

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/research \
  -H 'Content-Type: application/json' \
  -d '{"question":"How does mRNA vaccine work?","findings":["Snippet about lipid nanoparticles"],"mode":"deep"}'
```

### `POST /api/verify`

Auth: cookie. The claim verifier ([[Fact-Checking-and-Web-Search]]): judges a drafted answer only against its own numbered sources, catching the case where a token exists in the sources but the claimed relationship doesn't (a real film wrongly attributed to a director). It returns structured JSON that the client edits in code; the verifier's prose never reaches the user.

Request: `{"question": "...", "answer": "draft ...", "sources": "[1] ... [2] ...", "model": null}`

Response `200`:
```json
{"ok": true, "model": "llama3.2:3b", "verdict": "revise",
 "core_supported": true, "unsupported_claims": ["Avengers: Infinity War"]}
```

`verdict` is `"ok" | "revise" | "abstain"`, with server-side consistency repairs (an `abstain` with a supported core is downgraded, a `revise` with no concrete claims becomes `ok`). The exception path is the canonical fail-open:

```python
except Exception as e:
    log("verify failed: %s" % e)
    return {"ok": True, "model": router, "verdict": "ok", "core_supported": True,
            "unsupported_claims": []}   # FAIL-OPEN: never blank a good answer
```

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/verify \
  -H 'Content-Type: application/json' \
  -d '{"question":"Who directed Jaws?","answer":"Steven Spielberg directed Jaws.","sources":"[1] Jaws (1975), directed by Steven Spielberg."}'
```

### `POST /api/multihop`

Auth: cookie. Runs the Wikidata knowledge-graph multi-hop engine ([[Knowledge-Graph-Engine]]): deterministic question decomposition into a seed entity plus relation hops (or a two-set combine), single-hop resolution against Wikidata/Wikipedia with web fallback, and recomposition in code rather than in model weights.

Request: `{"question": "Which countries border both France and Spain?", "rewritten": ""}`

Response `200` on success:
```json
{"ok": true, "multihop": true, "context": "...evidence text...", "final": "Andorra",
 "steps": [{"op": "knowledge graph — Wikidata intersect", "a": "Andorra"}],
 "sources": [{"title": "...", "url": "...", "content": "..."}],
 "graph": {"nodes": [{"id": "andorra", "label": "Andorra"}],
           "edges": [{"source": "france", "target": "andorra", "rel": "borders", "confidence": "extracted"}]}}
```

`graph` is a typed knowledge subgraph (nodes and edges with `extracted`/`inferred` confidence) the frontend renders as a visual trace; it is `null` when the answer came through the web path. When the engine can't ground an answer it returns `{"ok": false, "multihop": true}` and the frontend falls back to the normal web pipeline; the engine refuses to guess.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/multihop \
  -H 'Content-Type: application/json' \
  -d '{"question":"Which countries border both France and Spain?","rewritten":""}'
```

---

## Teaching mode

Two distinct systems share this section: lessons (teacher→student distillation, where a strong model rescues a question the small model failed, and the solved example is distilled into a one-line reusable rule, embedded, and retrieved for future similar questions, the same file doubling as an SFT dataset) and courses/quizzes (the user-facing tutoring UI). See [[Teaching-Mode]].

### `POST /api/lessons/find`

Auth: cookie. Embedding-similarity retrieval over stored lessons (cosine ≥ 0.78, near-identical duplicates of the same question skipped).

Request: `{"question": "Which planet has the most moons?"}` → Response `200`:
```json
{"lessons": [{"q": "Which country has the most time zones?",
  "approach": "For 'most X' questions, compare the actual counts per candidate rather than assuming the largest entity wins.",
  "answer": "France", "sim": 0.81}]}
```

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/lessons/find \
  -H 'Content-Type: application/json' -d '{"question":"Which planet has the most moons?"}'
```

### `POST /api/lessons/add`

Auth: cookie. Stores a solved `(question, answer)` pair: the local 3B distills a one-sentence generalized rule, the question is embedded, and the lesson is appended (capped at 2000 items).

Request: `{"question": "...", "answer": "..."}` → `200` `{"ok": true, "approach": "...the distilled rule..."}` (`{"ok": false}` if either side is under 6 chars).

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/lessons/add \
  -H 'Content-Type: application/json' \
  -d '{"question":"Which country has the most time zones?","answer":"France, with 12 time zones."}'
```

### `POST /api/lessonplan`

Auth: cookie. Builds a progressive course outline for a broad topic, or deliberately refuses to: the model is instructed to return an empty lesson list for single-concept questions, and the server only declares `is_course` when at least 3 lessons came back, because the model classifies badly but writes lessons well.

Request: `{"topic": "teach me machine learning", "recent": []}` → Response `200`:
```json
{"is_course": true, "title": "Machine Learning",
 "lessons": [{"title": "What is Learning?", "focus": "How models generalize from data."}]}
```

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/lessonplan \
  -H 'Content-Type: application/json' -d '{"topic":"teach me machine learning","recent":[]}'
```

### `POST /api/quiz`

Auth: cookie. Generates a 5-question multiple-choice quiz. If `taught` (the actual lesson content shown to the user) is provided, questions are constrained to that exact material rather than general knowledge. Malformed questions are dropped server-side (exactly 4 options enforced, out-of-range `correct` coerced to 0).

Request: `{"topic": "Machine Learning", "lessons": ["What is Learning?"], "taught": [{"title": "...", "content": "..."}]}`

Response `200`:
```json
{"questions": [{"q": "What does a loss function measure?",
  "options": ["Model error", "Dataset size", "GPU memory", "Training time"],
  "correct": 0, "explanation": "Loss quantifies prediction error."}]}
```

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/quiz \
  -H 'Content-Type: application/json' \
  -d '{"topic":"Machine Learning","lessons":["What is Learning?"]}'
```

---

## Tool endpoints

### `POST /api/calc`

Auth: cookie. A safe arithmetic evaluator: an AST walker over a whitelist of operators, math functions, and constants; no `eval`, no code execution. It also normalizes the notation LLMs actually emit (leading `FV =` assignments, currency signs, thousands commas, postfix `%` to `/100`, `^` to `**`) so valid math isn't rejected, and bounds exponents and result size so it can't be used as a CPU bomb.

Request: `{"expr": "4500*(1+0.065)**12"}` → Response `200` `{"ok": true, "result": 9580.933086953124}`, or `{"ok": false, "error": "division by zero"}`. Float results that are whole numbers come back as integers (`sqrt(15129)` becomes `123`). Note the error is inside a `200`: to the pipeline a failed calc is data, not a transport failure.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/calc \
  -H 'Content-Type: application/json' -d '{"expr":"sqrt(15129)"}'
```

### `POST /api/websearch`

Auth: cookie. Runs the fallback search chain: Brave (if `brave_api_key` set), then SearXNG (if `searxng_url` set), then DuckDuckGo HTML (keyless), then Wikipedia (keyless, overlap-gated), then optionally Ollama's paid web search (only when `allow_ollama_web: true` in `config.json`, because it costs account quota). SearXNG instant answers and knowledge panels ride at the front of the results, and a supersession-reconcile pass floats any "X overtook Y" or "now the #1" source above stale ranking tables before returning (see [[Fact-Checking-and-Web-Search]]).

Request: `{"query": "highest-grossing film 2026", "max_results": 8}` (query capped at 400 chars, `max_results` clamped to 1 to 10)

Response `200`:
```json
{"results": [{"title": "...", "url": "https://...", "content": "...snippet..."}],
 "backend": "duckduckgo", "weak": false, "error": null}
```

`backend` names which provider actually served the results; `weak: true` marks low-confidence output (Wikipedia keyword fallback, or nothing found). `400` `{"error": "empty query"}` for a blank query; provider failures return `200` with `results: []` and an `error` string.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/websearch \
  -H 'Content-Type: application/json' -d '{"query":"highest-grossing film 2026","max_results":5}'
```

### `POST /api/vision`

Auth: cookie. Internal pipeline step, not a general endpoint: the fixed vision model (`llava:7b`, hidden from the model picker) produces an exhaustive factual description of an image, every object, all visible text transcribed, which the frontend then feeds as context to whichever model the user actually selected. This lets every model "see" images while only one vision model occupies VRAM.

Request: `{"image_b64": "<base64 image>", "prompt": "optional custom instruction"}`

Response `200` `{"description": "A whiteboard covered in..."}`, or, on failure, `200` `{"description": "", "error": "Could not analyze the image (...)"}` (fail-open). `400` `{"error": "no image"}` if `image_b64` is missing.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/vision \
  -H 'Content-Type: application/json' \
  -d "{\"image_b64\":\"$(base64 -w0 photo.jpg)\"}"
```

### `POST /api/extract`

Auth: cookie. Server-side text extraction from an uploaded file (base64-encoded), for feeding into chat context or `/api/kb/add`. Hard limits: 25 MB upload, extracted text truncated to 16,000 chars (`MAX_DOC_CHARS`) so it fits the model context; the response tells you when that happened.

Request: `{"name": "paper.pdf", "content_b64": "<base64 bytes>"}`

Response `200` `{"name": "paper.pdf", "text": "...", "chars": 48210, "truncated": true}`. Extraction failure returns `200` with `"text": ""` and an `error` string; `400` `{"error": "bad file data"}`; `413` `{"error": "file too large (max 25 MB)"}`.

```bash
curl -b cookies.txt -X POST http://localhost:8080/api/extract \
  -H 'Content-Type: application/json' \
  -d "{\"name\":\"paper.pdf\",\"content_b64\":\"$(base64 -w0 paper.pdf)\"}"
```

---

## Streaming inference

### `POST /api/chat` · `POST /api/generate`

Auth: cookie. The core inference endpoints: authenticated streaming proxies that accept the standard Ollama request body unchanged and re-chunk the upstream NDJSON stream to the browser line by line (`Content-Type: application/x-ndjson`, `Transfer-Encoding: chunked`, explicit `flush()` per line so tokens render as they arrive).

The one piece of routing logic is the cloud-model dispatch: a model name ending in `-cloud` is sent to `https://ollama.com` with the account key as a bearer token instead of the local daemon, same request shape, same streaming loop, so the frontend is completely agnostic about where inference runs:

```python
if isinstance(model, str) and model.endswith("-cloud"):   # cloud model → run on Ollama's cloud, not the local box
    key = get_web_key()
    if not key:
        return self._send(400, {"error": "Cloud models need an Ollama account key in config.json"})
    target = "https://ollama.com" + path
    headers["Authorization"] = "Bearer " + key
```

```mermaid
sequenceDiagram
    participant B as Browser (SPA)
    participant A as Aurora Handler
    participant L as Local Ollama
    participant C as ollama.com (cloud)
    B->>A: POST /api/chat (cookie + Ollama JSON body)
    A->>A: auth check, parse "model"
    alt model ends in "-cloud"
        A->>C: POST /api/chat + Bearer key
        C-->>A: NDJSON token stream
    else local model
        A->>L: POST /api/chat
        L-->>A: NDJSON token stream
    end
    loop each NDJSON line
        A-->>B: chunked line + flush
    end
```

Error behavior: upstream HTTP errors are relayed with the upstream status code and body; an unreachable backend is `502` `{"error": "Model backend unreachable: ..."}`; a `-cloud` model with no configured key is `400`. If the browser disconnects mid-stream (`BrokenPipeError` / `ConnectionResetError`), the upstream connection is closed promptly so an abandoned generation doesn't keep burning GPU time. The proxy timeout is 900 s to accommodate long generations; the response body itself is exactly Ollama's NDJSON, one JSON object per line, final line carrying `"done": true` (see Ollama's API docs for the message schema).

Request (identical to Ollama's `/api/chat`):
```json
{"model": "llama3.2:3b", "stream": true,
 "messages": [{"role": "user", "content": "Explain beam search in two sentences."}]}
```

```bash
curl -N -b cookies.txt -X POST http://localhost:8080/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2:3b","stream":true,"messages":[{"role":"user","content":"Explain beam search in two sentences."}]}'
```

(`-N` disables curl buffering so you see tokens live. Swap the model for `gpt-oss:120b-cloud` to exercise the cloud path.)

---

### See also

- [[Request-Pipeline]]: how the frontend sequences plan, search, multihop, draft, and verify per message
- [[Examples-and-Walkthroughs]]: full transcripts of these endpoints working together
- [[Security-and-Multi-User-Design]]: sessions, hashing, per-user isolation
- [[Architecture]]: why one file, no framework, stdlib only
