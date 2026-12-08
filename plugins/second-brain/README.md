# second-brain

Use an Obsidian vault as a per-project second brain for Claude Code.

Before the first task in a repo, Claude finds the project of the repo and reads its
hub, code conventions and test conventions. It reads a decision or ticket note
when the task needs it. It writes to the vault only when you ask, and it shows you
a draft first.

The rules are in a skill, not in `CLAUDE.md`, so they load only when they are
needed.

## Skills

| Skill | Use |
| ----- | --- |
| [`second-brain`](skills/second-brain/SKILL.md) | Loads project context from the vault. Claude invokes it. |
| [`obsidian-cli`](skills/obsidian-cli/SKILL.md) | Manages the vault through the Obsidian CLI. Manual: `/second-brain:obsidian-cli`. |

## Setup

1. Copy [`vault-template/`](vault-template/) into your vault. Rename
   `Example Project` to your project.
2. Add your repos or a name rule to `<Project>/Repos.md`.
3. Set the vault path in `~/.claude/settings.json`:

   ```json
   { "env": { "SECOND_BRAIN_VAULT": "~/Documents/MyVault" } }
   ```
