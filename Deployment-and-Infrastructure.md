# Deployment and Infrastructure

Aurora runs on constrained, real-world hardware: a virtualized Windows guest with a passed-through 2014-era NVIDIA Tesla K80. That single fact drives most of the operational design: a pinned legacy CUDA stack, aggressive model unloading, a push-based deployer that assumes nothing about the target beyond SSH, and a frozen regression suite that gates every release tag. This page covers the GPU passthrough setup, the deploy and rollback workflow, the full configuration surface, and a local quickstart.

For what the code actually does once deployed, see [[Architecture]] and [[Request-Pipeline]].

---

## 1. The lab GPU VM

The production host is the lab GPU VM: a Windows guest running under oVirt/KVM, with an NVIDIA Tesla K80 attached by PCIe passthrough. The K80 is a dual-GPU board, two GK210 dies behind an onboard PCIe switch, with 11.4 GB of VRAM and compute capability 3.7 (Kepler).

Two passthrough facts cost real debugging time and are worth writing down:

- **The whole IOMMU group must be passed through.** Both GK210 dies sit behind the K80's onboard PCIe switch and land in a single IOMMU group. VFIO requires every device in a group to be detached from the host together, so there is no configuration in which the guest gets one die and the host keeps the other. The board moves as a unit.
- **Passthrough changes need a full cold power cycle, not a reboot.** A warm reboot does not reliably reset the K80's PCI configuration space, so after attaching or detaching the board the guest re-enumerates a device in a stale state and the driver fails to initialize it. Only a complete power-off of the VM re-enumerates the card cleanly. This turns "quick passthrough tweak" into a scheduled maintenance event, which is exactly why the software stack below is pinned and left alone.

### The pinned stack

Kepler support has been removed from every modern layer of the NVIDIA toolchain, so each layer on the VM is pinned to the last version that still speaks to the card:

| Layer | Pinned version | Why this version |
|---|---|---|
| NVIDIA driver | **475.14** | The last driver branch with Kepler support. Newer branches drop the K80 entirely; the device simply does not appear. |
| CUDA | **11.3** | The last CUDA generation shipping `sm_37` (compute capability 3.7) kernels; CUDA 12 removed Kepler. Also the newest toolkit compatible with the 475 driver branch. |
| PyTorch | **1.12.1** | The newest PyTorch with official CUDA 11.3 (`cu113`) builds. Later releases moved to CUDA 11.6+/12 toolchains whose binaries no longer include Kepler kernels. |
| NumPy | **`numpy<2`** | NumPy 2.0 broke the C ABI for extensions compiled against 1.x. PyTorch 1.12.1 predates NumPy 2 and fails at import against it, so NumPy is capped. |

Upgrading any one layer breaks the chain, so the whole column is treated as immutable. The pin cascade runs in one direction: the hardware fixes the driver, the driver fixes CUDA, CUDA fixes PyTorch, PyTorch fixes NumPy.

Aurora itself needs none of this. `server.py` is stdlib-only Python and talks to the GPU exclusively through Ollama's HTTP API. The pinned CUDA/PyTorch stack serves the lab's other research workloads sharing the same card. That separation is deliberate: the chat platform stays deployable even when the ML environment is mid-surgery.

### Models served by Ollama on the VM

Ollama runs on the VM and owns the GPU. The models pulled there map to distinct roles in the backend:

| Model | Role | Where it's wired |
|---|---|---|
| `gemma2:27b` | Large general-purpose answer model, selectable in the UI | Model picker (populated live from `GET /api/tags`) |
| `llama3.2:3b` | Router and structured-JSON workhorse: query planning, claim verification, suggestion generation | `SUGG_MODEL` in `server.py`; see [[Request-Pipeline]] |
| `llava:7b` | Internal vision model, describes uploaded images, hidden from the model picker | `VISION_MODEL` in `server.py` |
| `nomic-embed-text` | Embeddings for RAG over uploaded documents | `EMBED_MODEL` in `server.py`; see [[RAG-and-Memory]] |

