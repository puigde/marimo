# `--uds` flag: Unix domain socket support

## What

Add `--uds <path>` CLI option to `marimo edit`, `marimo run`, and `marimo new`.
When set, uvicorn binds to a Unix domain socket instead of TCP `host:port`.

## Why

On shared Linux servers, binding to `127.0.0.1:8080` with `--no-token` lets any
local user `curl localhost:8080` for full code execution. A Unix domain socket
with filesystem permissions (`chmod 600`, or a `0700` parent directory) provides
kernel-enforced access control with zero auth friction. Combined with
`tailscale serve unix:<path>`, this enables secure multi-device access over HTTPS.

## Design decisions

- **uvicorn's native `uds=` param**: No custom socket logic needed. Uvicorn
  handles bind/listen/cleanup. We pass `uds` via `**uvicorn_kwargs` to keep the
  Config call clean.
- **Force `headless=True`**: A `unix:` path can't be opened in a browser.
- **Force `port=0`**: Prevents `find_free_port()` from running. The port value
  flows into state but is never used for URL construction (early returns in
  `_startup_url` and `_mcp_startup_url`).
- **Auth token in UDS display**: When UDS is active, the printed URL is
  `unix:<path>` — not openable. We append `(token: ...)` so the user can
  configure reverse proxies.
- **Skip network URL**: `--host 0.0.0.0 --uds` is contradictory; we suppress
  the "Network" line to avoid garbage output from `_get_network_url`.
- **`_colorized_url` guard**: `urlparse("unix:...")` gives `hostname=None`;
  we return the string as-is with `bold()` instead of producing `unix://None`.

## Files changed

| File | Change |
|---|---|
| `marimo/_cli/cli.py` | `--uds` click option on `edit`, `run`, `new` |
| `marimo/_server/start.py` | `uds` param, skip port-finding, force headless, pass to uvicorn |
| `marimo/_server/config.py` | `uds: str \| None = None` field on state dataclass |
| `marimo/_server/api/deps.py` | `uds` property on `AppStateBase` |
| `marimo/_server/api/lifespans.py` | UDS handling in `_startup_url`, `_mcp_startup_url`, `logging` |
| `marimo/_server/print.py` | `_colorized_url` handles non-HTTP URLs |

## Status

### Before PR: dev environment + checks

Marimo uses `pixi` (or `hatch`) for dev environment management.

```bash
# Setup (one-time)
pixi shell            # or: hatch shell
make fe && make py    # install frontend + python deps

# Required checks (must pass before PR)
make py-check         # lint + typecheck + format (ruff, mypy)
make py-test          # python unit tests (pytest)
make fe-check         # frontend lint + typecheck (biome, tsc)
make check            # all of the above

# Optional
uvx pre-commit install   # auto-check on commit
```

- [ ] Run `make py-check` — fix any lint/typecheck issues
- [ ] Run `make py-test` — ensure no regressions
- [ ] Add unit tests (pytest) for:
  - `_startup_url()` / `_mcp_startup_url()` with UDS state
  - `_colorized_url()` with `unix:` URL
- [ ] Sign CLA: comment `I have read the CLA Document and I hereby sign the CLA` on the PR
- [ ] Remove this `CHANGES.md` before PR (move relevant bits to PR description)

### Manual testing

- [ ] `marimo edit notebook.py --uds /tmp/test.sock --headless` — socket created
- [ ] `curl --unix-socket /tmp/test.sock http://localhost/` — serves HTML
- [ ] `ls -la /tmp/test.sock` — check permissions (uvicorn sets 0o666)
- [ ] `tailscale serve unix:/tmp/test.sock` — HTTPS endpoint works
- [ ] WebSocket — cells execute through tailscale serve
- [ ] `marimo run notebook.py --uds /tmp/test.sock` — run mode works
- [ ] `marimo edit --uds /tmp/test.sock` (no file) — directory mode works
- [ ] `--uds` + `--port` combined — port silently ignored, no crash
- [ ] Auth token printed in startup message for UDS mode
- [ ] Permission isolation: other user gets "Permission denied" on socket

### Known limitations (acceptable)

- `tutorial` command does not support `--uds` (intentional)
- No Windows support (UDS unavailable; uvicorn also excludes it)
- No socket path validation (length, parent dir) — uvicorn errors are clear enough
- Cookie suffix is `_0` for all UDS instances — one instance at a time by design
