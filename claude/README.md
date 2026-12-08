# Claude Code Configuration

This folder documents my preferred Claude Code settings and interface
customizations.

- [`CLAUDE.md`](CLAUDE.md): my global instructions (`~/.claude/CLAUDE.md`).
  Responses in ASD-STE100 Simplified Technical English, evidence for every claim,
  drafts before outward-facing writes, and test names as acceptance criteria.

The configuration files are kept in the nested [`.claude/`](.claude/) directory:

- [`settings.json`](.claude/settings.json) — permissions, feature preferences,
  and the plugins I use.
- [`statusline-command.sh`](.claude/statusline-command.sh) — a two-line,
  color-coded status line showing the model, working directory, Git branch and
  dirty state, token usage, session duration, and cost.

[![Claude Code status line preview](status-line.webp)](status-line.webp)

The settings expect the status-line script at
`~/.claude/statusline-command.sh`; copy or link the script there when using
these settings on another machine.
