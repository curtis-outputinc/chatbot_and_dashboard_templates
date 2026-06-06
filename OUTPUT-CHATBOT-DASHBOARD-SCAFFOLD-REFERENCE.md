# Output Chatbot Dashboard — scaffold reference

This document is the architectural blueprint of the **Output Systems admin insights dashboard** living at `chat.output.systems/admin`. It is the companion to `OUTPUT-CHATBOT-SCAFFOLD-REFERENCE.md`. The dashboard reads from the same Supabase tables the chatbot writes to; the schema is the single source of truth across both halves.

Pair this with the chatbot scaffold to spin up a complete chatbot + dashboard product for a new client. Decide up front whether the client gets the chatbot alone (Part 1 of the chatbot scaffold) or the chatbot + dashboard combo. The dashboard is the "Output Two" half of Output Systems' philosophy — the business-facing intelligence layer.

---

## Part 1 — What the dashboard does

The dashboard is an internal-only admin surface for the operator to:

- See at-a-glance metrics across a chosen date range (conversations, leads, bookings, unanswered)
- Read individual conversation transcripts
- Browse and filter conversations, leads, and bookings
- Generate AI-written insight reports over a date window (weekly, monthly, on-demand)
- Build ad-hoc charts via natural language ("pie chart of pricing questions this week")
- Get AI-backed help for "how do I…" questions
- Download data: CSV exports for tables, DOCX for full reports, Print-to-PDF for chart summaries and reports
- Run a scheduled weekly cron that generates an automatic "last week" report

It does **not** modify the chatbot's behavior, edit corpus content, or send messages to visitors. It is read-mostly. Writes are limited to the `reports` and `ai_query_log` tables it owns.

---

## Part 2 — Stack additions on top of the chatbot stack

Everything the chatbot uses (Next 16, React 19, TypeScript strict, Tailwind 4, Supabase, Anthropic SDK, Resend) is shared. The dashboard adds two npm packages:

| Package | Used by | Notes |
|---|---|---|
| `recharts` | `app/admin/components/ChartTile.tsx`, `app/admin/components/ChartResultView.tsx`, `app/admin/page.tsx` | Line / bar / pie / donut rendering. React 19 compatible. |
| `docx` | `lib/insights/exporters.ts` (`reportToDocxBuffer`) | Server-side Word doc generator |

No new Anthropic models — the dashboard uses the same SDK and two models from `lib/anthropic.ts`:
- `claude-haiku-4-5-20251001` for the intent classifier and chart classifier (cheap, fast)
- `claude-sonnet-4-6` for report generation, chart narrative, and help Q&A (quality)

---

## Part 3 — Project layout (dashboard side)

