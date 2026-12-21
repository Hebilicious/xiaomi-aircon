---
name: pr
description: "Use when writing a pull request description or public change summary for xiaomi-aircon."
---

# Pull Request Template

Use this structure when writing a PR body or summarizing a change for review:

```markdown
## Summary

<one or two sentences on why the change exists, plus a compact tree, diff sketch, or diagram when helpful>

## Evidence

- **Before:** <command output or failing test>
- **After:** <command output or passing test>

## Merge Danger

**Door:** <one-way or two-way>

**Blast Radius:** <narrow | moderate | wide>

<short note on compatibility, hardware, or release impact>

## Scope

- <what this covers, and what it deliberately leaves out>
```

## Guidance

- Keep prose brief and free of preamble; keep the body under ~40 lines.
- **Summary:** Pick the smallest visual (shallow file tree, short diff, or sequence diagram) that makes ownership or control flow obvious.
- **Evidence:** Show real command outputs (`moon run aircon:check aircon:lint aircon:test aircon:build`, `moon run omarchy:check`, or CLI/MCP output). Never include real IPs, tokens, MAC addresses, or device IDs.
- **Merge Danger:** Note whether changes affect live AC control, CLI/MCP compatibility, config format, or release artifacts.
- **Scope:** Limit to 1–3 bullets. Leave SHAs, rebase logs, and exhaustive checklists out of the body.
