# claude-code-setup

My opinionated Claude Code configuration. Commands, skills, CLAUDE.md, and plugin recommendations from a lawyer/developer who uses Claude Code daily for full-stack development.

This isn't an encyclopedic reference or a curated link list. It's my actual setup: what I use, how it's configured, and why. Think of it as a dotfiles repo for Claude Code.

## What's here

| Path | What it is | How to use it |
|------|-----------|---------------|
| [`commands/quiz.md`](commands/quiz.md) | Socratic quiz on what you just built | `/quiz` after building something |
| [`commands/tutor.md`](commands/tutor.md) | Socratic tutor for learning any topic | `/tutor <topic>` |
| [`commands/plan.md`](commands/plan.md) | Implementation planning before coding | `/plan` before starting a feature |
| [`commands/wrap-up.md`](commands/wrap-up.md) | End-of-session summary and doc updates | `/wrap-up` when finishing a session |
| [`commands/analyze-history.md`](commands/analyze-history.md) | Mine conversation history for CLAUDE.md improvements | `/analyze-history` periodically |
| [`skills/writing-collaborator/`](skills/writing-collaborator/SKILL.md) | Writing collaboration skill | Activates on writing tasks |
| [`claude-md/global-claude-md.md`](claude-md/global-claude-md.md) | My global `CLAUDE.md` | Place at `~/.claude/CLAUDE.md` |
| [`plugins.md`](plugins.md) | Plugin recommendations | Reference guide |

## Installing

### Commands

Copy any command file to your Claude Code commands directory:

```bash
# copy one
cp commands/quiz.md ~/.claude/commands/quiz.md

# or copy all
cp commands/*.md ~/.claude/commands/
```

Then use them in any Claude Code session with `/quiz`, `/tutor`, `/plan`, `/wrap-up`, or `/analyze-history`.

### Skills

Copy the skill directory to your Claude Code skills directory:

```bash
cp -r skills/writing-collaborator ~/.claude/skills/writing-collaborator
```

The skill activates automatically when you work on writing tasks (drafting, editing, structural feedback).

### Global CLAUDE.md

Review [`claude-md/global-claude-md.md`](claude-md/global-claude-md.md) and copy the sections that match your workflow to `~/.claude/CLAUDE.md`. This file is meant to be adapted, not copied wholesale. The sections that tend to be most broadly useful:

- **Plan Before Code** and **Design-First Communication**: prevents Claude from jumping straight to implementation
- **Scoped Changes Only**: stops Claude from "helpfully" refactoring code you didn't ask it to touch
- **Prompt Structure: Static First, Dynamic Last**: essential if you're building apps that call the Claude API
- **Schema Design: UUID vs. Serial**: saves painful migrations later

### Plugins

See [`plugins.md`](plugins.md) for descriptions and install instructions. Plugins are managed in `~/.claude/settings.json` or via the `/plugins` command.

## What's not here (yet)

- **Hooks**: My notification hook is simple enough that it's just in the README below
- **MCP servers**: Not using any custom ones yet

## My notification hook

I use a macOS notification hook so I know when Claude needs attention:

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

Add this to your `~/.claude/settings.json` under `hooks`.

## Contributing

This is a personal setup repo, but if you have suggestions or want to share your own configurations, feel free to open an issue.
