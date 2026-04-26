# AI Automation Business

The single source of truth for the consultancy: clients, deliverables,
internal ops, and the dashboard that ties it all together.

## What's in here

```
AI-Automation-Business/
├── CLAUDE.md                     ← orientation Claude reads every session
├── 01- to 13-                    ← 13 service categories
│   └── clients/<slug>/           ← one folder per client
├── 09-industry-specific/         ← has 5 vertical sub-folders
├── _template/                    ← copied for each new client
├── _archive/                     ← retired clients land here
├── shared-assets/                ← reusable templates, prompts, contracts
├── client-database/              ← top-level rollups
├── internal-operations/          ← finances, sales, marketing, delivery
├── dashboard/                    ← Next.js app that visualizes the whole repo
└── .claude/
    ├── skills/                   ← 30 domain skills, loaded on demand
    └── commands/                 ← slash commands for common workflows
```

## Quick start

### Daily workflow with Claude Code
```
/status                          # what needs my attention today
/new-client acme-corp 05         # scaffold a new client in service 05
/discovery acme-corp             # run structured intake
/scope acme-corp                 # generate three-tier scope + pricing
/proposal acme-corp              # draft client-ready proposal
/handoff acme-corp               # post-launch handoff doc + retainer pitch
/case-study acme-corp            # turn results into publishable case study
/audit acme-corp                 # service 12 strategic audit
```

### Run the dashboard
```bash
cd dashboard
npm install
npm run dev
# open http://localhost:3000
```

The dashboard reads every `clients/*/intake.md` file. Update frontmatter,
refresh, see the change. No DB, no sync — files are the truth.

## Architecture decisions

### Lean CLAUDE.md, rich skills
CLAUDE.md files in each folder are intentionally short (orientation only).
Domain knowledge lives in skills under `.claude/skills/`, which load
on-demand based on the task. This keeps Claude's context budget healthy.

### Frontmatter as schema
Every `intake.md` has YAML frontmatter with a known set of fields. The
dashboard parses these to render. To extend: add a field to `_template/`,
update the dashboard's `lib/clients.ts` schema, done.

### Status as state machine
```
lead → intake → discovery → scoped → build → qa → launched → maintenance
                                                          ↓
                                                       archived
```

Each transition is a frontmatter update — usually done by Claude during
the matching slash command.

### Skills mapped to services
30 skills total:
- 11 cross-cutting (used by every service)
- 13 service-specific
- 5 vertical (real estate, healthcare NL, legal, finance NL, education)

See `.claude/skills/README.md` for the full map.

## Privacy and security

- API keys / passwords NEVER in repo — reference 1Password item IDs
- `.gitignore` blocks: `.env*`, `clients/*/secrets/`, dashboard build output
- Compliance-sensitive client folders use `complianceLevel: high-risk`
  in frontmatter — dashboard surfaces the flag before launch
- For regulated verticals (healthcare, finance, legal), see the matching
  vertical skill before any client work

## Maintaining

- Skills evolve with practice — when you find a pattern, capture it as
  a skill update. They're version-controlled markdown.
- Add new skills under `.claude/skills/<name>/SKILL.md` with proper
  frontmatter (name + description). The description is what makes Claude
  trigger the skill — write it specifically.
- Prune client folders when projects archive (move to `_archive/`).
- Quarterly: review `internal-operations/delivery-process/learnings.md`
  for patterns to fold back into skills.
