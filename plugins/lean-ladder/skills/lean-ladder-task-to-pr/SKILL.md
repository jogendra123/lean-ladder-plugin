---
name: lean-ladder-task-to-pr
description: "Turns a task into a reviewed pull request on GitHub, Bitbucket Cloud or Bitbucket Data Center (branch, code, tests, PR, up to 10 lean-ladder-review rounds whose comments get fixed, answered and resolved). Pushes and posts, so run it only when the user asks for it by name."
disable-model-invocation: true
---

# Task to PR

Take one task from request to a clean, reviewed PR. Leave the PR open for
the user to merge.

Run this only when the user asks for it by name ("lean-ladder task to PR",
"task to PR"), never on your own: it pushes and posts on the git host.

Needs git, the `lean-ladder-review` skill, and access to the git host (see
step 0).

## 0. Find the host and check access

Read `git remote get-url origin`:

- `github.com` → **GitHub**. Needs the `gh` CLI signed in (`gh auth status`).
- `bitbucket.org` → **Bitbucket Cloud**. Needs `BITBUCKET_EMAIL` (the
  Atlassian account email) and `BITBUCKET_API_TOKEN` (an Atlassian API token
  with Bitbucket repository and pull request read/write scopes) in the
  environment. App passwords no longer work.
- Any other host serving Bitbucket → **Bitbucket Data Center**. Needs
  `BITBUCKET_URL` (e.g. `https://git.example.com`) and `BITBUCKET_TOKEN`
  (an HTTP access token with repository write). Resolving threads needs
  Data Center 8.9 or later.

A Bitbucket variable missing: stop and tell the user which ones to set in
their shell. Never ask them to paste a token into the chat, never print a
token, and never put one in a URL or a file in the repo.

Take the workspace (Cloud) or project key (Data Center) and the repo slug
from the remote URL. Then use the commands for that host in the
**Host commands** section at the end, wherever the steps below say
"create the PR", "post a comment", and so on.

## 1. Get the task

- Argument is a link to an open PR: continue that PR, open no new one. The
  task is what is still open on it; read the PR and its comments. Step 2:
  work on the PR's branch, in the worktree that already has it
  (`git worktree list`), else in a new worktree; create no branch. Skip
  step 3. Step 4: fill the decisions list from findings already rejected on
  the PR, start the round counter one past the highest
  `lean-ladder-review (round N)` there, do 4b and 4c first, then go on with 4a.
- Argument is a URL or ticket ID: read the ticket. GitHub issue:
  `gh issue view <n> --comments`. Jira, Notion, Linear or any other system:
  use the connector or MCP tool for it. No tool for that system: ask the
  user to paste the ticket text. Never guess ticket content.
- Argument is plain text, or there is no argument: the task is that text plus
  what was discussed in the conversation.
- Restate the task in one or two sentences and give the plan in plain words.
  Name the host, and say that the plan includes pushing the branch, opening
  the PR, posting reviews, and replying to and resolving comments on it.
  Wait for the user's go, then carry out the approved workflow. Ask before
  expanding its scope.

## 2. Worktree and branch

- Reuse the current checkout if it is a linked worktree. Compare the absolute
  paths from `git rev-parse --path-format=absolute --git-dir --git-common-dir`.
  Different paths identify a linked worktree.
- Otherwise create a worktree from the up-to-date default branch: with your
  host's worktree tool if it has one, else `git worktree add`. If your host
  can link a worktree or PR to the chat (Codex desktop: `create_attachment`),
  do it.
- Always create a feature branch. Follow the repo's branch naming if it has
  one, else `feat/<ticket-id>-<short-slug>` or `fix/<short-slug>`.

## 3. Implement and open the PR

- Implement the task. Run the tests and linters the repo has. Gate on exit
  code.
- Commit, push, and create the PR. Follow the repo's PR template if it has
  one. Include what changed, why, how it was tested, and a link to the
  ticket if there is one.

## 4. Review loop

Keep a round counter, starting at 1, and a list of **decisions**: findings
you rejected, each with the reason.

### 4a. Review (fresh agent)

Each round, start a NEW agent that has not seen this conversation, so it
reviews with fresh eyes, and wait for its answer:

- Claude Code: the Agent tool, general-purpose, not a fork.
- Codex: `spawn_agent` with `fork_turns="none"`.
- Another host with sub agents: its sub agent tool, without the conversation.
- No sub agents: a new headless run of your agent CLI with the prompt below
  (for example `claude -p` or `codex exec`). If that is not possible either,
  review it yourself from the diff only, and say in the report that the
  review was not independent.

Its prompt (paste in the Host commands for this host):

> Review PR `<url>` on `<GitHub | Bitbucket Cloud | Bitbucket Data Center>`.
> The code is checked out at `<worktree path>`. This is review round `<N>`.
> Change no code. The user approved posting this review on the PR.
> 1. Apply the `lean-ladder-review` skill to the PR: load it with your skill
>    tool, or read its SKILL.md from the skills folder.
> 2. These decisions are already made. Do not report them again unless you
>    have a new concrete case: `<decisions list, or "none">`.
> 3. Post one inline comment per finding, on the new-side line it is about,
>    with the commands below. Every comment body starts with
>    `**lean-ladder-review (round <N>): <Must fix|Should fix|Nice to have>**`
>    and then has the four parts of the finding. Then post one summary
>    comment with the counts per group.
> 4. An inline comment must sit on a line that is part of the PR diff, or
>    the host rejects it. Check each line against the PR diff. A finding
>    outside the diff goes on the nearest changed line it belongs to, or
>    into the summary comment.
> 5. No findings: post only the summary comment
>    `lean-ladder-review (round <N>): no findings.`
> 6. Answer with the number of findings per group and the PR URL.
> `<Host commands for posting: inline comment, summary comment>`

### 4b. Collect everything open

List every comment and thread on the PR, from all authors, not only the
review agent's.

- Unresolved inline threads: every one needs an answer.
- General PR comments and review bodies: every one that asks for something
  and that you have not answered yet.
- A comment is from the review agent only if its body starts with
  `**lean-ladder-review`. Everything else is from a human or another tool.

### 4c. Judge, fix, answer, resolve

For each open item decide one of:

- **Real issue:** fix it at any review severity: must fix, should fix and
  nice to have all get fixed.
- **False positive:** the reviewer is wrong. Prove it with a concrete case
  from the code.
- **Intended:** a product or design decision the reviewer did not know
  (from the ticket, the conversation, the repo docs, earlier PRs).

Do not accept a finding just because it was written down, and do not reject
one just because it is extra work. Cannot tell if something was intended:
ask the user this one question, keep working on the rest.

Then, in this order:

1. Run tests, commit, push. Normal commits, no force push, so comments stay
   on their lines.
2. Answer EVERY item on the PR, in plain English, as a reply in its thread
   (general comments and review bodies cannot be resolved, only answered:
   post a new general comment that quotes the point):
   - fixed: `Fixed in <short sha>: <what changed>.`
   - false positive or intended: the reason in one or two sentences.
3. Resolve the thread. One exception: a thread from a **human** that you
   rejected (false positive or intended) gets the answer but stays OPEN, so
   the person can answer back. Threads you fixed, and all review agent
   threads, get resolved.
4. Add every rejected finding to the decisions list.

### 4d. Again or done

- Done when the review agent of the last round reported no findings AND the
  only unresolved threads are human threads you answered and left open.
- Otherwise: round counter plus 1, back to 4a.
- After round 10 with something still open: stop. Tell the user what is
  left and ask if you should run more rounds.

## 5. Report

PR link, host, number of rounds, what was fixed, what was rejected and why,
which human threads are still open and waiting for an answer, and that the
PR is open for the user to merge.

## Host commands

Write every JSON body to a temp file and send it with `--data @<file>`, so
quotes and newlines in comments survive. Check every call's HTTP status;
on an error, show the response body (never the token) and stop that step.

### GitHub

- Create the PR: `gh pr create --body-file "<file>"`. Read it:
  `gh pr view <n> --comments`. Diff: `gh pr diff <n>`.
- Post the review (inline comments + summary in one call): write
  `{"event":"COMMENT","body":"<summary>","comments":[{"path":"...","line":N,"side":"RIGHT","body":"..."}]}`
  to a file and run `gh api repos/{owner}/{repo}/pulls/<n>/reviews --input <file>`
  (`start_line` plus `line` for a range). GitHub rejects the whole review if
  one comment sits outside the diff.