```
/app
  /admin
    layout.tsx                  ← persistent header + theme toggle + command bar + nav
    page.tsx                    ← Insights home (tiles, charts, top-N lists)
    /conversations
      page.tsx                  ← filterable conversation list
      /[id]
        page.tsx                ← transcript detail (predates the dashboard; hardcoded dark)
    /leads
      page.tsx                  ← lead list
    /bookings
      page.tsx                  ← booking list
    /reports
      page.tsx                  ← report list
      GenerateReportButton.tsx  ← client component for the generate dropdown
      /[id]
        page.tsx                ← report detail viewer
    /query
      page.tsx                  ← Ask page (chart builder)
      QueryRunner.tsx           ← client component that calls /api/admin/insights/chart
    /guide
      page.tsx                  ← static user guide + AI Q&A overlay
      GuideAsker.tsx            ← client component that calls /api/admin/help/ask
    /components
      AdminCommandBar.tsx       ← natural-language input bar (in the layout)
      ChartResultView.tsx       ← chart + breakdown rendering for /admin/query
      ChartTile.tsx             ← reusable chart wrapper for the Insights page
      EmptyState.tsx            ← empty-state primitive
      MetricTile.tsx            ← clickable metric card primitive
      RangePicker.tsx           ← Today / This week / etc. button row
      ReportViewer.tsx          ← full report renderer
      SectionCard.tsx           ← bordered card primitive
      StatusPoller.tsx          ← polls report generation status
      ThemeToggle.tsx           ← dark / light switch
  /api/admin
    /insights
      /generate
        route.ts                ← POST kicks off async report generation
      /[id]/status
        route.ts                ← GET polls report status
      /command
        route.ts                ← Haiku-classified command bar intent
      /chart
        route.ts                ← chart generation (recipe + Sonnet narrative)
    /export
      /conversations
        route.ts                ← CSV stream
      /leads
        route.ts                ← CSV stream
      /report/[id]
        /docx
          route.ts              ← DOCX stream
        /csv
          route.ts              ← workbook-style CSV
    /help
      /ask
        route.ts                ← Sonnet-backed help Q&A
  /api/cron
    /weekly-insights
      route.ts                  ← weekly cron entry point
/lib
  /insights
    chart-classifier.ts         ← Haiku intent classifier for chart requests
    chart-narrator.ts           ← Sonnet narrative + segment percentages
    chart-recipes.ts            ← 10 deterministic chart data fetchers
    command-classifier.ts       ← Haiku intent classifier for the command bar
    dates.ts                    ← Monday-Sunday week boundaries + parseRange
    exporters.ts                ← CSV writer + DOCX builder
    help-answer.ts              ← Sonnet help Q&A with guide as context
    queries.ts                  ← safe SQL query primitives
    report-generator.ts         ← Sonnet-driven structured report pipeline
    theme.ts                    ← theme init script (head-level inline)
    types.ts                    ← shared TypeScript types
/supabase
  /migrations
    20260606000001_insights_reports.sql ← reports + ai_query_log tables
/vercel.json                    ← cron schedule
```

---

## Part 4 — Dependency on the chatbot

The dashboard depends on the chatbot in three ways:

1. **Reads the same Supabase tables.** `conversations`, `messages`, `leads`, `bookings`, `handoffs`. All filtered by `tenant_id`. No new tables created for reads — only for writes (`reports`, `ai_query_log`).

2. **Reuses `lib/anthropic.ts`, `lib/supabase.ts`, and `lib/handoff-summary.ts`.** The report generator is a more general cousin of the per-conversation handoff summary pattern.

3. **Shares the global root layout and `globals.css`.** The theme init script is in `app/layout.tsx`'s `<head>` (chatbot pages are unaffected because they use hardcoded dark Tailwind classes; theme variables only apply where they're referenced).

What this means for a new client build: **the chatbot ships first, the dashboard layers on top.** Don't try to deploy the dashboard against a tenant with no `conversations` data; it will render empty states everywhere.

---

## Part 5 — Theme system

Three pieces:

### 5a. Theme init script in `<head>` before paint

`lib/insights/theme.ts` exports `themeInitScript`. Inserted into `app/layout.tsx`'s `<head>` via `<script dangerouslySetInnerHTML>`. Reads `localStorage.getItem('output-admin-theme')`, falls back to `prefers-color-scheme`, defaults to dark. Adds `theme-dark` or `theme-light` class to `<html>` before React hydrates. Use `suppressHydrationWarning` on `<html>`.

### 5b. CSS variables in `globals.css`

Two scoped blocks: `.theme-dark { … }` and `.theme-light { … }`. Variables include:

```
--admin-bg, --admin-bg-elevated, --admin-bg-tile
--admin-fg, --admin-fg-muted, --admin-fg-subtle
--admin-border, --admin-border-strong
--admin-accent, --admin-accent-dim
--admin-tile-hover
--admin-link, --admin-link-hover
--admin-success, --admin-warning, --admin-danger, --admin-info
--admin-chart-1 … --admin-chart-5, --admin-chart-grid, --admin-chart-text
--admin-input-bg, --admin-input-border, --admin-input-placeholder
```

