# Example Merge Decision

Merge-ready:

- current head commit has a completed review pass
- the posted independent local agent review has a `commit_id` equal to the
  current head commit and no unfixed valid findings
- all required checks are green
- no review threads remain unresolved
- protected-branch discipline is satisfied by a feature branch and PR
- PR body links the main issue with `Closes #42`
- merge authority is valid for the requested merger
- merge can proceed without force, admin-bypass, or skipped required gates
