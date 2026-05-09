# EconOptics — Project Context for Claude Code

## Mantra
**We describe what is. We do not predict what will be.**

## Vision (one paragraph)
EconOptics is a public-facing economic indicators dashboard for people who want better insight into and easier access to US economic and housing data. It pulls from authoritative sources (FRED first, then BLS, BEA, FHFA), presents data with visual and statistical rigor, and includes a calibrated narrative layer explaining what trends *could* mean without overclaiming. Bloomberg-grade reliability, Robinhood-grade accessibility, with epistemic humility.

## Design Philosophy: Progressive Disclosure
- **Default surface:** Robinhood-clean. Lots of negative space. One prominent number per card. Single-accent color system.
- **Detailed surface:** Bloomberg-dense. Methodology, recession shading, multi-series overlays, monospace numerals. Only on user request (expand card, toggle detail view).
- **Approachable by default. Authoritative on demand.**

## Stack (target — not yet installed)
- **Frontend:** Next.js 15 + TypeScript + Tailwind CSS v4 + shadcn/ui
- **Charts:** Recharts (Phase 1); migration path to ECharts/Highcharts if performance ceiling hit
- **Backend:** Python FastAPI service for ETL
- **Database:** Postgres (managed)
- **Hosting:** Vercel (frontend) + Railway or Fly.io (backend + DB)
- **Scheduler:** GitHub Actions cron for daily ETL refresh

## Current Phase
**Phase 0, Step 1: Documentation Scaffold** — no application code yet.

## Coding Standards (apply when we begin Phase 1)
- TypeScript strict mode, no `any`
- Python with type hints, validated via mypy
- All non-trivial logic must have tests
- Conventional commits (`feat:`, `fix:`, `chore:`, `docs:`)
- Every meaningful change updates the relevant doc as part of definition-of-done

## Reference Documents
- `docs/vision.md` — full project vision
- `docs/chart-rules.md` — visual and statistical standards (read before any chart code)
- `docs/ia.md` — information architecture and indicator schema
- `docs/sources-draft.yaml` — v1 indicator catalog
- `docs/backlog.md` — features deferred to v2+
- `docs/architecture-brief.md` — full architecture document

## Sub-Agents
Two reviewer sub-agents must be invoked on relevant changes:
- `.claude/agents/economist-reviewer.md` — reviews charts, rule cards, story pages, LLM commentary
- `.claude/agents/data-integrity-checker.md` — reviews ETL changes, source integrations, schema migrations

## Prompting Standards
- For first major prompt of a feature: optionally run through `cc-prompt-optimizer` skill
- Standing structure for build prompts lives in `.claude/prompt-template.md`
- Decompose by feature, not by file
- Always specify success criteria (test name, build success, etc.)

## Living Documentation Commitments
- This `CLAUDE.md` updates as the project changes
- `docs/backlog.md` gets reviewed quarterly, not just appended to
- Every PR includes relevant doc updates
