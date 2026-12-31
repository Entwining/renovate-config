---
name: renovate
description: Decide Renovate dependency-update policy and write it into configuration - which updates share a pull request, which may automerge, how long a release waits (minimumReleaseAge), how often Renovate runs, and what belongs in a shared preset versus a repository's renovate.json - then verify the effective result. Use when creating, changing, simplifying, migrating, or reviewing a Renovate configuration or preset on GitHub or GitLab, or when deciding how a dependency's updates should be grouped, delayed, or merged. Not for fixing the code a Renovate pull request breaks.
---

# Renovate policy

## Read the resolved configuration first

A repository's `renovate.json` is only the last layer. Renovate resolves `extends` in order, merges the repository's own keys last, and appends its `packageRules` after every preset's, so a later rule overrides an earlier one that matches the same update. Read every preset a repository extends before judging or changing it. For repositories that extend `github>Entwining/renovate-config`, [`default.json`](https://github.com/Entwining/renovate-config/blob/main/default.json) owns grouping, breaking-update review, release ages, the default schedule and `platformAutomerge`. Keep only repository-specific exceptions in the consumer.

Use a built-in preset when one expresses the rule (`config:best-practices`, `group:monorepos`, `packages:linters`, `security:minimumReleaseAge*`); write a rule only for what none covers.

## Decide which pull request an update joins

Entwining uses `group:all` so one pull request covers the repository's version updates, including majors. Keep review requirements on the packages that need them with `automerge: false`. A local `groupName`, even `null`, can split the batch. Keep security alerts and scheduled lock file maintenance independent.

With `separateMajorMinor: false`, Renovate proposes the newest eligible version of a dependency. A breaking 0.x minor can hide a compatible patch even with `separateMinorPatch: true`. If a repository needs those patches independently, it needs both separation settings enabled for those crates. Match the `crate` datasource so workflow pins count too, and use `matchCurrentVersion` because Renovate chooses the bucket before it knows the update type.

For other repositories, follow the owner's grouping policy. Keep packages with matching version or peer requirements together across update types. Use a separate group when a failed upgrade must not hold back other updates.

## Decide what may automerge

A major or other breaking update needs review by default; Renovate's versioning decides what is breaking: for npm any 0.x or prerelease update, for Cargo any prerelease, any 0.0.x update, and a 0.x minor; a versioning without its own rule counts only majors. Until [renovatebot/renovate#47102](https://github.com/renovatebot/renovate/pull/47102) is released, Renovate's GitHub Actions versioning reads its `isBreaking` arguments in reverse and marks no upgrade breaking, so use the update type to identify majors. Check the `breaking=` column of the comparison below for actions. A repository may list a dependency's breaking updates for automerge only when a pull-request check exercises what changes, and its description names that check. Read the release notes first for effects no check sees, such as defaults that relax a linter or a changed output format; when unsure, leave it unlisted, which costs one manual merge per release. Dependencies that only release, publish, deploy, or tag-push workflows run never automerge their majors, because no pull request exercises them.

Pull requests automerge only when every update in them allows it, so one breaking update in a group holds the whole group for review. Keep `platformAutomerge: false` unless branch protection requires every check that should gate a merge, because the platform's native automerge waits only for required checks.

## Decide how long a release waits

Wait seven days by default; three is acceptable when the repository has a reason. Packages that release almost daily, such as coding agents, wait one day.

- **Floor:** Renovate's `minimumReleaseAge` for a package must be at least every other release-age window that resolves it, such as npm's `min-release-age`, Bun's `minimumReleaseAge`, uv's `exclude-newer`, or a CI flag; otherwise that installer rejects the pin (npm reports `ETARGET`). A shorter Renovate age needs the same package exempted in each of those windows, as npm's `min-release-age-exclude` does.
- **Missing timestamps:** under the default `minimumReleaseAgeBehaviour` (`timestamp-required`), a release without a timestamp never passes. Each datasource's documentation says whether it returns timestamps; GitHub runner labels, Git tags and refs, and Docker registries other than Docker Hub return none. For a datasource that never returns one, set `minimumReleaseAge: null` in a rule matching it; `timestamp-optional` also lets those releases through, but Renovate then reports them as a repository problem on every run. Keep `timestamp-optional` for a datasource whose timestamps depend on the registry, such as Docker, and set it in a rule matching that datasource rather than for everything, so a registry that does return timestamps keeps its wait.
- **What the age does not cover:** lock file maintenance, pins, replacements, and the other update types `security:minimumReleaseAge*` resets carry no release timestamp, so an age rule without that reset holds them forever; a repository rule that sets an age after the reset needs `matchUpdateTypes` that exclude them. With the reset, a lock file maintenance refresh picks up brand-new transitive versions unless the repository commits the package manager's own window, such as `min-release-age` in `.npmrc` or `[install] minimumReleaseAge` in `bunfig.toml`; Renovate's npm and Poetry lockfile updates for ordinary updates already apply the age.
- **Security fixes:** pull requests opened for a vulnerability alert ignore `minimumReleaseAge` and `schedule` by default. On GitHub that needs Dependabot alerts enabled on the repository; elsewhere it needs `osvVulnerabilityAlerts: true`. Do not shorten the general age to get fixes sooner.

## Decide the schedule

Check weekly unless the upstream releases more than once a week and the repository adapts to its internals; then check daily and state both facts in the description.

## Decide commit types

Set `semanticCommits` per repository, from the convention it already follows or the release tool that reads commit types. With semantic commits on, `config:recommended` types runtime-dependency updates `fix` and everything else `chore`, so under semantic-release a runtime dependency update publishes a patch.

## Write descriptions

A rule's description says why its matchers and actions are needed, which the keys cannot show; it does not restate `groupName` or `automerge`. A top-level description sits apart from the setting it explains, so it names that setting.

## Verify

1. Run `npx --yes --package renovate renovate-config-validator --strict --no-global <file>` on every changed configuration file.
2. Compare the effective treatment before and after with [`scripts/compare-rules.mjs`](scripts/compare-rules.mjs); without this skill's directory, save it from `gh repo read-file skills/renovate/scripts/compare-rules.mjs -R Entwining/renovate-config`. Install Renovate into a temporary directory with `npm install --prefix <dir> renovate --ignore-scripts`, then run `node scripts/compare-rules.mjs --renovate <dir> --repo <checkout> --old <old.json> --new <new.json>`. Pass `--preset <owner/repo>=<dir>` to resolve a preset for the new side from a local directory, and `--old-preset` for the old side. Explain every update whose treatment changes; one you did not intend is a defect.
3. A preset change reaches every repository that extends it on that repository's next run, because presets are read from the default branch. Before pushing it, compare each such repository with its unchanged configuration as both `--old` and `--new`, the current preset as `--old-preset`, and the candidate as `--preset`.
