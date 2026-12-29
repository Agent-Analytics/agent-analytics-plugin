# Agent Analytics widget design

This spec is the visual contract for MCP UI building blocks. Every analytics view uses the same tokens, type scale, density, chart polish, and brand mark. Widgets use paper surfaces, warm ink, and a clear type hierarchy.

CSP-safe. Zero external webfonts. Body type uses the system UI stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`. View titles use the system serif stack: `ui-serif, "New York", Georgia, serif`.

## Typography

| Role | Size | Weight | Tracking | Color |
| --- | --- | --- | --- | --- |
| Project name | 28px / 32px | 700 | -0.03em, serif, normal case | `--aa-text` |
| Project domain | 13px / 18px | 400 | none | `--aa-text-muted` |
| Demo badge | 11px | 600 | none | `#101313` on `#ebe4d3` |
| View title (`h1`) | 22px / 26px | 700 | -0.03em | `--aa-text` |
| Subtitle / UTC window | 13px / 18px | 400 | tabular-nums | `--aa-text-muted` |
| Panel heading | 14px | 650 | none | `--aa-text` |
| KPI label | 11px | 600 | 0.06em, uppercase | `--aa-text-muted` |
| Hero KPI value | 40px | 700 | -0.03em, tabular-nums | `#f3efe4` on `#101313` |
| KPI value | 28px | 700 | -0.03em, tabular-nums | `--aa-text` |
| KPI delta pill | 12px | 600 | tabular-nums | `#086638` or `#9A3507` |
| Caption / note | 12px / 18px | 400 | none | `#505757` |

The project is the heading context. The project name sits above the view title, with a 36px monogram tile from the first letter and the project domain under the name. A remote favicon is not used, because the widget cannot rely on a third-party icon. At 320px the project name and domain truncate with an ellipsis. The demo workspace renders as `Orrel & Finch` on all-sites, with the subline `Workspace · 4 sites` in place of a domain. Each demo project renders its own name and domain, starting with `Orrel & Finch` and `orrelandfinch.com`. When the session is the synthetic demo, exactly one visible marker sits 8px after the project name: a quiet `Demo` badge, 20px high with 8px horizontal padding. The full `Demo · synthetic read-only data` string stays on the badge `title` and `aria-label`. `Agent Analytics` appears only in the small mark at the bottom right. All-sites rows lead with the same monogram, name, and domain. A custom `title` replaces the default view title. A custom `subtitle` keeps the UTC window and appends ` · <subtitle>`.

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

Brand colors come from agentanalytics.sh and the shared Agent Analytics tokens: paper `#f3efe4`, card `#fbf8f1`, ink `#101313`, green `#0f9f5b`, blue `#3f6df6`, orange `#f06a19`. Dark hosts use the matching night surfaces.

```css
:root {
  --aa-bg: #f3efe4;
  --aa-surface: #fbf8f1;
  --aa-surface-2: #ebe4d3;
  --aa-border: rgba(16, 19, 19, 0.10);
  --aa-border-strong: rgba(16, 19, 19, 0.18);
  --aa-text: #101313;
  --aa-text-muted: #505757;
  --aa-text-subtle: #5c635c;
  --aa-accent: #0b7f4a;
  --aa-accent-2: #3f6df6;
  --aa-accent-warm: #f06a19;
  --aa-accent-soft: rgba(11, 127, 74, 0.12);
  --aa-on-accent: #f7f2e6;
  --aa-positive: #086638;
  --aa-negative: #9A3507;
  --aa-warning: #9A3507;
  --aa-track: #ddd3c0;
  --aa-grid: rgba(16, 19, 19, 0.08);
  --aa-radius-sm: 8px;
  --aa-radius-md: 20px;
  --aa-radius-lg: 24px;
  --aa-pad: 16px;
  --aa-gap: 12px;
  --aa-chart-h: 180px;
}
```

Dark hosts (`prefers-color-scheme: dark`) switch to `--aa-bg: #111412`, `--aa-surface: #1a1f1c`, `--aa-text: #f3efe4`, `--aa-text-muted: #c5cbc2`, and brighter series colors. Users lines and bars use the lighter blue `#7b97f8`. The dark demo badge uses `#232926` with `#c5cbc2` text. The dark lead card uses `#183d2b` with a 1px `#2f5a45` border, `#f3efe4` text, and a `#3dce87` sparkline. Selected dark tabs use `#f3efe4` fill and `#101313` text. Light tracks use `#ddd3c0`. Dark tracks use `#323a36`.

The widget sits in one container with 24px radius and 16px padding. Body background is `--aa-bg`. Cards, KPI tiles, and panels use `--aa-surface` with a 20px radius, 16px padding on mobile, and 20px padding on desktop. Nested chips and bar tracks use `--aa-track`. Cards use 12px gaps on mobile and 16px on desktop. The brand mark sits 12px below the actions.

