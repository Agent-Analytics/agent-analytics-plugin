# Agent Analytics widget design

This spec is the visual contract for MCP UI building blocks. Every analytics view uses the same tokens, type scale, density, chart polish, and brand mark. Hosts may be light or dark. Widget surfaces stay dark and readable on both.

CSP-safe. Zero external webfonts. System UI stack only: `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.

## Typography

| Role | Size | Weight | Tracking | Color |
| --- | --- | --- | --- | --- |
| Eyebrow / meta label | 11px | 600 | 0.06em, uppercase | `--aa-text-muted` |
| View title (`h1`) | 19px to 20px | 700 | -0.02em | `--aa-text` |
| Subtitle / UTC window | 12.5px | 400 | tabular-nums | `--aa-text-muted` |
| Panel heading | 13px | 600 | none | `--aa-text` |
| KPI label | 11px | 600 | 0.06em, uppercase | `--aa-text-muted` |
| KPI value | 22px to 24px | 700 | tabular-nums | `--aa-text` |
| KPI delta pill | 11px | 600 | tabular-nums | positive or negative token |

The project slug is the eyebrow, not the title. When the session is the synthetic demo, a Demo badge sits beside the slug. A custom `title` replaces the default view title. A custom `subtitle` keeps the UTC window and appends ` · <subtitle>`.

Default titles:

- Traffic overview
- Conversion funnel
- Event breakdown
- Top pages
- User paths
- Cohort retention
- Activity heatmap
- Sessions
- Insights
- Analytics tray
- Explain change
- Period comparison
- Growth audit
- Web vitals
- Errors

`errors` is text-only. It has no widget, so it has no default widget title in the renderer. The Errors label above is the report name used in conversation.

## Tokens

Shared CSS custom properties:

```css
:root {
  --aa-bg: #0f172a;
  --aa-surface: #1e293b;
  --aa-surface-2: #334155;
  --aa-border: rgba(148, 163, 184, 0.18);
  --aa-border-strong: rgba(148, 163, 184, 0.36);
  --aa-text: #f8fafc;
  --aa-text-muted: #cbd5e1;
  --aa-text-subtle: #94a3b8;
  --aa-accent: #818cf8;
  --aa-accent-2: #22d3ee;
  --aa-accent-soft: rgba(129, 140, 248, 0.18);
  --aa-positive: #86efac;
  --aa-negative: #fca5a5;
  --aa-warning: #fcd34d;
  --aa-radius-sm: 6px;
  --aa-radius-md: 10px;
  --aa-radius-lg: 14px;
  --aa-pad: 16px;
  --aa-gap: 12px;
  --aa-chart-h: 228px;
}
```

Dark surfaces stay guaranteed. Do not add light-mode overrides or `!important` theme hacks. Body background is `--aa-bg`. Cards and KPI tiles use `--aa-surface`. Nested chips use `--aa-surface-2`.

Chart series use the same tokens: `--aa-accent` `#818cf8`, `--aa-accent-2` `#22d3ee`, `--aa-warning` `#fcd34d`, `--aa-positive` `#86efac`, and `--aa-negative` `#fca5a5`. Positive report deltas use `--aa-positive`. Negative report deltas use `--aa-negative`.

Primary actions such as **Explain this** and **Run analysis** use `--aa-accent` fill, `#0f172a` text, and weight 600. **Copy prompt** uses the secondary button style: 12px type, 7px 9px padding, surface fill, and default text color. Tray **Run analysis** and **Copy prompt** use that same 12px type, padding, and height.

## Spacing and density

Standard mode uses `--aa-pad: 16px`, `--aa-gap: 12px`, and `--aa-chart-h: 228px`.

`compact: true` tightens the same tokens: padding near 10px, chart height near 170px, and smaller KPI strip and panel gaps. Compact hides the lab controls drawer, the Explain footer, and the demo banner. The eyebrow Demo badge stays. Compact is for composed reports that stack several blocks.

KPI cards stack from the top with a 4px gap so labels and values share one baseline whether or not a card has a delta pill. Delta pills stay `fit-content` and left-aligned.

