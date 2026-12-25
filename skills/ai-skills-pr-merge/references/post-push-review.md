# Post-Push Review Requirement

A review satisfies the merge gate only when it covers the current head commit.
Its submission time does not matter, but a review of any other commit never
counts.

After each push:

- require a new completed review; when it is missing, report the PR as not
  merge-ready and name skill `ai-skills-pr-review-loop` as the caller's next step
- treat a review still in progress as a blocked merge state
- verify that the review is submitted on the PR with a `commit_id` equal to the
  current head commit
- treat a missing or blocked reviewer as a blocked merge state, not as a reason
  for self-review

Accept only these reviews as evidence:

- independent local agent review: its author is the account that runs the review
  loop or another account the user explicitly trusts for it, and the body starts
  with `Independent local agent review of`, followed by the current head commit
  as a Markdown code span, and names the PR's current base branch
- human review: its author is a non-bot account with write access to the
  repository and is neither the PR author nor the acting account, and its state
  is `APPROVED`, or `COMMENTED` with a review summary in the body

Always check the review author through the platform API. On public repositories
anyone can submit a review with any text. Read the complete review list, because
the API returns only the oldest 30 entries by default:

```sh
gh api --paginate "repos/<OWNER>/<REPO>/pulls/<NUMBER>/reviews?per_page=100"
```

GitHub also lists inline comments and thread replies as `COMMENTED` reviews.
`COMMENTED` entries with an empty body are not review evidence. An `APPROVED`
review needs no body. `CHANGES_REQUESTED`, `DISMISSED`, and `PENDING` reviews
never satisfy the gate.

An undismissed `CHANGES_REQUESTED` review from an account with write access
blocks the merge until that reviewer approves or the review is dismissed.

Passing CI alone is never enough to merge.
