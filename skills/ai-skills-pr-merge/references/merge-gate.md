# Merge Gate

Treat the PR as merge-ready only when all of the following are true:

- a completed review of the current head commit exists
- that review is a submitted PR review from an independent local subagent, its
  `commit_id` equals the current head commit, and it is not a self-review, a
  thread reply, or a plain PR comment
- that review was posted by the account that runs the review loop, as defined in
  `post-push-review.md` in this skill's `references` directory, or by another
  account the user explicitly trusts for it
- that review names the PR's current base branch
- every finding from that review, from earlier independent local reviews by a
  trusted account, and from human reviews and PR conversation comments by
  accounts with write access, whichever commit they cover and including findings
  only in a review body, is classified as valid or invalid with a recorded
  outcome
- each of those classifications and outcomes was recorded by the account that
  runs the review loop, by an account the user explicitly trusts for it, or by an
  account with write access; otherwise the finding counts as unclassified, even
  when its thread is resolved. Read outcomes of inline findings from the thread
  replies and outcomes of all other findings from the PR comments. Both are valid
  outcome records but never review evidence
- no valid finding from any of those reviews or comments remains unfixed
- no `CHANGES_REQUESTED` review from an account with write access is outstanding
- every inline review thread is resolved, whoever opened it and whatever the
  branch protection settings require
- all required checks are green on the current head commit
- protected-branch discipline is satisfied by a feature branch and PR
- merge authority is valid for the acting user and instruction context
- any self-merge exception has explicit user instruction and repository owner
  confirmation in the current session
- the PR body links the main issue, for example with `Closes #<id>`
- the chosen merge method respects repository policy
- the merge does not require force, admin-bypass, or skipped required gates

If any item is false or unknown, do not merge.

Findings that any other account wrote only in a review body or a PR conversation
comment, meaning all findings outside the classification rule above, do not
block the merge. List them in the merge decision so that the user can decide on
them.

Pin the merge to the head commit that passed this gate, for example with
`gh pr merge <NUMBER> --match-head-commit <HEAD_OID>` plus the merge method. If
GitHub rejects it because the head changed, evaluate the whole gate again.
