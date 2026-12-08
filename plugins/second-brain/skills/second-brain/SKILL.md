---
name: second-brain
description: >
  Load project context from the user's Obsidian vault before work in a project repo:
  hub, code and test conventions, decisions and tickets. Use at the start of a task in
  a repo, when the user mentions a past decision or ticket, or asks to save a note.
---

# Second brain

## Vault location
- Read the vault path from the `SECOND_BRAIN_VAULT` environment variable.
- If it is not set, ask the user for the path. Tell them to add it to `env` in `~/.claude/settings.json`.

## Vault layout
```
<vault>/
  Templates/Decision.md, Ticket.md
  <Project>/
    _Hub.md              # links to everything below
    Repos.md             # repos that belong to this project
    Code Conventions.md
    Test Conventions.md
    Test Accounts.md     # optional, sensitive
    Decisions/
    Tickets/
```

## Find the project
- Look for the current repo name in each `<Project>/Repos.md`. A `Repos.md` can also give a name rule, for example "names that start with `abc-`".
- If no project matches, ask the user. After they reply, add one line to that `Repos.md`.

## Read
- Before the first task in a project repo, read `<Project>/_Hub.md`, `Code Conventions.md` and `Test Conventions.md`.
- Read a linked Decision or Ticket note when it is related to the task.
- Read `Test Accounts.md` only when a task needs an account. Do not repeat its values in replies, commits, PRs or messages.

## Write
- Write to the vault only when the user asks. Show the draft first.
- Use the note templates in `Templates/`. Link the new note from the project hub.

## Conflicts
- If a vault note and a CLAUDE.md rule do not agree, the CLAUDE.md rule wins. Tell the user about the conflict.
