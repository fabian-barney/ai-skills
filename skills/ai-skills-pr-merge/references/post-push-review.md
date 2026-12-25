# Post-Push Review Requirement

A review that predates the latest push does not satisfy the merge gate.

After each push:

- run a new independent local review through skill `ai-skills-pr-review-loop`
  and let it complete
- treat a review still in progress as a blocked merge state
- verify that the latest review covers the current head commit
- verify that the review is submitted on the PR with a `commit_id` equal to the
  current head commit
- treat a missing or blocked reviewer as a blocked merge state, not as a reason
  for self-review

Accept only these reviews as evidence:

- independent local agent review: the review body starts with
  `Independent local agent review of` followed by the current head commit
- human review: the reviewer is neither the PR author nor the acting account,
  the state is `APPROVED`, or `COMMENTED` with a review summary in the body

GitHub also lists inline comments and thread replies as `COMMENTED` reviews.
Entries with an empty body are not review evidence. `CHANGES_REQUESTED`,
`DISMISSED`, and `PENDING` reviews never satisfy the gate.

Passing CI alone is never enough to merge.
