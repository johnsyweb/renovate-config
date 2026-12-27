# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset and reusable aube-lock and aube-audit workflows for johnsyweb repositories that use [aube](https://aube.jdx.dev/) + [mise](https://mise.jdx.dev/).

One place to pin Melbourne timezone, open schedules, dependency dashboards, Conventional Commits, and major automerge — plus lockfile regeneration that Mend Renovate cannot do alone — so every fleet repo inherits the same supply-chain posture.

## Getting started

In a consumer repo, extend this preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>johnsyweb/renovate-config"]
}
```

Save as `.github/renovate.json`, then finish the [Use in a repo](#use-in-a-repo) checklist (aube-lock workflow, Dependabot removal, cooling, README refresh) and list the repo in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra).

## Help

[GitHub Issues](https://github.com/johnsyweb/renovate-config/issues). Fleet membership questions belong in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra).

## Maintainers

[johnsyweb](https://github.com/johnsyweb) (Pete Johns).

## Development status

Maintained. Active preset for ambassy, progression, agent-skills, tampermonkey-parkrun, eventuate, parkrun-by-lga, foretoken, and further fleet migrations.

## Local development

This repository has no package install. Edit `default.json` for preset overrides and `.github/workflows/aube-lock.yml` and `aube-audit.yml` for the reusable workflows. Consumer repos pin each workflow by full commit SHA.

Preset highlights (extends [jdx/renovate-config](https://github.com/jdx/renovate-config)):

| Override | Value |
| --- | --- |
| Timezone | `Australia/Melbourne` |
| Schedule | at any time (no branch-creation window) |
| Dependency dashboard | enabled |
| Commit messages | Conventional Commits `chore(deps): …` |
| Majors | automerged when CI is green |
| Closed PRs | `recreateWhen: always` (👻 Immortal, not 🔕 Ignore). Node + `@types/node` are grouped explicitly so Renovate’s built-in types pairing cannot mark that PR Ignore |
| Automerge | Renovate merges the pull request itself (`platformAutomerge: false`) only when **every** check and status on it has finished green. GitHub’s auto-merge waits only for required checks, so it merged pull requests with a red `renovate/artifacts` status or tests still queued. Fleet rulesets in [github-infra](https://github.com/johnsyweb/github-infra) still require `renovate-verify` and the CI jobs |
| GitHub Actions | Every update, majors included, goes into one `github actions` PR. jdx groups only the non-major ones, so each major opened its own PR and its own CI run |
| Rebasing | `rebaseWhen: behind-base-branch`, overriding jdx’s `conflicted`. Fleet rulesets require a pull request to be up to date with its base branch before it merges, so a pull request that is merely behind could never be merged by Renovate |

Cooling (`minimumReleaseAge: 7 days`) and ecosystem grouping come from jdx’s preset.

GitHub Actions are pinned by digest with a full semver comment (`uses: actions/checkout@<sha> # v7.0.1`), via `helpers:pinGitHubActionDigestsToSemver`. A floating comment such as `# v7` makes Renovate see only a digest change with no release timestamp, so `minimumReleaseAge` can never be met and the PR sits on a pending `renovate/stability-days` status forever; the helper rewrites such comments to the full tag on the next update.

### No-App aube-lock pattern

Renovate’s npm manager updates `package.json` but does not understand `aube-lock.yaml`. The reusable `aube-lock` workflow:

1. Regenerates every tracked `*aube-lock.yaml` on `renovate/**` pushes from renovate[bot]
2. Commits with `GITHUB_TOKEN` when needed
3. After a commit, starts the consumer’s `ci_workflows` with `workflow_dispatch` on the branch: pushes made with `GITHUB_TOKEN` do not start workflows, but dispatches do, so the real required checks run on the **final** HEAD
4. Runs the consumer’s verify command (default `./script/cibuild`)
5. Publishes the `renovate-verify` Check Run on the final HEAD

It never publishes copies of the consumer’s required checks. A copy that passes before the real CI has finished lets a pull request merge with failing or unfinished tests.

No GitHub App secrets are required.

### Use in a repo

