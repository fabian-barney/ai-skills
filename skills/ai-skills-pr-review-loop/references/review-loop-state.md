# Review Loop State And Review-Readiness Gate

Track each active PR with at least these fields:

- `current-head-oid`
- `review-signal-state`
- `review-round`
- `valid-finding-rounds`
- `last-reviewed-head-oid`
- `last-reviewed-base-branch`
- `open-review-threads`
- `unfixed-valid-findings`
- `low-confidence-findings-audit-status`
- `required-checks-green`
- `issue-link-present`
- `pr-scope-focused`
- `review-readiness-gate-passed`

Treat `current-head-oid` as the current PR `headRefOid`.

Define `review-signal-state` as exactly one of:

- `review-required`: no independent local review covering `current-head-oid` and
  the current base branch is posted, no reviewer is running for them, and the
  head is not `review-blocked`
- `review-running`: an independent review subagent was started for
  `current-head-oid` and its result is not posted yet
- `review-submitted`: the result of an independent review subagent is posted
  by the account that runs this loop, or another account the user explicitly
  trusts for it, as a GitHub review whose `commit_id` equals `current-head-oid`
  and whose reviewed base branch is the PR's current base branch
- `review-blocked`: the harness cannot start an independent subagent, or the
  review preparation, the reviewer, or the posting failed again after one retry
  for `current-head-oid`

`review-blocked` ends only when the head changes or the reported blocker is
resolved. Do not start another reviewer on later queue passes before that. When
only the posting failed, keep the payload file. Once the blocker is resolved and
the head and base branch are unchanged, post that result instead of starting
another reviewer.

A review covers the PR when its `commit_id` equals `current-head-oid` and its
base branch is the current one. Submission time does not matter: a head that
returns to an already reviewed commit keeps that review. A review tied to
another commit never satisfies `current-head-oid`. When the PR moves to another
base branch, its head becomes `review-required` again. New commits on the same
base branch do not require a new review.

When a session resumes and no reviewer is known to be running, derive the state
from the complete, paginated list of reviews posted on the PR. Check their
author first: on public repositories anyone can post a review that imitates the
expected body. The account that runs this loop is the one currently
authenticated for `gh`, as shown by `gh api user --jq .login`. Never infer it
from a review.

Count `review-round` per PR and increase it for every posted review. Increase
`valid-finding-rounds` only for rounds with at least one valid finding; it is
the counter for the 5-round limit. Reset it to 0 after a round without valid
findings and when the user decides to continue the loop. Record that decision in
a PR comment that names the last completed round.

When a session resumes, restore `review-round` from the `Round` line of the
latest loop review. Recount `valid-finding-rounds` from the classifications in
the thread replies and outcome comments, but only for rounds after the latest
reset: a recorded decision to continue or a round without valid findings. If the
count stays unclear, ask the user before starting another round.

Accept classifications, outcomes, and decisions to continue only from the account
that runs this loop, an account the user explicitly trusts for it, or an account
with write access. Treat a finding classified only by another account as
unclassified, even when its thread is resolved.

Every push resets `low-confidence-findings-audit-status` to `pending`. Define it
as exactly one of:

- `pending`: no review is posted for `current-head-oid` yet, or its findings are
  not triaged yet; this value never passes the gate
- `completed`: the reviews to triage contained low-confidence or non-thread
  findings, and each was triaged before the PR was treated as clean
- `not-applicable`: the reviews to triage contained none

The reviews to triage are the loop's own review of `current-head-oid`, plus every
earlier loop review by a trusted account and every human review or PR
conversation comment by an account with write access that has findings without a
recorded outcome, whichever commit it covers. Comments that only record outcomes
or loop decisions are not findings. Read the conversation comments with
`gh api --paginate "repos/<OWNER>/<REPO>/issues/<NUMBER>/comments?per_page=100"`.
Check the access with
`gh api "repos/<OWNER>/<REPO>/collaborators/<LOGIN>/permission" --jq .permission`;
only `write` and `admin` count, and `author_association` does not prove it. The
call needs push access. A 403 response means that the access is unknown, never
that it is missing: treat findings and `CHANGES_REQUESTED` reviews of that
account as if it had write access, do not accept its classifications, outcomes,
or decisions, and tell the user. A new review or comment with findings sets the
status back to `pending`.

Findings that any other account wrote only in a review body or a PR conversation
comment, meaning all findings outside the reviews to triage, do not block the
gate. List them in the loop status so that the user can decide on them.

The review-readiness gate passes only when all of these are true in the same
evaluation round:

- `review-signal-state` is `review-submitted`
- `last-reviewed-head-oid` equals `current-head-oid`
- `last-reviewed-base-branch` equals the current base branch of the PR
- no open review threads remain in the complete, paginated thread list, whoever
  opened them
- no `CHANGES_REQUESTED` review from an account with write access is outstanding
- every finding from the reviews and comments to triage, including findings only
  in a review body, is classified, and no valid one remains unfixed
- `low-confidence-findings-audit-status` is `completed` or `not-applicable`
- required checks are green
- the PR body links the main issue with an issue-closing link
- the PR scope remains focused on the linked issue without unrelated bundled
  repository changes

Treat missing or ambiguous review/check state as gate failure, not as an
implicit pass.

This gate only proves that the current head was reviewed cleanly enough to be
considered for merge. Repository merge-method policy and final merge execution
still belong to skill `ai-skills-pr-merge`.
