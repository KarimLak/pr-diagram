---
name: pr-diagram
description: Draw a Mermaid diagram of what a pull request changes (sequence, flowchart, state, ER/class or component graph, chosen from the diff) and put it in the PR description under a "Diagram" section, which GitHub and GitLab render natively. Use it every time you open a pull request (gh pr create, a ship/PR command, "open a PR", "push and make a draft PR"), and whenever the user asks to diagram, visualize, sketch or "draw what we're doing" or "make a mermaid diagram" for a PR, branch or diff, or to add or refresh the diagram on an existing PR. Also use it after pushing commits that change the shape of an open PR's flow.
license: MIT
compatibility: Needs git and the GitHub CLI (gh); glab works the same way on GitLab.
---

# PR diagram

Reviewers understand a change faster when they see its shape before reading the diff. This skill reads what a PR actually changes and adds one diagram (two at most) to the PR description as a code block tagged `mermaid`, which GitHub and GitLab draw, between markers so later runs replace it instead of stacking copies.

## 1. Find the change

- **Opening a PR now:** the base is the branch the PR will target (the repo's default branch unless the user or a stack of PRs says otherwise). Build the diagram before `gh pr create` and put the section in the body you pass it, so the PR is born with it.
- **Existing PR:** `gh pr view <n> --json number,title,body,baseRefName,headRefName,url,author`, and `gh pr diff <n>`.
- Read `git log --oneline <base>..HEAD`, `git diff --stat <base>...HEAD`, then the diff of the files that carry the behavior (skip lockfiles, snapshots, generated code, migration boilerplate). The PR title, ticket and commit messages give the intent; the diff gives the truth. Draw what the code does, not what the ticket hoped for. Tests in the diff are a good check: each branch you draw should match a case they cover.

## 2. Pick the diagram

Choose by the shape of the change, not by habit:

| The change mostly... | Draw |
|---|---|
| adds/changes a request path, a job, an event flow across services | `sequenceDiagram` (participants = UI, API, service, DB, queue) |
| adds branching logic, a feature flag, validation | `flowchart TD` with the decision nodes |
| adds or changes a lifecycle (statuses, transitions) | `stateDiagram-v2` |
| changes models, tables, columns, indexes, relations | `erDiagram` or `classDiagram` (only the touched entities and their neighbors) |
| moves or splits code (refactor, new module, new adapter) | `flowchart` of components; for before → after, `flowchart TB` with a `Before` and an `After` subgraph, each `direction LR`, so it stays readable at PR width |
| spans a stack of PRs or repos (frontend + backend) | the flow, with the other PR's part as a dashed node labelled with its repo and PR number |

When a feature flag gates the change, show both branches and label them `flag on` / `flag off`. The flag-off branch is the existing behavior, so drawing it is how a reviewer sees nothing changed there.

Skip the diagram when there is no shape to draw: dependency or lockfile bumps, version pins, typo and copy fixes, a one-line config change. Say in your reply that you skipped it and why, so it's a decision, not an omission.

## 3. Write the diagram

- Use the real names from the code: endpoints (`POST /uploads`), classes, functions, tables, flags, queues. Generic boxes like "Service" or "Database" teach the reviewer nothing.
- Keep it readable at PR width: about 15 nodes or 12 messages. If it doesn't fit, draw the main path and leave detail to the diff; don't add a second diagram for completeness.
- Mark what the PR adds or changes so it stands out from the context around it. In flowcharts:
  ```
  classDef added fill:#dafbe1,stroke:#1a7f37,color:#000
  classDef changed fill:#fff8c5,stroke:#9a6700,color:#000
  classDef removed fill:#ffebe9,stroke:#cf222e,color:#000,stroke-dasharray:4 3
  ```
  Always set `color:#000` with a fill, or the text vanishes in dark themes. In sequence diagrams, wrap new steps in `rect rgba(46,160,67,0.15)` … `end` (changed: `rgba(212,167,44,0.15)`); keep the fill see-through, because message text takes the theme's color and a solid light fill hides it in dark mode. Use `alt flag on` / `else flag off` for flags.
- A broken diagram renders as a red error box, so follow these rules; they cover nearly every rendering failure:
  - Node ids are plain words (`exportJob`, `db1`); never `end`, `graph`, `subgraph` or `class` as an id.
  - Quote any flowchart label with spaces or punctuation: `A["GET /search?q=term"]`, edge labels `-->|"flag on"|`.
  - No raw `"` inside a quoted label (use `#quot;` or rephrase); no `{}` outside decision nodes.
  - Sequence diagrams take no quotes at all: `participant B as media-api PR 123` (quotes would show literally), and no `;` or `#` in aliases or messages (write `PR 123`, not `#123`).
  - Use `<br/>` for line breaks in labels, not `\n`.
  - No `%%{init}%%` theme blocks; the host picks the theme.
  - In `erDiagram`, attribute types are single words (`varchar`, `int`), and relationship labels are quoted.
- Re-read the block once as the renderer would: every `subgraph`/`alt`/`opt`/`rect`/`loop` closed with `end`, every participant or node referenced exists.

## 4. Put it in the PR description

The section always has this shape, markers included, so a later run can find and replace it:

~~~~markdown
<!-- pr-diagram:start -->
## Diagram

<One sentence: what the diagram shows. Then the legend if colors are used: green = added, yellow = changed, red = removed.>

```mermaid
...
```
<!-- pr-diagram:end -->
~~~~

- **New PR:** append the section to the body you were going to send (after the summary, before any checklist the repo's template has). The template's other sections stay as they are.
- **Existing PR:** save the current description to a file, put the section in it, and write it back:
  ```bash
  tmp=$(mktemp -d)
  gh pr view <n> --json body -q .body > "$tmp/body.md"
  # edit "$tmp/body.md" (see below), then:
  gh pr edit <n> --body-file "$tmp/body.md"
  ```
  If the file already has a `<!-- pr-diagram:start -->` … `<!-- pr-diagram:end -->` block, replace everything from the start marker to the end marker, both included, with the new section. If it has neither marker, append the section at the end after a blank line. If it has only one of them, someone edited it by hand: stop and show the user rather than guess. Change nothing else in the file; the rest of the description belongs to the author. Read the file back before `gh pr edit` and check it holds exactly one start marker. On GitLab, use `glab mr view <n> -F json` to read the description and `glab mr update <n> --description "$(cat "$tmp/body.md")"` to write it.
- Editing the description of a PR the user didn't author changes someone else's text: show the section and ask first. On the user's own PRs, just do it.
- If a browser tool is available, open the PR once and check that the diagram drew (no red error box). Otherwise say it hasn't been looked at.
- After writing, give the user the PR link and a one-line note of what the diagram shows. Don't paste the whole diagram back into the chat unless asked.

## Refreshing

When new commits change the flow of an open PR (a new branch in the logic, a new participant, a renamed endpoint), re-run steps 1–4; the markers make it a replacement. Commits that only fix tests or style don't need a refresh.
