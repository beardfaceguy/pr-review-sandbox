# pr-review-sandbox

Synthetic GitHub pull request review experiment. No production data.

## Review gate

Pull requests are reviewed by [rubber_ducky](https://github.com/beardfaceguy/rubber_ducky)
and the verdict is published as the `rubber-ducky/code-review` commit status on
the pull request's head commit. It is a required status check on `main`. Because
a commit status is bound to one SHA, pushing a new commit leaves the new head
unreviewed rather than carrying an earlier approval forward.

The gate is split across two workflows, and what matters about the split is
which branch each definition is read from:

| Workflow | Trigger | Definition read from | Holds |
| --- | --- | --- | --- |
| [`rubber-ducky-trigger.yml`](.github/workflows/rubber-ducky-trigger.yml) | `pull_request` | the pull request's own branch | nothing |
| [`rubber-ducky-review.yml`](.github/workflows/rubber-ducky-review.yml) | `workflow_run` | the default branch | the provider credential and `statuses: write` |

A pull request cannot rewrite the job that judges it. Under a plain
`pull_request` trigger it could, since that event reads the workflow from the
pull request's own merge commit — editing the file to post `success`
unconditionally needs no more than the ability to push a branch.

`pull_request_target` would also read from the default branch, but GitHub blocks
that event on public repositories by default (enforced 2026-12-02) and allowing
it again takes an Actions event policy. `workflow_run` needs no policy.

Everything this file says about the two workflows describes them **as of #7**.
The links above are the authority; this is a summary and it can drift. As of
that pull request the trigger declares `permissions: {}` with no checkout and
no secrets, and the review job checks out the default branch, derives the
commit under review from `github.event.workflow_run.head_sha`, resolves the
pull request through `GET /repos/{repo}/commits/{head_sha}/pulls` keeping an
open pull request whose `head.sha` equals that commit, ignores
`workflow_run.pull_requests`, downloads nothing from the trigger run, and
fetches the diff with `gh pr diff` rather than from a working tree. Check the
files before relying on any of it.

### What the gate does and does not prevent

The gate is not tamper-proof. It raises the cost of merging unreviewed code; it
does not make it impossible. Three distinct holes, two closed:

**Closed — rewriting the judge.** `workflow_run` reads the review workflow from
the default branch, so changing it requires a merge to `main`, which the gate
guards.

**Closed — posting the verdict with your own token.** A commit status is matched
by context name, and the statuses API accepts a `success` under
`rubber-ducky/code-review` from any token with `repo:status`, no workflow run
required. What stops that counting is that the required check is bound to an
app: `required_status_checks.checks` is
`[{"context": "rubber-ducky/code-review", "app_id": 15368}]`, where 15368 is
GitHub Actions. Verified 2026-12-04 — a hand-posted `success` left the pull
request `BLOCKED` while GitHub's status rollup reported the context as
`SUCCESS`, because the rollup ignores which app posted and branch protection
does not.

**Open — adding a second workflow that posts the verdict.** The binding is to
the app, not to a workflow. Verified 2026-12-04 with a throwaway workflow on
its own branch: it requested `permissions: statuses: write`, was granted it
despite this repository's `default_workflow_permissions` being `read`, and
posted a commit status as `github-actions[bot]`. It posted under a probe
context, but it could have used the gate's. So anyone who can push a branch can
still forge the verdict by adding a workflow whose purpose is to forge it.

Closing that would take binding the check to a dedicated GitHub App instead of
to GitHub Actions — and then keeping the App's key behind an environment with
required reviewers, since a branch-added workflow can otherwise read the secret
and post as the App too — or a ruleset restricting `.github/workflows/**` on
every branch. Neither is in place. The threat this gate is actually for is a
careless agent merging its own unreviewed work, not a deliberate forgery, and
it stops that.

When setting `app_id`, set it explicitly. Omitted, GitHub fills it in from
whichever app recently posted that context, so an unbound check is an easy
accident — and an unbound check is satisfied by any collaborator's token.

### Failing safe

A branch can delete or break the trigger workflow, and the gate then never runs
— which leaves no status on the head commit, so the required check stays
pending and the merge is blocked. Within the limits above, stopping the gate is
the only influence a branch has over it, and stopping it blocks rather than
passes.

A fork's pull request is skipped before the review runs, because the job
requires `workflow_run.head_repository.full_name == github.repository`. **This
means a fork's pull request can never satisfy the gate** and cannot be merged
through it at all. Landing an outside contribution takes pushing the branch to
this repository, or an admin bypassing protection. That is a deliberate
trade-off: the review job holds the provider credential, and a fork must not
reach it.

### Reading the gate programmatically

Do not decide anything from `statusCheckRollup`. It reports the latest status
for a context regardless of which app posted it, so it can read `SUCCESS` while
the merge is blocked. `mergeStateStatus` is also recomputed asynchronously, so
immediately after a push it may still describe the previous head. Check that
`headRefOid` matches the commit you just pushed before trusting either. Both
behaviours were observed on 2026-12-03 and 2026-12-04.

The reviewer is not deterministic. The same diff reviewed twice has produced
different sets of blocking concerns — four, then one, on the same commit. The
verdict's direction has been stable, but a concern list is not a reproducible
artifact.