- List everything open:
  ```bash
  gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr=<n> -f query='
  query($owner:String!,$repo:String!,$pr:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$pr){
    reviewThreads(first:100){nodes{id isResolved isOutdated path line
      comments(first:50){nodes{author{login} body url}}}}
    reviews(first:50){nodes{author{login} body state submittedAt url}}
    comments(first:100){nodes{author{login} body createdAt url}}}}}'
  ```
- Reply in a thread:
  ```bash
  gh api graphql -f id='<thread id>' -F 'body=@<file>' -f query='mutation($id:ID!,$body:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$id,body:$body}){comment{url}}}'
  ```
  General comment: `gh pr comment <n> --body-file "<file>"`.
- Resolve a thread:
  ```bash
  gh api graphql -f id='<thread id>' -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
  ```

### Bitbucket Cloud

Base: `API=https://api.bitbucket.org/2.0/repositories/<workspace>/<repo>`.
Every call: `curl -sS -u "$BITBUCKET_EMAIL:$BITBUCKET_API_TOKEN" -H 'Content-Type: application/json'`.

- Create the PR: `POST $API/pullrequests` with
  `{"title":"...","description":"...","source":{"branch":{"name":"<branch>"}},"destination":{"branch":{"name":"<default branch>"}}}`.
  The answer has `id` and `links.html.href`.
- Read it: `GET $API/pullrequests/<id>`. Diff: `GET $API/pullrequests/<id>/diff`
  (or `git diff <default>...<branch>` locally).
- List comments: `GET $API/pullrequests/<id>/comments?pagelen=100`, following
  `next` until it is gone. Each comment has `id`, `content.raw`,
  `user.display_name`, `inline` (`path`, `to` = new-side line) for inline
  ones, `parent.id` for replies, and `resolution` (set when the thread is
  resolved). A thread is a top-level comment plus the replies whose
  `parent` chain leads to it. Skip `deleted` comments.
- Inline comment: `POST $API/pullrequests/<id>/comments` with
  `{"content":{"raw":"..."},"inline":{"path":"<file>","to":<new line>}}`.
- Summary or general comment: the same call with only `content`.
- Reply in a thread: the same call with `{"content":{"raw":"..."},"parent":{"id":<comment id>}}`.
- Resolve a thread: `POST $API/pullrequests/<id>/comments/<top-level comment id>/resolve`.

### Bitbucket Data Center

Base: `API=$BITBUCKET_URL/rest/api/latest/projects/<KEY>/repos/<slug>`.
Every call: `curl -sS -H "Authorization: Bearer $BITBUCKET_TOKEN" -H 'Content-Type: application/json'`.

- Create the PR: `POST $API/pull-requests` with
  `{"title":"...","description":"...","fromRef":{"id":"refs/heads/<branch>"},"toRef":{"id":"refs/heads/<default branch>"}}`.
  The answer has `id` and `links.self[0].href`.
- Read it: `GET $API/pull-requests/<id>`. Diff: `GET $API/pull-requests/<id>/diff`
  (or `git diff <default>...<branch>` locally).
- List comments: `GET $API/pull-requests/<id>/activities?limit=100`, paging
  with `start=<nextPageStart>` until `isLastPage` is true. Take the
  `COMMENTED` activities: each `comment` has `id`, `version`, `text`,
  `author.displayName`, `anchor` (`path`, `line`) for inline ones,
  `threadResolved`, and its replies nested under `comments`.
- Inline comment: `POST $API/pull-requests/<id>/comments` with
  `{"text":"...","anchor":{"path":"<file>","line":<new line>,"lineType":"ADDED","fileType":"TO","diffType":"EFFECTIVE"}}`
  (`lineType` `CONTEXT` for an unchanged line shown in the diff).
- Summary or general comment: the same call with only `text`.
- Reply in a thread: the same call with `{"text":"...","parent":{"id":<comment id>}}`.
- Resolve a thread: `GET $API/pull-requests/<id>/comments/<top-level id>` to
  read its current `version`, then `PUT` the same URL with
  `{"version":<version>,"threadResolved":true}`. A 409 means the version
  changed: read it again and retry once.
