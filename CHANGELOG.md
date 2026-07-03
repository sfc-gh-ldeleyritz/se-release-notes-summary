# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/); versioning is [SemVer](https://semver.org/).

---

## [1.0.0] - 2026-07-03

First release as a standalone plugin. Migrated from the vendored copy in `commercial-plugin-library` to match the standard standalone-repo format used by the other `se-*` plugins.

### Added
- **`release-notes-summary`** skill (authored by Miranda Zachopoulou).
- `.cortex-plugin/plugin.json` manifest, README, `.gitignore`.

### Changed
- Dropped the `.claude-plugin/plugin.json` manifest (its `skills` field is rejected by the Claude Code validator; the marketplace uses `.cortex-plugin` + the library manifest, matching the other plugins).