Per-brand customization: change the accent (`--admin-accent`), the chart palette, the success fluorescent (`--admin-success`). Keep `--admin-fg-muted` and `--admin-fg-subtle` collapsed to the main `--admin-fg` color if you want "no gray text" (Output's choice). Or restore opacity-based variants if you want classic visual hierarchy.

### 5c. ThemeToggle client component

`app/admin/components/ThemeToggle.tsx`. Reads current theme from `<html>` classList, writes the toggled class, persists to `localStorage`. ~30 lines.

Print styles also live in `globals.css` with `@media print` blocks that force black-on-white when "Print to PDF" is invoked.

---

## Part 6 — Admin layout shell

`app/admin/layout.tsx` wraps every `/admin/*` page in:

```tsx
<div className="admin-shell flex flex-col min-h-screen">
  <header className="border-b sticky top-0 z-30 backdrop-blur no-print" …>
    <div className="max-w-7xl mx-auto …">
      <Link href="/admin"> logo + Insights subtitle </Link>
      <nav> NAV_LINKS </nav>
      <ThemeToggle />
    </div>
    <div className="max-w-7xl mx-auto px-6 pb-4">
      <AdminCommandBar />
    </div>
  </header>
  <main className="flex-1 max-w-7xl w-full mx-auto px-6 py-8">{children}</main>
  <footer> brand strip </footer>
</div>
```

Key points:
- `.admin-shell` wraps everything so theme variables apply. Chatbot pages live outside this wrapper.
- Header is `sticky top-0` so the command bar follows the visitor as they scroll.
- Footer is one-line text. `.no-print` so it doesn't appear in PDF exports.
- `NAV_LINKS` is an array; add or remove entries to change the nav.

---

## Part 7 — Command bar (`AdminCommandBar`)

Client component. Mounted in the layout. Visible on every admin page.

What it does:
1. Visitor types or speaks a request.
2. Detects help intent ("how do I", "user guide", "what is the", "help me") via a regex. Routes to `/admin/guide?q=<question>`.
3. Detects chart intent ("pie chart", "bar chart", "line chart", "donut", "graph", "visualize") via a regex. Routes to `/admin/query?q=<question>`.
4. Falls through to POST `/api/admin/insights/command`. Haiku classifies the intent; client routes to filtered conversations, generates a report, jumps to a section, etc.
5. Voice input via Web Speech API (`webkitSpeechRecognition` + auto-restart). Mic button only renders if browser supports.
6. Clears input on submit, clears feedback on route change (`usePathname` effect).

Feedback states: info (Thinking…), success (Showing…), warn (Could you rephrase?), error.

Routing patterns (in order of priority):
1. Help (guide page)
2. Chart (query page)
3. Generated report (POST /api/admin/insights/generate → push to /admin/reports/[id])
4. Find pattern → `/admin/conversations?q=…`
5. Filter conversations → `/admin/conversations?…`
6. Show top-X → `/admin?range=…#anchor`
7. Unclear → render clarification in feedback strip, keep visitor on page

---

## Part 8 — Query primitives (`lib/insights/queries.ts`)

All Supabase reads filtered by `tenant_id` and wrapped in typed helpers. Each is a small async function over the chatbot's tables.

Exposed functions:
- `getTenantId()`
- `getConversationCount`, `getMessageCount`, `getLeadCount`, `getBookingCount`, `getUnansweredCount`
- `getCountsBundle(tenant, start, end)` — parallel call to all of the above plus avg messages per conversation
- `getTopUserQuestions(tenant, start, end, limit)` — coarse string clustering of user messages
- `getTopUnansweredQuestions(tenant, start, end, limit)` — top flagged-unanswered turns with their preceding user message
- `getTopPagesByEngagement(tenant, start, end, limit)` — group by `page_context`, include unanswered overlay
- `getLeadFunnel(tenant, start, end)` — conversations → leads → bookings + rates
- `getConversationVolumeByDay(tenant, start, end)` — for the line chart
- `searchMessagesByKeyword(tenant, keyword, start, end, limit)`
- `getConversationSamples(tenant, start, end, maxConv, maxMsgsPerConv)` — input for the report generator

These primitives are the **safe SQL layer**. The AI never writes SQL. It picks from a finite set of these helpers (or chart recipes which wrap them).

---

## Part 9 — Date helpers (`lib/insights/dates.ts`)

ISO weeks, Monday start (per operator preference). UTC dates for timestamptz compatibility.

Exports:
- `startOfWeek(date)`, `endOfWeek(date)`, `startOfMonth`, `endOfMonth`, `startOfDay`, `endOfDay`
- `today()`, `thisWeek()`, `lastWeek()`, `thisMonth()`, `last7Days()`, `last30Days()` — each returns `{ start, end, label }`
- `parseRange(token)` — resolves URL parameter tokens like `today`, `this_week`, `last_week`, `this_month`, `last_7d`, `last_30d`, and literal ISO ranges (`2026-06-01..2026-06-07`). Defaults to `last_7d`.
- `formatShort`, `formatLong`, `formatDateTime` — for display.

For a new client, you may want to flip to Sunday-Monday weeks. Change `startOfWeek` and `endOfWeek` only; everything else cascades correctly.

---

## Part 10 — Report generator (`lib/insights/report-generator.ts`)

Pipeline:

1. Mark the report row as `running`.
2. Pull `counts`, `topQuestions`, `topUnanswered`, `topPages`, `samples` in parallel.
3. Write `counts` to the report row immediately so they survive an AI failure.
4. Format an input block (period summary, aggregates, raw cluster data, conversation samples up to 40 conversations × 16 messages).
5. Call Sonnet with a locked JSON-output system prompt:
   - `summary` (2-4 sentence narrative)
   - `top_questions` (clustered phrasings + counts)
   - `top_unanswered` (the gold for KB gaps)
   - `top_pages` (engagement + unanswered overlay)
   - `suggested_actions` (each with priority + rationale + source signal)
   - `sentiment` (one line)
6. Parse the JSON with `parseClaudeJSON`. On parse failure, fall back to a minimal sections object built from the raw queries.
7. Update the report row to `complete` with all sections + raw_response.
8. On any error: mark `failed` + store `error_message`.

The system prompt is a locked template — Claude only fills variable content; structure and beats are non-negotiable. This keeps reports on-brand without needing to re-prompt each time.

---

## Part 11 — Command bar classifier (`lib/insights/command-classifier.ts`)

Single Haiku call. Returns a `CommandResult` JSON shape:

```json
{
  "intent": "summarize_period | find_pattern | filter_conversations | show_top_questions | show_top_unanswered | show_page_engagement | show_lead_funnel | show_conversation_volume | unclear",
  "summarize": { "range_token": "…", "focus": "…" },
  "pattern": { "keyword": "…", "range_token": "…" },
  "filter": { "range_token": "…", "unanswered_only": true, "page_context": "…", "keyword": "…" },
  "top": { "range_token": "…", "limit": 10, "unanswered_only": false },
  "clarification": "…"
}
```

The system prompt enumerates every intent with concrete trigger phrases. Haiku is the right model here: short, structured output, accuracy matters less than latency, ~3× cheaper than Sonnet.

---

## Part 12 — Chart recipes + classifier + narrator

Three-file pipeline.

### `chart-recipes.ts`

10 deterministic recipes, each a function `(params) => Promise<RecipeResult>`:

- `keyword_split` — keyword match vs. total
- `by_page` — conversations grouped by page
- `by_source` — conversations grouped by source tag
- `by_outcome` — conversations grouped by outcome
- `volume_daily` — daily counts (line chart)
- `volume_hourly` — hour-of-day distribution
- `funnel` — conversations / leads / bookings split
- `top_questions` — top user questions by count
- `top_unanswered` — top flagged-unanswered
- `top_pages_engagement` — top pages with engagement + unanswered overlay

Each returns `{ chart_type, title, data, total, series?, x_label?, y_label? }`. Multi-series support lets bar and line charts show two metrics side by side (e.g., conversations and unanswered per page).

### `chart-classifier.ts`

Haiku call. Picks one recipe + chart type + range + optional keyword/limit from natural language. Output:

```json
{
  "recipe": "keyword_split",
  "chart_type": "pie",
  "range_token": "this_week",
  "keyword": "pricing",
  "user_question": "verbatim user input"
}
```

Or `{ "recipe": "unclear", "clarification": "…" }`.

### `chart-narrator.ts`

Sonnet call. Takes the recipe result + the user's original question, returns:

```json
{
  "title": "Short, clear chart title (8-12 words)",
  "summary": "1-2 sentence direct answer",
  "segments": [
    { "label": "…", "count": 12, "percentage": 24.0, "note": "…" }
  ],
  "observations": [ "Actionable bullet 1", "Bullet 2" ]
}
```

Server-side double-checks the percentage arithmetic against the raw counts so the math is always right even if the model fumbles.

---

## Part 13 — Help AI (`lib/insights/help-answer.ts`)

Sonnet call. System prompt contains the **entire dashboard guide** as context so the AI answers grounded in real features. Returns:

```json
{
  "answer": "2-4 sentence direct answer",
  "steps": ["Concrete step 1", "Concrete step 2"],
  "tips": ["Optional one-liner"],
  "related_section": "Conversations | Reports | Ask | …"
}
```

Grade 6-7 reading level enforced in the prompt. The `/admin/guide` page renders the AI answer in a teal-accented card above the static guide.

---

## Part 14 — Export endpoints

Three patterns, all server-side `runtime: 'nodejs'`:

### CSV (`rowsToCsv` in `lib/insights/exporters.ts`)

Manual CSV writer. Universal Excel / Sheets / Numbers compatibility. No XLSX dependency.

`/api/admin/export/conversations` and `/api/admin/export/leads` stream CSV downloads.

`/api/admin/export/report/[id]/csv` produces a workbook-style CSV with section dividers (Field/Value table, Top questions, Top unanswered, Pages, Suggested actions, Summary).

### DOCX (`reportToDocxBuffer` in `lib/insights/exporters.ts`)

Uses the `docx` package. Builds heading + bullet + paragraph blocks. Priority-colored action callouts. `/api/admin/export/report/[id]/docx` streams the binary buffer back with the correct MIME type.

### Print-to-PDF

No server-side PDF library. Print-friendly CSS in `globals.css` (`@media print` rules) drops colors, hides `.no-print` elements, and lays out cleanly. The chart result view and report viewer both have a button that calls `window.print()`. Browser dialog → Save as PDF.

This decision (no native PDF) was deliberate: print-to-PDF is universal, zero new deps, no licensing concerns, and the browser handles cross-platform rendering. Add a server-side PDF endpoint later if needed (e.g., for emailing PDFs from cron).

---

## Part 15 — Schema additions (`supabase/migrations/20260606000001_insights_reports.sql`)

Two tables:

### `reports`

```
id uuid pk
tenant_id uuid fk -> tenants
type text ('weekly'|'monthly'|'on_demand'|'ad_hoc_query')
label text
range_start, range_end timestamptz
status text ('pending'|'running'|'complete'|'failed')
conversation_count, message_count, lead_count, booking_count, unanswered_count integer
avg_messages_per_conversation numeric
summary text
top_questions, top_unanswered, top_pages, suggested_actions jsonb
sentiment text
raw_response text
started_at, finished_at timestamptz
error_message text
created_at, updated_at timestamptz
```

JSONB for sections is intentional — lets us evolve the report template without migrations.

### `ai_query_log`

```
id uuid pk
tenant_id uuid fk -> tenants
raw_input text
intent text ('help'|'generate_chart'|'summarize_period'|…)
parsed_params jsonb
tools_called jsonb
response_summary text
response_data jsonb
result_count integer
duration_ms integer
status text
error_message text
created_at timestamptz
```

Both RLS-enabled with `deny_all_*_anon` policies. The service-role key bypasses RLS for server reads/writes.

The `reports` table gets a `set_updated_at` trigger (function defined in the initial chatbot schema).

---

## Part 16 — Cron weekly insights

`vercel.json` adds:

```json
{ "path": "/api/cron/weekly-insights", "schedule": "0 12 * * 1" }
```

`/api/cron/weekly-insights/route.ts`:
- Optional `CRON_SECRET` check via `Authorization: Bearer …`
- Computes `lastWeek()` range
- Inserts a `reports` row of type `weekly`
- Calls `after()` to run the Sonnet generation in the background
- Returns `{ ok: true, report_id }` immediately

Vercel cron runs in the production environment with full env access.

Add an email step later if you want the weekly report auto-emailed: extend the cron route to call Resend with the generated report body after `generateReport` completes.

---

## Part 17 — Customizing for a new client (step-by-step)

After the chatbot scaffold is in place for the client (see Part 16 of the chatbot scaffold), layer the dashboard on:

1. **Apply the migration.** Copy `supabase/migrations/20260606000001_insights_reports.sql` into the client's Supabase SQL editor and run it.
2. **Pick a brand accent for the dashboard.** Update `--admin-accent`, `--admin-success` (fluorescent variant), `--admin-chart-1` … `--admin-chart-5` in `globals.css`.
3. **Replace the logo in the admin header.** `app/admin/layout.tsx` references `/public/logo.png`.
4. **Update `NAV_LINKS`** in `app/admin/layout.tsx` if the brand wants a different set of nav items.
5. **Decide which recipes to expose.** If the client doesn't track outcomes, drop `by_outcome` from `chart-recipes.ts` and the classifier. If they have additional dimensions (e.g., product SKU for e-commerce), add a recipe.
6. **Update the help system prompt context.** `lib/insights/help-answer.ts` includes the dashboard guide as system context. If the dashboard's feature surface differs for this client, update the `GUIDE_CONTEXT` block.
7. **Update the static guide page.** `app/admin/guide/page.tsx` has hand-written sections; replace with the brand's vocabulary.
8. **Verify Vercel cron schedule.** If the brand wants a different cadence (e.g., monthly instead of weekly), update `vercel.json` and `app/api/cron/weekly-insights/route.ts`.
9. **Set the same env vars the chatbot uses.** No new env vars unique to the dashboard except optionally `CRON_SECRET`.
10. **Confirm the chatbot's `tenants` row exists.** The dashboard reads/writes by `tenant_id`; without the row, every page renders an empty state.

For a multi-tenant productized version (later), add Clerk auth in front of `/admin/*`, pull `tenant_id` from the authenticated session instead of hardcoded `OUTPUT_TENANT_SLUG`, and surface tenant switching in the header.

---

## Part 18 — Things that bit us (so you don't have to find out)

1. **Next 16 `searchParams` and `params` are Promises.** Always `await` them. Forgetting silently makes `searchParams` evaluate to `undefined` and you get an "Insights for the last 7 days" page that's actually wrong.
2. **`getSupabaseService()` bypasses RLS.** Don't expose it to the browser. Only use it in server components and API routes. The chatbot's `lib/supabase.ts` enforces this with a check on `SUPABASE_SERVICE_ROLE_KEY` existence.
3. **The `after()` callback runs after the response is sent, not after the function returns.** Don't put anything in `after()` that you need the user to see immediately in the same request.
4. **Claude `result.content` blocks.** Filter on `c.type === 'text'` with a plain ternary, not a type predicate. The SDK's `TextBlock` shape has fields the predicate can't satisfy cleanly.
5. **`parseClaudeJSON` is tolerant for a reason.** Models sometimes wrap JSON in ```json fences or in prose preamble. The parser tries raw, then fenced, then the substring between first `{` and last `}`. Always wrap LLM JSON parsing in it.
6. **Theme variables vs hardcoded Tailwind.** Existing pages (like `/admin/conversations/[id]`) that predate the theme system use hardcoded `text-white/40` classes. They render fine in dark mode but don't respond to the light toggle. Refactor when needed; document in SESSIONS until then.
7. **Recharts and CSS variables.** Recharts evaluates `fill`/`stroke` as CSS values, so `var(--admin-chart-text)` works. But the `tick.fill` prop sometimes only gets evaluated once — if the theme changes after render, a hard re-render may be required for some chart pieces.
8. **Print styles.** `@media print` rules drop background colors and force `color: #000`. The chart result view and report viewer wrap their content in `.report-print-wrapper` so the wrap class can be targeted by the rules.
9. **Migration not auto-applied.** No automated migration runner. The user must paste SQL into the Supabase SQL editor. Document this loudly.
10. **Per-conversation message fetch in the report sample loop.** `getConversationSamples` makes one Supabase call per conversation. With 40 conversations × ~16 messages, that's 40 queries. Tolerable for the report's once-per-week cadence; if you ever need this at the chat hot path, batch with a single `IN` query.

---

## Part 19 — Future features to wire (placeholders)

- **Native PDF generation.** Replace the print-to-PDF flow with a server-side library (Puppeteer in headless Vercel function, or `@react-pdf/renderer`). Required if you ever want to email the PDF report via Resend.
- **Excel-native XLSX export.** Swap CSV for SheetJS-generated XLSX if a client specifically needs formatting, formulas, or multiple sheets.
- **Multi-tenant onboarding.** Clerk auth, tenant switcher in the header, per-tenant accent color stored in `tenants.metadata`.
- **Real-time updates.** Supabase Realtime channels on `conversations` so the Insights tiles update without a refresh.
- **Custom dashboards per client.** A drag-and-drop tile builder where the operator picks which metrics to show. JSON spec saved to `tenants.metadata.dashboard_layout`.
- **Cohort analysis.** "Of visitors who landed on /pricing, what percent ended in a booking?" Requires a new recipe + visualization (Sankey or funnel).
- **Sentiment over time.** Add a sentiment column on `messages` (Haiku-tagged), chart it over time.
- **AI-suggested website fixes.** Each report's `suggested_actions` could include direct edits to the brand's website (PR drafts) when a top-unanswered cluster maps to a known page-clarity issue.
- **A/B testing.** Pick a system-prompt change, ship it to 50% of conversations, compare conversion rates in the dashboard.
- **Per-page heatmap.** Where on a page do visitors click before opening the chat? Requires the embed script to forward more telemetry.

---

## TL;DR

For a new client deployment:

- **Lift wholesale:** the entire `app/admin/*` shell, the layout, every primitive component (`SectionCard`, `MetricTile`, `EmptyState`, `ThemeToggle`, `RangePicker`, `ChartTile`, `ChartResultView`, `StatusPoller`, `ReportViewer`, `AdminCommandBar`, `GuideAsker`), every API route under `/api/admin/*`, every file under `/lib/insights/*`, the migration SQL, the cron config.
- **Adapt:** `--admin-accent` and chart palette, `NAV_LINKS`, the static guide page content, the help system prompt context, the report system prompt's brand-specific phrasing.
- **Decide:** which recipes to expose, what cron cadence, whether to add Clerk, whether the client wants a native PDF endpoint.
- **Build new:** anything from Part 19 the client specifically asked for.

The dashboard is the "Output Two" half of Output's two-output philosophy: the business-facing intelligence that takes a chatbot from "answer questions" to "improve the business while answering questions." Sell it as the differentiator.

The next document, `OUTPUT-SCAFFOLD-USER-GUIDE.md`, walks file-by-file through both scaffolds so an agent picking up the build has a per-file map.

output.systems
