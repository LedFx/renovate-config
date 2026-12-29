# renovate-config

The shared Renovate policy for LedFx repositories. Extend it from each repo's
`renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>LedFx/renovate-config"]
}
```

Renovate's onboarding PR suggests this preset automatically, because it lives in
`<org>/renovate-config` with a `default.json`.

## Policy

- `config:best-practices`: digest-pinned Actions and Docker images, abandoned-package detection, weekly lock file maintenance.
- Renovate opens update PRs once a week, before 04:00 UTC on Monday (`schedule:weekly`). Automerge doesn't wait for the schedule, it happens whenever CI goes green. Security fixes don't wait for it either.
- Lock file maintenance is created before other updates (`prPriority`). Renovate would otherwise create it last, and the Monday window could end first. Only security fixes go ahead of it.
- Dependency updates normally wait 14 days after release (npm included); majors wait 30 days. The two exceptions below have no waiting period.
- Minor, patch, digest, pin and lock file updates automerge (squash) once CI is green. Majors never automerge, nor do the two exceptions below. For now, lock file maintenance in LedFx/LedFx waits for a person; the rule goes once the next refresh there is merged.
- `requires-python` is never updated: it's a support policy. Python/Node runtime bumps (base images, `.python-version`, `.nvmrc`) never automerge.
- Security fixes skip the wait, provided Dependabot alerts are on in the repo.
- Conventional Commit prefixes on commits and PR titles (`chore(deps): …`, `fix(deps): …`).
- At most 10 open Renovate PRs per repo, labelled `dependencies`, and no limit an hour. With 5, and Renovate's default of 2 an hour, LedFx/LedFx got about 8 updates a week and the rest had to wait.
- Minor, patch and digest updates come in batches: one PR each for GitHub Actions, Python packages, npm packages, Docker images and the tools in `mise.toml`. See [Batches](#batches).
- Hook `rev`s in `.pre-commit-config.yaml` are updated too (the `pre-commit` manager is off by default in Renovate). prek reads the same file.
- ruff minor releases never automerge: on 0.x they can change formatting or default rules repo-wide.

Automerge is only as safe as the repo's required checks. Renovate itself won't merge a
branch with no passing checks, but GitHub's auto-merge (`platformAutomerge`) waits only
for the checks that branch protection requires.

## Batches

- An update that is still in its waiting time holds up no batch: Renovate leaves it out until it is old enough.
- A batch merges itself only when each update in it may. So what a person merges is in none, and neither are security fixes, majors and our own packages. For a new update that a person must read, set `"groupName": null` beside `"automerge": false`.
- One bad update turns its whole batch red. Hold it with `allowedVersions` in that repo's `renovate.json`, and the others go in.
- When Renovate can't look up a package ("Package lookup failures" on the dashboard), it opens no batch in that run. That is mostly over at the next run. If the same package stays there, mend it, or no batch comes any more.

## Merge queue

In a repository with a [merge queue](https://github.com/LedFx/.github/blob/main/docs/merge-queue.md),
an automerge goes through the queue:

- Renovate turns on GitHub's auto-merge when it opens the PR.
- Once the PR's required checks are green, GitHub puts it into the queue.
- The queue tests it again on the newest `main`, and merges it if that is green too.

This needs "Allow auto-merge" in the repository's settings. Where Renovate can't turn
auto-merge on, it tries to merge the PR itself on a later run, once the checks are green,
and adds it to the queue when GitHub refuses that.

Renovate doesn't rebase a PR just because `main` moved on, only for a conflict: the queue
does that testing. A major still waits for a person, who puts it into the queue.

## Shared release action

`LedFx/release-ci` is publication infrastructure: every update requires a person
to review it, including minor, patch and digest changes. Its narrow package
rule removes the normal age and weekly scheduling delays, while keeping immutable
SHA pins. Other dependencies keep their existing delays, schedule and merge policy;
the limit of open PRs still applies.

Consumers should use a full commit SHA with its released version comment:

```yaml
uses: LedFx/release-ci/actions/release@5e683ef142d08c81e46164062cff23aa1091d3f1 # v0.2.0
```

Renovate's built-in `github-actions` manager tracks the subdirectory action under
package name `LedFx/release-ci`. It updates both the SHA and version comment when a
new release is available. A bare SHA without the version comment cannot reliably
track releases. No custom regex manager is needed.

An eligible update is offered on the **next Renovate run**, subject to the existing
PR limits; this preset does not install a release webhook or trigger an immediate
run. See the [GitHub Actions manager documentation](https://docs.renovatebot.com/modules/manager/github-actions/).

Repo-specific rules go in that repo's `renovate.json`; they're applied after this
preset and win. Keep later consumer rules from overriding this action's manual
review and release tracking policy.

## Shared checks and autofix

Repositories use [`LedFx/.github`](https://github.com/LedFx/.github) at a commit of its
`main`: the checks in `hk.pkl`, and the autofix workflow.

```pkl
amends "hk:/git/github.com/LedFx/.github@<commit sha>/hk/base.pkl"
```

A custom manager finds that line, and the `github-actions` manager finds the workflow.
Both move in one pull request, in the weekly window. A commit has no release date, so
the 14-day wait would hold it forever: the last package rule takes the wait away. A
person merges it, because what is on `main` there can run code in every other repository.

## Changing it

`default.json` is read from `main` on every Renovate run in every repo that extends
it. Check a change before merging, as CI does. `mise run check` runs the
[shared checks](https://github.com/LedFx/.github#checks) with [mise](https://mise.jdx.dev),
and Docker runs Renovate's own validator, in the image that
`.github/workflows/ci.yml` pins and Renovate updates:

```sh
image=$(grep -o 'renovate/renovate:.*' .github/workflows/ci.yml)
docker run --rm -v "$PWD:/w:ro" -w /w --entrypoint renovate-config-validator \
  "$image" --strict --no-global default.json renovate.json
```

The validator doesn't look up presets or read durations: a misspelled preset
(`config:best-practises`) or age (`14 dayz`) passes. Look twice when you change one.
