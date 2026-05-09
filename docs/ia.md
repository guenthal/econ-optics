# Information Architecture

## Primary Navigation: Story Bundles

Users think in topics, not in indicator types. The four v1 bundles:

- **Inflation** — CPI, Core PCE
- **Labor** — Unemployment, Nonfarm Payrolls
- **Housing** — 30Y Mortgage Rate, Case-Shiller HPI, Housing Starts
- **Yields/Fed** — Fed Funds, 10Y Treasury, 2Y Treasury, 30Y Mortgage Rate

Indicators can belong to multiple bundles. The 30Y Mortgage Rate is in both Housing and Yields/Fed because that's the truth — it's the bridge.

## Per-Indicator Description Structure

Every indicator carries four short prose blocks, human-authored:

- **What it is** — one-sentence plain-language definition
- **Why it matters** — one-sentence relevance
- **How to read it** — what up/down moves mean
- **Watch for** — what would be unusual or notable

These are universal. Rules are deferred to v1.5; the "Watch for" lines become rule-card source material when we build the rule engine.

## Typed Relationships

Each indicator declares its relationships using a controlled vocabulary:

| Type | Meaning |
|---|---|
| `tracks` | Closely follows another series (e.g., 30Y Mortgage tracks 10Y Treasury) |
| `influences` | Has causal effect on another series |
| `influenced_by` | Receives causal effect from another series |
| `co_moves_with` | Correlated without clear causation |
| `leading_indicator_for` | Moves before another series does |

Relationships are stored per-indicator in `sources-draft.yaml`. This is a graph data structure: in v1 we render it as a tag block per chart; in v2 we can render it as a full relationship view without re-modeling.

## Indicator Card Layout

A single indicator card carries:

1. Chart (primary visual)
2. "What it is" + "Why it matters" — always visible, short
3. Metadata strip — source, frequency, last update, units, SA/NSA
4. Related indicators block — typed relationships rendered as tag cloud
5. Click-through to detail page (full description, methodology, expanded chart, full relationship view)

## Detail Page Layout

1. Larger chart with controls (timeframe, level/change toggle, smoothing toggle)
2. Full four-part description
3. Full relationship graph
4. Metadata, source link, methodology link
5. Recent revisions (Phase 2+)
