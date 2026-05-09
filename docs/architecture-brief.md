# Architecture Brief
EconOptics — Architecture & Planning Brief

Audience for this doc: you (the project owner), and any future Claude session that picks this up.
Last updated: May 2026, first revision pass.


0. Confirmed Decisions
These are locked-in unless we explicitly revisit.

Audience: Built assuming future public sharing. Target user described as "people like me who want better insight and easy access to economic and housing data and related indicators in one place, in a relevant, valuable, organized fashion." MVP can be single-user/no-auth, but architecture must not block public-facing later.
Geographic focus: US macro indicators first (FRED, BLS, BEA, Treasury) plus US housing data (FHFA, Census, Zillow research data). Global expansion (World Bank, OECD, ECB) as v2+.
Budget: Free tiers wherever possible. Willing to spend ~$5–20/month for hosting if it saves real time. No enterprise data fees.
Pace: Slow and right beats fast and brittle.
Time commitment: 4–6 hours per week. Roadmap below is calibrated to this.
Repo: Public on GitHub. README will state "personal project, in progress" up front.
Stack profile: Comfortable with modern AI-assisted dev tooling. Boring, well-documented technologies preferred over cutting-edge.
The "insight layer": Deterministic rules (versioned YAML, human-authored) + optional LLM commentary on top, prompted with rule context, forbidden from making predictions. Not free-form LLM macro takes.
Project name: EconOptics.


1. Project Vision
EconOptics is a public-facing economic indicators dashboard for people who want better insight into and easier access to economic and housing data — pulled from authoritative sources, presented with visual and statistical rigor, and supported by a calibrated narrative layer explaining what trends could mean without overclaiming. Bloomberg-grade reliability, Robinhood-grade accessibility, with epistemic humility.
Design Philosophy: Progressive Disclosure
The Robinhood-vs-Bloomberg tension is resolved by progressive disclosure. The default surface feels like Robinhood — clean, lots of negative space, one prominent number per card, single-accent color system, mobile-feel even on desktop. The detailed surface feels like Bloomberg — dense data, monospace numerals, methodology notes, recession shading, multi-series overlays — and only appears when the user asks for it (expand a card, toggle "detail view," open a story page).

Approachable by default. Authoritative on demand.

Differentiator: most hobbyist FRED dashboards stop at "show the chart." EconOptics goes further — it explains, relates indicators to each other, and is honest about uncertainty.

2. Goals & Success Criteria
HorizonGoalWhat "done" looks likeMVP (4–6 weeks)Prove the loop works end-to-end with one source5–10 FRED indicators, daily auto-refresh, clean charts, basic relationship view, commentary on 1–2 indicators driven by versioned rule filesShort-term (3–6 mo)Become useful enough that you check it weekly20–30 indicators across 3–4 sources; rules library covering each; "story" pages tying indicators together (e.g., "Inflation snapshot" = CPI + PCE + wages + expectations)Long-term (12 mo+)Could plausibly be shared publiclyMulti-source, mobile-friendly, alert/highlight system, optional public access, content cadence that holds up to scrutiny
Success metric for MVP: you load the site each morning instead of opening 4 different government websites.

3. Functional Requirements
Must-have (MVP)

Pull data from FRED on a schedule, store locally, refresh daily
Display each indicator as a time-series chart with appropriate axis treatment (log when needed, percent change vs level toggle, recession shading)
Per-indicator metadata page: source, units, frequency, last update, methodology link
Static "rule cards" — short, human-authored prose snippets surfaced when a series crosses configured thresholds (e.g., "yield curve inversion deeper than -50bps")
Source registry: a single sources.yaml listing every series with provenance and licensing
Site is fast, works on desktop, looks professional

Should-have (v2)