The frontend's model picker is not hardcoded: it is filled from Ollama's own `/api/tags` (proxied through the authenticated backend), with `qwen3:1.7b` as the preferred default when present. So the deployable roster is simply whatever `ollama list` shows on the VM.

One VRAM-conscious detail: the backend's router, vision, and helper-model calls to Ollama pass an explicit `keep_alive` of a few minutes (`"2m"` to `"5m"` depending on the call site), so those models unload shortly after use instead of squatting in the K80's limited VRAM alongside the 27B answer model. The embedding call is the exception; it relies on Ollama's default keep-alive.

```mermaid
flowchart LR
    subgraph DEV["Developer machine (git repo lives here)"]
        REPO["aurora-app repo<br/>server.py + index.html + deploy.py"]
    end
    subgraph VM["Lab GPU VM (oVirt/KVM Windows guest)"]
        TASK["Scheduled task<br/>'Aurora LLM UI'"]
        SRV["server.py<br/>0.0.0.0:8080"]
        OLL["Ollama<br/>127.0.0.1:11434"]
        GPU["Tesla K80 (PCIe passthrough)<br/>2x GK210, sm_37"]
        TASK --> SRV --> OLL --> GPU
    end
    REPO -- "deploy.py: SSH + SFTP" --> VM
    USERS["Lab users (browsers)"] --> SRV
```

---

## 2. Deployment: `deploy.py`

**Git is not installed on the VM.** Rather than bootstrap a toolchain on a machine that gets cold-power-cycled for GPU maintenance, version history lives entirely in the local repository and deployment is push-based: a small Paramiko script that SFTPs the two application files and bounces the service. The VM needs nothing but an SSH server and the Windows scheduled task that starts Aurora.

Connection settings come from environment variables, never from constants in the script, so credentials never enter the repository:

| Variable | Meaning |
|---|---|
| `AURORA_DEPLOY_HOST` | SSH host of the target VM |
| `AURORA_DEPLOY_USER` | SSH username |
| `AURORA_DEPLOY_PASSWORD` | SSH password (omit to use key-based auth instead) |
| `AURORA_DEPLOY_REMOTE` | Remote directory holding `server.py` and `index.html` |
| `AURORA_DEPLOY_PORT` | App port to restart (default `8080`) |
| `AURORA_DEPLOY_TASK` | Windows scheduled-task name that runs the app (default `"Aurora LLM UI"`) |

A deploy is five steps, executed over one SSH session:

1. **Preflight**: abort unless `server.py` and `index.html` both exist next to `deploy.py` (a half-checkout must never ship), and unless the required environment variables are set.
2. **Upload**: SFTP both files into the remote app directory.
3. **Stop**: find whatever process is listening on the app port and kill it, rather than tracking a PID file that could go stale.
4. **Start**: re-run the Windows scheduled task named by `AURORA_DEPLOY_TASK`, which is the single definition of how Aurora starts on the VM (working directory, environment, port).
5. **Health check**: `GET /` on the app port from inside the VM and print the HTTP status, so a deploy that uploaded fine but failed to boot is caught immediately.

The stop, start, and verify sequence, adapted from `deploy.py` (`%s` placeholders are filled from the environment variables above):

```python
run("kill app on " + PORT, PS + '"Get-NetTCPConnection -LocalPort %s -State Listen '
    '-ErrorAction SilentlyContinue | ForEach-Object '
    '{ Stop-Process -Id $_.OwningProcess -Force -ErrorAction SilentlyContinue }; Write-Output KILLED"' % PORT)
time.sleep(2)
run("start task", PS + '"schtasks /run /tn \'%s\' | Out-Null; Write-Output RAN"' % TASK)
time.sleep(6)
run("GET / status", PS + '"try{(Invoke-WebRequest http://127.0.0.1:%s/ -UseBasicParsing '
    '-TimeoutSec 8).StatusCode}catch{$_.Exception.Message}"' % PORT)
```

