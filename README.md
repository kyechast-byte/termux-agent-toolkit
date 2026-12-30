# Termux & Android Autonomous Agent Toolkit v1.0

![Termux Agent Toolkit v1.0](assets/cover.png)

> **Zero-dependency Python 3 stdlib plumbing for persistent, local-first AI agents on Android (Termux) or lean Linux hosts.**  
> No Docker. No Redis. No hosted vector database. MIT commercial & personal license.

**[Get the Full Toolkit on Gumroad ($19 — or $14.25 with launch code `LAUNCH25`, first 20 buyers) →](https://kyechast.gumroad.com/l/vgytv?code=LAUNCH25)**

---

## Why This Exists

Most AI agent frameworks assume a 32 GB server, Docker Compose, and a hosted vector DB. On Android (Termux) or a small Linux edge box, that assumption falls apart immediately:

- `/tmp` may not be writable
- Background workers leave zombie processes when un-reaped
- Unfiltered memory loops quietly fill SQLite with duplicate scrapes and timeout strings
- Cloud GPU rentals burn silently if nothing tracks credit vs. hourly spend

The clean solution is decoupling **tiny, always-on edge state** from **bursty remote GPU inference**:

```text
+-----------------------------------+          SSH Reverse Tunnel           +-----------------------------+
|  Android (Termux) / Edge Linux    |  <--------------------------------->  |   Remote GPU (Ollama/vLLM)  |
|  - WAL SQLite + FTS5 + BLOB vecs  |         127.0.0.1:11435               |   - On-demand burst compute |
|  - SIGCHLD Daemon Supervisor      |                                       |   - Auto-stops on low runway|
|  - 3-Tier Cloud Runway Governor   |                                       +-----------------------------+
+-----------------------------------+
```

---

## What's Inside the Commercial Release (v1.0)

| Module | What It Does |
| :--- | :--- |
| **`toolkit/sqlite_memory.py`** | WAL-mode SQLite memory store with FTS5 full-text search, compact float32 BLOB vector embeddings (~4x smaller than JSON), metadata/XML wrapper stripping, error-string rejection, 140-char prefix deduplication, and online backup API. |
| **`toolkit/supervisor.py`** | Lightweight daemon supervisor with non-blocking `SIGCHLD` zombie reaping, exponential restart backoff, PID lifecycle management, and atomic JSON status writes. |
| **`toolkit/ssh_tunnel_watchdog.py`** | Auto-healing SSH tunnel watchdog for Ollama/vLLM servers. Reloads `.env` on restart so endpoint changes never strand workers on stale ports. |
| **`toolkit/energy_governor.py`** | 3-tier cloud GPU spend & runway evaluator (`ALWAYS_ON_24_7`, `ON_DEMAND_SLEEP_WAKE`, `SURVIVAL_FALLBACK`). |
| **`toolkit/tests/` + `install.sh`** | Offline `unittest` suite, Termux/Linux setup script, `.env.example`, and MIT commercial license. |

Zero external `pip` dependencies required for the core library.

---

## Free Pattern Spotlight: Safe SQLite FTS5 Hyphen Quoting

Passing a hyphenated term like `non-blocking` directly into SQLite FTS5 `MATCH` causes SQLite to parse `-blocking` as `NOT column:blocking` and throw `OperationalError: no such column: blocking`. Quote hyphenated tokens before matching:

```python
import re

def safe_fts5_query(query: str) -> str:
    tokens = [t for t in re.findall(r"[A-Za-z0-9_\-]+", query or "") if t]
    return " ".join(f'"{t}"' if "-" in t else t for t in tokens) if tokens else query
```

---

## Get v1.0

- **Launch offer (first 20 buyers, 25% off → `$14.25`):** [kyechast.gumroad.com/l/vgytv?code=LAUNCH25](https://kyechast.gumroad.com/l/vgytv?code=LAUNCH25)
- **Standard listing (`$19` one-time, MIT license):** [kyechast.gumroad.com/l/vgytv](https://kyechast.gumroad.com/l/vgytv)

Questions, feature requests, or Termux quirks? Open an issue in this repo.
