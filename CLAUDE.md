# Agentic Playbook — Project Instructions

This file is both functional (it guides AI agents working on this repo) and educational (it demonstrates CLAUDE.md best practices taught in the Project Memory module).

## Project Overview

This is an open-source book teaching agentic software engineering with Claude Code and Codex CLI. Built with mdBook. Content lives in `src/` organized as a progressive curriculum, random-access reference, hands-on projects, and case studies.

## Architecture

### Content Structure (all under src/)
- `src/foundation/` — Beginner modules (what-is-agentic-dev, first-hour, project-memory, prompting)
- `src/intermediate/` — Intermediate modules (hooks-and-commands, sub-agents, mcp-servers, session-architecture)
- `src/advanced/` — Advanced modules (agent-teams, headless-ci-cd, orchestration-patterns, team-adoption)
- `src/reference/` — Patterns, anti-patterns, cheatsheets, configs, prompts, troubleshooting
- `src/projects/` — Practice projects
- `src/case-studies/` — Real-world walkthroughs
- `src/appendix/` — Glossary, contributing guide, roadmap, style guide
- `src/SUMMARY.md` — The book's table of contents (mdBook reads this)
- `templates/` — Contributor templates (not part of the book)

### Each curriculum module contains:
- `concepts.md` — Tool-agnostic principles (stable, rarely changes)
- `claude-code.md` — Claude Code specifics (version-pinned)
- `codex-cli.md` — Codex CLI specifics (version-pinned)
- `exercises.md` — Hands-on practice

### Content Conventions
- All content files use YAML frontmatter with: title, tested_with, last_updated, status, difficulty, prerequisites
- Status values: experimental, proven, battle-tested
- Difficulty values: beginner, intermediate, advanced
- Tool-agnostic concepts go in concepts.md; tool-specific details go in {tool}.md files
- Never mix tool-specific instructions into concepts.md

## Writing Standards

- Write in second person ("you") addressing the reader directly
- Lead with the "why" before the "how"
- Every code block must be copy-paste ready with "Adapt this by..." notes where needed
- Include token cost estimates for workflows that consume significant tokens
- Define terms on first use; link to appendix/glossary.md for formal definitions
- Use concrete examples, not abstract descriptions
- Maximum 1500 words per concepts.md file

## Building the Book

- Build: `mdbook build` (outputs to book/)
- Serve locally: `mdbook serve --open`
- Config: `book.toml`
- Deploy: GitHub Actions auto-deploys to Pages on push to main

## When Editing Content

1. Check YAML frontmatter is present and complete
2. Update `last_updated` field when modifying any content file
3. If changing tool-specific content, verify `tested_with` version is current
4. Ensure all internal links use relative paths within src/
5. If adding a new page, add it to `src/SUMMARY.md`
6. Run `mdbook build` to verify no broken links

## When Adding New Content

- New patterns: copy `templates/patterns-template.md` into `src/reference/patterns/`, fill all sections
- New anti-patterns: copy `templates/anti-patterns-template.md`
- New case studies: copy `templates/case-study-template.md`
- New curriculum modules require an RFC (see src/appendix/contributing.md)
- Always add new pages to `src/SUMMARY.md`

## Common Tasks

- **Add a new pattern**: Create file in `src/reference/patterns/` using template, add to SUMMARY.md, submit PR
- **Update for new tool version**: Update `tested_with` in affected files, verify examples still work
- **Fix a broken example**: Update the code, bump `last_updated`, run `mdbook build`
- **Preview changes**: `mdbook serve --open` to see the book locally
