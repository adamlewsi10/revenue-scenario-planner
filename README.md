# Siloy Revenue Scenario Planner

A single-page tool for BBD Boom's leadership team to understand and model agency revenue.

## How to use

Open `index.html` in any modern browser, or deploy to Netlify.

## Four tabs

### 1. Explain
Visual explainer of how agency revenue works — the formula, four variables, rate leakage waterfall, and glossary. Designed for people encountering these concepts for the first time.

### 2. Revenue Engine
Interactive sliders for effective rate, headcount, utilisation, and billable rate. Instant output cards (annual/monthly revenue, rate efficiency). Save up to 4 named scenarios for comparison.

### 3. Deep Dive
Analytics layer — rate distribution histogram, category breakdown, summary stats (mean/median/std dev), top/bottom projects by rate, hours vs budget scatter plot. All update when filters change in Tab 4.

### 4. Data
Project data validator. Pulls live CSV from Google Sheets on load (falls back to sample data). Category/type/source filter pills that propagate to Tabs 2 and 3. Inline budget editing, flag-for-review, CSV export.

## Data flow

Filters in Tab 4 update the filtered project set, which flows to:
- Tab 3 (Deep Dive): all analytics recalculate
- Tab 2 (Revenue Engine): effective rate slider updates to match filtered data

Manual budget overrides (stored in localStorage) also propagate.

## Google Sheets integration

On load, fetches CSV from the published sheet URL. If CORS blocks or fetch fails, falls back to hardcoded sample data. "Refresh Data" button to re-fetch.

## Tech

- React 18, Tailwind CSS, PapaParse (all via CDN)
- Custom SVG charts (no Recharts dependency)
- Playfair Display + Outfit fonts from Google Fonts
- Siloy brand palette
- localStorage for scenarios, overrides, and flags
- No build step required

## Branding

Siloy Group palette: Yellow #FEF5AC, Blue #DAEAFF, Green #EAFDD6, Beige #ECECE7, Black #010103.
