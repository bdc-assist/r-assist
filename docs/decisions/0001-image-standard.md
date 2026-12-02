# 0001: Adopting the bdc-assist image standard

Dec 2, 2026. Step 5 (templates) of `bdc-assist/ci` `STANDARD.md`. Packaging and CI, plus lockfile-only security upgrades; no application code changed.

| Choice | Why |
| --- | --- |
| CI builds and scans the image but **never pushes** (`push: false`); the caller still grants `packages: write` and `id-token: write`. | Spec: templates don't deploy, but a repo made from one starts compliant. `build-image.yml` requests those permissions, and a caller can't grant less than a called job asks for. |
| `CMD` runs `sh -c 'exec uvicorn r_assist.api:app --host 0.0.0.0 --port ${PORT:-8000}'`; health is the existing `GET /health`. | Same as bdc-assist: spec's `PORT`, and SIGTERM reaches uvicorn as PID 1. |
| Lockfile upgrades: `certifi` → 2026.11.20, `pyasn1` → 0.6.5, `urllib3` → 2.8.0 (all transitive). | Trivy: `certifi` had a fixable CRITICAL (GHSA-6q48-6c7w-9gw2), which fails the image build; the others had fixable HIGHs. Tests pass (22). |
| Ruff findings ignored per file; `.gitignore` whitelists `.dockerignore` and `.github`. | Pre-existing findings (ruff 0.17 defaults); the `/.*` rule would hide both files. |

Known differences from bdc-assist (application changes, out of scope here): startup fails while an MCP server in `mcp_servers.yaml` is unreachable, and there is no `<SERVER>_URL` override. Tested: with a mounted `mcp_servers.yaml` pointing at the r-doc-mcp template's MCP server, `/health` returns 200.
