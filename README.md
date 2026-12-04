# pr-review-sandbox

Synthetic GitHub pull request review experiment. No production data.

## Review gate

Pull requests are reviewed by [rubber_ducky](https://github.com/beardfaceguy/rubber_ducky)
and the verdict is published as the `rubber-ducky/code-review` commit status on
the pull request's head commit. Because a commit status is bound to one SHA,
pushing a new commit leaves the new head unreviewed rather than carrying an
earlier approval forward.

The gate is split across two workflows, and what matters about the split is
which branch each definition is read from:

| Workflow | Trigger | Definition read from | Holds |
| --- | --- | --- | --- |
| [`rubber-ducky-trigger.yml`](.github/workflows/rubber-ducky-trigger.yml) | `pull_request` | the pull request's own branch | nothing |
| [`rubber-ducky-review.yml`](.github/workflows/rubber-ducky-review.yml) | `workflow_run` | the default branch | the provider credential and `statuses: write` |

Both files are linked above rather than described from memory; they were
introduced in #7, and the properties this section relies on are declared there:
the trigger's `permissions: {}` and its absence of any checkout or secret, the
review job's default-branch checkout, and its diff being fetched through
`gh pr diff` rather than from a working tree. Read the workflows for the
current state of any of that — this file summarises intent, it does not
implement it.

A pull request cannot rewrite the job that judges it. Under a plain
`pull_request` trigger it could, since that event reads the workflow from the
pull request's own merge commit — editing the file to post `success`
unconditionally needs no more than the ability to push a branch.

`pull_request_target` would also read from the default branch, but GitHub
blocks that event on public repositories by default and allowing it again takes
an Actions event policy. `workflow_run` needs no policy.

### Why the verdict cannot simply be posted by hand

Securing the workflow is only half of it. A commit status is matched by context
name, and the statuses API will accept a `success` under
`rubber-ducky/code-review` from any token with `repo:status` — no workflow run
required. That was confirmed by posting one.

What makes the gate hold is that the required check is bound to an app:
`required_status_checks.checks` is
`[{"context": "rubber-ducky/code-review", "app_id": 15368}]`, where 15368 is
GitHub Actions. A status from any other creator does not satisfy the check. A
hand-posted `success` was observed leaving the pull request blocked, while
GitHub's own status rollup reported the context as `SUCCESS` — the rollup
ignores which app posted; branch protection does not.

Anything rebuilding this check should set `app_id` explicitly. GitHub infers it
from whichever app recently posted the context, so an unbound check is an easy
accident, and an unbound check is forgeable by any collaborator.

### Failing safe

A branch can delete or break the trigger workflow, and the gate then never runs
— which leaves no status on the head commit, so the required check stays
pending and the merge is blocked. The only influence a branch has over the gate
is to stop it posting, which blocks rather than passes.

### Reading the gate programmatically

Do not decide anything from `statusCheckRollup`. It reports the latest status
for a context regardless of which app posted it, so it can read `SUCCESS` while
the merge is blocked. `mergeStateStatus` is also recomputed asynchronously, so
immediately after a push it may still describe the previous head. Check that
`headRefOid` matches the commit you just pushed before trusting either.

The reviewer is not deterministic. The same diff reviewed twice has produced
different sets of blocking concerns. The verdict's direction has been stable,
but a concern list is not a reproducible artifact.
