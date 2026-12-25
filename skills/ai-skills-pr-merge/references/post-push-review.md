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

Passing CI alone is never enough to merge.