1. Ensure the repo is listed in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra) `renovate/repos.yaml` (after the one-time Mend install documented there).
2. Add the repo to [github-infra `renovate/rulesets.yaml`](https://github.com/johnsyweb/github-infra/blob/main/renovate/rulesets.yaml) with `renovate-verify` plus that repo’s CI job names (or `skip: true` if rulesets are unavailable). Without this, a person can merge while aube-lock is still red.
   Every required job must **run** on Renovate pull requests and on `workflow_dispatch`. GitHub counts a *skipped* required check as passing, so a job guarded by `github.actor != 'renovate[bot]'`, `!startsWith(github.head_ref, 'renovate/')` or `github.event_name == 'pull_request'` can let a pull request merge before its tests have run. Only the `renovate-verify` twin may be skipped on Renovate branches, because aube-lock publishes the real `renovate-verify` there. When aube-lock pushes a regenerated lockfile the head moves, and the required checks stay pending until the dispatched CI workflows finish.
3. Add `.github/renovate.json` as in [Getting started](#getting-started).
4. Add `.github/workflows/aube-lock.yml` (pin this repo’s commit SHA), listing in `ci_workflows` every workflow that produces a required check:

```yaml
name: aube-lock

on:
  push:
    branches: ['renovate/**']

permissions:
  actions: write
  contents: write
  checks: write

jobs:
  aube-lock:
    uses: johnsyweb/renovate-config/.github/workflows/aube-lock.yml@<pin-sha>
    with:
      verify_command: ./script/cibuild
      check_name: renovate-verify
      ci_workflows: |
        ci.yml
```

   Add `workflow_dispatch:` to the `on:` triggers of each workflow in `ci_workflows`, so aube-lock can start it.

5. Remove Dependabot npm/docker/github-actions config so you do not get duplicate PRs. Close open Dependabot PRs with a pointer to Renovate.
6. Align aube cooling with Renovate: set `minimumReleaseAge: 10080` (7 days, in minutes) in `aube-workspace.yaml`.
7. **Refresh the root README in the same change** — done when (a) no Dependabot claims remain, (b) install / update / CI commands match mise + aube, and (c) dependency ownership names Renovate (and the ADR) rather than Dependabot. If the README is substantially stale beyond those lines, run the `/readme` skill so the cutover does not leave a `#dependabot` anchor pointing at fiction.

Local within-range bumps in consumers: `aube outdated` then `aube update`, or `mise run update-deps` where that task exists. Keep `mise run update` for “after git pull”.

### Audit dependencies

Every repository with an `aube-lock.yaml` runs `aube audit --audit-level moderate --ignore-unfixable`:

- **On pull requests and `main`:** `./script/audit` runs inside a required CI job and in `./script/cibuild`, so it also gates Renovate's lockfile commits.
- **Weekly:** `.github/workflows/aube-audit.yml` calls the shared workflow, to catch advisories published against an unchanged lockfile:

```yaml
name: aube-audit

on:
  schedule:
    - cron: '0 20 * * 0' # Monday morning in Melbourne
  workflow_dispatch:

permissions:
  contents: read

jobs:
  audit:
    uses: johnsyweb/renovate-config/.github/workflows/aube-audit.yml@<pin-sha>
```

### Fleet migration plan

**Phase 1 — aube-native (in progress).** Apply this preset + aube-lock to repositories that already use `aube-lock.yaml`.

| Order | Repository | Notes |
| --- | --- | --- |
| 1 | [ambassy](https://github.com/johnsyweb/ambassy) | Pilot on aube `1.40.0`; exit after a successful open → lock → automerge cycle |
| 2 | [progression](https://github.com/johnsyweb/progression) | Phase 2 hybrid → aube + Renovate (pnpm retired) |
| 3 | [agent-skills](https://github.com/johnsyweb/agent-skills) | aube-native; Renovate replaces Dependabot + Monday `aube-update` |
| 4 | [tampermonkey-parkrun](https://github.com/johnsyweb/tampermonkey-parkrun) | Phase 2 hybrid → native aube-lock + Renovate (pnpm retired) |
| 5 | [eventuate](https://github.com/johnsyweb/eventuate) | aube-native; cutover PR open |
| 6 | [parkrun-by-lga](https://github.com/johnsyweb/parkrun-by-lga) | aube-native; cutover PR open |
| 7 | [foretoken](https://github.com/johnsyweb/foretoken) | aube-native; cutover PR open |
| 8 | Remaining aube-native | Including lower-traffic clones under `~/src` |

**Pilot exit criteria:** Renovate opens PRs → aube-lock regenerates `aube-lock.yaml` → verify Check Runs green → automerge lands at least one non-major; `mise run update-deps` run once locally.

**Phase 2 — hybrids and legacy lockfiles.** Repositories that still use `pnpm-lock.yaml` / `package-lock.json` are not on this pattern yet.

| Rule | Behaviour |
| --- | --- |
| Usage-first | Migrate repos you touch monthly+ before dormant ones |
| Opportunistic | Dormant repos wait until next real touch |
| Gate | If the touch changes dependencies or CI, migrate to aube + this Renovate pattern in the same effort |
| Content-only | One-line content fixes need not force migration |
| Docs | Same PR: ADR(s) + root README refreshed per step 6 above |

Record each migration with a short ADR in the target repo. Migration is incomplete while the README still documents Dependabot or the old package manager.

### Supply-chain posture

- Renovate and aube both wait **7 days** before taking a new release.
- `paranoid: true` and explicit `allowBuilds` stay fail-closed: a Renovate PR that needs a new lifecycle script stays red until a human blesses it.
- Automerge (including majors) only after every check is green — Deliver!

## Contributing

Open a PR against this repository. Prefer Conventional Commits. Changes to `default.json` or `aube-lock.yml` affect every fleet consumer on the next Renovate run or the next SHA pin bump.

## Releasing

Merging to `main` publishes the preset (`github>johnsyweb/renovate-config`) and the reusable workflows at the new commit SHA. Consumers that pin aube-lock by SHA must bump the pin deliberately; the preset `extends` string tracks `main`.
