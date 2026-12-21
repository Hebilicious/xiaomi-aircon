---
name: testing
description: "Govern tests and verification evidence for xiaomi-aircon (Rust CLI, MCP server, miIO protocol, and Omarchy widget)."
---

# Testing

A **Promise** is an independently stated public behavior, protocol encoding contract, interlock invariant, or reproduced regression. Retain one proof at the cheapest seam that observes it completely.

## Seams

- **Unit (`crates/aircon`):** Pure Rust tests via `moon run aircon:test` (`cargo test --package aircon`) for miIO packet framing/encryption, control parsing and encoding, interlock rules, and config handling.
- **Binary smoke:** Run the compiled `aircon` binary with offline commands (`aircon --help`, `aircon controls`) to confirm CLI wiring without touching hardware.
- **Widget validation (`omarchy`):** Run `moon run omarchy:check` (`jq empty manifest.json`) and keep `predict()` in `omarchy/Panel.qml` aligned with `crates/aircon/src/device.rs` and `docs/protocol.md`.
- **Live hardware (manual only):** Never run hardware commands in automated tests, and never cycle compressor power. When verifying a new control on hardware, record `aircon status --json` first, restore every changed property afterward, and confirm with a second read.

## Worthless tests

Do not write or retain a test that:

- Restates the implementation by deriving expected values from the code under test rather than an independent literal or protocol spec value.
- Breaks on valid refactors by pinning internal helper structure or exact diagnostic phrasing when only the parsed result or accepted values matter.
- Tests only third-party crate behavior.
- Duplicates another test that already fails for the same defect at a cheaper seam.

## Reliability

- Never add sleeps, retries, or widened timeouts to make a test pass.
- Never weaken or delete an assertion to turn a red test green; diagnose the root cause.
- Keep unit tests deterministic and completely offline (no LAN broadcasts, no Xiaomi cloud calls, no personal data).

## Verification commands

```sh
moon run aircon:check aircon:lint aircon:test aircon:build
moon run omarchy:check
```