Killing by port instead of by process name is deliberate: it guarantees the port is free for the restart even if a previous deploy left an orphaned interpreter, and it can never kill the wrong Python process doing unrelated work on a shared lab machine.

```mermaid
sequenceDiagram
    participant D as deploy.py (local)
    participant S as SSH/SFTP (Paramiko)
    participant V as Lab GPU VM
    D->>D: preflight: server.py + index.html exist
    D->>S: connect (AURORA_DEPLOY_* environment variables)
    S->>V: SFTP put server.py, index.html
    S->>V: kill listener on the app port
    S->>V: schtasks /run "<AURORA_DEPLOY_TASK>"
    S->>V: GET http://127.0.0.1:<port>/
    V-->>D: HTTP 200 (or error message)
```

### Rollback

Because `deploy.py` always ships the files sitting next to it, rollback is just a checkout followed by a redeploy, with no separate artifact store and no "rollback mode" in the deployer:

```bash
git log --oneline            # find the version you want
git checkout good-baseline   # any tag or commit hash
python deploy.py             # push that exact version live
git checkout main            # return to latest when done
```

The repo is the artifact store; tags are the release ledger. This is the payoff for keeping the entire application in two files: a full release is small enough that "copy two files and restart" is the whole deployment story, and any historical version is one checkout away from being live.

---

## 3. The frozen regression suite

Aurora's hardest code path is the Wikidata multi-hop engine ([[Knowledge-Graph-Engine]]), and it regresses silently: a change that fixes one question's decomposition can quietly break another's, and the answer degrades from a verified fact to a plausible hallucination, which no crash or log line will ever flag.

So releases are gated behaviorally. A frozen set of compound questions is replayed against the live `POST /api/multihop` endpoint (which takes `{"question": ...}` and runs the full planner, Wikidata, and synthesis chain) before a version tag is cut. Hitting the live endpoint rather than unit-testing internals is intentional: it exercises the real planner, the real Wikidata calls, and the real answer synthesis, end to end, on the same hardware users hit.

The frozen questions and their expected answers:

| # | Frozen question (paraphrased) | Expected answer | Passing since |
|---|---|---|---|
| 1 | Best-selling smartphone of 2025 → CEO of its maker | **Tim Cook** | `good-baseline` |
| 2 | Director of the highest-grossing film + their other films | **James Cameron** (Titanic, Aliens, and others) | `good-baseline` |
| 3 | CEO of the company that makes the PlayStation | **Hiroki Totoki** | `good-baseline` |
| 4 | Most populous country | **India** | `good-baseline` |
| 5 | Most populous country → its capital → the capital's population | India, then New Delhi, then **249,998** (Wikidata `P1082` quantity) | `v2-q3q4-fixed` |
| 6 | Highest-grossing film's box office / director comparison | **Avatar / James Cameron**, released **18 December 2009** (Wikidata `P577`), about $2.85B gross | `v2-q3q4-fixed` |

And the tags they gate:

| Tag | State |
|---|---|
| `good-baseline` | Questions 1 through 4 verified on live `/api/multihop`. Questions 5 and 6 known-broken: the capital-population chain returned hallucinated numbers, and the box-office comparison drifted to "Avengers: Endgame" with an impossible "2026" release date. |
| `v2-q3q4-fixed` | All six pass. Q5 now resolves through Wikidata's `P1082` (population) quantity, an authoritative number instead of a generated one, and Q6 is pinned to Avatar with its `P577` (publication date) value. |

The suite is frozen in the strict sense: questions and expected answers never change between releases, so a pass means "everything that ever worked still works," not "the tests were adjusted until green." Full transcripts of these chains are in [[Examples-and-Walkthroughs]].

---

## 4. Configuration surface

### Server environment variables

