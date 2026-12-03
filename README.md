# memory-learnings-review

A skill that teaches a coding agent to curate its own long-term memory: turn a
session's findings into a small number of high-value, deduplicated memory
entries — and prefer saving *nothing* over saving noise.

## What it is

Agents like Claude Code and OpenCode can keep durable memory across sessions,
but left alone they fill it with junk: speculation, duplicates, ticket trivia.
This skill is the curation gate. When you say "save what we learned", "update
memory", or "what should we remember", the agent runs a fixed five-step review
and writes back only entries that survive a value test.

## How the memory system works

The skill is the curation layer on top of a simple file-based memory store:

1. **Memory store** — per-project markdown files. An index file (`MEMORY.md`)
   lists the topic files; each topic file is a bullet list of one-line entries.
   The convention is `~/.claude/projects/<project-slug>/memory/`, where
   `<project-slug>` is the absolute project path with `/` replaced by `-`.
2. **Recall** — the index is injected into the agent's context once per
   session (by the bundled `memory-inject` OpenCode plugin, or by Claude
   Code's auto-memory feature), so every session starts knowing what is
   stored. Topic files are read on demand.
3. **Write path** — the `memory_note` tool (registered by the same plugin; or
   plain file edits) appends one bullet per entry and adds an index line for
   new topic files. If you have several checkouts of the same project mapped
   in the plugin config, the same topic files stay in sync across them.
4. **Curation** — this skill. It decides *what* is worth writing and *where*.
   Global, cross-project rules can live in a global agent-instructions file
   (e.g. `~/.config/opencode/AGENTS.md`). A generic example is shipped at
   [`AGENTS.md`](AGENTS.md) — install it as your agent's standing rules if
   you want the honesty/no-workaround/verification discipline this skill
   assumes.

### The `memory-inject` plugin

An OpenCode plugin (`plugins/memory-inject/index.ts`, no runtime
dependencies) that provides recall and the write path:

- On the first prompt of each session it attaches the matching project's
  `MEMORY.md` to the prompt (once per session, keyed in plugin storage). To
  keep first-turn context small, `maxIndexBytes` (default `4096`) automatically
  compacts oversized indexes to bare topic titles, and `injectIndex: false`
  disables turn-1 attachment altogether (relying on `memory_search` on demand).
- It registers two tools (sharing `memory-core.mjs` with the MCP server):
  - `memory_note`: validates the note (one bullet, ≤500 chars), appends it
    idempotently to the topic file, syncs sibling configured projects, and
    indexes new topic files in `MEMORY.md`. Pass `stage: true` to park an
    unreviewed candidate in `_staging.md` mid-session for later curation.
  - `memory_search`: lists all topic files with bullet counts, unindexed/bloat
    flags, and pending `_staging.md` candidates (when called with no args),
    searches across stores by keyword (`query`), reads a single topic file
    (`file`), or clears `_staging.md` (`clearStaging: true`).
- Project → memory-dir resolution, in priority order:
  1. explicit `memoryDirs` mappings (longest prefix first, so nested checkouts
     beat parent dirs; also keeps shared topic files in sync across siblings);
  2. if `baseDir` is set, `<baseDir>/<slug>` — **fork-store mode**, where
     this repo's `memory/` directory is the user's memory store;
  3. the Claude Code slug convention.
- `globalDir` (optional): a cross-project store. Its `MEMORY.md` is attached
  to **every** session, and `memory_note` with `global: true` writes there
  instead of the project store. This repo ships the author's general rules
  pre-seeded in `memory/global/` — editing those files (or adding to them)
  is how you shape the defaults every session starts with.
- `openchamberDir` (optional): an OpenChamber-only store. Its `MEMORY.md` is
  attached **only in OpenChamber sessions** (the plugin detects them via the
  `OPENCHAMBER_HOST` env var that OpenChamber injects), and `memory_note`
  with `openchamber: true` writes there. Use it for rules that reference
  OpenChamber-specific tools (sessions, schedules, the knowledge panel) and
  should not leak into plain OpenCode, Cursor, or Copilot contexts.

  Config lives at `~/.config/opencode/plugins/memory-inject/config.json`
  (see `config.example.json`); `~` is expanded. `install.sh` creates it for
  you in fork-store mode when none exists. The config path can be
  overridden with the `MEMORY_INJECT_CONFIG` environment variable.

The plugin's behavior (write, index, sync, dedup, validation, recall,
slug fallback) is covered by a test harness that runs the real module
against a mock host in a sandboxed `$HOME`:

