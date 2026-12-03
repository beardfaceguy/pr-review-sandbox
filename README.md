# pr-review-sandbox

Synthetic GitHub pull request review experiment. No production data.

## Review gate

Pull requests are reviewed by [rubber_ducky](https://github.com/beardfaceguy/rubber_ducky)
and the verdict is published as the `rubber-ducky/code-review` commit status on
the pull request's head commit. Because a commit status is bound to one SHA,
pushing a new commit leaves the new head unreviewed rather than carrying an
earlier approval forward.

The gate is deliberately split across two workflows, because what matters is
which branch each definition is read from:

| Workflow | Trigger | Definition read from | Holds |
| --- | --- | --- | --- |
| `rubber-ducky-trigger.yml` | `pull_request` | the pull request's own branch | nothing: no checkout, no secrets, `permissions: {}` |
| `rubber-ducky-review.yml` | `workflow_run` | the default branch | the provider credential and `statuses: write` |

A pull request therefore cannot rewrite the job that judges it. Under a plain
`pull_request` trigger it could, since that event reads the workflow from the
pull request's own merge commit — editing the file to post `success`
unconditionally needs no more than the ability to push a branch.

`pull_request_target` would also read from the default branch, but GitHub
blocks that event on public repositories by default and allowing it again
takes an Actions event policy. `workflow_run` needs no policy.

The split fails safe. A branch can delete or break the trigger, and the gate
then never runs — which leaves no status on the head commit, so a required
check stays pending and the merge is blocked. The only influence a branch has
is to stop the gate posting, which blocks rather than passes.

The code under review is never written to disk in the credentialed job and
never executed: the diff is fetched from the API, and nothing passes between
the two workflows through artifacts.

The context name is `rubber-ducky/code-review`; it is a required status check
on `main`, so a commit with no verdict on it cannot be merged.
