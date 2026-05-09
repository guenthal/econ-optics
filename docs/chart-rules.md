# Chart Rules — Visual & Statistical Standards

These rules are non-negotiable for every chart in EconOptics. Every chart implementation references this document.

## Statistical Integrity

### Units
- Always show units explicitly. "%", "Index, 1982–84=100", "Chained 2017 USD". Never assume the reader knows.
- Display unit prominently on the chart, not just in a tooltip.

### Levels vs. Changes vs. Year-over-Year
- Distinguish clearly. Default views and toggles must be available.
- Never silently mix levels and changes on the same chart.
- When showing percent change, label whether it's MoM, QoQ, YoY, or annualized.

### Seasonal Adjustment
- Tag every series as SA (seasonally adjusted) or NSA (not seasonally adjusted).
- Surface this tag on the chart itself, not buried in metadata.
- Never compare SA and NSA series on the same axis without explicit alignment logic and a disclosure.

### Frequency
- Don't plot monthly and quarterly data on the same axis without explicit alignment.
- Display frequency on every chart (Daily, Weekly, Monthly, Quarterly, Annual).

### Revisions
- FRED data is revised. For Phase 1, accept this and disclose it in `docs/methodology.md`. For Phase 2, plan vintage tracking via FRED's ALFRED API.

### Recession Shading
- Use NBER recession dates for shading on macro charts where time horizon includes recessions.
- Shade lightly; do not let it dominate the chart.

## Visual Honesty

### Y-Axis
- Default to zero-baseline on bar/percent charts.
- Use log scales for compounding series (M2, GDP, total assets).
- Never truncate axes to exaggerate moves. If a tight range is needed, disclose with an axis break or note.

### Smoothing
- If you smooth (rolling average, e.g., 3-month or 12-month), label it explicitly on the chart.
- Never replace the raw series silently with a smoothed version.

### Color
- Single-accent color system. Color carries meaning, not decoration.
- Skip default red/green (color-blind unsafe). Use a tested palette like Okabe-Ito or shadcn-compatible neutral + accent.
- Meet WCAG AA contrast.

## Commentary Language (when added in v1.5+)
- Forbidden: "this means", "this proves", "X will cause Y", "expect"
- Preferred: "is consistent with", "historically associated with", "in past episodes"
- Every commentary block must show the rule that triggered it.

## Accessibility
- All chart controls keyboard-navigable
- Alt summary text for screen readers
- Color is never the only signal (use shape, label, or position too)
