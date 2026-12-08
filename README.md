# AI Agent Artefacts

My Claude Code setup: global instructions, settings, and plugins.

## Contents

- [Claude Code configuration](claude/README.md): global `CLAUDE.md`, settings,
  and the status line.
- [`second-brain` plugin](plugins/second-brain/README.md): use an Obsidian vault
  as a per-project second brain.
- [`clean-code-architect` plugin](plugins/clean-code-architect/skills/clean-code-architect/SKILL.md):
  clean-code and anti-slop rules.

## Install the plugins

This repo is a Claude Code plugin marketplace. Install only the plugins you want:

```
/plugin marketplace add ivdyankov/ai-agent-artefacts
/plugin install second-brain@ai-agent-artefacts
/plugin install clean-code-architect@ai-agent-artefacts
```

Restart Claude Code after the install.
