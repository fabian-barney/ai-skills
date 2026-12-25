---
name: ai-skills-pr-review-loop
description: >-
  Run the post-push pull request review loop until no valid findings remain and
  merge gates are satisfied. Use when one or more active PRs must be driven
  through independent local subagent review, fixes, thread handling, and final
  merge readiness.
---
<!-- markdownlint-disable MD025 -->

# Purpose

Drive active PRs through a repeatable post-push review loop so valid findings
are handled, review threads converge cleanly, and merge decisions are made only
after an independent local review subagent has reviewed the latest push.

# When to Use

- use when one or more PRs are already open and should be advanced through
  review to a clean merge gate
- use when every push needs a fresh review by an independent subagent in the
  local agent harness
- use when multiple PRs can be progressed round-robin without idle waiting
- use skill `ai-skills-pr-review` for family-root classification and closure
  boundaries
- use skill `ai-skills-pr-review-respond` for thread replies and finding
  classification handling
- use skill `ai-skills-pr-merge` for final merge gating and merge execution
- use `references/review-loop-state.md` for the required per-PR state model and
  review-readiness gate
- use `references/review-loop-queue.md` for round-robin queue behavior
- use `references/local-review-subagent.md` for starting the independent
  reviewer and posting its result
- use `examples/review-loop-status.md` when reporting loop state or completion

# Inputs

- one or more active PRs with their latest head commits
- session entry preferences when already answered:
  `RUN_REVIEW_LOOP`, `IMPLEMENT_AFTER_PLAN`, and `MERGE_AFTER_CLEAN_LOOP`
- the current head commit, base branch, posted reviews, review threads,
  low-confidence and non-thread findings, and required checks for each PR
- repository preferences about whether clean PRs should be merged
- an agent harness that can start a subagent with fresh context
- access to `gh api` to read PR state and to post reviews and replies
- the repository rulesets that apply to the changed files
- the main linked issue for each PR and whether the PR body contains an
  issue-closing link
- the intended bounded scope for each PR, used to detect unrelated bundled
  changes
- skill `ai-skills-pr-review`
- skill `ai-skills-pr-review-write`
- skill `ai-skills-pr-review-respond`
- skill `ai-skills-pr-merge`
- `references/review-loop-state.md`
- `references/review-loop-queue.md`
- `references/local-review-subagent.md`

# Workflow

1. Capture session entry preferences once when the user prompt did not already
   answer them: `RUN_REVIEW_LOOP`, `IMPLEMENT_AFTER_PLAN`, and
   `MERGE_AFTER_CLEAN_LOOP`. Do not ask again in the same session.
2. If `RUN_REVIEW_LOOP=false`, report that the loop is intentionally skipped
   for this session and stop before mutating PR state.
3. Build the active PR queue and track the current state for each item using
   the fields in `references/review-loop-state.md`.
4. Process active items in round-robin order instead of waiting idly on a
   single PR.
5. After each push, derive the state for that PR head again: clear the previous
   pass assumptions, capture the current `headRefOid` and base branch, and
   inspect required checks, unresolved threads, and posted reviews.
6. If a review from an independent local subagent is already posted for
   `headRefOid` by the account that runs this loop, or by another account the
   user explicitly trusts for it, treat the head as `review-submitted` and
   continue at step 11. Ignore such reviews from any other account. A review of
   another base branch does not count.
7. If a reviewer is still running for `headRefOid`, treat the head as
   `review-running` and continue with the next item without starting another
   reviewer.
8. If the head is `review-blocked` and its blocker is unresolved, report it and
   continue with the next item. If the blocker is resolved and only the posting
   had failed, post the kept result as in step 9. If the head has no accepted
   review, no running reviewer, and no unresolved blocker, treat the head as
   `review-required`. If `valid-finding-rounds` has reached 5 and no later
   decision to continue is recorded, ask the user instead of starting a reviewer.
   Otherwise start one new, independent review subagent with fresh context by
   following `references/local-review-subagent.md`, then move on to the next item
   without blocking.
9. When the reviewer returns, confirm that `headRefOid` and the base branch still
   match what was reviewed. Discard the result and return to step 5 when either
   differs. Otherwise post the complete result as one GitHub review pinned to
   that commit before classifying any finding. Withhold only what
   `references/local-review-subagent.md` requires, such as secret values.
10. If the harness cannot start an independent subagent, or the review
   preparation, the reviewer, or the posting fails again after one retry, treat
   the head as `review-blocked`, report the blocker, and never substitute
   self-review.
11. When the review is posted, audit the low-confidence and non-thread findings
   from it, from earlier loop reviews, and from human reviews and PR conversation
   comments by accounts with write access, as long as they have no recorded
   outcome. Record whether the audit is `completed` or `not-applicable`. Do not
   wait for running checks before handling findings in step 12. When only running
   checks are left, keep the PR active and continue with the next item.
