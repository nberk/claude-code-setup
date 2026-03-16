Perform an end-of-session wrap-up for the work completed in this conversation.

## Steps

### 1. Summarize the session
List what changed:
- Features added or modified
- Bugs fixed
- Files created or significantly changed
- Any decisions made and why

### 2. Update living documentation
- Check if `CLAUDE.md` needs updating: new commands, env vars, tables, architecture patterns, or conventions established this session
- Check if any `docs/` files are now out of date
- Make the updates — don't just flag them

### 3. Suggest a commit
Propose a commit message in the format: `verb + what + context`
Examples:
- "Add FSRS review grading with minimum-bar philosophy"
- "Fix streaming token tracking in chat route"
- "Refactor concept extraction to use db.transaction()"

Do not run `git commit` — just suggest the message.

### 4. Flag open threads
Note anything that came up during the session that wasn't resolved:
- Known limitations of what was built
- Follow-up work worth doing
- Anything the user should be aware of before using this in prod

## Format

Output as a short structured summary — not a wall of text. The commit message should be easy to copy.
