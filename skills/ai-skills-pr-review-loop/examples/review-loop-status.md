# Example Review Loop Status

- `#71` skill `ai-skills-compliance-dependency`: checks green, issue link present, focused scope,
  round 1 review posted for the current head with no findings, no open review
  threads, `review-submitted`, low-confidence audit `not-applicable`, waiting
  only for merge execution
- `#72` skill `ai-skills-performance-db`: round 1 review had one valid finding
  that was fixed and one low-confidence finding outside the diff that was
  explained, round 1 audit completed, fix pushed 2 minutes ago, new head is
  `review-required` with audit `pending`, starting a new reviewer for round 2
- `#73` skill `ai-skills-release-github`: independent reviewer started for the
  current head, `review-running`, checks still running, loop moved on to the
  next item
- `#74` skill `ai-skills-bootstrap-ci-pipeline`: the harness cannot start an
  independent subagent, `review-blocked`, audit `pending`, not merge-ready, no
  self-review used as a substitute, needs a user decision