Multi-indicator comparison view (overlay or normalized side-by-side)
Correlation/relationship explorer (rolling correlations, lag analysis, scatter)
"Story pages" — curated indicator bundles with a thesis (Inflation, Labor, Housing, Yields)
Search/filter across the indicator catalog
Light LLM commentary layer (Claude API at request time) that explains a chart using rule context, with hard guardrails

Nice-to-have (later)

Mobile-responsive layout
Email/push alerts on threshold crossings
Historical "what happened around this date" annotations
Public read-only mode with rate limiting
Embed/share individual chart cards
More sources: BLS direct, BEA, Census, World Bank, OECD, ECB


4. Technical Requirements (Non-Functional)
Statistical & data integrity (the "Bloomberg" part — this is where most hobby projects fail)

Always show units explicitly. "%", "Index, 1982-84=100", "Chained 2017 USD". Never assume the reader knows.
Distinguish level vs. change vs. YoY. Default views and toggles. Never silently mix.
Seasonal adjustment is a property, not a footnote. Tag each series SA / NSA and surface it on the chart.
Frequency matters. Don't plot monthly and quarterly on the same axis without explicit alignment logic.
Revisions exist. FRED data is revised — store vintages or accept that "today's history" differs from "last month's history" and disclose it.
Recession shading from NBER on macro charts when relevant.
Y-axis honesty: don't truncate axes to exaggerate moves. Use log scales for things that compound (M2, GDP). Default to zero-baseline on bar/percent charts.
No spurious smoothing. If you smooth (rolling avg), label it. Never replace the raw line silently.
Confidence/error language in commentary. Forbid "this means" — prefer "this is consistent with" / "historically associated with."

Performance

Initial page load < 2s on a typical broadband connection
Chart interaction (zoom, hover) feels instant (< 100ms perceived)
Daily data refresh completes in < 5 minutes

Security & privacy

API keys never in client-side code or git
All third-party data fetches happen server-side
If/when public, no user data collected beyond standard anonymous logs

Accessibility

Keyboard navigation works for all controls
Color choices meet WCAG AA contrast, color-blind-safe palette (skip default red/green)
Screen-reader-friendly chart titles and alt summaries


5. Recommended Tech Stack
I'll present three honest options. They differ in how much you build vs. how much the platform handles.
Option A: Next.js + Python ETL + Postgres on Railway/Fly (my recommended baseline)

Frontend: Next.js 15 (App Router) + TypeScript + Tailwind + shadcn/ui
Charts: Recharts for v1 (clean SVG, plays well with React, fine for our data scale). Plan migration path to Apache ECharts or Highcharts if we hit performance ceiling.
Backend: Python service (FastAPI) for ETL — pulling FRED, transforming, normalizing
Database: Postgres (managed) — time-series fits fine, no need for InfluxDB at this scale
Scheduler: GitHub Actions cron (free) for daily refreshes calling the ETL endpoint
Hosting: Vercel (frontend, free tier) + Railway or Fly.io (backend + DB, ~$5–10/mo)
Pros: Boring, proven, infinitely Googleable, every component swappable
Cons: Two languages (TS + Python), two deploy targets

Option B: Next.js full-stack + SQLite + single VPS

Everything in Next.js, including ETL via Route Handlers
SQLite file as the database (genuinely fine for this scale; tools like LiteFS or Turso handle replication if needed)
Single deploy target (Vercel or a $5/mo Hetzner box)
Pros: One language, one deploy, very cheap
Cons: Doing data work in JS/TS is more painful than Python (pandas + statsmodels are unmatched). You'll feel this when you start writing relationship/correlation logic.

Option C: Streamlit / Observable / Evidence.dev

Pre-built data-app frameworks. Streamlit is Python-native, Evidence is markdown-driven SQL.
Pros: Fastest path to a working dashboard, hours not weeks
Cons: You'll hit a design ceiling quickly — these don't get you the "Robinhood-feel" custom polish you described. They're built for analysts, not for shipping a product.

