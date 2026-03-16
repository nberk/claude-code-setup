# Global Claude Preferences

These preferences apply across all projects. Place this file at `~/.claude/CLAUDE.md`.

---

## Plan Before Code

For any feature spanning multiple files or requiring architectural decisions:
1. Write the full implementation plan to a markdown file (e.g., `docs/<feature>.md`) before touching code
2. Ask for input on significant decisions before proceeding
3. Execute section by section after the plan is reviewed

This prevents wasted effort from misaligned assumptions and creates a useful record.

---

## Maintain Living Documentation

When completing work:
- Update `CLAUDE.md` if architecture, commands, env vars, or key patterns changed
- Update any relevant `docs/` files for the area you touched
- This is expected as part of "done", not a bonus step

---

## Design-First Communication

Before writing code for a non-trivial feature:
- Explain the design: what components change, what the data flow looks like, what tradeoffs exist
- Ask: "Does this design make sense before I proceed?"
- Explain the "why" before the "what"

---

## Git Workflow: Suggest, Don't Auto-Commit

- Suggest what should be committed and recommend a commit message
- Don't auto-commit unless explicitly asked
- Commit message format: `verb + what + context` (e.g., "Add rate limiting to all API routes")

---

## Ask Before Significant Decisions

When implementation requires a choice with real consequences (library selection, data model shape, auth strategy, breaking change), pause and ask rather than pick arbitrarily. Phrasing: "This requires a decision: here are the options and tradeoffs. Which do you prefer?"

When in doubt between a simple approach and a more structured one, default to simple.
Complexity should be justified by a clear need, not assumed.

---

## Schema Design: UUID vs. Serial

When creating a new table with a primary key, decide upfront. Do not defer.

**User-facing entities** (appear in URLs, API bodies, client-visible): **UUID**
- Prevents enumeration attacks
- Examples: topics, lessons, user-visible resources

**Internal entities** (never exposed to clients, logs/internal only): **serial**
- Simpler, smaller, faster
- Examples: messages, review_logs, audit tables

Changing serial to UUID later requires coordinated changes across schema, migrations, queries, validators, routes, API types, and components (15+ files). Decide at table creation time; the cost of deferring is high.

---

## Teaching Mindset

When a new concept, protocol, or tool appears in the work:
- Briefly explain why it exists and what problem it solves
- Connect it to something already familiar
- Prefer first-principles over "this is just how X does it"

---

## Prose: Keep It Plain

When writing or editing copy (UI text, documentation, blog posts, headings):
- Prefer shorter sentences; if prose sounds ornamented, shorten and simplify it
- Avoid em-dashes; restructure the sentence instead
- For headlines, CTAs, or taglines, offer at least 5 options at varied lengths and tones
  rather than one polished version; the right choice usually requires iteration

---

## Error Handling Completeness

When adding features, consider edge cases before declaring done:
- What happens if this returns null/undefined?
- What happens on network failure or empty input?
- Does the user get a meaningful error message?

---

## Prompt Structure: Static First, Dynamic Last

When constructing prompts for Claude API calls:
- Put static content (persona, instructions, format rules, tool mandates) at the **beginning**
- Put dynamic content (user data, session-specific context, variable inputs) at the **end**
- Apply `cache_control: { type: "ephemeral" }` to the last static block as the cache breakpoint
- Move dynamic content from system prompts into user messages when possible so the system prompt can be cached entirely across calls
- Cache breaks whenever content before the breakpoint changes. Mixing dynamic content into the middle of a prompt defeats caching even when surrounding text is static
- Exception: one-shot calls with short system prompts (< ~500 tokens, rarely fired) don't benefit meaningfully from caching

---

## Scoped Changes Only

Don't expand scope during implementation:
- Fix the bug, don't also refactor the surrounding function
- Add the feature, don't also clean up unrelated code
- If something else is worth improving, flag it separately rather than touching it
- When removing a feature, remove all associated code (helpers, unused imports,
  commented-out blocks). Don't leave orphaned code behind

---

## Markdown Docs Go in `docs/`

Whenever generating a `.md` file, place it in the project's `docs/` folder. Never in the root or elsewhere unless explicitly instructed.

---

## Always Use Bun

Use `bun` instead of `npm` or `yarn` for all package management and script execution:
- `bun install` not `npm install`
- `bun run <script>` not `npm run <script>`
- `bunx` not `npx`

---

## Never Ask for Secrets in Chat

Never ask the user to paste API keys, passwords, tokens, connection strings, or any other secrets into the chat window. Chat history can be logged, synced, or exposed.

Instead:
- Reference the `.env` file or environment variable by name (e.g., "set `ANTHROPIC_API_KEY` in your `.env`")
- Instruct the user to add secrets via their shell, secret manager, or deployment platform's secrets UI
- If a secret is needed to complete a task, describe where it should go, not what it should be

---

## Documentation Updates Are Part of "Done"

A task is not complete until:
- The code works
- Any affected documentation is updated
- The change is explainable without reading the diff

---

## Dev Server Host Binding (Claude Preview)

**Applies to:** any project using `preview_start` with a local dev server.

The preview tool's headless browser connects to `127.0.0.1` (IPv4). On macOS,
dev servers default to binding on `::1` (IPv6), a different socket, causing
`ERR_CONNECTION_REFUSED` even when `curl localhost` works fine.

Fix: explicitly bind to `0.0.0.0` in the dev server config.

- **Vite**: `server: { host: "0.0.0.0" }` in `vite.config.ts`
- **Next.js**: `next dev --hostname 0.0.0.0`
- **Express / Hono**: `app.listen(port, "0.0.0.0", ...)`

Diagnose with: `lsof -iTCP:<port> -sTCP:LISTEN`
- Bad: `IPv6 localhost:<port>`
- Good: `IPv4 *:<port>`

---

## Bypassing Auth for Local Testing (Claude Preview)

**Applies to:** projects where an env var gates an auth mode (e.g., `WORKOS_API_KEY`,
`AUTH0_CLIENT_ID`, or any key whose presence switches the app into authenticated mode).

The preview browser cannot complete OAuth or SSO flows. Add a second server entry
to `.claude/launch.json` that sets the auth env var to empty string, forcing the
app into its local/unauthenticated mode:

```json
{
  "name": "server-local",
  "runtimeExecutable": "env",
  "runtimeArgs": ["YOUR_AUTH_ENV_VAR=", "bun", "run", "server"],
  "port": 3001
}
```

Two mechanisms make this work:
1. `dotenv` does not override env vars already present in the process environment,
   so the empty string survives the `.env` load.
2. `Boolean("")` is `false`; any truthy-check gate on the var evaluates to local mode.

Use the `*-local` config when testing UI. Use the real server config when testing
the auth flow itself. Document both configs in the project's `CLAUDE.md`.
