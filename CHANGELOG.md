# Changelog

All notable changes to this project are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/), versions follow [SemVer](https://semver.org/).

## [1.0.0] - 2026-12-04

First tagged release: three agent skills for backend developers.

### Added
- `skill-finder`, `token-optimizer`, `task-observer` (Agent Skills format, MIT).
- Install guide for Cursor, Claude Code, Codex and Google Antigravity, with links to each agent's official docs.
- `CHANGELOG.md`.

### Fixed
- `task-observer`: invalid YAML frontmatter (an unquoted `: ` inside `description`) made `npx skills add` skip the skill, so only 2 of 3 skills installed. The description is now quoted and all 3 install.
- `skill-finder` and `task-observer`: verification and write paths now use `.agents/skills/` (what the skills CLI installs to), noting `.cursor/skills/` as an older location Cursor also reads.

### Changed
- Reworded the rule for restricted projects generically ("a client project where AI tools were restricted by contract or policy") in the README, `skill-finder` and `task-observer`.
- `token-optimizer`: replaced the unsourced "tool results are usually 80%+ of tokens" with a sourced, scoped statement; the memory-plugin test is now cited with its scope (plugin version, project size, date) and no longer claims a trimmed index was measured cheaper.
- `task-observer`: updated the upstream reference (2,600+ observations across 88 skills, author-reported) and noted its CC BY 4.0 licence.
- README rewritten for search and clarity: hook, badges, usage example per skill, install table checked against official docs, evidence section, link to https://noyzidev.com.
