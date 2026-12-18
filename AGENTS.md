# AGENTS.md — Lure

## Stack
- **CLI (`lure.py`)**: Python 3.8+, stdlib-only core. Optional LLM SDKs in `requirements.txt` (`anthropic>=0.40`, `openai>=1.40`); local inference uses Ollama over HTTP.
- **Web Demo (`index.html`, `article/`)**: Single-file vanilla HTML/CSS/JS; no Node/PHP toolchain (`package.json`, `composer.json`, and `.env.example` do not exist) and no build step.
- **Self-Hosted Backend (`deploy/`, `docker-compose.yml`)**: Stdlib Python 3.12 HTTP proxy (`deploy/lure_llm.py`, `ThreadingHTTPServer`), Ollama (`llama3.2:3b` in Compose; `qwen3:4b` proxy default), and Nginx (`deploy/lure.nginx.conf`).

## Run, Build & Test Commands
- **No build step or automated test suite** — verify with syntax checks and CLI/HTTP smoke tests:
  - Syntax & JSON checks: `python3 -m py_compile lure.py deploy/lure_llm.py` and `python3 -m json.tool seed_playbook.json > /dev/null`
  - Zero-key CLI checks: `python3 lure.py segments`, `python3 lure.py playbook --segment meta_facebook`, `python3 lure.py demo --segment email`
  - Scoring check (isolated): `LURE_PLAYBOOK=/tmp/test_playbook.json python3 lure.py score examples/sample_results.csv --segment email`
  - Real generation: `LURE_MODEL=llama3.2:3b python3 lure.py generate "<offer>" --segment email -n 8` (or set `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`).
  - Full web stack: `docker compose up` -> `http://localhost:8080` (proxy health: `curl http://localhost:8080/llm/health`).

## Directory Layout
- `lure.py` — Main CLI (`demo`, `generate`, `score`, `add-winner`, `add-loser`, `add-rule`, `playbook`, `segments`).
- `seed_playbook.json` — Read-only seed winners, losers, and `houseRules` per segment (`email`, `meta_facebook`, `google_ads`, `affiliate`, `linkedin`).
- `index.html` — Playable 4-tab demo (`Cast`, `In the Water`, `The Catch`, `Tacklebox`); stores state in `localStorage`, calls `/llm/health` and `/llm/generate` with built-in fallback.
- `deploy/lure_llm.py` — Stdlib Ollama proxy (`GET /health`, `POST /generate`) with single-concurrency `GEN_LOCK` and per-IP rate limiting.
- `deploy/lure.nginx.conf` & `docker-compose.yml` — Static web serving + `/llm/` reverse proxy to `lure-llm:8788`.
- `examples/`, `article/`, `logo/`, `og/` — Sample CSV (`angle,score`), launch article, and static brand/OG assets.

## Architectural Conventions
- **Layered Playbook Memory**: Keep `seed_playbook.json` as read-only baseline; user scores/entries write to `playbook.json` (`LURE_PLAYBOOK`) and merge at prompt time.
- **Double-Enforced Losers ("Throwbacks")**: Negative phrases are forbidden in prompts AND hard-filtered from output (`contains_loser()` in `lure.py`, `parse_hooks()` in `deploy/lure_llm.py`).
- **Zero-Dependency Core**: Keep `lure.py` (demo + Ollama paths) and `deploy/lure_llm.py` stdlib-only; keep `index.html` build-free.
- **Environment Config**: CLI reads `LURE_MODEL`, `OLLAMA_HOST`, `LURE_PLAYBOOK`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`. Proxy reads `LURE_MODEL`, `OLLAMA_URL`, `LURE_HOST`, `LURE_PORT`, `LURE_MAXTOK`, `LURE_RPM`. `qwen3*` models append `/no_think` and strip `<think>` blocks.
- **Public Repo & Human-Gate Guardrails**: Never auto-spend or auto-publish; never commit secrets, `.env*`, local `playbook.json`/`pending.csv`/`results.csv`, or internal notes/plans (see `.gitignore`).