12. For thread-backed findings, apply skill `ai-skills-pr-review` and skill `ai-skills-pr-review-respond`
    to classify handled findings as valid or invalid, reply to every handled
    thread, fix every valid finding, and resolve all handled threads before the
    round is complete. For non-thread findings, still classify them as valid or
    invalid, fix every valid finding, and record each outcome in one PR
    comment. When a finding repeats one already shown to be invalid, reply with
    a pointer to the earlier rationale after confirming that it still holds.
    Handle real defects that may lie outside the PR's scope through the
    out-of-scope rule of skill `ai-skills-pr-review-respond`.
13. If fixes were pushed, restart the same post-push review cycle for that PR
   with a new reviewer instead of treating earlier review results as
   sufficient. When another round is needed but `valid-finding-rounds` has
   reached 5, stop the loop for that PR and ask the user how to proceed.
14. If no push was needed, verify the PR remains focused on the linked issue
   and the PR body contains the issue-closing link, then evaluate the
   review-readiness gate from `references/review-loop-state.md`.
15. When the review-readiness gate passes and
   `MERGE_AFTER_CLEAN_LOOP=true`, hand the PR to skill `ai-skills-pr-merge` for
   the remaining merge-policy checks and merge execution; otherwise report the
   blocking gate conditions or clean-but-unmerged status.
16. Use `examples/review-loop-status.md` when communicating queue state,
   remaining blockers, or clean completion.

# Outputs

- a per-PR status showing review state, remaining blockers, and merge
  readiness
- explicit note when a current head is `review-required`, `review-running`,
  `review-submitted`, or `review-blocked`
- one posted GitHub review per completed round, pinned to the reviewed head
  commit, whose body starts with the fixed line
  `Independent local agent review of` followed by that commit as a Markdown code
  span, and which names the reviewed base branch; skill `ai-skills-pr-merge`
  relies on both
- low-confidence finding audit status for the current head:
  `pending`, `completed`, or `not-applicable`
- untriaged findings that any account outside the triage rule wrote only in a
  review body or a PR conversation comment, listed for the user
- captured session preferences or explicit note that the loop was skipped
- handled review threads with explicit valid or invalid classification,
  required replies, and final resolution
- issue-link and focused-scope status for each PR
- merged PRs only when post-push review readiness is satisfied and
  skill `ai-skills-pr-merge` allows merge execution

# Guardrails

- do not ask session entry preference questions more than once per session
- do not bundle unrelated repository changes into a PR being advanced through
  the loop
- do not treat a review of any commit other than the current head as sufficient
  for merge
- do not wait idly on one PR when other active items can progress
- do not use fixed wait timers as merge gates; use review/check/thread state
- do not review your own implementation as a substitute for the independent
  subagent, and do not use a fork or a resumed reviewer
- do not pass implementer reasoning, suspected problems, or earlier findings
  to the reviewer
- do not let the reviewer edit files, commit, push, or write to GitHub
- do not drop, merge, or soften reviewer findings before posting them, except
  for the details that `references/local-review-subagent.md` requires to be
  withheld
- do not reveal withheld details in replies, comments, commits, or PR text
- do not start a second reviewer for a head that is `review-running` or
  `review-submitted`
- do not present the posted review as a human review or an approval
- do not request or wait for a hosted review bot
- do not merge while review is still running, checks are incomplete, or threads
  remain unresolved
- do not declare a clean review round while low-confidence or non-thread
  findings from any review to triage remain untriaged
- do not delete review comments to make threads disappear; resolve handled
  threads and preserve the history
- do not pretend a non-thread finding was replied to or resolved in-thread when
  it has no thread; record its outcome in a PR comment instead
- do not declare a review round complete while any handled thread lacks a
  reply, any valid finding remains unfixed, or any handled thread remains open
- do not resolve invalid findings without leaving a concise rationale first
- do not merge a PR that lacks the required issue-closing link

# Exit Checks

- every active PR has an explicit current-state summary
- every active PR state includes the current head commit and review-signal
  state
- session entry preferences were captured once or were already supplied by the
  user prompt
- no PR is marked merge-ready without a completed post-push review for its
  latest head commit
- every PR reported as clean or merge-ready has a posted review from an
  independent local subagent whose `commit_id` equals its latest head, and a
  low-confidence finding audit status of `completed` or `not-applicable`
- every other PR names its review state and the concrete reason it is not clean
- each merge-ready PR is focused on its linked issue and has an issue-closing
  link in the PR body
- each completed review round classified handled findings as valid or invalid,
  fixed all valid findings, replied to every handled thread, and resolved
  handled threads
- remaining blockers are concrete, not generic
- merged PRs passed the review-readiness gate in the same evaluation round,
  and skill `ai-skills-pr-merge` then allowed merge execution
