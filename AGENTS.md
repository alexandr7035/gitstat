# GitStat

Android app (single `app` module) showing a GitHub user's contributions and repository stats.
Versions, SDK levels and dependencies live in `app/build.gradle` and the root `build.gradle` — read them there.

## Build

- `./gradlew assembleDebug` — debug build (`.debug` application id suffix)
- `./gradlew test` — unit tests
- Release signing reads `keystore.properties` (gitignored). Never commit it.

## Branching

- `master` is the release line. Every merge into it is a release.
- Work happens on a `release/X.Y.Z` branch (or a short-lived feature branch) cut from `master`.
- The last commit of a release is `Bump app version` (`versionCode` + `versionName` in `app/build.gradle`).
- Merge to `master` with a PR (`--no-ff`), then tag the merge commit.
- `develop` is abandoned (last used 2023). Don't branch from or merge into it.

## Release tags

- Annotated tag `vX.Y.Z` on the `master` merge commit, never lightweight.
- Message: `Release vX.Y.Z. Date: DD.MM.YYYY`, a blank line, then one bullet per user-visible change from the release.
- Example: `git tag -a v5.7.4 -m "Release v5.7.4. Date: 01.01.2027" -m "- Fix X" -m "- Add Y"`

## Git

Git write commands (commit, branch, merge, tag, push) run only after the author confirms the specific action. Propose the exact command and wait for a yes. Report every branch, commit and tag created.