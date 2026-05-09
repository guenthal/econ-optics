# Backlog

> **Discipline:** This list is reviewed quarterly. Items get done, revised, or cut. Not just appended to.
> **Last reviewed:** [date of initial commit]

## Post-MVP (Phase 2+)

### Insight & Commentary
- Rule engine: deterministic rule cards triggered by data conditions
- LLM commentary layer (Claude API) using rule context as input, with hard guardrails
- "Watch for" lines from per-indicator descriptions become rule sources

### Discovery & Comparison
- Tags-with-links: relationship tags become clickable, opening source pages, methodology, related news
- Multi-indicator comparison view: user picks 2+ indicators to overlay or normalize side-by-side
- Search across the indicator catalog
- Story pages: curated indicator bundles with a thesis (Inflation snapshot, Housing health, etc.)

### Personalization
- User preferences / customization (favorites, default views, chart preferences)
- Saved dashboards
- Alerts on threshold crossings (email/push)

### Data Quality
- Vintage data tracking (FRED ALFRED): preserve "as-of" snapshots so screenshots remain accurate
- Methodology page on the public site explaining all data handling decisions
- Per-indicator changelog when descriptions or relationships change

### Platform
- Mobile-responsive polish (Phase 3)
- Public read-only mode with rate limiting
- Embed/share individual chart cards
- Dark mode

### Sources Expansion
- BLS direct (employment, prices)
- BEA direct (GDP, income detail)
- FHFA HPI (housing alternative to Case-Shiller)
- Treasury Fiscal Data (debt, rates)
- World Bank (global development indicators)
- OECD (G20 macro)
- ECB / Bank of England (international rates)

### Sub-Agents
- `visual-standards-auditor` — runs on chart PRs against `chart-rules.md` (may merge into `economist-reviewer` if scope stays small)
- `docs-keeper` — catches doc drift on PRs that touch features without updating docs

## Cut / Deferred Indefinitely
*(Items considered and explicitly deferred. Helps future-you remember why.)*
- ISM Manufacturing PMI in v1 — strong indicator but story bundles cover the conceptual ground
- Real GDP in v1 — quarterly with 2-month lag; bad fit for daily-refresh dashboard

## Done
*(Move items here as they ship, with the date and PR link.)*
