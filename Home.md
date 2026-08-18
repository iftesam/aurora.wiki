# Aurora

**Aurora is a self-hosted, multi-user LLM chat platform with zero third-party runtime dependencies.** The entire system is two files: a 2,493-line pure-stdlib Python backend (`server.py`) and a 2,743-line single-file SPA (`index.html`), about 5,200 lines in total, running against [Ollama](https://ollama.com) on the lab GPU VM. There is no `pip install`, no `npm install`, no build step, and no framework. The backend is `http.server`, `urllib`, and `hashlib`. The frontend loads no external script, stylesheet, or font. On top of that minimal base, Aurora adds per-user authentication and private conversation storage, a planner and router, a five-provider web-search chain, a Wikidata knowledge-graph multi-hop engine, per-user RAG and long-term memory, a guided teaching mode, and a claim verifier, so that small local models produce answers they could not produce alone.

![Login](images/login.png)
*The login screen. Accounts are server-side with salted PBKDF2-SHA256 hashing; seeded users must change their password on first sign-in.*

## The core idea

Query decomposition, knowledge-graph traversal, set-logic composition, and answer verification run in deterministic orchestration code, not in model weights. A 3B-parameter model reliably fails at compositional questions like *"which countries share a land border with both the world's most populous country and the country with the largest land area?"* It has to hold two intermediate answers and intersect them, and it confabulates somewhere in the chain. Aurora never asks the model to do that: the model only performs single-hop lookups and classification, and the chaining is code. From the source, at the top of the multi-hop engine:

```python
# ----------------------------- multi-hop: decompose -> solve each single hop -> recompose in code -----------------------------
# Breaks the composition barrier for small models: the model only ever does single-hop lookups; the CHAINING (placeholder
# substitution + set intersection/union/difference) happens deterministically in the harness, not in the model's weights.
```

The set logic itself is literal Python set algebra over Wikidata claim triples, so the composition step cannot hallucinate:

```python
def kg_combine(A, B, relation, comb):
    # answer a 'related to BOTH/either/except' question purely from Wikidata triples. Returns (items, ok).
    qa, qb, pid = _wd_qid(A), _wd_qid(B), _wd_prop(relation)
    if not (qa and qb and pid):
        return [], False
    na, nb = set(_wd_claims(qa, pid)), set(_wd_claims(qb, pid))
    if not (na and nb):
        return [], False
    keys = (na & nb) if comb == "intersect" else (na | nb) if comb == "union" else (na - nb)
```

The same pattern repeats through the codebase:

- **Routing is structured, then overridden deterministically.** A planner call returns typed JSON (`{query, depth, needs_calc, multihop, verify_query, hard}` against a JSON schema at temperature 0), but unambiguous patterns ("borders both X and Y", superlative-plus-relation compositions like "the director of the highest-grossing film", volatile statistics like populations and box-office grosses) are force-routed by regex, because the 3B router silently drops them. See [[Request-Pipeline]].
- **Facts come from structured triples, not free generation.** The knowledge-graph engine resolves entities to Wikidata QIDs, follows curated property maps (forward relations like CEO → `P169` and reverse relations like "films directed by" → `P57`, type-constrained so a stray item can't leak into a filmography), and reads current values by honoring Wikidata's preferred-rank and end-time qualifiers, so "the sitting CEO" means the sitting CEO. See [[Knowledge-Graph-Engine]].
- **Superlatives are read from ranked lists, not recalled.** "The most populous country" is resolved by fetching the current #1 row of the relevant Wikipedia ranked list, so answers that changed recently (India overtaking China in 2023) resolve correctly instead of echoing stale training data.
- **Answers are checked before they ship.** A verifier pass audits the drafted answer against its own sources and returns `ok`, `revise`, or `abstain`, and it fails open, so a network hiccup never blanks a good answer. Deterministic client-side gates catch what the model verifier can't. See [[Fact-Checking-and-Web-Search]].
- **Arithmetic is evaluated, not generated.** A `needs_calc` route sends expressions to an AST-walking safe calculator (arithmetic operators and a small function whitelist, no code execution), so "compound interest on $4,500 at 6.5% for 12 years" is computed exactly.

The result: small, free, locally hosted models answer compositional and current-events questions with an accuracy profile they do not have on their own.

![Chat with a conversation open](images/chat.png)
*A conversation in progress. Responses stream token-by-token through the backend's chunked NDJSON proxy; multi-hop answers show their knowledge-graph trace.*

## System at a glance

```mermaid
flowchart LR
    B["Browser SPA<br/>index.html (single file)"] -->|"JSON / NDJSON streaming"| S["server.py<br/>stdlib-only HTTP server"]
    S -->|"chat, embeddings, vision,<br/>structured routing calls"| O["Ollama<br/>(lab GPU VM)"]
    S --> W["Web search chain<br/>Brave / SearXNG / DuckDuckGo / Wikipedia / Ollama"]
    S --> K["Wikidata + Wikipedia<br/>knowledge graph"]
    S --> D[("data/<br/>users, sessions, chats,<br/>kb, memory, lessons")]
```

Every request is authenticated by cookie session before it can reach Ollama or any user data. The full component breakdown lives in [[Architecture]]; the per-message flow is traced end to end in [[Request-Pipeline]].

## The pipeline, visually

Two of the traces below are real, saved responses replayed in the UI; the other two show the moment Teaching Mode decides a topic is too broad for one reply. Full write-ups of each are on their own pages.

| | |
|---|---|
| ![Multi-hop trace resolving iPhone to Apple to Tim Cook on the knowledge graph](images/multihop.png) | ![Deep web research trace with a research loop and knowledge panel](images/research.png) |
| A multi-hop answer. The knowledge-graph card shows the exact hop-by-hop trace: node QIDs, the Wikidata properties followed, and which edges are extracted triples versus web-inferred. See [[Knowledge-Graph-Engine]]. | A deep-research trace. The research loop shows the initial search, a gap-filling round, and a cross-check round, plus a claim the verifier removed for being unsupported. See [[Fact-Checking-and-Web-Search]]. |
| ![Teaching Mode offering a guided course versus a quick answer for a broad topic](images/teach_offer.png) | ![A lesson in progress with syllabus progress markers and a checkpoint quiz prompt](images/teach_lesson.png) |
| The broad-topic offer. A pattern detector on the client flags "teach me machine learning from scratch" as broad, the server drafts a course outline, and the user chooses a guided course or a single answer. | A lesson in progress. The syllabus shows which lessons are done, which is current, and which are upcoming, with a checkpoint quiz due at lesson 3. See [[Teaching-Mode]]. |

## Feature matrix

| Capability | How it works | Details |
|---|---|---|
| Multi-user auth | Salted PBKDF2-SHA256 (200,000 iterations), constant-time digest compare, 30-day cookie sessions, forced password change for seeded accounts | [[Security-and-Multi-User-Design]] |
| Private conversations | Server-side per-user JSON store; chat IDs validated against `^[a-f0-9]{16}$`; atomic writes via `fsync` and `os.replace`; one user can never read another's chats | [[Security-and-Multi-User-Design]] |
| Streaming chat | Chunked NDJSON proxy to Ollama; models with a `-cloud` suffix transparently route to Ollama's hosted API with a bearer key | [[API-Reference]] |
| Planner / router | One schema-constrained JSON call classifies each message (search depth, calc, multi-hop, false-premise check, "hard" reasoning), with deterministic regex force-routes layered on top | [[Request-Pipeline]] |
| Web search | Five-provider fallback chain: Brave (key) → SearXNG (URL) → DuckDuckGo → Wikipedia → Ollama web search (opt-in), plus supersession detection to reconcile contradictory results | [[Fact-Checking-and-Web-Search]] |
| Knowledge-graph multi-hop | Decompose → resolve entities to Wikidata QIDs → follow forward/reverse property chains → recompose with set intersection/union/difference in code | [[Knowledge-Graph-Engine]] |
| Superlative resolver | Reads the current top row of the matching Wikipedia ranked list, so recently changed superlatives resolve to today's answer | [[Knowledge-Graph-Engine]] |
| Claim verifier | Audits the drafted answer against its own sources; verdicts `ok`, `revise`, or `abstain`; fail-open by design | [[Fact-Checking-and-Web-Search]] |
| Per-user RAG | Document knowledge base per user: 900-char chunks with 150 overlap, `nomic-embed-text` embeddings via Ollama, cosine top-k retrieval with a 0.35 floor | [[RAG-and-Memory]] |
| Long-term memory | Background per-user profile extraction from conversations; rebuilt from scratch when a chat is deleted so removed information is actually forgotten | [[RAG-and-Memory]] |
| Teaching mode | Model-drafted lesson plans (4 to 7 progressive lessons, with an honest "this is not a course" path for narrow topics) plus schema-constrained quizzes | [[Teaching-Mode]] |
| Teacher→student lessons | When a strong model rescues a hard question, a one-sentence reusable approach is distilled, embedded, and retrieved for future similar questions (cosine ≥ 0.78); the same file doubles as an SFT dataset | [[Teaching-Mode]] |
| Safe calculator | AST-walking arithmetic evaluator (operators plus `sqrt`/`log`/`ln`/`exp`/`factorial`), no `eval`, no code execution | [[Request-Pipeline]] |
| Vision & documents | A hidden `llava:7b` "eyes" model describes uploaded images; PDF/DOCX/text extraction feeds documents into chat and the KB | [[RAG-and-Memory]] |
| Voice | Browser-native dictation (SpeechRecognition) and read-aloud (speechSynthesis), with zero external dependencies | [[Architecture]] |
| Deployment | Single Paramiko script: SFTP the two files to the lab GPU VM, restart the service, health-check `GET /` | [[Deployment-and-Infrastructure]] |

![Welcome screen](images/welcome.png)
*The welcome screen after login, with daily model-generated conversation starters and the model picker.*

## Running it

```bash
python server.py 8080     # that's it, no dependencies to install
```

| Setting | Where | Default | Purpose |
|---|---|---|---|
| `AURORA_OLLAMA` | env var | `http://127.0.0.1:11434` | Base URL of the Ollama instance |
| `AURORA_DATA` | env var | `./data` | Root for users, sessions, chats, KB, memory, lessons |
| `AURORA_USERS` | env var | `demo` | Comma-separated accounts seeded on first boot (initial password equals the username; a change is forced on first login) |
| `brave_api_key` | `config.json` | unset | Enables Brave as the primary web-search provider |
| `searxng_url` | `config.json` | unset | Enables a SearXNG instance as the second provider |
| `ollama_api_key` | `config.json` | unset | Enables `-cloud` models and Ollama-hosted web search |
| `allow_ollama_web` | `config.json` | off | Opt-in gate for the Ollama web-search fallback |

Deployment to the lab GPU VM is one command (`python deploy.py`, configured through `AURORA_DEPLOY_*` environment variables rather than constants in the script), detailed in [[Deployment-and-Infrastructure]].

## By the numbers

| Number | What it is |
|---|---|
| **2 files, ~5,200 lines** | The entire platform: `server.py` (2,493) + `index.html` (2,743) |
| **0** | Third-party runtime dependencies (the sole optional extra is `pypdf`, for PDF text extraction) |
| **35** | HTTP endpoints, every one documented with request/response shapes in [[API-Reference]] |
| **5** | Web-search providers in the graceful-degradation chain |
| **200,000** | PBKDF2-SHA256 iterations per password hash, with per-user random salts |
| **900 / 150** | Document chunk size and overlap in characters, tuned for `nomic-embed-text` |
| **0.35 / 0.78** | Cosine floors: loose for document RAG, strict for reusing a distilled lesson |
| **30 days** | Session lifetime; a password change revokes every other session for that account |
| **16 hex chars** | Conversation IDs (`secrets.token_hex(8)`), validated twice before they can touch a filesystem path |
| **25 MB / 16,000 chars** | Upload cap and extracted-text cap per document, keeping any single file inside the model's context budget |
| **6** | Frozen compound questions replayed against the live engine before any release tag is cut |

## Reviewing this in ten minutes

If you are evaluating the engineering rather than the feature list, this path hits the load-bearing decisions fastest:

1. **The multi-hop trace** in [[Examples-and-Walkthroughs]] (§1), a compound question decomposed by regex, hopped on Wikidata triples, and recomposed in code, with the exact JSON the server returns.
2. **The property maps and grounding invariant** in [[Knowledge-Graph-Engine]], where "composition happens in code, not weights" stops being a slogan and becomes set algebra, rank filters, and a refusal to guess.
3. **The force-rules table** in [[Request-Pipeline]]: the model proposes, regex has one-directional veto power, and every rule is anchored to an observed small-model failure.
4. **"Honest limitations"** in [[Security-and-Multi-User-Design]], the threat-model scoping an internal tool actually made, stated plainly instead of hidden.
5. **The frozen regression suite** in [[Deployment-and-Infrastructure]], behavioral release gating on the live endpoint, with the two recorded failures that motivated it.

## Wiki guide

| Page | What it covers |
|---|---|
| [[Architecture]] | The two-file design, threading and locking model, storage layout, and why "stdlib only" is a feature |
| [[Request-Pipeline]] | A message's full journey: plan → search → retrieve → generate → gate → verify, with every deterministic override |
| [[Knowledge-Graph-Engine]] | Wikidata QID resolution, property chains, set-logic composition, superlative resolution, and the failure modes that shaped them |
| [[Fact-Checking-and-Web-Search]] | The five-provider search chain, supersession reconciliation, false-premise checks, and the fail-open verifier |
| [[RAG-and-Memory]] | Per-user document KB, embedding and chunking choices, long-term memory extraction and deletion semantics |
| [[Teaching-Mode]] | Guided courses with quizzes, and the teacher→student lesson distillation loop |
| [[Security-and-Multi-User-Design]] | Password hashing, sessions, per-user isolation, prompt-injection guards, and the fail-closed seeding logic |
| [[Deployment-and-Infrastructure]] | The Paramiko deployer, the lab GPU VM runtime, and rollback through git |
| [[API-Reference]] | Every HTTP endpoint with request/response shapes |
| [[Examples-and-Walkthroughs]] | Real compositional questions traced through the system step by step |

## About this snapshot

This wiki documents the public snapshot of a platform originally built for internal lab use. Three things follow from that:

- **Names and credentials are scrubbed.** The lab usernames, the VM's hostname, and the deployer's SSH credentials stay out of this repo; the deployer reads them from environment variables instead of constants in the script, and configuration surfaces here are documented by shape, not by value.
- **The screenshots are real.** They come from a running instance: the login screen, a grounded conversation mid-stream, the post-login welcome screen, and the trace and teaching-mode views above.
- **Live values drift.** Entity answers quoted in the traces (CEOs, rankings, populations) were captured against live Wikidata and Wikipedia and change as the world does; the JSON shapes are fixed by the code and shown exactly as the server builds them.

---

*Aurora was built by Iftesam Nabi for a university research lab. The best starting points for evaluating the engineering are [[Knowledge-Graph-Engine]] and [[Request-Pipeline]].*
