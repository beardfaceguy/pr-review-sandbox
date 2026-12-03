# pr-review-sandbox

Synthetic GitHub pull request review experiment. No production data.

## Review gate

Pull requests are reviewed by [rubber_ducky](https://github.com/beardfaceguy/rubber_ducky)
and the verdict is published as the `rubber-ducky/code-review` commit status on
the pull request's head commit. Because a commit status is bound to one SHA,
pushing a new commit leaves the new head unreviewed rather than carrying an
earlier approval forward.

The workflow is triggered by `pull_request_target`, so its definition and the
gate script are both read from the base branch. A pull request cannot alter the
job that judges it, and the code under review is never written to disk in the
credentialed job: the diff is fetched from the API.
