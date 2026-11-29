<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="Skippy Collaborative IDE: pair-program with your team and an agent" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<h3>Pair-program with your team <i>and</i> an agent.</h3>

<p>
A self-hosted, browser-based IDE. Edit code live together in Monaco, share real terminals,<br>
and let <b>Skippy</b> edit the same project. Every agent run is checkpointed, so you can diff it and roll it back.
</p>

<p>
  <a href="#-quick-start"><b>Quick start</b></a> ·
  <a href="#-features"><b>Features</b></a> ·
  <a href="#-how-it-works"><b>Architecture</b></a> ·
  <a href="#-configuration"><b>Configuration</b></a> ·
  <a href="#-development"><b>Development</b></a>
</p>

<p>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-56C0F2?style=flat-square&logo=react&logoColor=white&labelColor=111118">
  <img alt="Monaco" src="https://img.shields.io/badge/Monaco-0.53-56C0F2?style=flat-square&logo=visualstudiocode&logoColor=white&labelColor=111118">
  <img alt="Yjs CRDT" src="https://img.shields.io/badge/CRDT-Yjs-56C0F2?style=flat-square&labelColor=111118">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.115-56C0F2?style=flat-square&logo=fastapi&logoColor=white&labelColor=111118">
  <img alt="Ollama and OpenRouter" src="https://img.shields.io/badge/LLM-Ollama%20%C2%B7%20OpenRouter-56C0F2?style=flat-square&logo=ollama&logoColor=white&labelColor=111118">
  <img alt="Node 18+ and Python 3.10+" src="https://img.shields.io/badge/node-%E2%89%A518-4ADE80?style=flat-square&logo=nodedotjs&logoColor=white&labelColor=111118">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-%E2%89%A53.10-4ADE80?style=flat-square&logo=python&logoColor=white&labelColor=111118">
</p>

</div>

<!-- TODO: drop a short demo here (two cursors + Skippy editing in one room).
     Drag an MP4 into the GitHub editor and paste the user-attachments URL on its own line. -->

<br>

## ✦ Features

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/assets/feature-collab.svg" width="40" alt=""><br>
      <b>Real-time rooms</b><br>
      <sub>Yjs CRDT editing in Monaco with live cursors. The host approves who joins. Includes room chat and a peer-to-peer WebRTC voice lobby.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/assets/feature-agent.svg" width="40" alt=""><br>
      <b>Skippy, an agent in the room</b><br>
      <sub>Run it on local Ollama models or OpenRouter. Everyone in the room watches its edits stream in. If a person and the agent edit the same file, the person's edit wins.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/assets/feature-terminal.svg" width="40" alt=""><br>
      <b>Shared terminals</b><br>
      <sub>Real PTYs (ConPTY on Windows) in tabs, with explicit <i>Take control</i> / <i>Release input</i>. Run <code>skippy</code> right in the shell.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/assets/feature-checkpoints.svg" width="40" alt=""><br>
      <b>Checkpoints</b><br>
      <sub>A project snapshot is taken before every agent run. You can review a file-level diff and restore it. Restoring makes a recovery checkpoint first.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/assets/feature-github.svg" width="40" alt=""><br>
      <b>GitHub in and out</b><br>
      <sub>Import repos through OAuth. Push selected files, the active file or the whole workspace to any branch, and create the branch if it's missing.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/assets/feature-safety.svg" width="40" alt=""><br>
      <b>Local-first and gated</b><br>
      <sub>Only localhost can connect unless you set a token. The agent shell is off by default, and each command needs approval. Secrets are stripped from child processes.</sub>
    </td>
  </tr>
</table>

## ⚡ Quick start

