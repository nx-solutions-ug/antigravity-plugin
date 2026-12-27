# Repository Guidelines

## Project Overview

`@chronova/antigravity-plugin` is a heartbeat-tracking plugin for **Google Antigravity** (Gemini 2.0 IDE/CLI). Antigravity discovers the plugin via `plugin.json` and registers lifecycle hooks from `hooks.json`. On each tool call (`PreToolUse`) and at session end (`Stop`), the plugin reads a JSON payload from stdin, extracts the touched file path, classifies it as read or write, persists pending changes to disk (rate-limited to one heartbeat per 60s per project), and dispatches them to `chronova-cli` as a detached, fire-and-forget child process. The plugin is deliberately **fail-soft**: every handler wraps work in try/catch and always returns a benign `{"decision":"allow"}` / `{}` so it can never block the IDE.

## Architecture & Data Flow

```
Antigravity tool call / session stop
        │
        ▼
 hooks.json  ──►  node dist/index.js --hook <PreToolUse|Stop>
        │
        ▼
 src/index.ts          readStdin() ─► parseHookArg() ─► handleHook()
        │
        ▼
 src/tracker.ts        extractProjectFolder ─► extractToolCall ─► parseToolCall
                       resolvePath (~expand, file://, strip :line/#L, reject URIs)
                       classify read|write   ·   isIgnoredPath   ·   findMatchingWorkspace
        │
        ▼
 src/state.ts          queuePendingChange (entity-keyed: dedupes same file)
                       shouldSendHeartbeat (RATE_LIMIT_SECONDS = 60)
        │
        ▼  if rate-limit allows (or Stop force-flush)
        │
 src/heartbeat.ts      flushPendingHeartbeats ─► getPendingHeartbeats
                       buildHeartbeatArgs ─► execFile(chronova-cli, args, cb)
                       child.unref() (fire-and-forget) ─► updateLastHeartbeat
        │
        ▼
 chronova-cli  ──►  Chronova dashboard
```

**Key design points:**

- **Stateless per invocation.** Every hook invocation is a fresh `node` process; all state persists to per-project JSON files at `~/.chronova-antigravity-plugin/state/<sha256(folder).slice(0,16)>.json` (`state.ts:15-18`).
- **Entity-keyed pending queue.** `pendingChanges` is keyed by entity path, so repeated edits to the same file collapse into one heartbeat (`state.ts:67-81`).
- **Rate limiting.** 1 heartbeat / 60s / project (`RATE_LIMIT_SECONDS`, `state.ts:9`). During cooldown, changes queue on disk. `Stop` force-flushes via `flushPendingHeartbeats(folder, true)` (`index.ts:82-95`).
- **chronova-cli invocation** (exact shape, `heartbeat.ts:67-96`):
  ```
  execFile(cliPath, [
    "--entity", <resolvedAbsPath>,
    "--entity-type", "file",
    "--project-folder", <projectFolder>,
    "--plugin", "antigravity/2.0 chronova-antigravity-plugin/<version>",
    "--category", "coding",
    ( "--write" if isWrite )
  ], cb)   // + child.unref()
  ```
  `cliPath` resolution: `CHRONOVA_CLI_PATH` env → `~/.local/bin/chronova-cli` → `chronova-cli` on PATH (`heartbeat.ts:16-23`).
- **PostToolUse** handler exists in `src/index.ts:97-113` (opportunistic flush) but is **not registered** in `hooks.json`.

## Key Directories

