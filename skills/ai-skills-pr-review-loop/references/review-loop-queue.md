# Review Queue Behavior

Use round-robin progression across active PRs:

1. inspect the next item
2. push fixes if needed
3. classify the current head as `review-required`, `review-running`,
   `review-submitted`, or `review-blocked`
4. start one independent review subagent only when the current head is
   `review-required`
5. skip an item while a reviewer runs for its current head, or when only running
   checks are left; triage and fix posted findings without waiting for checks
6. continue with the next item instead of waiting

This keeps multiple PRs moving in parallel while preserving the rule that each
push needs its own fresh review before merge.

Treat `review-running` as an operational queue state, not as an instruction to
block. Revisit those PRs on later passes. When no other item can progress,
wait for the harness to report the reviewer's completion instead of polling.

Derive the state again after every push. The new head is `review-required` unless
an accepted review already covers it. Let a reviewer that is still running for
an older head finish or stop it, but never use its result.

Follow `local-review-subagent.md` in this skill's `references` directory for
starting the reviewer and posting its result. Do not start a second reviewer
for a head that is already `review-running` or `review-submitted`.

Once the review for the current head is posted, triage its low-confidence and
non-thread findings before treating the round as clean. This is an audit
obligation attached to the current head, not a new queue state. Record
the outcome as `completed` or `not-applicable`; until then it is `pending`.

A round ends the loop for that PR when it has no valid findings, or when every
valid finding was fixed without changing the head, such as in the PR
description. When the head changed and another round is needed, but
`valid-finding-rounds` has reached 5, stop the loop for that PR and ask the user
how to proceed.

If a PR cannot proceed because of missing permissions, missing branch updates,
or `review-blocked`, keep it in the queue with an explicit blocker instead of
silently dropping it.