Chart series use `--aa-accent`, `--aa-accent-2`, `--aa-accent-warm`, `--aa-positive`, and `--aa-negative`. Positive report deltas use `--aa-positive`. Negative report deltas use `--aa-negative`. Overview KPI deltas compare the selected window with the previous window of equal length. Events and Users show a signed percent only, like `+12.4%`. When the previous Events or Users value is 0, show the absolute change and no percent. Bounce rate shows the change in percentage points only, like `−12.0 pts`, and a fall is good. Use a true minus sign. One caption under the date reads `Changes vs. previous N days` when any KPI delta is present. Render a delta only when the previous window has data and falls inside retention, and for bounce rate only when bounce can be computed for both windows. Otherwise render no delta. If bounce cannot be computed, the Bounce card shows `-`.

Primary actions such as **Explain this** and **Run analysis** use `#101313` fill and `#f3efe4` text. **Copy prompt** uses the secondary button style: 13px type, 44px minimum height, surface fill, and default text color.

## Spacing and density

Standard mode uses 16px card padding on mobile, 20px on desktop, 12px gaps between mobile cards, and a trend chart near 168px to 200px.

`compact: true` tightens the same tokens: padding near 12px, chart height near 176px, and smaller KPI strip and panel gaps. Compact hides the Explain footer. The single demo marker stays. Compact is for composed reports that stack several blocks. Production views do not show debug controls.

The analytics tray status stays empty of change copy on first load. After the selection differs from the initial state, show `Run analysis to update these results.` Hide that message when the selection returns to the initial state or after a run.

Overview KPIs put Events in a lead card: `#101313` background, `#f3efe4` text, 20px radius, 40px/700 value, and a sparkline in `#3dce87`. Users and Bounce sit in two cards below on mobile. All sites reuses that card system: Events as the lead card, Users with its delta, then Top site with a subline such as `44.2% of events`. All-sites KPI labels and sublines use `--aa-text-muted`. At 390px and wider each secondary KPI puts the compact change such as `+8.1%` or `−3.0 pts` on the same row as the value. Below 390px the change stacks under the value when the row would overflow. Cards and grid columns use `min-width: 0`. On desktop the three KPIs sit in one row, columns `1.6fr 1fr 1fr`, 112px tall, 12px gaps, with secondary card content vertically centered, change badges vertically centered against the big numbers, and a 40px sparkline 16px from the number. Event types are not a KPI card. The Events by type heading includes `Share of N events` on its own line under the title on phones.

The project name is the serif headline and sits 8px above the view title. The title sits 4px above the date. The date uses 13/18 with a 4px top margin. The first card sits 16px below the date. The phone trend plot is 140px tall at 390px. The default overview includes Daily trend, Top countries, and Events by type. At 320px the project name and view title are slightly smaller. The footer logo sits 8px below Explain this.

At 420px width, the Users and Bounce cards stay in two columns. Labels stay fully visible. The view must not overflow horizontally. Do not hide overflow to conceal a spill.

The action area has no surrounding card. At 390px and wider, `Changes vs. previous N days` sits right-aligned on the date line. At 320px it sits below the date. **Explain this** and **Copy prompt** are two equal 44px buttons with an 8px gap. In dark hosts **Explain this** uses a flat `#f3efe4` fill. Chart-type switches, diagnose actions, and action buttons keep a 44px tap target. Header, cards, buttons, and the footer logo share the same 16px outer edges.

Host, fallback, and debug messages stay out of the visible UI. Selection sync failures log to the console. The copy-prompt path may show `Copy the prompt to continue.`

The default funnel view is one card. It leads with a 12px uppercase `CONVERSION` label, then the overall rate at 40px/700 on the same row as the Bar/Table switch, and a 13px line such as `93 of 390 people completed all steps`. A 12px muted right-aligned caption above the steps reads `% of step 1`. Each step has one first line: a 20px number circle, 8px gap, 14px semibold name on the left, and `count · %` in 13px tabular figures on the right, aligned to the bar end. An 8px gap sits above each 13px full-width bar. Between steps, an 8px gap separates the bar from a 44px row that shows drop-off copy on the left, aligned with the step label text, and a **Diagnose** pill on the right. The pill is 34px tall inside a 44px hit area, with no underline, and its right edge aligns with the percentages above. Normal drop-off copy reads `Lost 102 (26%)`. The biggest drop is a full-width tinted row: `#f8e5d7`, 8px radius, reading `Biggest drop: lost 195 (68%)` in `#9A3507`, with equal gaps above and below the highlight. Drop copy stays on one line at 320px and 390px. At 320px `93 of 390 people completed all steps` uses the full card width. Desktop does not repeat a second biggest-drop summary. The first step is not faded, and its previous-step value is `-`. Table view keeps the full table with `People` and `From previous step`, and uses the same drop-off copy. A 1px divider sits 16px above and 12px below a 12/18 note: `Counts people who finish each step in order.` The note stays on one line at 390px. On phones the funnel subtitle uses two lines: the UTC window, then friendly step names such as `Page view to Signup`. At 320px and 360px, step names may wrap to two lines. Values and Diagnose stay unshrunk.

