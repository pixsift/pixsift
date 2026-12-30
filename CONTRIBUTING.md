# Contributing to Pixsift

## Branches and pull requests

Keep main releasable and dev ready for integration. Both branches are permanent. All changes go through pull requests. Never push directly to either branch, force-push them or delete them.

| Change | Start from | Source | PR target |
| --- | --- | --- | --- |
| Feature | dev | feat/image-grid | dev |
| Routine defect | dev | fix/empty-selection | dev |
| Other work | dev | docs/, test/, refactor/, perf/, chore/, ci/, build/, style/ or revert/ plus a slug | dev |
| Release | existing dev | dev in this repository | main |
| Urgent released defect | main | hotfix/export-crash in this repository | main |

Use a single lowercase slug with digits and single hyphens. Example workflow for normal development:

```sh
git fetch origin
git switch --no-track -c feat/image-grid origin/dev
# Commit a focused change and run checks.
git push -u origin feat/image-grid
gh pr create --base dev --head feat/image-grid
```

Select the correct base explicitly in GitHub. Use a descriptive title such as "fix: preserve selection across pages". Link related work, describe risks and include reproducible verification. Request review from a teammate. Resolve comments and obtain one approval on the latest changes. Keep refactoring separate from unrelated behavior changes.

## Releases and hotfixes

A human maintainer manually opens the release PR from dev into main after checking the full diff, test results, compatible component versions and rollback plan. Never automate opening or merging releases. Use a merge commit to preserve dev ancestry and keep dev after release. Tag the approved main commit.

For an urgent production defect, branch from current main and include only the repair and regression test. After the hotfix PR merges, create fix/backport-short-description from current dev, cherry-pick the repair and open a PR into dev. Verify the regression there before the next release.

## Quality bar

- Add a failing regression case for a bug and cover happy paths, boundaries and failures for new behavior.
- Keep interfaces explicit. Explain non-obvious decisions. Update affected contracts, fixtures and documentation together.
- Use synthetic or permitted test data. Keep credentials, local configuration, generated build output and private images out of Git.
- Run available checks and report skipped checks. Treat a missing test environment as an unverified result.

Keep Core deterministic and independent of HTTP, storage and queues. Test numerical fixtures, immutable inputs, invalid images and replayed jobs where applicable. With the first Python file, provide requirements-ci.txt with pinned test dependencies including Ruff and pytest. Run compilation, Ruff lint and format checks, and pytest from the repository root.

## Enforcement setup for maintainers

The Branch policy job validates source names, target branches and same-repository release or hotfix origins. It rejects bot-authored release PRs. Reviewers verify human intent, starting branch and hotfix scope. The Contribution quality job checks introduced whitespace and conflict markers. Application checks run only when the corresponding source exists.

After these checks run successfully on dev PRs, review existing rules and import [the repository ruleset](.github/rulesets/protected-branches.json) once under Settings → Rules → Rulesets. Confirm both checks are available. The file alone does not activate protection. It targets main and dev, requires a PR and one independent approval, dismisses stale approvals, requires resolved discussions and both checks, and blocks deletion and force pushes. Verify with a test PR. Keep release merge commits enabled.
