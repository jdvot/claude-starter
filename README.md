# Claude Starter — greenfield projects

Starter Claude Code + Claude Design générique pour démarrer un nouveau projet **sans tech imposée**.

> Pour ajouter Claude à un projet **existant**, voir [`claude-overlay`](../claude-overlay) à la place.

## What you get

- `.claude/settings.json` avec Agent Teams activés
- 3 agents prêts (`researcher`, `challenger`, `page-writer`)
- 2 skills (`/kickoff`, `/design-handoff`)
- 2 hooks (block secrets pre-edit, auto-format post-edit)
- 3 rules (coding, git, security)
- `CLAUDE.md` template (à compléter)
- `DESIGN.md` template 9 sections (à compléter — Claude Design ou edit manuel)
- `.mcp.json` avec Notion + Context7 (autres en commentaire)
- `.gitignore` qui couvre les vrais cas (secrets, builds, OS)
- MIT License

**Pas inclus** : pas de framework imposé, pas de package.json, pas de pyproject.toml. Tu choisis ton stack après le kickoff.

## How to use

```bash
# 1. Clone (ou use as template via GitHub UI)
gh repo create my-project --template jdvot/claude-starter --public --clone
cd my-project

# 2. Lance Claude Code
claude

# 3. Bootstrap le projet
> /kickoff
# (Claude lit ton brief, customize CLAUDE.md, propose un stack, génère DESIGN.md initial)

# 4. (Optionnel) Lance Claude Design pour le visual
# https://claude.ai/design — uploade ton DESIGN.md + assets, itère, handoff to Claude Code

# 5. Code ton projet
> /design-handoff [path/to/handoff-bundle]
# (scaffold Next.js + Tailwind + Shadcn matchant le design)

# 6. Lance des agents en parallèle si task complexe
> /team
# (Requires Opus 4.6 + tmux/iTerm2)
```

## Position vs autres starters

| Starter | Focus | Tech imposée | Claude Design layer |
|---|---|---|---|
| [serpro69/claude-toolbox](https://github.com/serpro69/claude-starter-kit) | Production-ready, multi-lang | Non | ❌ |
| [halans/cc-marketplace-boilerplate](https://github.com/halans/cc-marketplace-boilerplate) | Plugin marketplace | Non | ❌ |
| [scotthavird/claude-code-template](https://github.com/scotthavird/claude-code-template) | Comprehensive | Non | ❌ |
| **`claude-starter` (ce repo)** | **Greenfield + Claude Design** | **Non** | **✅ DESIGN.md template + skill /design-handoff** |
| [`claude-overlay`](https://github.com/jdvot/claude-overlay) | Drop-in projet existant | N/A | ✅ |

## Customize after clone

1. **`CLAUDE.md`** — remplace les `[PROJECT NAME]` par ton nom + WHAT/WHY/Stack/Commands
2. **`DESIGN.md`** — soit tu le remplis à la main, soit tu l'envoies à Claude Design pour itérer dessus
3. **`.mcp.json`** — décommente les MCPs dont tu as besoin (Playwright, Figma, Sentry, Linear)
4. **`.claude/agents/`** — ajoute des agents spécifiques à ton domaine (ex: `db-migration-reviewer`, `api-contract-checker`)
5. **`.claude/skills/`** — ajoute des skills custom (ex: `/release`, `/audit`, `/standup`)
6. **`.claude/rules/`** — ajoute des rules métier si nécessaire (ex: `healthcare-compliance.md`, `gdpr.md`)

## Gotchas connus

- **Agent Teams** requiert Claude Pro/Max avec Opus 4.6. Vérifié 2026-05-03.
- **Tmux split-pane** ne marche **PAS** dans VS Code terminal, Windows Terminal, Ghostty. Utilise iTerm2 sur macOS.
- **Hooks bloquants** (`pre-edit-secrets.sh`) : si jq n'est pas installé sur la machine, le hook fail-soft (retourne 0 = autorise). Installe `jq` si tu veux le hard block.
- **MCPs OAuth** (Notion) : le 1er prompt Claude Code te demandera de t'authentifier dans le navigateur.

## Sources

Best practices appliquées dans ce starter :
- [Claude Code Best Practices — Anthropic](https://code.claude.com/docs/en/best-practices)
- [How Anthropic teams use Claude Code (PDF)](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- [Writing a good CLAUDE.md — HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [Hooks reference — Anthropic](https://code.claude.com/docs/en/hooks)
- [Skills reference — Anthropic](https://code.claude.com/docs/en/skills)
- [Agent Teams — Anthropic](https://code.claude.com/docs/en/agent-teams)
- [Awesome Claude Design — VoltAgent](https://github.com/VoltAgent/awesome-claude-design)
- [Set up Claude Design system — Anthropic Help](https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design)

## License

MIT — voir [LICENSE](LICENSE).