| Path                 | Purpose                                                                                                                          |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `src/`               | Plugin source — 6 modules (index, tracker, heartbeat, state, logger, types). Compiled to `dist/` via `tsc`.                      |
| `tests/`             | Vitest unit tests — one `*.test.ts` per source module, colocated here (not in `src/`).                                           |
| `dist/`              | Compiled output (`tsc`, `outDir: dist`). Published artifact. Git-ignored.                                                        |
| `.github/workflows/` | 7 CI workflows (test, release, claude, claude-ci, claude-code-review, claude-fix-issue, auto-manage).                            |
| `public/`            | Static assets (e.g. README banner).                                                                                              |
| `plugin.json`        | Antigravity plugin manifest (`name` only).                                                                                       |
| `hooks.json`         | Antigravity hook registration — `PreToolUse` (matcher `*`) and `Stop`, both `node dist/index.js --hook <Type>` with 15s timeout. |

## Development Commands

```bash
bun install                # install dependencies (uses bun.lock)
bun run build              # tsc (prebuild cleans dist/ first)
bun run type-check         # tsc --noEmit
bun run lint               # oxlint
bun run test               # vitest run (single pass)
bun run test:watch         # vitest (watch mode)
bun run pack               # bun pm pack (local tarball)
bun run clean              # rm -rf dist
bun run semantic-release   # semantic-release (CI only)
```

CI runs the full gate: `type-check` → `lint` → `test` → `build` (`.github/workflows/test.yml`).

## Code Conventions & Common Patterns

- **ESM only.** `"type": "module"`; all relative imports use explicit `.js` extension (`import { x } from "./x.js"`), even in source (bundler resolution). Node builtins: `import * as fs from "node:fs"`.
- **Named exports only.** No default exports anywhere. camelCase functions; UPPER_SNAKE_CASE constants (`PLUGIN_VERSION`, `RATE_LIMIT_SECONDS`, `IGNORED_PATH_PATTERNS`, `DEFAULT_CLI_PATH`). Types are `interface`s in `src/types.ts`.
- **Fail-soft error handling.** Every hook handler wraps in try/catch and returns a benign decision (`index.ts:47,83,98`). `sendHeartbeat` catches spawn errors (`heartbeat.ts:78-84`). State read/write catch and log (`state.ts:22-43`). `logger.write` swallows all failures (`logger.ts:30-36`). Errors are logged, never rethrown. Bootstrap catch writes `{"decision":"allow"}` and exits 0 (`index.ts:132-140`).
- **Async.** Only `readStdin` (Promise over stdin events) and `main` are async. All else is synchronous — `fs.*Sync` calls, `execFile` with callback. No timers, debounce, or file watchers. Rate-limit is the only throttle (60s gate).
- **Direct-invocation guard.** `main()` only auto-runs when `process.env.NODE_ENV !== "test"` **and** `process.argv[1]` ends with `index.js`/`index.ts` (`index.ts:133-139`). This is what lets tests import and call handlers directly without triggering the CLI bootstrap. Vitest sets `NODE_ENV=test` automatically.
- **State & log directories.** All plugin data lives under `~/.chronova-antigravity-plugin/`: `state/<sha256(folder).slice(0,16)>.json` (per-project pending changes + last heartbeat timestamp) and `plugin.log` (file logger). `CHRONOVA_STATE_DIR` overrides the state dir root.
- **Path handling** (`tracker.ts`): expands `~`, decodes `file://`, strips `:line`/`#L` selectors, rejects non-file URI schemes (`artifact://`, `memory://`, `ssh://`). Enforces workspace boundary via `findMatchingWorkspace`. Ignores internal paths matching `.gemini`, `.chronova`, `.omp`, `node_modules`, `.git`, `/tmp`, `/proc`, `brain/`, `mcp/`, etc. (`IGNORED_PATH_PATTERNS`, `tracker.ts:124-137`).
- **Tool name → read/write classification** (`parseToolCall`, `tracker.ts:167-215`): `view_file`/`read_resource` = read; `write_to_file`/`replace_file_content`/`multi_replace_file_content` = write; `call_mcp_tool` inspects inner `ToolName` for write verbs; generic fallback via regex.
- **Strict TypeScript.** `strict: true`, target ES2022, `moduleResolution: bundler`, no declaration files / source maps. `no-unused-vars` errors with `^_` ignore pattern for args/vars.
- **oxlint** (`.oxlintrc.json`): typescript, unicorn, oxc, import, react and vitest plugins with the `correctness` category as errors. Ignores `node_modules/`, `dist/`, `build/`, `out/`, `.worktrees/`.
- **oxfmt** (`.oxfmtrc.json`): single quotes, semicolons, 2-space indent, 100 columns, trailing commas.

