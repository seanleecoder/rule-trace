# Changelog

All notable changes to this project are documented here. This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and semantic versioning.

## [Unreleased]

### Removed
- The agent-driven evals, the compliance pilot, and old specs and design reviews. None of them was in the npm package.

## [1.4.0] - 2026-07-14

### Changed
- Cursor `.mdc` generated importers now use either global `alwaysApply: true` or glob-scoped `alwaysApply: false`; existing generated `.mdc` files preserve frontmatter on sync, so hand-edit the frontmatter or delete/recreate the file before running `rule-trace sync`.
- Report `unwaivedMust` / `unwaivedMustGaps` semantics now follow the strongest configured severity while preserving stable JSON field names.
- Aligned the two CI validate-job wiring snippets (`templates/wiring/github-actions.yml`, `references/ci-wiring.md`); documented that their differing install commands (vendored vs. published) are intentional, not drift.

Older entries are in the [GitHub releases](https://github.com/seanleecoder/rule-trace/releases) and in this file's Git history.
