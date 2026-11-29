# Security policy

- Report: GitHub Security Advisory → <https://github.com/dumbzombies/mistral-vibe-opencode/security/advisories/new>
- Scope: the loopback server in `plugins/mistral-vibe.ts` and `install.sh`.
- Model: the server binds `127.0.0.1` only, never calls home, and reads keys
  only from `~/.mistral-vibe/keys.json` or the `MISTRAL_VIBE_KEY` env var.
  `/api/state` returns key fingerprints only. `install.sh` backs up every file
  it overwrites (`*.bak-vibe2api`) and is a no-op with `--dry-run`.