## Important Files

| File               | Role                                                                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `src/index.ts`     | Entrypoint + hook router. `readStdin`, `handleHook`, `handlePreToolUse`, `handleStop`, `handlePostToolUse`, `main`.                                                |
| `src/tracker.ts`   | Path/tool-call parsing. `parseToolCall`, `resolvePath`, `extractToolCall`, `extractProjectFolder`, `isIgnoredPath`, `findMatchingWorkspace`.                       |
| `src/heartbeat.ts` | chronova-cli integration. `getCliPath`, `buildHeartbeatArgs`, `sendHeartbeat` (execFile + unref), `flushPendingHeartbeats`.                                        |
| `src/state.ts`     | Persistent per-project state. `readProjectState`, `writeProjectState`, `shouldSendHeartbeat`, `queuePendingChange`, `getPendingHeartbeats`, `clearPendingChanges`. |
| `src/logger.ts`    | File logger → `~/.chronova-antigravity-plugin/plugin.log`.                                                                                                         |
| `src/types.ts`     | Type-only: `ToolCall`, `PreToolUsePayload`, `PostToolUsePayload`, `StopPayload`, `HeartbeatPayload`, `ProjectState`.                                               |
| `hooks.json`       | Antigravity hook registration (`PreToolUse` matcher `*`, `Stop`).                                                                                                  |
| `plugin.json`      | Antigravity plugin manifest.                                                                                                                                       |
| `package.json`     | Manifest, scripts, `packageManager: bun@1.4.2`, `engines: node>=20`.                                                                                               |
| `.releaserc.json`  | semantic-release config (main/beta/alpha branches, npm + git + github plugins).                                                                                    |

## Runtime/Tooling Preferences

- **Package manager: Bun** (`packageManager: bun@1.4.2`). Use `bun install` (not `npm ci` / `npm install`).
- **Node >= 20** required (`engines`). CI uses Bun + Node 25.
- **Build: `tsc`** (no bundler). `prebuild` cleans `dist/`; `prepublishOnly` builds.
- **Publishing:** `semantic-release` publishes to npm (`@chronova/antigravity-plugin`, public access). Published files allowlist: `dist/`, `plugin.json`, `hooks.json`, `README.md`, `LICENSE`.
- **Renovate:** `config:recommended`, automerge (squash) minor + patch.
- **Commit conventions:** Conventional Commits (`feat:`, `fix:`, `chore:`, etc.). `fix:` triggers patch release. Release commits: `chore(release): <version> [skip ci]`.

## Environment Variables

| Variable                       | Default                                | Purpose                                                                            |
| ------------------------------ | -------------------------------------- | ---------------------------------------------------------------------------------- |
| `CHRONOVA_CLI_PATH`            | `~/.local/bin/chronova-cli` (or PATH)  | Path to `chronova-cli` binary. Set to `"true"` in tests to stub with no-op binary. |
| `CHRONOVA_STATE_DIR`           | `~/.chronova-antigravity-plugin/state` | Per-project state directory. Set to `os.tmpdir()` path in tests.                   |
| `CHRONOVA_ANTIGRAVITY_DEBUG`   | —                                      | Enable debug logging (any truthy value).                                           |
| `CHRONOVA_PI_DEBUG`            | —                                      | Enable debug logging (any truthy value).                                           |
| `CHRONOVA_DEBUG`               | —                                      | Enable debug logging (any truthy value).                                           |
| `~/.chronova.cfg` `debug=true` | —                                      | Enable debug logging via config file.                                              |

