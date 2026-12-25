---
name: ai-skills-pr-merge
description: >-
  Merge a PR only after its current head has a completed review pass, all
  review conversations are resolved, and all merge gates are green. Use when
  deciding or executing a PR merge in a gated review workflow.
---
<!-- markdownlint-disable MD025 -->

# Purpose

Enforce the final merge gate so a PR is merged only after its current head is
fully reviewed, all conversations are resolved, required checks are green, and
merge authority is explicit.

# When to Use

- use when deciding whether a PR is merge-ready
- use when executing a merge in a GitHub-based review workflow
- use as the merge child skill under skill `ai-skills-pr-review`
- when the current head has no independent local review, report not-ready and
  name skill `ai-skills-pr-review-loop` as the caller's next step; do not start
  that loop from this skill
- use `references/merge-gate.md` for the hard gate checklist
- use `references/post-push-review.md` for the requirement that a review
  must cover the current head commit
- use `examples/merge-decision.md` when a concrete merge-ready or not-ready
  decision shape helps

# Inputs

- the current PR head commit
- the submitted reviews and the commit each one covers
- the posted independent local agent review, including its author, `commit_id`,
  base branch, and findings
- human reviews and conversation comments on the PR, whichever commit they cover
- thread replies and PR comments that record the classification and outcome of
  findings, including their authors
- unresolved review threads or conversations
- required status checks for the current head commit
- repository merge permissions and policies
- PR creator, intended merger, and explicit user merge instruction
- linked main issue evidence such as `Closes #<id>` in the PR body
- `references/merge-gate.md` and `references/post-push-review.md`

# Workflow

1. Read the current head commit, review state, thread state, and required checks
   for the current PR head.
2. Verify protected-branch discipline: the PR targets the protected branch from
   a feature branch and does not require direct protected-branch pushes.
3. Verify merge authority before evaluating readiness: identify the PR creator,
   intended merger, explicit user merge instruction, and any owner-confirmed
   self-merge exception.
4. Block self-merge when the intended merger created or substantially authored
   the PR. Treat the actor as substantially authoring the PR when they created
   the implementation branch, authored the main implementation commit, or
   authored most commits in the PR. Allow the exception only when the user
   explicitly instructs the merge and confirms in the current session that they
   are a repository owner authorizing it.
5. Verify that the PR body links the main issue before merge, such as with
   `Closes #<id>`.
6. Verify that a completed review covers the current head commit, not only an
   earlier one.
7. Verify through the platform API that this review is a submitted PR review
   from an independent local review subagent, as defined by skill `ai-skills-pr-review-loop`,
   that its author is trusted for it, that its `commit_id` equals the current
   head commit, and that it names the current base branch. If it is missing, stop
   with a not-ready decision. Reject self-review, plain PR comments, thread
   replies, and unposted session claims as merge-readiness proof. Apply the
   evidence conditions in `references/post-push-review.md`.
8. Verify that all required checks are green for the current head commit.
9. Verify that every inline review thread from any account is resolved, and that
   every finding from the independent local reviews by trusted accounts and from
   human reviews and PR conversation comments by accounts with write access,
   whichever commit they cover and including findings only in a review body, has
   a recorded classification and outcome from an account that
   `references/merge-gate.md` accepts. A missing classification blocks the merge.
10. Verify that the merge method respects repository policy and never requires a
   force, admin-bypass, or skipped required gate.
11. Merge only when every gate in `references/merge-gate.md` is satisfied in the
   same evaluation round, and pin the merge to the head commit that was evaluated.
12. Use `examples/merge-decision.md` when a concrete decision summary helps.

# Outputs

- an explicit merge-ready or not-ready decision
- a merged PR when policy, permission, and all gates allow it
- a concrete list of blocking gate failures when merge is not yet allowed
- explicit merge-authority evidence when the decision is merge-ready
- untriaged findings that any account outside the triage rule wrote only in a
  review body or a PR conversation comment, listed for the user

# Guardrails

- do not merge without a completed review of the current head commit
- do not treat self-review, plain PR comments, or unposted session claims as
  sufficient review evidence
- do not treat an unavailable or blocked reviewer as an implicit pass
- do not treat the local agent review as merge authority or as an approval
- do not merge without explicit user merge instruction
- do not merge a PR you created or substantially authored unless the user gives
  the specific merge instruction and explicitly confirms repository owner
  authorization for the self-merge exception in the current session
- do not merge while review conversations remain unresolved
- do not merge a head commit other than the one that passed the gate
- do not merge with failing or missing required checks
- do not force, admin-bypass, or otherwise bypass a merge gate
- do not merge before the PR body links the main issue
- do not broaden this skill into full review-response orchestration

# Exit Checks

- protected-branch discipline is satisfied by a feature branch and PR
- merge authority is explicit and any self-merge exception has owner
  confirmation
- the PR body links the main issue
- the current head commit is covered by a completed review pass
- the review evidence is a submitted PR review from an independent local
  subagent, posted by a trusted account, with a `commit_id` equal to the current
  head and the current base branch
- required checks are green on the current head
- every inline review thread is resolved, whoever opened it
- every finding from the reviews named in the merge gate has a recorded
  classification and outcome
- the merge decision is explicit and auditable
