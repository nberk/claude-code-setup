# Plugins

The plugins I use and why. All of these are installed through Claude Code's plugin system (`/plugins` or `settings.json`).

## Official Claude Plugins (`claude-plugins-official`)

### playground
Creates interactive HTML playgrounds: self-contained single-file explorers that let you configure something visually, see a live preview, and copy out a prompt. Useful for prototyping UI components or exploring configuration spaces without spinning up a full project.

**Who it's for:** Anyone who prototypes in the browser or wants quick visual feedback loops.

### frontend-design
Generates production-grade frontend interfaces with high design quality. The key value: it avoids the generic "AI-generated" look that plagues most generated UIs. It produces distinctive, polished code.

**Who it's for:** Full-stack developers who want Claude to handle UI work without producing cookie-cutter Bootstrap-looking output.

### code-simplifier
Reviews recently modified code for reuse opportunities, quality issues, and efficiency improvements. Useful as a post-implementation pass. Think of it as a second pair of eyes focused specifically on "did I overcomplicate this?"

**Who it's for:** Anyone who wants a lightweight code review after making changes.

### security-guidance
Adds security awareness to code generation and review. Flags common vulnerabilities (OWASP top 10, injection risks, auth issues) as you work rather than after the fact.

**Who it's for:** Anyone shipping code that handles user input, auth, or sensitive data.

### explanatory-output-style
Makes Claude provide educational insights alongside its work. Instead of just writing code, it explains implementation choices and connects new concepts to familiar ones. Particularly valuable when working in unfamiliar territory.

**Who it's for:** Developers who want to learn from the process, not just get output. Especially useful if you're picking up a new framework or language.

### claude-md-management
Tools for auditing and improving CLAUDE.md files. Can scan for quality issues, suggest improvements, and help maintain project memory files over time.

**Who it's for:** Anyone maintaining CLAUDE.md files across multiple projects.

### typescript-lsp
Enables TypeScript Language Server Protocol integration for better type-aware code intelligence. Gives Claude access to type information, completions, and diagnostics from your actual TypeScript project.

**Who it's for:** TypeScript developers who want Claude to understand their project's type system.

## Third-Party Plugins

### document-skills (`anthropic-agent-skills`)
A large collection of document-oriented skills: PDF manipulation, Word docs, spreadsheets, presentations, and more. Also includes skills for creating algorithmic art, building MCP servers, and testing web apps with Playwright.

The standout capabilities:
- **PDF**: Read, merge, split, rotate, watermark, OCR
- **PPTX/DOCX/XLSX**: Create and edit Office documents programmatically
- **webapp-testing**: Browser automation with Playwright for testing local apps
- **skill-creator**: Meta-skill for building new skills

**Who it's for:** Anyone who needs Claude to work with document formats beyond plain text, or who wants to extend Claude's capabilities with custom skills.

### postgres-best-practices (`supabase-agent-skills`)
Postgres performance optimization guidance from Supabase. Provides best practices for query writing, schema design, indexing, and database configuration. Activates automatically when you're working with Postgres.

**Who it's for:** Anyone writing Postgres queries or designing schemas. Especially useful if you're not a DBA but need to make good database decisions.

### neon-postgres (`neon-agent-skills`)
Guides and tools for working with Neon Serverless Postgres. Covers connection methods, branching, the Neon CLI, and platform API. Includes MCP tools for running SQL, managing branches, and comparing schemas directly from Claude.

**Who it's for:** Neon users who want database operations integrated into their Claude workflow.

## How to Install

Plugins are managed in `~/.claude/settings.json` under `enabledPlugins`. You can also browse and toggle them with the `/plugins` command in Claude Code.

```json
{
  "enabledPlugins": {
    "playground@claude-plugins-official": true,
    "frontend-design@claude-plugins-official": true,
    "code-simplifier@claude-plugins-official": true
  }
}
```
