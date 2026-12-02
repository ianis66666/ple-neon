# ple-neon

Autonomous engineering agent harness for Physical-Engineering's Last Exam (PLE), scaffolded from the official `agy-gemini` sample submission.

## Overview

- **Model**: `google-cloud/gemini-4-neon` (Google-sponsored, `AGY_EFFORT: "high"`)
- **Runtime**: `serve.py` exposes the competition WebSocket protocol (`taskbridge.py`) and launches headless Antigravity CLI (`agy` 1.4.10, installed via `install.sh`) with built-in local tools disabled.
- **Task interface**: `task_mcp.py` bridges `shell`, `read_file`, `write_file`, and `edit_file` to the isolated task container via MCP, alongside any task-provided MCP servers.

## Checking Locally

From the `ple/` competition kit directory (requires `uv`, a local Docker daemon, and a local `MODEL_PROXY_URL` / `MODEL_PROXY_KEY` for `google-cloud/` models):

```bash
uv run python -m kit check ../my-harness
```

To run and score the dev set and generate `artifacts/`:

```bash
uv run python eval/run.py ../my-harness
uv run python -m kit artifacts ../my-harness
```

## License

Apache License 2.0 (see [LICENSE](LICENSE)).
