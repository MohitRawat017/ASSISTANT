# Tsuzi

<div align="center">

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white)
![LangGraph](https://img.shields.io/badge/Agent-LangGraph-111111?style=for-the-badge)
![Ollama](https://img.shields.io/badge/LLM-Ollama-222222?style=for-the-badge)
![CI](https://img.shields.io/github/actions/workflow/status/MohitRawat017/ASSISTANT/safe-smoke.yml?branch=main&style=for-the-badge&label=Safe%20Smoke)

**A local-first desktop AI assistant built with Python, LangGraph, and Ollama.**

*Run Tsuzi in your terminal or message it from Telegram to manage long-term memory, schedule alarms, check Google Calendar/Tasks/Gmail, automate Windows apps, and click UI elements via screen vision.*

</div>

---

## Illustrative Terminal Preview

Tsuzi runs a concurrent terminal + optional Telegram runtime (`python -m src.main`). With only local Ollama running (no Telegram, Google, or cloud vision keys required), the expected startup and first-turn flow is illustrated below (**illustrative example** based on [`src/main.py`](src/main.py) and [`src/graph/agent.py`](src/graph/agent.py), not captured from a live run):

```text
Agent initialized with SQLite checkpoints.
Loading TTS Model on cpu...
Kokoro TTS Ready.
Telegram setup failed: TELEGRAM_BOT_TOKEN is not configured
Starting Tsuzi — Terminal only.
Type your message. Type 'exit' to stop both interfaces.

You: Remember that I prefer concise replies
Tsuzi: Got it, master. I'll keep my replies concise!

You: exit
Bye, master.
```

> **Note:** No screenshot, video demo, or captured terminal recording is committed to this repository yet.

---

## Supported Platforms & Prerequisites

| Environment | Status | Notes |
| --- | --- | --- |
| **Windows 11 + Python 3.12+** | **Primary target (offline CI smoke; interactive launch separate)** | Full desktop runtime (`pywinauto`, `pycaw`, `comtypes`, `AppOpener`, Windows Task Scheduler). [GitHub Actions CI](.github/workflows/safe-smoke.yml) runs deterministic, mocked `safe_smoke` and Wave 1 tests on `windows-latest` with Python 3.12; it does not run an interactive `python -m src.main` session against live Ollama, Kokoro weights, or desktop apps. |
| **Linux / macOS** | **Deterministic tests only** | [`requirements.txt`](requirements.txt) includes Windows-only packages without platform markers, and [`src/tools/pc_automation/`](src/tools/pc_automation/) and [`src/scheduler_windows.py`](src/scheduler_windows.py) are Windows-native. Core `safe_smoke` and Wave 1–3 tests pass on Linux Python 3.12 when installing core dependencies. |

### Required before first launch

- **Python 3.12+** (pinned in [`.python-version`](.python-version) and [`pyproject.toml`](pyproject.toml))
- **[Ollama](https://ollama.com/)** installed and running locally at `http://localhost:11434`
- **A local Ollama chat model** matching `OLLAMA_MODEL` in [`.env.example`](.env.example) (default: `qwen3.5:4b`)
- **Kokoro-82M TTS weights** (see note in Setup step 4 below; `src/main.py` initializes `KokoroTTS` at startup)

---

## Quickstart (Windows 11)

Clone the `ASSISTANT` repository, install dependencies, configure `.env`, pull the local Ollama model, and launch Tsuzi:

```powershell
git clone https://github.com/MohitRawat017/ASSISTANT.git
cd ASSISTANT

python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Optional GPU PyTorch install (recommended for faster Kokoro TTS / Whisper ASR on CUDA GPUs):

```powershell
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

Configure your environment and local model:

```powershell
Copy-Item .env.example .env
ollama pull qwen3.5:4b
```

Verify Kokoro TTS weights before launching:

> **Startup note:** [`src/audio_output/KokoroTTS.py`](src/audio_output/KokoroTTS.py) currently loads `Config.TTS_CONFIG_PATH` (`models/tts/Kokoro-82M/config.json`) and `Config.TTS_MODEL_PATH` (`models/tts/Kokoro-82M/kokoro-v1_0.pth`) from disk, and `src/main.py` exits if `TTSHandler()` fails. Place those two files from [`hexgrad/Kokoro-82M`](https://huggingface.co/hexgrad/Kokoro-82M) under `models/tts/Kokoro-82M/` before launching `python -m src.main`.

Launch Tsuzi:

```powershell
python -m src.main
```

### First Successful Interaction

1. Confirm startup prints `Agent initialized with SQLite checkpoints.` and `Kokoro TTS Ready.` (Telegram/Google warnings are non-fatal if unconfigured).
2. At the `You:` prompt, ask `What can you help me with?` or `Remember that my favorite editor is VS Code`.
3. Tsuzi responds in the terminal, speaks the reply via Kokoro TTS, persists conversation state in `data/checkpoints.db`, and writes a redacted trace record to `logs/agent_traces/agent_trace_YYYYMMDD.jsonl`.
4. Type `exit` to shut down cleanly.

---

## Optional Integrations

All defaults in [`.env.example`](.env.example) run locally with zero cloud keys. Add these only when you want extra channels or tools:

| Integration | Env Vars / Files | Notes |
| --- | --- | --- |
| **Telegram bot (text + voice)** | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USER_ID` | Only the allowlisted numeric user ID can interact. Voice notes use `faster-whisper` (`models/asr/faster-whisper-large-v3-turbo-ct2`, downloadable via [`download_model.py`](download_model.py)). |
| **Screen vision** | `VISION_PROVIDER=auto` (or `ollama` / `nvidia`), `NVIDIA_API_KEY` | Defaults to local Ollama (`qwen3.5:4b`) when `NVIDIA_API_KEY` is unset. Cloud NVIDIA vision also requires `pip install langchain-nvidia-ai-endpoints>=0.3.0`. |
| **Google Calendar, Tasks & Gmail** | `src/credentials/credentials.json` + `python -m src.tools.google.auth` | Generates `src/credentials/token.json`; subsequent runs refresh expired tokens silently. |
| **Email reminders (SMTP)** | `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD`, `REMINDER_EMAIL` | Used by [`src/services/send_reminder.py`](src/services/send_reminder.py) when alarms fire via Windows Task Scheduler. |

> **Terminal voice note:** Microphone ASR (`USE_ASR`) is disabled by default (`USE_ASR = False` in [`src/main.py`](src/main.py)); Telegram voice notes are enabled automatically whenever Telegram is configured and the Whisper model is present.

---

## How Tsuzi Works

```mermaid
flowchart TD
    A[Terminal / Telegram Text or Voice] --> B[LangGraph ReAct Agent\nsrc/graph/agent.py]
    B --> C[SQLite Checkpoints\nsrc/graph/checkpoint.py]
    B --> D[Long-Term Memory\nsrc/memory/long_term_memory.py]
    B --> E[44 Wrapped Tools\nsrc/tools/wrapped_tools.py]
    E --> F[Windows PC Control\nsrc/tools/pc_automation/]
    E --> G[Screen Vision\nsrc/vision/screen_vision.py]
    E --> H[Google APIs\nsrc/tools/google/]
    E --> I[Alarms & Reminders\nsrc/managers/ & src/scheduler_windows.py]
    B --> J[Kokoro TTS + Redacted JSONL Traces]
```

### Core Components & Entry Points

- **Shared Runtime ([`src/main.py`](src/main.py)):** Runs startup alarm reconciliation (`reconcile_startup()`), non-interactive Google auth check, agent/TTS initialization, and concurrent `run_terminal` + `run_telegram` event loops.
- **LangGraph Agent Core ([`src/graph/agent.py`](src/graph/agent.py)):** Builds a `create_react_agent` loop backed by `ChatOllama` (`OLLAMA_MODEL`, `OLLAMA_BASE_URL`), refreshes long-term memory into the system prompt on every query, trims message history to a 6,000-token estimate, and writes redacted, size-rotated JSONL traces (`TRACE_RETENTION_DAYS=14`, `TRACE_MAX_BYTES=5000000`). Set `DEBUG_MODE=true` for live console tool traces.
- **Durable Checkpoints ([`src/graph/checkpoint.py`](src/graph/checkpoint.py)):** `PersistentSqliteSaver` wraps `langgraph-checkpoint-sqlite` with SQLite WAL mode, busy timeout, and worker-thread async bridging so `terminal_main`, `telegram_<chat_id>`, and `telegram_<chat_id>_digest` threads survive restarts. `CHECKPOINT_RETENTION=keep_latest` prunes older snapshots per thread, and Telegram `/clear` deletes only the active thread.
- **Bounded & Fenced Memory ([`src/memory/long_term_memory.py`](src/memory/long_term_memory.py)):** Stores categorized facts (`name`, `location`, `schedule`, `preference`, `project`, `relationship`, `other`) in `data/memory/long_term.db` with WAL mode, category-aware similarity deduplication, character/category budgets (`MEMORY_CONTEXT_MAX_CHARS=6000`), and `<untrusted_user_memory>` fencing.
- **Durable Alarm Lifecycle ([`src/managers/alarm_manager.py`](src/managers/alarm_manager.py), [`src/scheduler_windows.py`](src/scheduler_windows.py), [`src/services/alarm_reconciliation.py`](src/services/alarm_reconciliation.py), [`src/services/send_reminder.py`](src/services/send_reminder.py)):** Persists alarm lifecycle states (`active`, `overdue`, `delivered`, `delivery_unknown`, `cancelled`, `disabled`) in `data/alarms.db`, registers `TsuziReminder_<id>` tasks in Windows Task Scheduler (`schtasks`), runs non-sending startup reconciliation, uses atomic delivery claims/leases, and exposes `retry_alarm_cleanup` and `retry_alarm_delivery`.
- **Tool Registry ([`src/tools/wrapped_tools.py`](src/tools/wrapped_tools.py)):** Registers 44 `@tool` functions across alarms (9), Google Calendar/Tasks/Gmail (11), memory (2), web search (1), Windows PC automation (15), and screen vision (6).

---

## Verification & Tests

Run the deterministic CI smoke gate and Wave 1–3 regression checks without live Ollama, Google, Telegram, or desktop side effects:

```powershell
# Collect deterministic suite
python -m pytest tests/test_safe_smoke.py tests/test_managers.py tests/test_registry_smoke.py tests/test_google_auth.py tests/test_redaction.py tests/test_reliability_r2.py tests/test_alarm_lifecycle_r3.py tests/test_checkpoint_r8.py tests/test_memory_safety_r6.py --collect-only -q --no-test-report

# Safe smoke gate (matches .github/workflows/safe-smoke.yml)
python -m pytest -q tests/test_safe_smoke.py tests/test_managers.py tests/test_registry_smoke.py tests/test_reliability_r2.py tests/test_alarm_lifecycle_r3.py tests/test_checkpoint_r8.py tests/test_memory_safety_r6.py -m safe_smoke --no-test-report

# Deterministic regression suites (OAuth, redaction, reliability, alarms, checkpoints, memory)
python -m pytest -q tests/test_google_auth.py tests/test_redaction.py tests/test_reliability_r2.py tests/test_alarm_lifecycle_r3.py tests/test_checkpoint_r8.py tests/test_memory_safety_r6.py --no-test-report
```

> **Note on `tests/test_managers.py`:** Only `TestAlarmManager` is marked `safe_smoke` and maintained; legacy task/calendar/habit manager test classes in that file reference removed prototype modules and are intentionally excluded from CI. Local side-effect tests (`python -m pytest` or `python tests/run_tests.py --quick`) may open apps, capture screenshots, or call live services.

---

## Development History & Documentation

- **Implemented Phases:** Phase 1 (LangGraph ReAct agent), Phase 2 (long-term memory), Phase 3 (Telegram interface + shared runtime), Phase 4 (Windows PC automation), Phase 5 (tool-driven screen vision).
- **Stabilization & Changelog:** See [`CHANGELOG.md`](CHANGELOG.md) for `v0.1.0`, `v2.0.0`, and `Unreleased` reliability waves (R1–R10: OAuth silent refresh, redacted/rotated traces, reliability contract, durable alarm lifecycle, SQLite checkpoints, bounded/fenced memory). Note: GitHub Releases have not been published yet; [`CHANGELOG.md`](CHANGELOG.md) and [`docs/reports/`](docs/reports/) carry the release history.

| Topic | Document |
| --- | --- |
| Product vision & roadmap | [`docs/product/vision.md`](docs/product/vision.md), [`docs/product/roadmap.md`](docs/product/roadmap.md) |
| Architecture, stack & flow | [`docs/architecture/overview.md`](docs/architecture/overview.md), [`docs/architecture/tech-stack.md`](docs/architecture/tech-stack.md), [`docs/architecture/coding-flow.md`](docs/architecture/coding-flow.md), [`docs/architecture/folder-structure.md`](docs/architecture/folder-structure.md) |
| Standards & decisions | [`docs/standards/`](docs/standards/), [`docs/decisions/`](docs/decisions/), [`docs/glossary.md`](docs/glossary.md) |
| Stabilization reviews | [`docs/reports/tsuzi-v2-stabilization-review.md`](docs/reports/tsuzi-v2-stabilization-review.md), [`docs/reports/tsuzi-v2-next-wave-plan.md`](docs/reports/tsuzi-v2-next-wave-plan.md) |

## Contributing, Security & License

See [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), and [`SECURITY.md`](SECURITY.md). Licensed under the MIT License — see [`LICENSE`](LICENSE).
