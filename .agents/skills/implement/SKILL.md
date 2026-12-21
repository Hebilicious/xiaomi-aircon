---
name: implement
description: "Use when implementing any change to xiaomi-aircon, including Rust code, Omarchy widget updates, CI, and documentation."
---

# Implement

Keep one clear goal per task (stateable in one sentence). Follow existing project conventions and the rules in [AGENTS.md](../../../AGENTS.md).

## Source of truth

`xiaomi-aircon` is published from a private monorepo with generated public commits. Never merge pull requests directly into the public mirror: port accepted changes into the monorepo with a `<public>...</public>` commit message section, verify the export, and publish from there.

## Workflow

1. **Inspect before editing.** Read the current code, `docs/protocol.md`, `Cargo.toml`, and open PRs or issues before designing a change.
2. **Design first for stateful or protocol changes.** For miIO packet handling, control interlocks, or QML state prediction (`predict()` in `omarchy/Panel.qml`), record the invariants before editing and cover them with unit tests.
3. **Keep changes minimal and compatible.** Preserve existing CLI flags, JSON output shapes, MCP tool schemas, and config paths (`~/.config/aircon/config.json`) unless a breaking change is explicitly requested.
4. **Protect the live AC.** Never cycle power in tests. Before any hardware experiment, capture `aircon status --json`, restore every modified control afterward, and confirm with a second status read.
5. **No personal data.** Never commit tokens, config files, IP or MAC addresses, device IDs, or account IDs. Use documentation placeholders (`192.0.2.x`).

## Verification

Run the documented checks before committing:

```sh
moon run aircon:check aircon:lint aircon:test aircon:build
moon run omarchy:check
```

For release configuration changes, validate `kazix.pkl` with `kazix check`. For UI edits in `omarchy/Panel.qml`, reinstall with `moon run omarchy:install` (which restarts the Omarchy shell).

## Handoff

Report what changed, the exact commands run and their results, any remaining blockers, and any product or hardware decisions that require the owner.
