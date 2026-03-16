Search through my Claude JSONL conversation history files for this project and analyze improvements to the current CLAUDE.md file.

## Where to find history files

Look in `~/.claude/projects/` for a directory matching the current project path (dashes replace slashes in the path). For example, a project at `/Users/jane/git/my-project` would have history at `~/.claude/projects/-Users-jane-git-my-project/`.

Only analyze the top-level `*.jsonl` files (main conversations), not files in `subagents/` subdirectories.

## What to search for

Launch multiple search agents in parallel to analyze the JSONL files for:

### 1. Frustration patterns
Search user messages for signs of frustration or correction:
- "no,", "wrong", "not what I", "I already said", "stop", "I told you", "you keep", "please just", "that's not"
- Tool use rejections (where the user denied a proposed action)
- The user repeating the same instruction within a session

### 2. Repeated requests across sessions
Identify instructions the user gives multiple times across different sessions — these indicate gaps in CLAUDE.md:
- Same topic coming up in 3+ separate sessions
- User explicitly saying "always do X" or "never do Y"
- User asking Claude to update CLAUDE.md (strongest signal)

### 3. Workflow patterns
- What types of tasks are most common?
- What does the user's preferred workflow look like?
- Are there common git/deploy/test patterns?

### 4. Corrections
- Where the user corrects Claude's assumptions or behavior
- Environment-specific issues (dev vs prod)
- Tool/runtime choice corrections

## Output format

Provide a structured report with:

1. **Frustration quotes** — Direct quotes with session file references
2. **Repeated patterns table** — Pattern, frequency, whether it's already in CLAUDE.md
3. **Specific CLAUDE.md additions** — Ready-to-apply text blocks for each gap found
4. **Priority ranking** — Ordered by how often the user had to repeat themselves

After presenting the report, ask if the user wants the changes applied to CLAUDE.md.