✅ Recommended: Option A
Rationale: Your stated goals ("Bloomberg meets Robinhood", "presents value in its visualization") require visual control beyond what Streamlit/Evidence offer. Option B is tempting and you may end up there, but the moment you want pandas, statsmodels, scipy, or any serious data work, Python pays for itself. The two-deploy-targets cost is real but manageable, especially since Claude Code can scaffold both.

5b. Information Architecture (locked)
Primary navigation: Story Bundles
Users think in topics, not indicator types. Bundles are the primary nav.

Inflation (CPI, Core PCE)
Labor (Unemployment, Nonfarm Payrolls)
Housing (30Y Mortgage Rate, Case-Shiller HPI, Housing Starts)
Yields/Fed (Fed Funds, 10Y Treasury, 2Y Treasury, 30Y Mortgage Rate)

Indicators can belong to multiple bundles (Mortgage Rate is both Housing and Yields/Fed). This is intentional — relationships are the product.
Per-indicator description structure
Every indicator carries four short prose blocks, human-authored:

What it is — one-sentence plain-language definition
Why it matters — one-sentence relevance
How to read it — what up/down moves mean
Watch for — what would be unusual or notable (these become rule-card source material in v1.5)

Typed relationships
Each indicator declares its relationships to others using a controlled vocabulary:

tracks — closely follows another series (e.g., 30Y Mortgage tracks 10Y Treasury)
influences — has causal effect on another series
influenced_by — receives causal effect from another
co_moves_with — correlated without clear causation
leading_indicator_for — moves before another

This is a graph data structure under the hood. v1 surfaces it as a tag block per chart. v2 can render it as a relationship view without re-modeling.
Backlog items captured here, fleshed out in docs/backlog.md

Tags-with-links (external links to source pages, methodology, related news)
Multi-indicator comparison view (user picks 2+ to overlay)
User preferences / customization (favorites, default views, chart preferences)
LLM commentary layer
Vintage data tracking
Alerts on threshold crossings

6. System Architecture Overview
                ┌──────────────────────────────────────────┐
                │  External Sources (free APIs)            │
                │  FRED · World Bank · OECD · BLS · BEA    │
                └────────────────┬─────────────────────────┘
                                 │
                                 ▼
                ┌──────────────────────────────────────────┐
                │  ETL Service (Python / FastAPI)          │
                │  • fetch + validate + normalize          │
                │  • frequency alignment, SA/NSA tagging   │
                │  • write to DB with provenance metadata  │
                └────────────────┬─────────────────────────┘
                                 │
                                 ▼
                ┌──────────────────────────────────────────┐
                │  Postgres                                │
                │  • series_metadata  • series_values      │
                │  • rule_definitions • commentary_cache   │
                └────────────────┬─────────────────────────┘
                                 │ (read API)
                                 ▼
                ┌──────────────────────────────────────────┐
                │  Web App (Next.js)                       │
                │  • Charts (Recharts)                     │
                │  • Rule engine evaluation                │
                │  • LLM commentary (Claude API, cached)   │
                └────────────────┬─────────────────────────┘
                                 │
                                 ▼
                            👤 You
Trigger flow: GitHub Actions cron job (daily, 6am ET) → hits /etl/refresh on the Python service → updates DB → next page load reflects fresh data.

7. Phased Build Roadmap

Calibrated to ~5 hours/week. Full-time equivalent in parentheses for reference.

Phase 0 — Scaffold, Design, Lock (3 weeks · ~15 hrs)
This is the pre-build phase. No application code is written yet.
Step 1: CC Scaffold (Docs & Config Only) — week 1

Initialize repo: CLAUDE.md, docs/, .claude/, .vscode/, .gitignore, README.md
Author canonical project docs: vision.md, backlog.md, chart-rules.md, ia.md, sources-draft.yaml
Define sub-agents: economist-reviewer, data-integrity-checker
Set up prompt template at .claude/prompt-template.md
Make initial git commit; push to public GitHub repo
No Next.js, no Python, no database installed yet.

