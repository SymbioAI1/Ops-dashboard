# AI Automation Business — Root Context

I run an AI automation consultancy. We deliver 13 service categories to
clients across industries. This repo is the single source of truth for
the business: clients, deliverables, internal ops, and the dashboard.

## File structure
- `01-` to `13-` — service categories, each with `clients/<slug>/`
- `shared-assets/` — reusable prompts, templates, brand assets
- `client-database/` — top-level rollups (active, past, leads)
- `internal-operations/` — finances, sales, marketing, delivery
- `dashboard/` — Next.js app that reads this whole repo
- `.claude/agents/` — multi-agent setup: 1 boss + 13 service specialists
- `.claude/skills/` — domain knowledge, loaded on demand
- `.claude/commands/` — slash commands (`/new-client`, `/audit`, etc.)
- `_template/` — client folder template, copied for each new client

## How knowledge is organized
- **CLAUDE.md files** = orientation only (file maps, naming, hard rules)
- **Skills** = domain knowledge, playbooks, prompts (loaded on demand)
- **Agents** = a boss + 13 specialists (one per service) for delegated work
- If something is service-specific, it's a skill, NOT inline in CLAUDE.md

## Multi-agent workflow
- Use `@boss` for any cross-service or portfolio-wide request
- Use `@<service>-agent` (e.g. `@marketing-agent`) for work in one service
- The boss has no write access — it only delegates via Task
- Specialists own their service folder exclusively
- See `.claude/agents/README.md` for the full roster and routing rules

## Per-client folder convention
Every client lives at `0X-service/clients/<slug>/`. Frontmatter on
`intake.md` is the source of truth for the dashboard.

Required frontmatter on `intake.md`:
- `client`, `slug`, `service`, `status`, `intakeDate`, `contact`,
  `timeline`, `budget`, `nextAction`, `nextActionDate`

Status values: `lead` → `intake` → `discovery` → `scoped` → `build`
→ `qa` → `launched` → `maintenance` → `archived`

## Workflow
- New client: run `/new-client <slug> <service>` (uses `client-onboarding` skill)
- Discovery call prep: invoke `client-discovery` skill
- Scope + pricing: invoke `scope-and-pricing` skill
- Proposal: invoke `proposal-writing` skill
- Project end: invoke `case-study-writing` skill, update `results.md`

## Naming conventions
- Client slug: `kebab-case-company` (no spaces, no caps)
- Files: lowercase, kebab-case
- Dates: ISO `YYYY-MM-DD`

## Hard rules
- NEVER store API keys/passwords in repo — reference 1Password item IDs
- NEVER overwrite a client folder; archive to `_archive/` first
- ALWAYS update `intake.md` frontmatter when status changes
- ALWAYS read service-level `CLAUDE.md` before client work in that service

## References
- Client schema: `@_template/intake.md`
- Service playbooks: each `0X-*/CLAUDE.md`
- Skill index: `@.claude/skills/README.md`
