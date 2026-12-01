**English** | [简体中文](./README.md)

# dsh-efficiency-orchestrator

[![npm version](https://img.shields.io/npm/v/dsh-efficiency-orchestrator.svg)](https://www.npmjs.com/package/dsh-efficiency-orchestrator)
[![DSH](https://img.shields.io/badge/DSH-0.1.7--rc.1%20~%200.2.1--rc.5%20%7C%200.2.2--alpha.3%20~%200.2.2--rc.5-blue)](#compatibility)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

A runtime plugin for [DeepSeek Harness](https://deepseek.com/harness) (DSH) that runs four efficiency capabilities under one in-process scheduler: OPS read-only tool takeover, reasoning-loop truncation, batch tool-call suggestions, and session-budget guards. The plugin replaces the official `read` / `glob` / `grep` in the model's view with `ops_inspect_local_file` / `ops_glob` / `ops_grep`. The official tools are mounted at profile scope in TUI / headless and in Agent preset scope in Web / Desktop, so registration and masking happen in the matching scope and the takeover runs at `agent/created`. The other three capabilities only touch prompt sections and streaming content and add no tools.

Status: developer preview. Source-level and running-Host verification on DSH `0.2.2-rc.2` + Cordis `4.1.0`; all 20 published DSH versions inside the `engines.dsh` range passed the smoke run — see [Compatibility](#compatibility).

## Quick start

```bash
dsh plugin --profile desktop add dsh-efficiency-orchestrator
```

Restart DSH to activate it. In Web / Desktop you can also install it from Plugins → Add plugin by package name; npm ships the prebuilt `lib/`, so no local build is needed. Other profiles work the same way, for example `--profile web`.

In a new session you should see:

- the plugin fiber is `ACTIVE`, with no `live/failed-fiber` and no `live/pending-missing-service`;
- in normal compositions the Agent sees only `ops_inspect_local_file` / `ops_glob` / `ops_grep`, not the official `read` / `glob` / `grep`, and the system prompt carries a one-line `⚠️` replacement note;
- with the batch section enabled (off by default) `dsh-efficiency-orchestrator:batch-policy` appears and names the read-only tools that Agent can see;
- the budget section registers according to its switch and renders empty when no budget is readable.

The plugin has no UI or settings page; every switch is passed through the bundle row's `config`. See [Configuration](#configuration).

### Alternative installs

Install straight from GitHub (npm clones the sources, installs devDependencies, and runs `prepare` to build):

```bash
dsh plugin --profile desktop add github:LAICH03/dsh-efficiency-orchestrator
```

From source or a local directory (development, build first):

```bash
npm install          # build-time devDependencies
npm run build        # emits lib/index.js and lib/types/
```

1. Web / Desktop Plugins panel: Plugins → Add plugin → select this directory.
2. DSH CLI: `dsh plugin --profile <profile> add <absolute path to this directory>`.

> [!IMPORTANT]
> A local-directory install resolves `package.json#exports["."].import = ./lib/index.js` directly, so make sure `lib/index.js` and `lib/types/index.d.ts` exist first.

## What changes in your session

| Dimension | Before (stock DSH) | After |
|---|---|---|
| Read-only tools | official `read` / `glob` / `grep` | a taken-over Agent sees only `ops_inspect_local_file` / `ops_glob` / `ops_grep` |
| Model guidance | none | one `⚠️` replacement line in the system prompt |
| Reasoning loops | the model may spin in place | `llm/stream` truncates the remaining reasoning deltas on a repetition / self-referential hit; the persisted block is the truncated one |
| Batch calls | no static suggestion section | with `execution.batch` enabled, a `:batch-policy` section names the read-only tools that Agent currently sees |
| Session budget | no reminder | reminders rendered from the readable budget; optional hard stop |
| External OPS provider | — | when one is detected, the plugin registers and masks nothing and reuses it |

## Configuration

Example:

```yaml
# cordis.patch.yml (or your profile patch row)
- insert:
    - id: dsh-efficiency-orchestrator
      name: 'dsh-efficiency-orchestrator'
      config:
        toolLayer:
          enabled: true
          warning: true      # default true: inject the "official tools disabled" notice after takeover
        streaming:
          enabled: true
        execution:
          enabled: true
          batch:
            enabled: true      # default false: no section unless enabled
            order: 9550        # clamped to 9550–9599
            maxToolHints: 4    # max visible tool ids named in the section
          notice: true         # only effective when the batch section registered
        session:
          enabled: true
          hardStop: false      # reject a step once the budget is exceeded (Host support required)
          fallbackStepLimit: 0 # 0 = the self-built counter never triggers
          warnWithin: 2        # render the reminder within this many steps of the limit
```

| Field | Default | Description |
|---|---|---|
| `toolLayer.enabled` | `true` | When off: no probing, registration, masking, or mapping table |
| `toolLayer.warning` | `true` | Inject the "official tools disabled" notice after takeover; rendered per Agent |
| `streaming.enabled` | `true` | When off: no `llm/stream` listener |
| `execution.enabled` | `true` | When off: no execution layer (batch section and notice both inactive) |
| `execution.batch.enabled` | `false` | Batch-policy section switch (registers only when explicitly enabled) |
| `execution.batch.order` | `9550` | Clamped to `9550–9599` |
| `execution.batch.maxToolHints` | `4` | Max tool ids named in the section (`0–12`) |
| `execution.notice` | `true` | Post-compaction notice (requires the batch section) |
| `session.enabled` | `true` | Session budget section switch |
| `session.hardStop` | `false` | Attempt `{ kind: 'reject' }` when the budget is exceeded |
| `session.fallbackStepLimit` | `0` | Self-built step limit when no external budget is readable; `0` = never triggers |
| `session.warnWithin` | `2` | Render the reminder at or below this many remaining steps / turns |

## Compatibility

`engines.dsh` declares the range `>=0.1.7-rc.1 <0.2.2-0 || >=0.2.2-alpha.3 <0.2.3-0`. Among the versions currently published on npm, exactly these 20 fall inside the range; other published versions (such as `0.2.2-alpha.2` and `0.2.3-alpha.*`) are outside it and are rejected by the install/load gate:

| Release line | Versions inside the range that passed |
|---|---|
| `0.1.7` | `0.1.7-rc.1`, `0.1.7-rc.2` |
| `0.2.0` | `0.2.0-rc.1`, `0.2.0-rc.2` |
| `0.2.1` | `0.2.1-alpha.1`–`0.2.1-alpha.5`, `0.2.1-rc.1`–`0.2.1-rc.5` |
| `0.2.2` | `0.2.2-alpha.3`, `0.2.2-rc.1`–`0.2.2-rc.5` |

> [!WARNING]
> A future DSH release inside the range is admitted automatically without version-by-version testing. To admit only the 20 tested versions, restore `engines.dsh` to the exact list of versions.

The 20 versions were verified with the `smoke` command of [`dsh-plugin-health`](https://www.npmjs.com/package/dsh-plugin-health), a separate verification tool and not a runtime dependency:

```sh
dsh-plugin-health smoke \
  --dsh-dir <installed @deepseek-ai/dsh for that version> \
  --plugin dsh-efficiency-orchestrator@0.1.1 \
  --boot-only
```

- Cordis `4.1.0` (`peerDependencies` declares `~4.1.0`);
- Node.js `>=20` (the build and runtime use `node:crypto`; the output is ES2022 ESM);
- no third-party runtime dependencies; `@deepseek-ai/cordis` is type-only (`import type`).

## Known limitations

- The built-in batch and budget section texts are Chinese; tool ids and config keys are English.
- The takeover is fixed to `read ↔ ops_inspect_local_file`, `glob ↔ ops_glob`, and `grep ↔ ops_grep` (`OPS_TOOL_PAIRS`); adding a tool requires extending both that table and the fields forwarded by `aliasDefinition`.
- If the Host lacks an Agent-scoped registration surface or `agent.ctx`, the Agent path only records a diagnostic and leaves the official tools visible while the profile path keeps working, so the plugin never breaks itself; debug logs print whether the current path is the profile path or the per-Agent path.
- With `session.hardStop` enabled and the budget exceeded, every later `pre-step` of that session is rejected until the budget state is reset (a new session or a plugin reload); keep `hardStop: false` when you do not want it.
- External budget probing is heuristic: it matches `turnLimit`, `maxTurns`, `maxUserTurns`, `maxRounds`, and `roundLimit` in the readable `settings` / `configEditor` / `agentPresets` configuration, so another plugin using one of those names for an unrelated value could be mistaken for an explicit turn cap. Disable the `session` layer if that matters.
- When `ops_inspect_local_file` / `ops_glob` / `ops_grep` are already resolved, the plugin registers and masks nothing and leaves the replacement semantics to the external implementation.
- There is no UI or settings page: configuration comes through the bundle row, and the plugin registers no Web route or client module.
- Disabling or removing the plugin revokes every OPS alias, mask, and prompt section; re-enabling creates a fresh scheduler instance.

## Development

```bash
npm install
npm run typecheck    # tsc --noEmit
npm run build        # tsc -> lib/
npm pack --dry-run   # inspect the packaged files
```

- `lib/` must be built before installation and is ignored by `.gitignore` along with `node_modules/`; the source is ES2022 ESM with `verbatimModuleSyntax` and `isolatedModules`, and every relative import carries the `.js` extension (NodeNext).
- Run `npm run typecheck` before committing; CI (GitHub Actions) runs `npm install && npm run typecheck && npm run build && npm pack --dry-run`.

## Acknowledgements

This plugin's design is related to the following community projects and specifications (MIT-licensed or public semantic references):

- [dsh-no-loop-plugin](https://github.com/54nanmiao/dsh-no-loop-plugin) — the signal model for streaming reasoning-loop breaking (ritual / recycle / tail with three sensitivity tiers) and the key insight that `block-end` must persist the truncated text.
- [dsh-batch-tool-calls](https://github.com/liancha22/dsh-batch-tool-calls) — placement of the static prompt section around order 9500 and the "insert one notice on the first `pre-step` after compaction" channel design.
- [dsh-ops](https://github.com/T-Auto/dsh-ops) — OPS tool naming and the replacement semantics of "hide the official tool only when the OPS counterpart is visible".

> The detector here is an independent TypeScript implementation (not a verbatim copy of any upstream source), but its signal model is inspired by the projects above. If you redistribute this project, keep this acknowledgement section.

## License

[MIT](./LICENSE) © 2026 LAICH03
