# docs - agent instructions

Shared SmartlyQ rules: `smartlyq-brain/AGENTS.md` (repo GLofficial/smartlyq-brain, cloned beside this repo). Read it first; it wins over this file except for facts about this repo. Full checked page for this repo: `smartlyq-brain/repos/docs.md`.

## What this repo is

The public SmartlyQ developer documentation: a Mintlify site (`docs.json`, MDX pages) published at `https://docs.smartlyq.com`, plus `openapi.json` (OpenAPI 3.1, server `https://api.smartlyq.com/v1`).

- `openapi.json` is the single source of truth for the public API surface: it renders the API Reference, triggers the SDK and CLI rebuilds and is copied into the MCP server.
- THIS REPO IS PUBLIC. Everything in it, this file included, is readable by anyone.
- It is not the user help center; user help articles are published elsewhere, not from this repo.

## How it deploys (what a push to main does)

- No deploy workflow: Mintlify rebuilds the site from `main` after each push. A green `git push` says nothing about the build: a broken build fails silently (one bad nav line kept it failing for 9+ hours on 2026-07-26). Check the live page after a push.
- Every push to `main` runs `secret-scan.yml` (gitleaks action on the pushed range).
- A push that touches `openapi.json` also runs:
  - `notify-sdks.yml`: dispatches the Node, Python, Go and PHP SDK repos and the API skill repo, waits for the Node SDK to republish, then dispatches the CLI. Those packages publish new versions within minutes.
  - `sync-mcp-spec.yml` (also daily 04:45 UTC): builds the MCP repo, copies the spec to its `spec/openapi.json`, refuses when the result has 0 operations or more than 10% fewer than before, runs its tests, and pushes "Spec snapshot: docs <sha>" to the MCP repo's `main`, which redeploys the live MCP server.
- A docs-only change (no `openapi.json`) triggers only the secret scan and the Mintlify rebuild.
- Mintlify auto-ignores only `README.md`, `LICENSE.md`, `CHANGELOG.md`, `CONTRIBUTING.md` and some folders (see the `.mintignore` header); `AGENTS.md` and `CLAUDE.md` are not on that list. Keep both listed in `.mintignore` so Mintlify never publishes them as pages.

## Checks to run before pushing

```sh
git config core.hooksPath .githooks   # once per clone: local secret gate (.githooks/pre-commit)
npx mintlify validate                 # on Node 22; it fails on Node 25
gitleaks git . --config .gitleaks.toml --redact --no-banner   # what secret-scan.yml checks, over full history
```

Also before every push that touches the spec or the nav:

- Diff the set of operations against the previous commit (nothing lost by accident).
- Sweep every `$ref` in `openapi.json` for a target that exists.
- Sweep `docs.json`: every operation has a `"METHOD /path"` line, and every line has an operation. Mintlify does not auto-list operations, and a nav line with no operation breaks every build after it.

## Rules and traps for this repo

- Public repo: no real keys or tokens, no internal hosts or IPs, no admin or white-label internals, no pricing internals, no customer data. Examples use obvious placeholders (`sqk_live_xxxxxxxxxxxx`, `YOUR_API_KEY`).
- Write JSON with Python `json.dumps(indent=2, ensure_ascii=False)` plus a trailing newline, never PHP pretty print.
- Never use the `/mcp` slug: Mintlify serves its own docs-search MCP there. The product MCP page is `mcp-server.mdx`.
- Scopes (`x-scopes` on every operation, plus the "Requires scope" sentence) are generated from the backend's route scopes (`scripts/api/dump_route_scopes.php` and `scripts/api/apply_spec_scopes.py` in `smartlyq`); regenerate them rather than hand-typing.
- Notable API changes get a dated entry in `changelog.mdx` (`<Update label="Month D, YYYY">`, newest first, date from the app commit).
- SDK and CLI pages exist only for packages that really publish.
- The secret scan covers only the pushed range, so old history can hold a finding a green run never sees. A random scan failure reading "missing license" is GitHub's anonymous API rate limit; re-run it.
- The dispatch to the API skill repo fails with a WARN on every SDK run checked; the run continues and the SDKs and CLI are still dispatched.
- The playground catalog in `smartlyq-app` (`src/pages/connect/playground-catalog.ts`) is edited by hand; no generator script exists.
- `guides/webhooks` sits in the Documentation tab on its own, so the Guides nav group lists one file fewer than `guides/` holds.