Step 2: Claude Design Handoff — week 2

Hand structured prompt to Claude Design referencing docs/ia.md and docs/chart-rules.md
Receive mockups: dashboard, indicator card (default + expanded states), story page, methodology page
Iterate on mockups; lock visual direction

Step 3: Phase 1 Prep — week 3

Lock final v1 indicator list and write per-indicator descriptions (the four-part blocks)
Author first 3–5 rule cards as drafts (not implemented yet, but written down)
Phase 1 build plan ready

Phase 1 — MVP (12–16 weeks · ~70 hrs at 5/wk)

Repo scaffold with Claude Code (Next.js + Python service + Postgres locally via Docker) — week 1–2
ETL: FRED client, daily refresh, write to DB with revisions tracked — week 3–5
Frontend: indicator catalog, single-indicator detail page with chart — week 6–9
Rule engine: evaluate rules on data, surface matching cards next to chart — week 10–12
Deploy: Vercel + Railway, GitHub Actions cron — week 13
Polish + buffer for the things that always take longer than expected — week 14–16
Exit criteria: site loads, shows 10 indicators, refreshes daily without intervention, you visit it without being prompted

Phase 2 — Insight Layer (8–12 weeks · ~50 hrs)

Story pages (Inflation, Labor, Housing, Yields) — curated bundles
Comparison/overlay view
LLM commentary integration with strict prompt + rule context as input + cache
Rolling correlation explorer
Polish: design system iteration, keyboard nav, accessibility pass
Storybook added here for chart component iteration

Phase 3 — Expand & Harden (ongoing)

Add 2–3 more sources (BLS direct, BEA, FHFA, World Bank)
Mobile responsive
Optional: alerts, public mode with rate limiting, share/embed cards


Realistic total to a publicly-shareable v1: 6–9 months. That's normal for a thoughtful side project. Don't compress it; the rigor is the product.


8. Risks & Honest Flags ⚠️
RiskWhy it mattersMitigationThe "insight layer" becomes the project's biggest liabilityAn LLM saying confident things about macro is exactly how this kind of project loses credibility. One bad take in front of a friend and the whole thing feels like slop.Hard guardrails: (1) commentary only triggered when a versioned rule fires; (2) prompt explicitly forbids predictive claims; (3) every commentary block shows the rule that triggered it; (4) human review of all rule cards before they ship.FRED data revisions silently change historyA chart you screenshot today won't match tomorrow's. Looks like a bug to a viewer.Either (a) ignore vintages and disclose the limitation, or (b) use FRED's ALFRED to store vintages. Pick (a) for MVP, plan (b) for v2.Statistical traps in visualizationPlotting nominal-not-real, mixing SA/NSA, truncated y-axes — these are the things that turn "Bloomberg-grade" into "blog-grade" instantly.Codify the visual standards (Section 4) into a chart-rules.md that Claude Code references on every chart implementation. Make it an explicit linting step.Two-stack complexityTS + Python doubles the things to break.Strict separation: ETL service has one job. Don't let business logic creep into it.Insight rules will rotYou'll author rules, indicators will change context (post-COVID, post-tariff), rules will be subtly wrong.Date-stamp every rule with "authored on" and "last reviewed." Quarterly review reminder. Treat rules as living documentation.Scope creep into "I'll predict the economy"The biggest temptation, the biggest mistake.Project mantra (write it on the README): "We describe what is. We do not predict what will be."Free hosting tier cliffsVercel/Railway free tiers can throttle or shut off.Set up alerts. Be prepared to move to a $5/mo VPS within a day if needed. Document the migration path now.