> [!NOTE]
> You need **Node ≥ 18** (20 LTS recommended) and **[uv](https://docs.astral.sh/uv/)**. uv downloads Python 3.10 for you if needed. **[Ollama](https://ollama.com)** is optional and is only used for local models.

```powershell
git clone https://github.com/Arnab-apk/Finalboss.git; cd Finalboss
.\setup.ps1          # venv + Python deps + npm ci + frontend build
npm.cmd start        # serves the built IDE on http://localhost:3100
```

Open **http://localhost:3100**, click **Collab** and create a room, then send the room code to a teammate. Use `npm.cmd run dev` instead of `start` for Vite hot reload. Copy `.env.example` to `.env` to configure models and access.

<details>
<summary><b>macOS / Linux (experimental)</b></summary>

<br>

The code has POSIX paths (`$SHELL` terminals and a bubblewrap/seatbelt sandbox for the CLI), but no setup script exists for these platforms and nothing is tested on them yet. Set it up manually:

```bash
uv venv --python 3.10 .venv310
uv pip install --python .venv310/bin/python -r requirements.txt
npm ci --prefix skippy_paradox/frontend && npm ci --prefix skippy_paradox/backend-socket
npm run build && npm start
```

`node-pty` may need a native toolchain if no prebuilt binary matches your platform.

</details>

## 🧭 How it works

Your browser only talks to **:3100**. That server hands the SPA to the browser and proxies all other traffic to the services behind it.

```mermaid
flowchart LR
  UI["Browser<br/>React 19 · Monaco · xterm.js · Yjs"]
  UI -- "HTTP + WS" --> IDE["IDE server :3100<br/>Vite dev or serve.mjs"]
  IDE -- "/api/*" --> API["FastAPI :8100<br/>auth · github · run code · harness"]
  IDE -- "/collab-ws · /workspace-api" --> COL["Collab server :4100<br/>Node · ws · Yjs · node-pty"]
  API -- "spawn per run · NDJSON" --> WW["Skippy web worker"]
  WW --> OLL[("Ollama")]
  COL -- "PTY" --> SH["Shell → skippy CLI"]
  SH --> LLM[("Ollama · OpenRouter · OpenAI · Groq · …")]
  COL --> DISK[(".skippy-ide/<br/>projects + checkpoints")]
  UI -. "direct HTTPS" .-> EXT[("OpenRouter · GitHub push")]
```

| Service | Port | Lives in | Role |
|---|---|---|---|
| IDE server | `3100` | `scripts/dev.mjs`, `scripts/serve.mjs` | Serves the SPA and reverse-proxies HTTP and WebSocket traffic |
| API | `8100` (127.0.0.1) | `skippy_paradox/backend` | GitHub OAuth, the read-only GitHub proxy, code execution and Ollama agent runs |
| Collab server | `4100` | `skippy_paradox/backend-socket` | Rooms, Yjs docs, chat and voice signalling, PTY terminals, projects, checkpoints, the agent lock |
| Skippy harness | n/a | `Skippy_harness` | Python coding agent. It runs as a per-run web worker or as the interactive `skippy` CLI |

<details>
<summary><b>Where the agent actually runs</b></summary>

<br>

- **Ollama in the Harness panel:** the browser claims the room's agent lock, which takes a checkpoint. FastAPI then spawns a `skippy_harness.web_worker` process in a temp dir and streams NDJSON events back. Tools: `read_file`, `write_file`, `str_replace`, `list_files` and `write_todos`. `bash` is added only when `SKIPPY_ALLOW_SHELL=true`, and each command needs approval.
- **OpenRouter in the Harness panel:** runs entirely in the browser with its own tool loop (at most 12 steps, no shell). It calls `openrouter.ai` directly with your key.
- **`skippy` in a terminal:** the full CLI with 10 providers (nvidia, openrouter, openai, groq, deepseek, gemini, mistral, together, ollama, custom), slash commands (`/provider /model /rewind /sessions /compact /tools`) and flags (`--resume --provider --model --check`). It holds a heartbeat lease on the same room agent lock, so the panel and the terminal never both run an agent at once.

</details>

## 🛠 Using it

<details>
<summary><b>Collaborate in a room</b></summary>

<br>

1. Click **Collab** and create a room with a display name.
2. Share the room code. Teammates request to join and the host approves them.
3. The host shares, unshares or reorders files. Shared files sync live with cursors and presence.
4. Chat in the room panel, or join the voice lobby (peer-to-peer WebRTC audio).

If the host leaves, the next member becomes host. When a room empties, it is deleted.

</details>

<details>
<summary><b>Ask Skippy to change code</b></summary>

<br>

1. Open the **Harness** panel and pick **Ollama** or **OpenRouter**, then pick a model.
2. Describe the change. Tool calls and file edits stream into the room as they happen.
3. If a collaborator edited a file mid-run, Skippy's edit to that file is rejected and the human's text is kept.
4. Open **Review changes** to diff against the automatic pre-run checkpoint, and restore it if needed.

</details>

<details>
<summary><b>Saved projects, terminals and checkpoints</b></summary>

<br>

1. **Save project** stores the browser files on disk. **Import folder** copies a local folder's UTF-8 text files. Saved projects live under `.skippy-ide/<id>/files`.
2. Editor changes save automatically. If the disk changed underneath you, choose **Use disk version** or **Keep editor version**.
3. Open **Terminal** and run `skippy` or `skippy --resume`. The selected provider, model and OpenRouter key are passed to new shells. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to interrupt, and <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> / <kbd>V</kbd> to copy and paste.
4. Use **+** to add terminal tabs, and **Take control** / **Release input** to hand the keyboard around. Unviewed idle shells close after 15 minutes.
5. Restoring a checkpoint requires that no agent is running and that all terminals are closed.

When the room host opens a project, it becomes the room's shared file set. Saved projects and checkpoints survive restarts. Live rooms and terminal processes do not.

</details>

<details>
<summary><b>GitHub import and push</b></summary>

<br>

- **Import** uses a GitHub OAuth app. Set `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`, and when running locally set `FRONTEND_URL=http://localhost:3100` so the OAuth popup can post back.
- **Push** uses a personal access token. The browser sends it straight to `api.github.com` and keeps it in local storage. Pick files, the active file or the whole workspace, and a branch. Missing branches are created from the default branch.

</details>

<details>
<summary><b>Run the current file</b></summary>

<br>

The API tries these runners in order: OnlineCompiler.io (if `ONLINECOMPILER_API_KEY` is set), then local Python / Node / C / C++ / Java with a 10 s timeout, then Judge0, then a local fallback. Local execution is **not sandboxed**.

</details>

## 🔐 Remote access

To use the IDE from another machine on your LAN, set `SKIPPY_ACCESS_TOKEN` in `.env`, restart, and open `http://<host-LAN-IP>:3100`.

> [!WARNING]
> Terminals are real shells on the host. Use a long random token, and put HTTPS in front of the IDE before you expose it beyond a trusted network. The collab server on **:4100** listens on all interfaces. Room and document channels are guarded by host approval, not by the token.

## ⚙ Configuration

The launcher reads the root `.env` and passes it to all three services. Use `KEY=value` lines with no inline comments.

| Variable | Default | Purpose |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434/v1` | Ollama endpoint for the harness and terminals |
| `OLLAMA_MODEL` | `qwen2.5-coder` | Default CLI model when none is chosen |
| `SKIPPY_ACCESS_TOKEN` | *(empty: localhost only)* | Bearer token for remote harness, workspace and terminal access |
| `SKIPPY_ALLOW_SHELL` | `false` | Gives the panel agent a `bash` tool. Each command still needs approval |
| `MAX_AGENT_STEPS` | `20` (panel, max 50) | Agent loop step limit |
| `LLM_TIMEOUT` | `180` s | LLM request timeout |
| `SKIPPY_WORKSPACE_ROOT` | `.skippy-ide/` | Where projects and checkpoints are stored |
| `SKIPPY_PYTHON` | `.venv310` interpreter | Python used for the API and terminal Skippy |

<details>
<summary><b>More variables: GitHub, code execution, frontend, providers</b></summary>

<br>

| Variable | Default | Purpose |
|---|---|---|
| `FRONTEND_URL` | `http://localhost:3000` | CORS origin plus OAuth redirect and `postMessage` target. Set it to `:3100` locally |
| `FRONTEND_ORIGINS` | *(empty)* | Extra comma-separated CORS origins |
| `BACKEND_PUBLIC_URL` | `FRONTEND_URL` | OAuth `redirect_uri` base |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | *(empty)* | GitHub OAuth app, required for import |
| `GITHUB_OAUTH_SCOPES` | `repo read:org read:user` | OAuth scopes |
| `ONLINECOMPILER_API_KEY` | *(empty)* | First-choice remote code runner |
| `JUDGE0_API_URL` / `JUDGE0_API_KEY` / `JUDGE0_API_HOST` | RapidAPI CE | Judge0 runner |
| `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `GROQ_API_KEY`, `DEEPSEEK_API_KEY`, `GEMINI_API_KEY`, `MISTRAL_API_KEY`, `TOGETHER_API_KEY`, `NVIDIA_API_KEY` | *(empty)* | Provider keys for the `skippy` CLI |
| `PROVIDER`, `MODEL`, `BASE_URL`, `API_KEY` | auto | CLI provider and model selection (`BASE_URL` + `API_KEY` select the `custom` provider) |
| `CONTEXT_WINDOW` / `MAX_OUTPUT_TOKENS` | `8192`–`128000` / `4096` | Context budget and completion length |
| `VITE_API_URL` / `VITE_COLLAB_URL` | *(empty: proxy)* | Build-time origins for split deployments |
| `VITE_GEMINI_API_KEYS` | *(empty)* | Comma-separated keys for the Gemini chat tab |

Don't put `PORT=` in the root `.env`. It overrides the collab server's `4100` and breaks the proxies.

</details>

## 🧪 Development

| Command | What it does |
|---|---|
| `npm.cmd run dev` | API, collab server and Vite with HMR on `:3100` |
| `npm.cmd start` | Same stack, serving the prebuilt `dist` (run `build` first) |
| `npm.cmd run build` / `typecheck` | Frontend production build / `tsc -b` |
| `npm.cmd run test:collab` | Two-client Yjs sync test |
| `npm.cmd run test:github` | GitHub push service tests |
| `npm.cmd run test:workspaces` | Workspace, checkpoint and PTY tests (the PTY test is Windows-only) |
| `npm.cmd run test:workspace-browser` | Playwright end-to-end run. Needs `npm install` at the root |

<details>
<summary><b>Python tests and the smoke test</b></summary>

<br>

```powershell
.\.venv310\Scripts\python.exe -m unittest discover -s tests -p test_bridge.py -v
$env:PYTHONPATH = "$PWD\Skippy_harness"
.\.venv310\Scripts\python.exe -m unittest discover -s Skippy_harness/tests -v
node tests/browser-smoke.mjs   # needs the stack running on :3100
```

</details>

<details>
<summary><b>Repository layout</b></summary>

<br>

```text
.
├── scripts/                 dev.mjs (launcher) · serve.mjs (static IDE server + proxies)
├── skippy_paradox/
│   ├── frontend/            React 19 + Vite + Monaco + xterm.js IDE
│   ├── backend/             FastAPI: auth, github, judge0, harness routers
│   └── backend-socket/      Node collab server: rooms, Yjs, PTYs, workspaces
├── Skippy_harness/          Python coding agent: CLI, web worker, tools, providers
├── tests/                   node:test, Playwright and unittest suites
├── setup.ps1                Windows bootstrap
└── render.yaml              Render deployment blueprint
```

Deeper docs: [`COMPLETE_DOCUMENTATION.md`](skippy_paradox/COMPLETE_DOCUMENTATION.md) · [`AGENTIC_HARNESS_SPEC.md`](skippy_paradox/AGENTIC_HARNESS_SPEC.md) · [`DEPLOYMENT.md`](skippy_paradox/DEPLOYMENT.md)

</details>

## ⚠ Known limitations

> [!IMPORTANT]
> Live rooms, chat and terminal processes are held **in memory** and disappear when the collab server restarts. Saved projects and checkpoints persist on disk.

- Projects are capped at 2,000 files / 50 MB. Text files over 1 MB are skipped by the editor.
- Windows is the supported platform. On Windows, the `skippy` CLI's bash tool has no OS sandbox.
- Terminal Skippy auto-allows read-only shell commands (`ls`, `cat`, `git status`, …). Every other command still needs approval.

## 📄 License

No license has been chosen yet, so all rights are reserved by default. The macOS sandbox profile in `Skippy_harness/skippy_harness/sandbox.py` is adapted from [openai/codex](https://github.com/openai/codex) (Apache-2.0).

<p align="right"><a href="#readme">↑ back to top</a></p>
