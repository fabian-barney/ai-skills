# Finding Classification

Use these states:

- `valid`: the finding identifies a real issue for the current scope
- `invalid`: the finding does not hold given the current code, rules, or
  evidence, or it is a real issue outside the current scope

A real issue is outside the current scope only when the change neither
introduces nor worsens it, and fixing it is not part of the linked issue, its
acceptance criteria, or the stated scope of the PR. An incomplete fix or an unmet
acceptance criterion is always `valid`.

For an issue outside the current scope, say in the reply that it is real but out
of scope, and record it as a follow-up issue. Report an exploitable vulnerability
in released code of a public repository privately to the user instead of opening
a public issue.

Every handled finding should move into one of these states explicitly.
Missing evidence, missing ruleset-read confirmation, or missing closure
authority is a blocked precondition, not a handled finding state.

When multiple findings compete for attention, triage them in this priority
order:

Canonical severity guidance lives in
skill `ai-skills-pr-review-write`. The ordering below is
the response-triage view of that guidance; if the two ever appear to differ,
follow skill `ai-skills-pr-review-write` and interpret this list consistently
with it.

1. correctness
2. security
3. compliance
4. data integrity
5. architecture
6. performance
7. observability
8. maintainability

For dependency-related findings, validate dependency need and security risk, and
use skill `ai-skills-compliance-dependency` as the source of truth for assessing
license compatibility and relevant transitive impact before choosing a state.
