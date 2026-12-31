# AGENTS.md

## Repository context
- Companion code for *An Illustrated Guide to AI Agents* (fork of `HandsOnLLM/An-Illustrated-Guide-To-AI-Agents`). `Readme.md` is the Russian book-club fork landing page; notebooks and some chapter READMEs contain Russian translations/comments. Preserve the surrounding language when editing.
- Two related code surfaces:
  - `src/illustrated_agents/chapters/ch*.py`: per-chapter annotated reference implementations imported directly by notebooks (e.g. `from illustrated_agents.chapters.ch2 import LLM`). `chapters/__init__.py` intentionally does not re-export them.
  - `src/illustrated_agents/*.py`: consolidated `TinyAgent` framework (`agent.py` loop, `llm.py`, `memory.py`, `tools.py`, `planning.py`, `toolbox.py`, `cli.py`, `utils.py` for notebook display/diff helpers). The CLI is the entrypoint `tinyagent = illustrated_agents.cli:main`.
- Notebooks are the primary tutorial source; `chapter05` order is `chapter05.ipynb` -> `_mcp` -> `_native_tool_calling` -> `_skills`; `chapter06` order is `chapter06.ipynb` -> `_native_react` (its README's `chapter06_skills.ipynb`/`planner.py`/`skills.py` references are stale).
- README snippets are stale in places: e.g. `src/illustrated_agents/README.md` uses `LLM(api_base=...)` (actual kwarg is `base_url`), omits the required `display` argument to `TinyAgent`, and misses `Skills` living in `tools.py`. Trust source and notebooks over prose.

## Gotchas
- Duplicated APIs exist: `llm.py` defines `Trajectory`/`Step` with `initialize()`/`add()` (used by `agent.py`), while `trajectory.py` (re-exported from package `__init__`) defines `new_run()`/`add_step()`. Check which is imported before editing.
- `memory.py` has both `MultimodalMemory` and `MultiModalMemory`; the CLI uses `MultimodalMemory`.
- `pyproject.toml` requires Python `>=3.12`, despite `.setup/README.md` saying 3.9+. Its `readme = "README.md"` does not match the fork's actual `Readme.md` filename on case-sensitive filesystems.
- No tests, CI workflows, or task runner exist. `pyproject.toml` only sets `[tool.ruff] line-length = 82`; there is no configured lint/test command to rely on.

## Environment and running
- Core package has no dependencies (uses stdlib `urllib.request`); it expects an OpenAI-compatible `/chat/completions` endpoint, defaulting to `http://localhost:11434/v1` with model `gemma4:e4b`. Ollama is the default local backend; notebooks pull models such as `gemma4:e4b`, `gemma3:12b`, and `embeddinggemma`.
- Extras: `jupyter`, `terminal` (`rich`), `mcp`, and `all` (= `jupyter` + `terminal`; **does not include `mcp`**). Use `mcp` for `chapter05_mcp.ipynb`; some notebook cells import undeclared packages such as `yaml`, `requests`, and `httpx`, so install them if running those cells.
- Preferred workflow (`uv`):
  - Notebooks: `uv sync --extra jupyter` then `uv run jupyter lab`
  - CLI: `uv sync --extra terminal` then `uv run tinyagent` (options `-m/--model`, `-ab/--api_base`, `-ak/--api_key`)
  - Chapter 10 CLI demo: `uv run python src/illustrated_agents/chapters/ch10.py` (requires the package installed/editable)
- `pip install illustrated-agents[terminal]` or `[jupyter]` also works; the `.setup/README.md` `[cli]` extra name is stale.