```bash
node --experimental-strip-types test/harness.mjs   # Node >= 22.6
```

### The MCP server (Cursor, Copilot, Claude Code, …)

The same write path and memory indexes are exposed as a zero-dependency
stdio MCP server (`plugins/memory-inject/memory-mcp.mjs`, shared logic in
`memory-core.mjs` — both installed alongside the plugin by `install.sh`), so
any MCP-capable agent can use the store:

- **Tools `memory_note` & `memory_search`** — same validation, idempotent
  append, sibling sync, indexing, staging (`stage: true`), and
  `global`/`openchamber` flags as the plugin, plus `memory_search` for
  inventory, keyword search, reading individual topic files, and clearing
  `_staging.md`. One difference: `memory_note` takes an explicit `directory`
  argument (the repo you're working in), because an MCP server doesn't know
  the agent's working directory; omitting it is a clean error, never a
  misrouted write.
- **Resources** — `memory://global`, `memory://global/<file>`,
  `memory://project/<path>`, and `memory://project/<path>/<file>` expose both
  `MEMORY.md` indexes and individual topic files (including `baseDir` and
  slug-fallback stores): the tool description tells
  the agent to read the resource for its working directory at session start.
  To make that bulletproof, add one line to your agent's global
  instructions (Cursor rule, `AGENTS.md`, …): *"At session start, read the
  memory-inject `memory://` resource for your working directory before
  working; record durable learnings with `memory_note`."*
  For Cursor, `install.sh` does both automatically when it finds
  `~/.cursor`: it installs the recall rule
  (`plugins/memory-inject/cursor-rule.mdc` →
  `~/.cursor/rules/memory-inject.mdc`) and registers the MCP server in
  `~/.cursor/mcp.json` without touching other entries.

Register it wherever your client keeps MCP servers, e.g. Cursor's
`~/.cursor/mcp.json` or a project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memory-inject": {
      "command": "node",
      "args": ["/Users/<you>/.config/opencode/plugins/memory-inject/memory-mcp.mjs"]
    }
  }
}
```

(The server reads the same `config.json` as the plugin, so both stay in
sync with the same store; the point it at via `MEMORY_INJECT_CONFIG`.)

The server is covered by a harness that spawns the real process and drives
the MCP protocol in a sandboxed `$HOME`:

```bash
node test/mcp-harness.mjs
```

## How the skill works

- **Collect candidates** — scan the session for verified mistakes and their
  causes, user corrections, time sinks, surprising verified facts, and fixes
  that passed for the wrong reason. Each candidate must carry evidence
  (ticket, PR, command output); no evidence, dropped.
- **Value test** — an entry is kept only if it is *generic* (useful beyond
  this ticket), *non-obvious*, *evidence-backed*, *actionable*, *not
  derivable from the code/git history/ticket*, and *not already stored*.
  Hard cap of 8 entries per run.
- **Deduplicate** — candidates are checked against the existing index and
  topic files; near-duplicates are skipped or refined, and contradictions are
  surfaced to the user rather than silently appended.
- **Route and write** — each entry goes to a topic file by type
  (execution rules, test rules, debugging, live operations, communication,
  project context). One tight bullet, ≤500 chars, naming its evidence.
  Secrets, tokens, and unverified claims never enter the store.
- **Report** — a few sentences: what was saved where, what was rejected and
  why, what contradicts existing memory, leading with gaps.

Guardrails: never rewrite or delete existing entries without asking, never
invent a root cause ("cause not established" is a valid finding), never store
the same lesson twice.

## Why it's worth having

- **Memory stays high-signal.** The value test plus the 8-entry cap means
  recall cost stays flat; the agent isn't reading a journal, it's reading
  rules.
- **Lessons survive handoffs.** Bugs fixed once, pitfalls hit once — future
  sessions (including on a fresh machine, since the files are plain markdown
  you can version) start knowing them.
- **No silent drift.** Deduplication and contradiction-checking keep the
  store consistent instead of accumulating conflicting advice.
- **Safe by construction.** Evidence required, secrets forbidden, no
  destructive writes.

## Porting to your setup

The skill's curation logic is tool-agnostic, with three spots to adapt:

- The memory paths in step 3 (`~/.claude/projects/<slug>/memory/`, and the
  global agent-instructions file if you use one).
- The topic-file names in step 4 — replace with your own categories.
- The `memory_note` tool reference in step 4 — substitute whatever write
  path you have (or plain file edits). If your agent speaks MCP, the
  bundled `memory-mcp` server already provides the tool, so this step works
  as written.

The plugin is generic out of the box; nothing to port unless your memory
store lives somewhere unusual.

## Install

- **Skill**: copy `skills/memory-learnings-review/` into your agent's skills
  directory (e.g. `~/.claude/skills/`).
- **Plugin** (OpenCode): copy `plugins/memory-inject/` into
  `~/.config/opencode/plugins/`, then register it by adding its directory
  to the `plugins` array in `~/.config/opencode/opencode.json`:

  ```json
  { "plugins": ["/Users/<you>/.config/opencode/plugins/memory-inject"] }
  ```

  Optionally add a `config.json` (see `config.example.json`) for explicit
  project → memory-dir mappings, especially for sibling checkouts of the
  same project.

No runtime, no API, no network — just markdown on disk.

## Using it as your own memory repo (the intended fork workflow)

Fork this repo and your fork becomes both the code and your memory store:

1. `git clone <your-fork>` (e.g. `~/Source/memory-learnings-review`).
2. `./scripts/install.sh` — installs the skill and plugin, and (if you have
   no config) writes one that sets `baseDir` to `<fork>/memory` and
   `globalDir` to the pre-seeded general rules in `<fork>/memory/global`.
   Those rules (execution, TDD, debugging, safe live ops, reporting) are
   injected into every session from day one — read them, prune or extend
   them; they're yours now.
3. From then on, every project's memory lives under
   `<fork>/memory/<project-slug>/` — plain markdown, version-controlled
   with your fork.
4. `./scripts/memory-push.sh` — commits and pushes `memory/` after a
   session (or put it on a cron/launchd job so it happens on its own).
5. New machine: clone your fork, run `install.sh` — your memory comes back
   with the checkout.

Optional: for several checkouts of the same project, add `memoryDirs`
mappings pointing them at one shared directory so lessons stay in sync
(see `config.example.json`).

### Keeping it up to date

- `scripts/install.sh` — install/upgrade on any machine from a checkout
  (copies the skill and plugin, registers the plugin in `opencode.json`).
  Idempotent; run it after `git pull`.
- `scripts/sync-live.sh` — for the author: pushes the live install into
  this repo (skill copy with an Adobe/machine-specific scrub gate; the
  plugin only when it matches the public version), then commits and pushes.

## Repo layout

- `skills/memory-learnings-review/SKILL.md` — the curation skill.
- `plugins/memory-inject/` — the recall + `memory_note` OpenCode plugin,
  `config.example.json`, and the MCP server (`memory-mcp.mjs` + shared
  `memory-core.mjs`) that exposes the same store to any MCP-capable agent
  (Cursor, Copilot, Claude Code, …).
- `memory/` — the fork's memory store (per-project slug directories);
  `memory/global/` — the pre-seeded cross-project general rules.
- `scripts/` — `install.sh` (install/upgrade), `memory-push.sh`
  (commit + push `memory/`), `sync-live.sh` (author-only publishing).
- `test/harness.mjs` — behavioral tests for the plugin;
  `test/mcp-harness.mjs` — protocol tests for the MCP server.
- `README.md` — this file.