Overview event rows put the name on the left and two right-aligned tabular columns on the right: counts in `#101313`, percents in `#505757` at weight 400. Bar length is the share of all events, so a 33.6% row draws a bar about one third of the track, and the percent labels stay shares of all events. Bars use the Events green. On phones the bars are 6px tall, with 8px between the label and the bar and 12px between rows. Long names may wrap to two lines. Known events use friendly names: Page view, Product viewed, Signup started, Signup. Other names drop a leading `$`, and the raw name stays in a tooltip. On desktop each event is one 40px row: a 200px label, a flexible bar, a 56px count column, and a 64px percent column. Top countries uses the same card, Bar/Table switch, and row layout. Its subtitle is `Share of N users`, rows show the full country name, the user count, and the share of unique users, and bars scale to that user total. Desktop shows 6 countries. The collapsed footer is one tappable line such as `Show 8 more countries`, and that control expands the list inline. The quiet note `People can appear in more than one country.` appears only after expand or in Table view, and it wraps inside the card. Omitting `countries` from `panels` hides the card.

Report horizontal bars size to the row count. One row uses about 88px of chart height. Notes use the heading `Notes` and dates such as `Dec 19`. Collapsed notes are one line with the date and title; tap to expand the full note. Desktop note rows share the same full card width.

The analytics tray keeps the analysis prompt behind **Copy prompt** and a collapsed **View prompt** disclosure. The prompt field does not resize.

## Chart polish

- Line and vertical bar charts keep only horizontal gridlines at `--aa-grid`, with 3 or 4 gridlines and no vertical axis line
- Horizontal bar charts keep only vertical gridlines at `--aa-grid`
- Ticks: `--aa-text-subtle`, 12px
- Bar corners: `borderRadius: 8`
- Chart type switcher: heading on the left, switch on the right, vertically centered. Track `--aa-track`, fully rounded, 44px height, with a 3px inset around the selected pill. Labels 13px. Inactive segment text `#3F4440` in light hosts. Options at least 44px wide and 44px tall. Selected segment is a rounded pill, `#101313` with `#f3efe4` text, not a near-circle. At 390px `Daily trend` stays on one line beside the switch, with a 12px gap. Below 360px the section header wraps and the switch drops to its own row. At 320px the trend switch spans the card width in four equal columns.
- Overview and all-sites trends default to Area and are titled `Daily trend`. All-sites uses the same chart: Area default, short dates, nice-number axis, legend, peak label, and the switch on the title row. Events use a 2px `#0b7f4a` line with round joins and a green fill fading to transparent. Users use a 1.5px `#3f6df6` line in light hosts and `#7b97f8` in dark hosts. A legend row under the title labels Events and Users with 12×2 rounded line swatches.
- Y axis starts at 0 and uses a tight rounded max from a nice-number helper. A peak of 107 uses max 120 and evenly spaced labels 0/30/60/90/120. A peak of 211 uses max 240. A peak of 233 uses max 250 and labels 0/50/100/150/200/250. Desktop plot is about 50px taller than the previous 200px chart wrap.
- When the last bucket is the current UTC day, that point is partial: the final segment is dashed, the last dot is hollow, and the legend and tooltip say `today, partial`. The legend item uses a dashed line and a hollow dot swatch. Peak and axis calculations exclude that partial day.
- Country, event, page, and site rows sort by the displayed count, highest first. On phones the overview country bar shows the top 5. Desktop shows 6. Both use one `Show N more countries` control. Table view can show every country.
- Annotation markers stay inside the plot. Each marker sits on the same UTC day as its annotation.
- X axis starts on the range start date and ends on the range end date, with edge labels aligned inward. Short ranges of 14 days or fewer show every day at 900px and every other day at 390px, always including the first and last day. Longer ranges keep 2 or 3 ticks between the ends.
- Peak: a 6px dot on the peak and the label `Peak: 60 events` in 12px weight 600, placed to the left or right of the point, or above the plot when the chart is too narrow, so it does not cross an annotation marker line, and shifted off nearby gridlines so it does not sit on the top gridline. A card-color mask with 4px horizontal padding sits behind the label. Phone plot area is 140px tall at 390px and 128px tall at 320px, with the zero baseline and the nice-number max kept.
- The latest complete point is a 6px filled dot with a 2px surface ring. A partial current day uses a hollow dot instead.
- Tooltips: surface fill, strong border, 12px to 13px type, 10px padding
- Hide the legend on single-series charts. Doughnut charts keep the slice legend. Overview `Top countries` and `Events by type` show no legend.
- Overview trend ticks stay horizontal and use dates such as `Sep 4` and `Oct 3`.
- Empty states sit in a dashed surface card with a short explanation of what is missing.

## Brand mark

Every view ends with a quiet right-aligned row after the view content: the real Agent Analytics ribbon logo from `https://agentanalytics.sh/logo-v2-96.png`, inlined as a PNG data URI, about 20px by 16px, plus the `Agent Analytics` wordmark at 12px. The logo stays full color so it remains crisp on paper and night surfaces. Do not substitute a generic bar-chart icon.

Date windows use `Sep 4 to Oct 3, 2026 · UTC`. Missing values use `-`. Funnel renders that UTC window in the subtitle whenever dates are present.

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
