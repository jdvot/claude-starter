# [PROJECT NAME] — fill in at kickoff

> First file Claude Code reads every session. Keep it under 300 lines.
> Use `WHAT / WHY / HOW` framework. (https://www.humanlayer.dev/blog/writing-a-good-claude-md)

## WHAT — project in 2 lines

[1-2 lines: what does this project do, for whom, what does success look like.]

## WHY — context Claude needs to make good calls

[Domain context, business constraints, non-obvious decisions already made.]

## Stack

[List your stack here. No assumptions baked in — you choose.]
- Frontend: ?
- Backend: ?
- DB: ?
- Auth: ?
- Hosting: ?

## Commands

[Fill these in once you've initialized.]

```bash
# Dev
?

# Build
?

# Test
?

# Lint
?
```

## Conventions

- See `.claude/rules/coding-standards.md` for code style.
- See `.claude/rules/git-workflow.md` for branching + PRs.
- See `.claude/rules/security.md` for secrets + data handling.
- See `DESIGN.md` for visual design system (when applicable).

## Agents available

- `researcher` — web research expert, factual-only output.
- `challenger` — devil's advocate, attacks every decision.
- `page-writer` — owns one page (Notion or markdown).

To launch an agent team: open a Claude Code session and use `/team`. Requires Opus 4.6 + tmux/iTerm2.

## Skills available

- `/kickoff` — initialize a fresh project (run once at project start).
- `/design-handoff` — receive a Claude Design bundle and scaffold Next.js + Tailwind + Shadcn.

## MCPs configured

- `notion` — boards, docs, tickets.
- `context7` — up-to-date library docs.
- (Optional) `playwright`, `figma`, `sentry`, `linear` — uncomment in `.mcp.json` per project need.

## Don't

- No emojis in code or marketing copy unless the user asks.
- No anglicismes inutiles si le projet est FR ("framework" → "méthode", "team" → "équipe").
- No premature abstractions (3 similar lines > a wrong helper).
- No hidden complexity. If a senior dev needs a comment to understand, rewrite.

## Project-specific notes

TODO add per-project gotchas, business rules, integrations.