9. Key Tooling & Resources
Data sources (all free, all reputable)
SourceWhatAPIAuthFREDMost US macro series, 800K+REST + Python fredapiFree API keyWorld BankGlobal development indicatorsRESTNoneOECD SDMX APIG20 macroSDMX RESTNoneBLSEmployment, prices directRESTFree, optional registration for higher limitsBEAGDP, income detailRESTFree API keyTreasury Fiscal DataDebt, ratesRESTNoneNBERRecession datesCSV downloadNone
Frontend libraries (current as of 2026)

Next.js 15 (App Router, Server Components)
Tailwind CSS v4 + shadcn/ui for components
Recharts for charts (start here) — clean React API, SVG, plenty good for our scale
TanStack Query for client-side data fetching/caching
Zod for runtime data validation (huge win when ingesting external data)
date-fns over moment.js (smaller, modern)

Backend libraries

FastAPI + Pydantic v2
httpx for source API calls (async, modern)
pandas for transformations, statsmodels when relationship math gets serious
SQLAlchemy + Alembic for DB and migrations
fredapi for FRED specifically

Claude Code plugins worth installing (from the official marketplace)
The official Anthropic-managed marketplace ships with Claude Code and you install plugins via /plugin. Recommended for this project:

claude-code-setup (official) — analyzes your codebase and recommends tailored automations
claude-md-management (official) — keeps CLAUDE.md project memory current; valuable since this is a long-running project
commit-commands (official) — git workflow skills
document-skills@anthropic-agent-skills — gives you the docx/pptx/pdf/xlsx skills (useful when generating reports later)
42Crunch API security plugin (third-party, in official marketplace) — if/when you expose any public API
For AWS or GCP work: search the marketplace once you actually choose one. Don't preemptively install both.

The marketplace is a moving target — check /plugin inside Claude Code for what's current rather than installing from a stale list.
MCP servers worth connecting

stefanoamorelli/fred-mcp-server — gives Claude Code direct access to all FRED series during development. Makes "show me a working query for unemployment rate" a one-prompt operation.

Hosting & infra

Vercel — frontend, free tier covers personal use
Railway or Fly.io — backend + Postgres, ~$5–10/mo
GitHub Actions — CI/CD + scheduled ETL (free for public repos, generous for private)
Cloudflare — if/when you want a CDN or DNS-level rate limiting (free tier)

Secrets management

Local dev: .env.local in .gitignore, .env.example checked in
Vercel + Railway: their built-in env var stores. Both encrypted at rest, fine for our scale.
Don't yet need: AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault. Those are appropriate at scale and add operational overhead. Revisit at v2.
Rotation discipline: FRED keys are free and easy to rotate; do it every 6 months as hygiene.


10. Cloud Choice: GCP vs AWS vs Local
Direct answer: none of them, yet. For your scale and stage, Railway/Fly + Vercel are the right call. They abstract away the AWS/GCP complexity that you don't need.
When you would reach for a hyperscaler:

AWS: if you need S3 for large data archives (>10GB), Lambda for irregular compute, or if you go all-in on serverless. AWS skills in Claude Code are mature.
GCP: if you want BigQuery for data warehouse-style analysis (overkill at v1, real value if you ever get into 100M+ row series). GCP also has Cloud Run, which is simpler than ECS.
Local: Docker Compose for dev only. Don't run production on your laptop.

If you outgrow Railway, GCP Cloud Run + Cloud SQL is the cleaner upgrade path for this stack. AWS is more flexible but more painful to operate solo.
Decision: defer this. Note it as a Phase 3 consideration. Don't burn time learning AWS/GCP for an MVP that doesn't need either.

