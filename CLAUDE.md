# CLAUDE.md

## What this repo is

A personal reference repo of Claude Code configuration: commands, skills, CLAUDE.md instructions, and plugin recommendations. This is not a software project. There is no build system, no dependencies, no tests. Everything here is Markdown or JSON.

## Repo structure

```
commands/          Slash command files (.md) that get copied to ~/.claude/commands/
skills/            Skill directories that get copied to ~/.claude/skills/
claude-md/         Example CLAUDE.md content for reference
plugins.md         Plugin descriptions and install instructions
README.md          Overview and install guide
```

## Writing style

All content in this repo should read like one developer talking to another:
- Short sentences. Plain words. No jargon unless it's the actual name of a thing.
- No em-dashes. Restructure the sentence instead.
- No filler ("simply", "just", "easily", "of course").
- Explain what something does and why it's useful. Skip the sales pitch.
- When describing a tool or plugin, lead with what it does, then who it's for.

## When editing content

- Keep the README table in sync with the actual files in the repo.
- If you add a command or skill, add a row to the table and an install example.
- Plugin entries in `plugins.md` follow a consistent format: description paragraph, then a "Who it's for" line.
- Don't reorganize or refactor content you weren't asked to touch.
