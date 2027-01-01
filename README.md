# Mark Gavrilov

Python backend, applied AI/ML, and systems automation developer.  
Focused on deterministic runtime tooling, lightweight local ML pipelines, quantitative simulation, and reliable 24/7 services on Linux.

## Selected Work

| Project | Stack | Overview |
| --- | --- | --- |
| **[pitwall](https://github.com/Mark423643/pitwall)** | Python, FastAPI, NumPy, SciPy, Docker | Formula 1 race strategy simulator and Huber-robust tire degradation engine on 5 real 2024 OpenF1 Grands Prix (`5,468` clean laps): train-only fuel-temperature orthogonalization, piecewise-quadratic thermal cliffs (`0.547s` Temporal / `0.534s` LODO CV MAE, `6/6` OOS gates), vectorized Monte Carlo 1/2/3-stop optimizer, Undercut/Overcut solver, Swiss Precision telemetry UI, and `69` automated tests. [Live sandbox](https://pitwall-danm.onrender.com). |
| **[agentshield](https://github.com/Mark423643/agentshield)** | Python, scikit-learn, FastAPI, MCP | Runtime security firewall for tool-calling AI agents (Python SDK + MCP stdio proxy). Three-layer CPU pipeline (`< 3 ms` latency, `0.957 F1` OOS, `109` tests): deterministic shell/AST/path/SSRF/secret checks, offline Platt-calibrated `LinearSVC` with span attribution, and session taint tracking. [Live sandbox](https://agentshield-eku5.onrender.com). |
| **[feedpulse](https://github.com/Mark423643/feedpulse)** | Python, asyncio, httpx, SQLite WAL, Docker | Async multi-source RSS/Atom/JSON stream monitor with ETag/`304` conditional caching, compiled weighted rule engine (`~168k items/s`), versioned SQLite WAL deduplication, HMAC-signed webhooks, `ntfy`/Telegram sinks, hardened `systemd` unit (`MemoryMax=64M`), and `30` automated tests. |
| **[quantbench](https://github.com/Mark423643/quantbench)** | Python, NumPy, pandas, GitHub Actions | Event-driven multi-asset portfolio backtester with strict zero-lookahead lag queues, integer lot sizing, spread/impact slippage, post-fee margin caps, exact cash-flow accounting (`residual < 1e-9`), rolling walk-forward and 2D sensitivity grids, zero-dependency SVG/HTML tearsheets, and `22` automated tests. |
| **[macos-squircle-icon-converter](https://github.com/Mark423643/macos-squircle-icon-converter)** | Python, Win32 API, Pillow, PyInstaller | Windows desktop utility and headless CLI (`v2.6.0`) generating California-standard macOS squircle `.ico` and PNG icons via 4x supersampled masking, native PE `.exe`/`.dll` icon extraction (`PrivateExtractIconsW`/`GetDIBits`), and UAC-aware desktop shortcut sync. |
| **TextSwap Studio** *(private)* | Python, FastAPI, React 19, TypeScript, PyMuPDF, RapidOCR, Docker | Full-stack web editor for in-place text editing and localization in PDFs, scans, and images (26 Cyrillic fonts, baseline anchoring, background inpainting), with `scrypt` auth, IDOR isolation, CSP, rate limiting, and YooKassa/Stripe billing. |
| **MOEX Systematic Trading Bot (`alpha-bot`)** *(private)* | Python, Finam Trade API, NumPy, pandas, systemd | Automated MOEX Portable Alpha engine (money-market collateral + FORTS Trend CTA and Term-Carry) with dynamic volatility targeting, FX/margin risk gates, limit-order partial-fill escalation, `61` unit/integration tests, and a 24/7 Linux VPS watchdog. |
| **HackRadar** *(private)* | Python (stdlib), SQLite, systemd | Zero-dependency scheduled aggregator monitoring Russian 14+ hackathons and IT internships across 4 platforms with HTML/API parsers, age/format/deadline filtering, SQLite deduplication, `ntfy` push alerts, `9` tests, and `< 35 MB` peak RSS on Linux VPS. |

## Core Stack

- **Languages:** Python 3.11+, SQL, PowerShell, Bash
- **Backend & APIs:** FastAPI, `httpx`, `asyncio`, REST, MCP (stdio), `aiogram`
- **AI / ML & Data:** `scikit-learn`, `numpy`, `scipy`, `pandas`, TF-IDF / linear models, structured LLM pipelines
- **Systems & Infra:** Linux (Debian/Ubuntu), `systemd`, Docker, Win32 API (`ctypes`), GitHub Actions
- **Engineering:** `pytest`, `unittest`, `ruff`, `uv`, reproducible benchmarks and CI pipelines