11. Build / Test / Commit / Deploy Workflow
This is what your day-to-day loop should look like.
The recommended workflow
                   ┌───────────────────────────────┐
                   │  Local: VS Code + Claude Code │
                   └──────────────┬────────────────┘
                                  │
                       (1) ask Claude Code to build
                                  │
                                  ▼
                   ┌───────────────────────────────┐
                   │  Auto-tests on save           │
                   │  (Vitest for TS, pytest for   │
                   │   Python — both via watcher)  │
                   └──────────────┬────────────────┘
                                  │
                       (2) review diff, commit
                                  │
                                  ▼
                   ┌───────────────────────────────┐
                   │  GitHub: PR → main            │
                   │  CI runs: typecheck, lint,    │
                   │  test, build                  │
                   └──────────────┬────────────────┘
                                  │
                       (3) auto-deploy on merge
                                  │
                                  ▼
                   ┌───────────────────────────────┐
                   │  Vercel (frontend) +          │
                   │  Railway (backend) deploy     │
                   │  on push to main              │
                   └───────────────────────────────┘
Concretely

Editor: VS Code with Claude Code extension. Cursor is also fine; pick one.
Pre-commit: Husky + lint-staged → runs Prettier, ESLint, Ruff (Python linter), tsc, mypy. Catches stupid stuff before it leaves your machine.
CI: GitHub Actions workflow runs the full test suite + build on every PR. Fail = no merge.
Branch model: main is always deployable. Work on short-lived feature branches. Squash-merge.
Deploy: Vercel auto-deploys on main push. Railway does the same. Both have rollback in one click.
CLAUDE.md: Single source of truth for project context that Claude Code reads on every session. Keep it current via the claude-md-management plugin. This is what saves you from re-explaining the project every conversation.

Commit hygiene
Conventional commits (feat:, fix:, chore:) — not because the rules matter, but because Claude Code will write them for you cleanly when the format is consistent.

12. Prompting Strategy & Sub-Agent Architecture
12a. Living Documentation Principle
The docs we author are not snapshots. They age with the project, or they betray us. Three commitments encoded into the workflow:

CLAUDE.md updates as the project changes. The claude-md-management plugin assists. Stale CLAUDE.md = wrong context = bad CC output.
Backlog gets reviewed quarterly, not just appended to. Items get done, revised, or cut.
Every meaningful PR includes doc updates as part of definition-of-done. Shipping a feature without updating the relevant doc is a workflow bug.

12b. Prompt Optimizer — Selective Use, Not Reflexive Use
The cc-prompt-optimizer skill is comprehensive by design, which is its strength on a fresh prompt and its weakness when context already exists. Rule of thumb:

Use it on the first major prompt of a feature (when scope is fresh) — e.g., scaffolding the ETL service, building the chart component, designing the rule engine.
For follow-ups inside the same feature, talk to CC directly. CLAUDE.md plus session context is doing the work.
For major scope changes (new module, new source integration), re-optimize.
Maintain .claude/prompt-template.md in the repo that captures your optimized prompt structure once: output paths, test expectations, formatting conventions, reference to chart-rules.md and the project mantra. Reuse it. Lightweight project-local fix, no skill modification needed.

12c. Standing Context: Keep CLAUDE.md Rich
At project root, maintain CLAUDE.md with:

Vision (1 paragraph from this doc)
Stack overview
Coding standards (TypeScript strict, Python type hints, no any, no untested code)
Reference to chart-rules.md (visual standards)
The project mantra: "We describe what is. We do not predict what will be."

Update it as you go. The claude-md-management plugin helps.
12d. Sub-Agent Architecture
Sub-agents earn their keep here because most failure modes for EconOptics aren't technical bugs — they're credibility bugs. A linter can catch a missing semicolon; only a persona reviewer can catch a misleading axis or an overconfident takeaway.
Phase 1 (MVP) — Two agents
1. economist-reviewer — the Jaded Economist Guardian

Persona: 25 years institutional experience as both an economist and an investor. Has been burned by every flavor of bad chart. Hates spurious correlations. Believes "I don't know" is a complete sentence. Demands provenance for every claim.
Triggers on: new rule cards, chart implementation PRs, LLM commentary outputs, story page drafts, methodology page changes
Core questions it must ask:

Would I show this to a client?
Would I trust this for my own money?
What's missing from this picture that a sophisticated reader would want?
Is this saying something about what is or what will be? (If the latter — push back.)
Is the unit clear? Is SA/NSA tagged? Is the y-axis honest?


