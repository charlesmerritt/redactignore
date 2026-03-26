# TODOS

## v1.1

### YAML path-aware projection
**What:** Implement `path` rule type for YAML files using a comment-preserving YAML parser.
**Why:** saphyr strips YAML comments on re-serialization. Deferred until the Rust YAML ecosystem has a production-stable comment-preserving parser. Users with YAML configs can use `regex` rules in v0.1 as a workaround.
**Pros:** Full YAML policy support; `path database.password` rules work for YAML files.
**Cons:** Blocked on ecosystem maturity. saphyr/yaml-rust2 need to gain comment round-trip support first.
**Context:** Decision made during plan-eng-review (2026-03-26). Track `yaml-rust2` and `saphyr` for comment preservation. When available, add dependency and implement `src/projection/yaml.rs` as a saphyr node walker.
**Depends on:** saphyr or yaml-rust2 gaining stable comment round-trip support.

---

### `redactignore serve` — shadow directory daemon
**What:** A daemon (`redactignore serve`) that watches the filesystem and keeps a `.redacted/` shadow directory in sync with safe projections of all project files.
**Why:** Removes the "agent cooperation" requirement for LLM protection. Without it, LLM protection requires explicitly configuring each AI agent to call `redactignore preview`. With a shadow dir, any agent pointed at `.redacted/` gets automatic protection.
**Pros:** Truly transparent LLM protection. Works with Cursor, Copilot, or any agent that reads files — not just Claude Code.
**Cons:** Daemon lifecycle complexity (start/stop, PID files, crash recovery). Requires filesystem watcher (`notify` crate). Two directories to manage.
**Context:** Approach B from /office-hours design session. The core projection engine from v0.1 is reused as-is; this adds a watcher layer on top.
**Depends on:** v0.1 projection engine stable.

---

## v0.2

### `redactignore init` interactive review mode
**What:** Add `--interactive` flag (or make interactive the default for first run) to `init`. Show the user what entropy/pattern detection found before writing `.redactignore` rules. Let them approve or reject each candidate.
**Why:** Shannon entropy at 4.2 bits/char will produce false positives on base64 data, UUIDs, and hashed values. Without a review step, `init` silently writes rules for non-secret high-entropy fields — creating "never commit this" noise.
**Pros:** Dramatically reduces false positives. Users build trust in autoconfig because they can see what it found.
**Cons:** Breaks the "zero-config, one command" UX slightly. Mitigate with `--yes` flag to skip confirmation.
**Context:** Flagged during plan-eng-review adversarial pass (2026-03-26). Current plan is auto-mode; users can edit `.redactignore` after, but a review step would be cleaner.
**Depends on:** Nothing — can be added to `init` at any time after v0.1 ships.
