# Changelog

All notable changes to this repository are documented here.

## 0.1.1

- Fixed cache invalidation in `autoname-sessions` to avoid repeated renames (#1).
- Fixed the npm publish tag pattern and added CI checks for extension paths (#1).
- Added `copy-last-response` and `repo-conditional-resources`.
- Updated the repository session picker to use the shared keybinding manager.

- Added `autoname-sessions` extension with manual command and optional autorun mode (`PI_AUTONAME_SESSIONS_AUTO=1`).
- Added transcript-based naming with deterministic fallback and cache-backed rename safety.
- Updated README usage instructions for installing directly from GitHub.

## 0.1.0

- Initial repository scaffold modeled after `mitsuhiko/agent-stuff`.
- Added `repo-shared-sessions` extension (`/repo-resume`, `/repo-resume latest`, `/repo-sessions`).
- Hardened remote normalization and improved command argument validation.
- Improved session lookup performance by resolving repository identities in parallel.
