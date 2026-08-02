# AGENTS.md

Agentic Control Framework (ACF) is a Node.js (CommonJS) toolkit that exposes task
management, filesystem, terminal, search, and browser tools to AI agents via a
CLI and a stdio MCP server. There is **no web GUI and no database** — the core
product is the CLI (`bin/acf`) and the MCP server
(`bin/agentic-control-framework-mcp`).

For architecture, commands, and conventions see `CLAUDE.md`, `README.md`, and the
`scripts` block in `package.json`. The notes below only cover non-obvious,
durable gotchas for working in this repo.

## Cursor Cloud specific instructions

- Dependency install is handled automatically by the startup update script
  (`npm install`). Node 18+ is required; the VM currently runs Node 22 and CI
  uses Node 20. No linter, formatter, or type checker is configured — mirror
  existing code patterns (see `CLAUDE.md`).
- `npm install` runs `scripts/postinstall.js`, which chmods `bin/*` and downloads
  Playwright browsers (+ Linux deps). This step is wrapped in try/catch and is
  cached on later runs, so a Playwright network hiccup will not fail the install.
  Set `ACF_SKIP_PLAYWRIGHT=1` to skip the browser download when you don't need the
  `browser_*` tools.
- Tests: `npm run test:cli` (CLI), `npm test` (MCP tools), `npm run test:priority`,
  and `npm run test:all`. On headless Linux the AppleScript (macOS-only) and
  Playwright browser MCP tests are automatically skipped/pending — that is
  expected, not a failure.
- Running the MCP server: `node ./bin/agentic-control-framework-mcp --workspaceRoot $(pwd)`
  (or `npm run start:mcp`). It is a JSON-RPC-over-stdio server that blocks waiting
  on stdin and does **not** exit on its own — don't run it as a foreground command
  expecting it to return. To smoke-test it, pipe newline-delimited JSON-RPC
  messages into it (`initialize`, then `tools/call`); it exits on stdin close or
  SIGTERM.
- The `[WARN] Sharp module not available - screenshot features will be disabled`
  log is benign. `sharp` is an optional dependency; run `ACF_INSTALL_SHARP=1 npm install`
  only if you need image/screenshot features.
- AI-backed commands (`parse-prd`, `expand-task`, `revise-tasks`) require a
  `GEMINI_API_KEY`. Without it, those specific commands error by design (the test
  suite asserts this), while all other CLI/MCP functionality works offline.
- Task state is written to `.acf/tasks.json` **per workspace root** and is
  gitignored (along with `/tasks/` and generated `tasks-table.md`). Initialize a
  project with `./bin/acf init` in whatever directory you treat as the workspace;
  don't expect this state to be committed.
- The optional cloud stack (auth proxy on `:3000` via `npm run start:auth`,
  mcp-proxy HTTP/SSE bridge on `:8080` via `docker-compose`) is not needed for
  core development or testing.