Log file: `~/.chronova-antigravity-plugin/plugin.log`.

## Testing & QA

- **Framework:** Vitest `^4.1.6`. No `vitest.config.*` — runs on defaults, auto-discovers `tests/*.test.ts`.
- **Layout:** `tests/<module>.test.ts` mirrors `src/<module>.ts` 1:1. Imports use `.js` extension (`../src/heartbeat.js`).
- **Structure:** `describe`/`it`/`expect` from `vitest`. Nested `describe` per function. `beforeEach`/`afterEach` only where state/env setup needed (`state.test.ts`, `index.test.ts`).
- **Direct-invocation guard:** Tests import handlers from `src/index.js` without triggering `main()` because the bootstrap guard checks `process.env.NODE_ENV !== "test"` (`index.ts:133-139`), which Vitest sets automatically.
- **Mocking patterns** (no `vi.mock`/`vi.fn`):
  - **CLI binary:** `process.env.CHRONOVA_CLI_PATH = "true"` → `execFile` spawns the no-op `/usr/bin/true` (`index.test.ts:20`).
  - **State/filesystem:** `process.env.CHRONOVA_STATE_DIR = os.tmpdir()/chronova-*-<Date.now()>`, created in `beforeEach`, `rmSync`'d in `afterEach` (`state.test.ts:14-25`).
  - **Time:** Directly mutate persisted state file's `lastHeartbeatAt` to `now - (60+5)s` → `writeFileSync` back (`state.test.ts:44-47`). No `vi.useFakeTimers`.
  - **Fixtures:** Inline JSON payloads per test; no shared fixture files.
- **Coverage:** Strong on pure functions (`tracker.ts`, `heartbeat.ts` args, `state.ts` transitions). Thinner on hook handlers (`index.ts`) — only happy-path JSON responses tested; no error-path, rate-limited-queue, or Stop force-flush assertions. `sendHeartbeat`/`flushPendingHeartbeats` execFile spawn path is only exercised indirectly via `CHRONOVA_CLI_PATH=true`.
- **Adding a test:** Create `tests/<module>.test.ts`, import from `../src/<module>.js`, import `{ describe, it, expect }` (plus `beforeEach`/`afterEach` if state/env needed), use the env-var patterns above for isolation, run `bun run test`. No config file to touch — vitest auto-discovers.

## CI/CD

| Workflow                 | Trigger                                                                                   | Purpose                                                                                                          |
| ------------------------ | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `test.yml`               | push (main/develop/feat/\*/fix/\*), PR                                                    | type-check → lint → test → build                                                                                 |
| `release.yml`            | push to main                                                                              | test gate → semantic-release (npm + git + github); then `gh release edit` to replace notes with full commit list |
| `claude.yml`             | issue_comment, pull_request_review_comment                                                | `/claude` or `@claude` comment → runs Claude Code (model `claude-sonnet-5`)                                      |
| `claude-ci.yml`          | issues/PRs events, manual dispatch                                                        | triage-issue, label-pr                                                                                           |
| `claude-code-review.yml` | PR opened/synchronize/ready_for_review/review_requested, review comments, manual dispatch | dependency-review (renovate/dependabot PRs), code-review (via `gh-pr-review` extension)                          |
| `claude-fix-issue.yml`   | `accepted` label set by a repository owner, manual dispatch by an owner                   | approval check, then Claude fixes the approved issue                                                             |
| `auto-manage.yml`        | issues/PRs opened/reopened                                                                | `needs-triage` label + auto-assign to `niklasschaeffer`                                                          |

All OMP agent workflows authenticate via a GitHub App token + `OLLAMA_API_KEY` and use model `ollama-cloud/glm-5.3-flash:max`.

## Contributing

