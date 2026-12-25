# Post-Push Review Requirement

A review satisfies the merge gate only when it covers the current head commit.
Its submission time does not matter, but a review of any other commit never
counts.

After each push:

- require a new completed review; when it is missing, report the PR as not
  merge-ready and name skill `ai-skills-pr-review-loop` as the caller's next step
- treat a review still in progress as a blocked merge state
- verify that the review is submitted on the PR with a `commit_id` equal to the
  current head commit
- treat a missing or blocked reviewer as a blocked merge state, not as a reason
  for self-review

Accept only an independent local agent review as evidence. It comes from a
subagent that the local agent harness started with fresh context for this head
commit: not a fork, not a resumed reviewer, and not the implementing agent. All
of these must be true:

- its author is the account that runs the review loop or another account the user
  explicitly trusts for it
- its body starts with `Independent local agent review of`, followed by the
  current head commit as a Markdown code span
- it names the PR's current base branch

The account that runs the review loop is the one currently authenticated for
`gh`, as shown by `gh api user --jq .login`. Never infer it from the review
itself. Every other account needs explicit trust from the user; when a review
fails only this condition, name its author in the not-ready decision.

Human reviews are welcome in addition, but they do not replace this review.
Their findings must be handled, and they can block the merge.

Always check the review author through the platform API. On public repositories
anyone can submit a review with any text. Read the complete review list, because
the API returns only the oldest 30 entries by default:

```sh
gh api --paginate "repos/<OWNER>/<REPO>/pulls/<NUMBER>/reviews?per_page=100"
```

PR conversation comments are not part of that list. Read them separately to find
human findings and recorded outcomes:

```sh
gh api --paginate "repos/<OWNER>/<REPO>/issues/<NUMBER>/comments?per_page=100"
```

Read the resolved state and the replies of every inline thread, across all pages:

```sh
gh api graphql --paginate -f owner=<OWNER> -f repo=<REPO> -F number=<NUMBER> -f query='
query($owner: String!, $repo: String!, $number: Int!, $endCursor: String) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 50, after: $endCursor) {
        pageInfo { hasNextPage endCursor }
        nodes {
          id
          isResolved
          comments(first: 100) { nodes { author { login } body } }
        }
      }
    }
  }
}'
```

GitHub also lists inline comments and thread replies as `COMMENTED` reviews with
an empty body. They are not review evidence.

An undismissed `CHANGES_REQUESTED` review from an account with write access
blocks the merge until that reviewer approves or the review is dismissed. Check
the permission, because `author_association` does not prove write access. Only
`write` and `admin` count:

```sh
gh api "repos/<OWNER>/<REPO>/collaborators/<LOGIN>/permission" --jq .permission
```

This call needs push access. A 403 response means that the access is unknown,
never that it is missing: treat findings and `CHANGES_REQUESTED` reviews of that
account as if it had write access, do not accept its classifications or outcomes,
and tell the user.

Passing CI alone is never enough to merge.
