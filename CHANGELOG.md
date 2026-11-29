# Changelog

All notable changes to this project are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
follow [Semantics](https://semver.org/) loosely (major.minor).

## [1.2.0] - 2026-11-29

### Changed
- Provider model ids are the friendly ones (`glm-5.3-flash`,
  `deepseek-v4.1-flash`, `mistral-large-4`, `mistral-medium`, `glm-5.3`);
  requests translate to the wire ids inside the plugin. Wire ids still work.

## [1.1.0] - 2026-11-29

### Changed
- Reasoning effort tables now match the measured endpoint exactly, including
  explicit `ultra` rows (`ultra` → `max` on GLM/DeepSeek, → `high` on Mistral
  Large/Medium); unknown levels still floor to the weakest accepted level.
- `opencode.jsonc.example` provider block carries the measured output caps
  (131072/131072/128000/262144/262144) and in-set default efforts
  (`high` everywhere but Mistral Large, which takes `medium`).
- `/v1/models` now carries `max_output_tokens` for the measured models.
- Default Vibe `User-Agent` version is `3.1.5`.

### Added
- Parallel-stream stress test: three concurrent turns must not cross wires.
- CI, release tagging and Pages workflows.

## [1.0.0] - 2026-11-26

### Added
- Mistral Vibe provider for opencode: loopback server on 8810, typed-part
  flattening, effort-ladder recovery (starved turns, truncated tool calls),
  `/vibe-quota`, one-shot `install.sh` (curl or clone, idempotent, `*.bak`
  backups, `--dry-run`).