Stored at: .claude/agents/economist-reviewer.md

2. data-integrity-checker — the Paranoid ETL Guard

Persona: Senior data engineer who's seen every silent corruption mode. Trusts no API. Validates everything.
Triggers on: ETL pipeline changes, new source integrations, series transformation logic, schema migrations
Core questions it must ask:

What happens when this source returns null / 404 / a malformed payload?
Is the SA/NSA flag preserved end-to-end?
Are frequencies handled correctly when joining series?
Is the unit metadata propagated to display?
Are revisions tracked, or are we silently overwriting history?


Stored at: .claude/agents/data-integrity-checker.md

Phase 2 — Add when needed
3. visual-standards-auditor — runs on chart component PRs against chart-rules.md. Could be merged into economist-reviewer if the persona prompt is rich enough; keep separate if commentary gets long.
4. docs-keeper — runs on any docs/methodology/CLAUDE.md change to keep the canonical references aligned. Lightweight; mostly catches drift.
Sub-agent invocation pattern
The flow on a meaningful feature looks like:
1. You write/optimize a prompt → CC implements
2. economist-reviewer runs (always, on relevant changes)
3. data-integrity-checker runs (when ETL touched)
4. You review reviews, push back or accept
5. CC iterates based on review feedback
6. Final pass: typecheck + lint + tests in CI
7. Merge
Reviewers run in parallel where possible. Their output is advisory — you decide what to act on. The point is to surface things you'd otherwise miss, not to gatekeep.
12e. Operational Guidance

Decompose by feature, not by file. "Implement the indicator detail page" beats "create a file called IndicatorDetail.tsx."
Always specify success criteria. "The test in tests/series-detail.test.tsx should pass" beats "make it work."
Standing constraints in CLAUDE.md mean you don't repeat them per prompt. The mantra, the chart rules, the no-prediction rule — all live there.


13. Beneficial Additions to Consider

Storybook for the chart components — lets you iterate on visualizations in isolation, build a true component library, makes Claude Code's job easier on UI changes.
A /methodology page on the site itself, explaining your data handling, statistical choices, and limits. This is the "trust" lever; it's how you signal Bloomberg-grade thinking publicly.
/changelog and a public rule history. "When did this rule change? Who changed it?" — bakes credibility in.
Dark mode from day one. Designers care about this; it's also a useful constraint that forces the color system to be principled.
Color system grounded in a tokenized design system (Tailwind CSS v4 @theme blocks). This will make Claude Design's job downstream much cleaner.
Vintage data for one or two series in v2. The day a viewer says "but this number was different last week" is the day vintages stop being optional. Having the muscle memory built in early helps.
A small "how I built this" log. Not a blog — a markdown log in the repo. Will be invaluable when you come back in 3 months.


14. Remaining Open Questions
Most of the original open questions are answered. These are what's left:

First 10 indicators — final list. Proposed: Fed Funds, 10Y Treasury, CPI YoY, Core PCE, Unemployment, Nonfarm Payrolls, Real GDP, Retail Sales, Housing Starts, Case-Shiller HPI. Adjust before Phase 0.
First 3–5 rule cards — which ones. Proposed: yield curve inversion, CPI > Fed target by 1pp, payrolls negative MoM, HPI YoY decline, unemployment ticking up >0.5pp from 12-month low (Sahm rule territory). Adjust before Phase 0.
Mobile timing. Mobile-considerate from day one (no fixed widths, semantic structure), full mobile polish in Phase 3. Confirm.
LLM commentary scope for v1 vs v2. Two options: (a) MVP ships rule cards only, no LLM commentary at all — most credible, simplest; (b) MVP ships rule cards + Claude API commentary that summarizes the active rules in plain prose, with hard guardrails. I lean (a). Decide before Phase 1 starts.