At 420px width, KPI grids wrap. Labels stay fully visible. The view must not overflow horizontally or clip KPI text.

At widths of 520px and below, **Explain this** and **Copy prompt** sit together on their own horizontal row under Metric and Segment.

The host-fallback notice stays hidden on first render. It appears only after **Explain this** when the host cannot send the explanation.

Funnel charts plot cumulative conversion from step 1. The chart caption is `Cumulative from step 1`. On desktop the table shows both `From step 1` and `From prev.`. On narrow widths the table keeps `From prev.`. Funnel `Diagnose` sits on its own row under the step name at 420px.

Overview country and event bars plot event counts. Captions are `Event count. Users can appear in more than one country.` and `Event count.`. Horizontal bar charts share a fixed left label width so the zero axes line up. Long labels truncate with an ellipsis.

Report horizontal bars size to the row count. One row uses about 88px of chart height. Annotation chips use `Annotations (N, UTC)` and `YYYY-MM-DD UTC`, with an optional category badge.

The analytics tray keeps the analysis prompt behind **Copy prompt** and a collapsed **View prompt** disclosure. The prompt field does not resize.

## Chart polish

- Line and vertical bar charts keep only horizontal gridlines at `rgba(148, 163, 184, 0.10)`
- Horizontal bar charts keep only vertical gridlines at `rgba(148, 163, 184, 0.10)`
- Ticks: `#94a3b8`, 11px
- Bar corners: `borderRadius: 4`
- Chart type switcher: segmented pills, not plain 12px outline boxes
- Tooltips: surface fill, strong border, 12px to 13px type, 10px padding
- Hide the legend on single-series charts. Doughnut charts keep the slice legend. Overview `Countries` and `Events by type` show no legend.
- Funnel x-axis labels stay horizontal and wrap onto two lines: step number, then event name truncated with an ellipsis when needed.

## Brand mark

Every view ends with a quiet right-aligned row after the view content: a 12px to 14px inline SVG geometric mark plus the `Agent Analytics` wordmark at 11px and about 0.45 opacity. Hover raises opacity slightly. The mark is inline SVG only.

Date windows use `to` and `UTC`, for example `2026-09-04 to 2026-10-03 UTC`. Missing values use `-`. Funnel renders that UTC window in the subtitle whenever dates are present.

## Building blocks

Each analytics UI tool returns one self-contained visual block. Optional inputs:

- `title`: string, max 120
- `subtitle`: string, max 200
- `compact`: boolean
- `chart`: view-specific chart type
- `panels`: panel ids, on multi-panel tools

A custom `subtitle` keeps the UTC window and appends ` · <subtitle>`.

| Tool | Default title | title | subtitle | compact | panels |
| --- | --- | --- | --- | --- | --- |
| analytics_overview | Traffic overview | yes | yes | yes | trend, countries, events |
| analytics_funnel | Conversion funnel | yes | yes | yes | no |
| analytics_breakdown | Event breakdown | yes | yes | yes | no |
| analytics_pages | Top pages | yes | yes | yes | no |
| analytics_paths | User paths | yes | yes | yes | no |
| analytics_retention | Cohort retention | yes | yes | yes | no |
| analytics_heatmap | Activity heatmap | yes | yes | yes | no |
| analytics_sessions | Sessions | yes | yes | yes | no |
| analytics_insights | Insights | yes | yes | yes | no |
| explain_change | Explain change | yes | yes | yes | no |
| compare | Period comparison | yes | yes | yes | no |
| growth_audit | Growth audit | yes | yes | yes | funnel |
| web_vitals | Web vitals | yes | yes | yes | no |
| errors | Errors | no | no | no | no |

`errors` returns text and structured data only. Do not pass `title`, `subtitle`, `compact`, or `panels` to `errors`.

Structured results include a normalized `block` object: `{ type, title, subtitle, compact, panels? }`.

There is no `compose_report` tool. For a personal report, call the needed tools and compose their blocks in order.
