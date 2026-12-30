# Mark Gavrilov

Python backend, applied AI/ML, and systems automation developer.  
Focused on deterministic runtime tooling, lightweight local ML pipelines, API integrations, and reliable 24/7 services on Linux.

## Selected Work

| Project | Stack | Overview |
| --- | --- | --- |
| **[agentshield](https://github.com/Mark423643/agentshield)** | Python, scikit-learn, FastAPI, MCP | Runtime security firewall for tool-calling AI agents (Python SDK + MCP stdio proxy). Three-layer CPU pipeline (`< 3 ms` latency, `0.957 F1` OOS, `109` tests): deterministic shell/AST/path/SSRF/secret checks, offline Platt-calibrated `LinearSVC` with span attribution, and session taint tracking. [Live sandbox](https://agentshield-eku5.onrender.com). |
| **[macos-squircle-icon-converter](https://github.com/Mark423643/macos-squircle-icon-converter)** | Python, Win32 API, Pillow, PyInstaller | Windows desktop utility and headless CLI (`v2.6.0`) generating California-standard macOS squircle `.ico` and PNG icons via 4x supersampled masking, native PE `.exe`/`.dll` icon extraction (`PrivateExtractIconsW`/`GetDIBits`), and UAC-aware desktop shortcut sync. |
| **MOEX Systematic Trading Engine** *(private)* | Python, REST API, NumPy, systemd | Automated multi-strategy futures and money-market engine with volatility targeting, FX/margin risk gates, limit-order escalation, `61` unit/integration tests, and a 24/7 Linux VPS watchdog. |
| **Multi-Source Event Monitor** *(private)* | Python, SQLite, systemd | Zero-dependency scheduled aggregator with HTML/API parsers, SQLite deduplication, push alerts, and low-memory Linux deployment (`< 35 MB` RSS). |

## Core Stack

- **Languages:** Python 3.11+, SQL, PowerShell, Bash
- **Backend & APIs:** FastAPI, `httpx`, `asyncio`, REST, MCP (stdio), `aiogram`
- **AI / ML:** `scikit-learn`, `numpy`, `pandas`, TF-IDF / linear models, structured LLM pipelines
- **Systems & Infra:** Linux (Debian/Ubuntu), `systemd`, Docker, Win32 API (`ctypes`), GitHub Actions
- **Engineering:** `pytest`, `unittest`, `ruff`, `uv`, reproducible benchmarks and CI pipelines