Vouching-based contribution model (see `CONTRIBUTING.md`). PRs from vouched contributors are auto-allowed; bots auto-allowed. Maintainers use `!vouch`/`!denounce`/`!unvouch` commands. Conventional Commits required for semantic-release.

## Structural code search (ast-grep)

Use `ast-grep` — not `grep`/`rg` — for anything **structural**: finding call
sites, function/class/JSX shapes, or code matching a pattern rather than a
string. Use it for **every multi-file rewrite**. Text search also hits
comments, strings and unrelated identifiers; ast-grep matches AST nodes.

Fall back to `rg` only for literal text, non-code files (Markdown, JSON, lock
files), or languages ast-grep cannot parse.

```bash
# Search — single-node patterns. Always single-quote: "$A" is shell-expanded.
ast-grep run -p 'console.log($ARG)' -l ts src/
ast-grep run -p 'useEffect($CB, $DEPS)' -l tsx --json src/ | jq -r '.[].file'

# Search — relational / composite queries
ast-grep scan --inline-rules 'id: await-in-loop
language: TypeScript
rule:
  kind: for_in_statement
  has:
    pattern: await $E
    stopBy: end' src/

# Rewrite — prints a diff by default; -i reviews each edit, -U applies all
ast-grep run -p 'var $N = $V' -r 'let $N = $V' -l ts -i src/
```

Non-obvious rules, in the order they bite:

- Invoke it as `ast-grep`, never the `sg` alias — `sg` collides with
  shadow-utils' setgid tool on Linux.
- **Single-quote patterns.** `"$PROP && $PROP()"` reaches ast-grep as `" && ()"`
  after shell expansion.
- In relational rules (`has`, `inside`, `precedes`, `follows`) set
  `stopBy: end`, or the search stops at the first non-matching node.
- **Write inline rules in block YAML, not flow maps.** `has: { pattern: f() { $$$B }, stopBy: end }`
  fails to parse — the pattern's `}` closes the flow mapping. Indented keys
  always work.
- **Zero matches ≠ code absent.** Patterns match whole AST nodes, so
  `-p 'log($MSG)'` does _not_ match `console.log("hello")`. Before concluding
  something isn't there, inspect the parse: `--debug-query=pattern` shows how
  ast-grep read your pattern, `--debug-query=ast` shows the named nodes.
- `--inline-rules` works in any directory; bare `ast-grep scan` (project rule
  dirs) requires an `sgconfig.yml` at the repo root.
- Not on `PATH` — CI runners included: `bun add -g @ast-grep/cli`.

Full reference: <https://ast-grep.github.io/llms-full.txt>

When a query needs a real YAML rule rather than a one-line pattern, invoke the
`ast-grep:ast-grep` skill (rule syntax, relational/composite rules, debugging
checklist); `ast-grep:outline` gives a file's structure. Both ship with the
`ast-grep` plugin; when it isn't installed (CI runners), fall back to the
reference linked above rather than reconstructing rule syntax from memory.

## Claude Code CI automation

The `.github/workflows/claude-*.yml` workflows run Claude Code through
`anthropics/claude-code-action@v1` and invoke the project commands in
`.claude/commands/` as slash commands, e.g. `/review-pr 42`. `$ARGUMENTS` is
expanded by Claude Code itself.

Tool permissions for those runs are declared centrally per job via
`claude_args: --allowedTools ...` in the workflow — deliberately not in command
frontmatter, so there is one place to look.

Triage never starts a fix. `claude-fix-issue` starts when a repository owner
(admin or maintain rights) sets the `accepted` label or starts it by hand; its
`approval` job checks that account through the API and saves the issue text as
approved, and the fix works on that copy only. Triage has no shell and no
GitHub login: Claude returns a classification, and the job's steps apply it.

`gh label create` exits 422 when the label already exists. Always pass
`--force`: it upserts the label, updating colour and description in place,
and unlike `|| true` it still surfaces a real failure such as a bad token,
a rate limit, or the wrong repository.
