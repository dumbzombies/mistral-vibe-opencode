# Contributing

- `bun test` must pass (mock upstream only; never commit a real `mstrl_` key).
- CI runs the same suite on push; releases are tags (`v*`).
- `install.sh` must stay idempotent, dry-run safe and backup-safe.
- Contract to keep: the three sibling plugins (pi, opencode, hermes) serve the
  same measured tables, caps, `/api/state` shape and retry policy — parity
  changes must land in all three or be documented as an intentional divergence.
