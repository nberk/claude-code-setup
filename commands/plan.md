Before writing any code, create a full implementation plan for the feature or task described.

## Steps

1. **Read first** — identify all files relevant to this change before planning anything
2. **Write the plan** to `docs/<feature-name>.md` using the structure below
3. **Ask for input** — after presenting the plan, explicitly ask: "Are there any decisions here you want to weigh in on before I start?"
4. **Wait for confirmation** — do not begin implementation until the user approves

## Plan file structure

```
# Plan: <Feature Name>

## What we're building and why
<1-2 sentences>

## Files that will change
- `path/to/file.ts` — what changes and why

## Decisions that need your input
- **Decision**: <what needs to be decided>
  - Option A: <description> — tradeoffs: <pros/cons>
  - Option B: <description> — tradeoffs: <pros/cons>

## Implementation steps
1. <step>
2. <step>
...

## What done looks like
<how we'll verify this works>
```

## Rules

- Do not write any implementation code until the plan file exists and is confirmed
- If the task is small (single-file change, obvious fix), say so and ask if a plan file is still wanted
- If a `docs/` directory doesn't exist, create it
