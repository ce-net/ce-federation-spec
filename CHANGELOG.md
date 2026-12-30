# Changelog

All notable changes to `ce-federation-spec` are documented in this file.

## [v1.0.0] - 2026-12-30

### Added
- Open specification `FEDERATION-OPEN-HOSTING-1.0.md` defining sovereign multi-seed federation, BLAKE3 content-addressed bundles, and founder-lock prevention.
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `ce-host-node.sh` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