| Variable | Default | Purpose |
|---|---|---|
| `AURORA_OLLAMA` | `http://127.0.0.1:11434` | Base URL of the Ollama instance to proxy |
| `AURORA_DATA` | `./data` | Root of all persistent state (see layout below) |
| `AURORA_USERS` | `demo` | Comma-separated accounts seeded on first boot |
| *(argv)* `python server.py [port]` | `8080` | Listen port; the server binds `0.0.0.0` |

Seeded accounts start with password equal to the username and a `must_change` flag that forces a password change at first login, acceptable for a closed lab bootstrap and covered in detail in [[Security-and-Multi-User-Design]]:

```python
for u in SEED_USERS:
    s, h = hash_pw(u)  # initial password == username; must_change forces an in-app reset on first login
    users[u] = {"salt": s, "hash": h, "created": int(time.time()), "must_change": True}
```

`SEED_USERS` itself is populated once at import time from `AURORA_USERS`: `[u.strip() for u in os.environ.get("AURORA_USERS", "demo").split(",") if u.strip()]`.

### `config.json` (next to `server.py`)

| Key | Purpose |
|---|---|
| `brave_api_key` | Enables Brave as the primary web-search backend (see [[Fact-Checking-and-Web-Search]]) |
| `searxng_url` | A self-hosted SearXNG instance as an alternative search backend |
| `ollama_api_key` | Ollama account key, enabling cloud models and Ollama's hosted web search |
| `allow_ollama_web` | Opt-in gate for Ollama-hosted web search; it costs account quota (about 1 request each), so it defaults to off |

Each key can also be supplied through environment (`BRAVE_API_KEY`, `SEARXNG_URL`, `OLLAMA_API_KEY`), with the env var winning over the file, convenient for the VM's scheduled task, which sets environment without touching deployed files.

### Data layout under `AURORA_DATA`

| Path | Contents |
|---|---|
| `users.json` | Accounts: per-user salt and PBKDF2 hash |
| `sessions.json` | Active login sessions |
| `chats/<user>/<id>.json` | One file per conversation, namespaced per user |
| `memory/` | Per-user long-term memory profiles ([[RAG-and-Memory]]) |
| `kb/` | Per-user uploaded-document chunks and embeddings |
| `lessons.json` | Shared teacher→student lesson store, distilled approaches plus embeddings ([[RAG-and-Memory]]) |
| `suggestions.json` | Daily-regenerated welcome suggestions |
| `aurora.log` | Append-only server log |

Backing up Aurora is backing up this one directory. Two details make that safe in practice. Every write goes through an atomic write-temp-then-rename with an explicit `fsync`, so a power cut (or the cold power cycles from section 1) can never leave a half-written JSON file:

```python
def _save(path, obj):
    tmp = path + ".tmp"
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(obj, f, ensure_ascii=False)
        f.flush(); os.fsync(f.fileno())
    os.replace(tmp, path)
```

And seeding fails closed: if `users.json` exists but is unreadable, the server refuses to start rather than silently reseeding, which would wipe every account and reset all passwords to defaults. The code path and its rationale are dissected in [[Security-and-Multi-User-Design]].

---

## 5. Local quickstart

Aurora's server has zero third-party dependencies; the only requirements are Python 3.10+ and a reachable Ollama:

```bash
# 1. An Ollama with at least one chat model (plus optional role models)
ollama pull llama3.2:3b        # router / structured-JSON calls
ollama pull nomic-embed-text   # optional: document RAG
ollama pull llava:7b           # optional: image understanding

# 2. Run the server (no pip install needed)
python server.py               # binds 0.0.0.0:8080
# or: AURORA_OLLAMA=http://gpu-box:11434 python server.py 9000
```

Open `http://localhost:8080`, log in as a seed user (accounts come from `AURORA_USERS`, comma-separated, default just `demo`; set it before first start for a local run; initial password equals the username), and change the password when prompted. Drop a `config.json` next to `server.py` if you want web search or cloud models. `pip install paramiko` is needed only if you intend to run `deploy.py`.

The full endpoint list lives in [[API-Reference]]; a top-down tour of what you just started is on [[Architecture]].
