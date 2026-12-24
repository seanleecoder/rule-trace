# Releasing rule-trace

Maintainers run the credentialed publishing and tag-push steps. The repository test suite enforces the version lockstep described below.

## Release process

1. Bump the version in all four lockstep locations:
   - `package.json`
   - `.claude-plugin/plugin.json`
   - `skills/rule-trace/metadata.json`
   - `skills/rule-trace/SKILL.md` frontmatter

   `tests/doc-integrity.test.mjs` checks these values agree with `package.json`.
2. Update `CHANGELOG.md`: move the relevant `[Unreleased]` entries under the new `X.Y.Z` heading and add a fresh empty `[Unreleased]` section.
3. Run `npm test`.
4. Commit the release as `chore: release rule-trace X.Y.Z`.
5. Tag and push the release:

   ```bash
   git tag vX.Y.Z
   git push --tags
   ```

6. Publish to npm:

   ```bash
   npm publish
   ```

   The `prepublishOnly` script runs the full Node test suite before publishing.
7. Create the GitHub release from tag `vX.Y.Z`; use the matching `CHANGELOG.md` section as the release body.

## What the package contains

- The tarball intentionally excludes `tests/`, `docs/`, and `.github/`.
- The publishable surface includes the CLI, skill, templates, plugin metadata, hooks, README, and license.
