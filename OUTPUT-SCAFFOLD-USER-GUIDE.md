# Output Scaffold User Guide

A practical, file-by-file walkthrough of both scaffolds (chatbot + dashboard). Read this alongside:
- `OUTPUT-CHATBOT-SCAFFOLD-REFERENCE.md`
- `OUTPUT-CHATBOT-DASHBOARD-SCAFFOLD-REFERENCE.md`

The two scaffold references explain **architecture and patterns**. This guide explains **what each file is, what it does, and what to change per client**.

---

## How to use this guide

For a new client build (e.g., the catering company you mentioned), use the guide in two passes:

1. **First pass (chatbot only):** read the chatbot scaffold reference end-to-end, then use the file-by-file index here to spin up the chatbot. Fill in the corpus, swap brand colors, configure Cal.com + Resend, ship.
2. **Second pass (dashboard layer):** once the chatbot is live and producing data, read the dashboard scaffold reference, then use this guide to layer the dashboard on top.

Some clients will only buy the chatbot. Skip the dashboard entirely for those — the chatbot stands alone.

---

## The two parts

| Part | What it is | When to ship | Required for the other |
|---|---|---|---|
| Part 1: Chatbot | Streaming, grounded brand concierge with lead capture | Always first | Yes — the dashboard reads chatbot data |
| Part 2: Dashboard | Internal admin insights + AI reports + chart builder + guide | Only if client buys the upgrade | No |

---

## Per-client onboarding checklist (the short version)

For each new client:

- [ ] Decide: chatbot only, or chatbot + dashboard?
- [ ] Spin up a new Vercel project and GitHub repo from the scaffold
- [ ] Spin up a new Supabase project; run the chatbot migration; insert a `tenants` row
- [ ] (Dashboard) run the insights migration too
- [ ] Verify the Resend sending domain for the client's brand domain
- [ ] Create a Cal.com booking link and webhook for the client
- [ ] Fill in corpus markdown (every file)
- [ ] Rewrite `lib/system-prompt.ts` BEHAVIOR_RULES for the brand
- [ ] Update `lib/greetings.ts` default greeting + chips
- [ ] Update `public/embed.js` brand color, icon, label
- [ ] Update `app/components/Chat.tsx` hero text and link map
- [ ] Update `app/layout.tsx` metadata
- [ ] Update `app/globals.css` brand accent
- [ ] Swap `/public/logo.png` and `/public/favicon.png`
- [ ] (Dashboard) update accent, chart palette, NAV_LINKS, guide content, help context
- [ ] Set all env vars in Vercel
- [ ] Deploy

Detailed file-by-file follows.

---

# Chatbot files

## `package.json`

The dependency list. The chatbot needs:
- `next`, `react`, `react-dom`, `typescript`
- `@anthropic-ai/sdk`, `@supabase/ssr`, `@supabase/supabase-js`
- `resend`
- `@tailwindcss/postcss`, `tailwindcss`, `@types/*`

**Per client:** update `name` and `description` only.

## `tsconfig.json`

TypeScript strict mode. No changes per client.

## `next.config.ts` (if present)

Image domains and any allowed CDNs. Update if the brand uses external image hosts.

## `app/layout.tsx`

Root layout. Loads Inter font, sets up html lang, body classes, OG/Twitter/SEO metadata.

**Per client:**
- `metadata.title`, `metadata.description`, `metadata.keywords`
- `metadata.openGraph.images`
- `metadata.twitter.images`
- `metadataBase` URL
- Theme init script include (only matters if the dashboard ships too)

## `app/page.tsx`

The chatbot homepage at `/`. Shows the logo and the `<Chat />` component.

**Per client:**
- Logo `src` if the file path differs
- Any wrapping marketing copy

## `app/globals.css`

Tailwind v4 + custom variants + admin theme variables.

**Per client:**
- `--color-brand-blue`, `--color-brand-green`, `--color-brand-teal` — replace with brand tokens
- Admin theme vars: `--admin-accent`, `--admin-success` (fluorescent), `--admin-chart-1` ... `--admin-chart-5`

## `app/components/Chat.tsx`

The chat UI. Streaming, mic, link rendering, hero, footer.

**Per client:**
- `DEFAULT_CALCOM_URL` constant
- `OUTPUT_SYSTEMS_LABELS` map → rename and update with brand's website paths
- Hero h1 and surrounding copy (just under the logo)
- Consent / privacy text in the bottom strip
- Privacy Policy URL in the footer
- The "Book A Free Call" link (URL above)

## `app/embed/widget/page.tsx`

Iframe target loaded by the embed script. Receives host page context via `postMessage`.

**Per client:** typically no changes; the page just renders the same `<Chat />` component with `embedMode=true`.

## `app/api/chat/route.ts`

The streaming chat endpoint. Pre-flight check, Anthropic streaming, post-flight clean, SUBMIT_LEAD marker handling, Supabase persist, optional chat-lead email fire.

**Per client:**
- `CALCOM_URL` constant (matches DEFAULT_CALCOM_URL in Chat.tsx)
- Fallback message string at top
- `UNANSWERED_MARKERS` regex list — adjust if the brand voice produces different "deflect to call" phrases

## `app/api/cal-webhook/route.ts`

Cal.com webhook receiver. HMAC verification, booking persist, async handoff email fire.

**Per client:** no code changes; only the env var `CALCOM_WEBHOOK_SECRET` differs per client.

## `app/api/cron/anonymize/route.ts`

Daily cron that anonymizes conversations older than 90 days (privacy compliance).

**Per client:** no code changes. The cron schedule lives in `vercel.json`.

## `lib/anthropic.ts`

Cached Anthropic client + model constants + tolerant JSON parser.

**Per client:**
- `CHATBOT_MODEL` (which Claude variant for the chatbot)
- Optionally: `HAIKU_MODEL`, `REPORT_MODEL` if you want different defaults per client

## `lib/supabase.ts`

Cached service-role Supabase client + tenant slug constant.

**Per client:**
- `OUTPUT_TENANT_SLUG` → rename to `BRAND_TENANT_SLUG` and update value

## `lib/system-prompt.ts`

The single biggest customization point. Contains `BEHAVIOR_RULES` (everything that doesn't change per visitor) + concatenated corpus.

**Per client:** rewrite `BEHAVIOR_RULES` end-to-end. Keep the structure (length/format rules, tone, pricing template, capabilities template, voice + product naming, forbidden language, locked two-option flow + SUBMIT_LEAD marker spec, page links, restricted topics, knowledge corpus intro). Replace the brand-specific specifics.

## `lib/corpus.ts`

The markdown loader. Reads `/corpus/*.md` recursively, ignores files/folders prefixed with `_`, sorts alphabetically, concatenates into a single string with file headers.

**Per client:** no changes. The convention (skip underscore-prefixed files) is universal.

## `lib/filters.ts`

Pre-flight + post-flight content filters.

**Per client:**
- `INJECTION_PATTERNS` — usually no change
- `DEFLECT_PATTERNS` — extend with brand-specific off-topic patterns if needed
- `FORBIDDEN_VENDORS` — list every vendor / tool the brand uses behind the scenes (their AI provider, hosting, etc.) that shouldn't appear in chatbot output
- `HYPE_WORDS` — usually no change
- Fallback message strings — update with brand vocabulary

## `lib/greetings.ts`

Default greeting + chips + optional per-page variants.

**Per client:**
- `DEFAULT_GREETING.text` — the brand's locked opening line
- `DEFAULT_CHIPS` — the 4 quick-pick suggestion buttons
- `PAGE_VARIANTS` — per-page openers if the brand has multiple marketing pages

## `lib/rate-limit.ts`

IP-based rate limit using Supabase.

**Per client:**
- Rate limit numbers (requests per minute, lockout duration) if the brand expects different volume
- Fallback message strings inside the route's 429 response

## `lib/handoff-email.ts`

Post-booking warm-context email via Resend.

**Per client:**
- `RESEND_FROM_EMAIL` default fallback (currently `connect@output.systems`)
- `HANDOFF_RECIPIENT` default fallback
- `meetingTimezone` default fallback (currently `America/Vancouver`)
- Subject line format if the brand wants different phrasing
- Body line ordering/copy

## `lib/handoff-summary.ts`

AI summarization of a single conversation. Called by the handoff email and (slightly differently) by the report generator.

**Per client:** no functional changes. The Claude system prompt inside refers to "Output Systems" — search and replace to the brand name. Or, better, parameterize.

## `lib/lead-email.ts`

Chat-captured lead email via Resend (when a visitor picks Option 1 of the locked two-option flow).

**Per client:**
- `RESEND_FROM_EMAIL`, `HANDOFF_RECIPIENT` defaults
- Subject line format
- Body copy

## `public/embed.js`

Vanilla JS embed widget. The pill bubble + iframe loader.

**Per client:**
- `TEAL` and `BLACK` constants (brand colors)
- SVG icon inside `bubble.innerHTML`
- Label text inside `bubbleLabel.innerHTML`
- Bottom position (mobile and desktop)
- Optional: pill border radius, padding, label font size

## `public/logo.png`, `public/logo-dark.png`, `public/logo-light.png`, `public/favicon.png`

Brand assets. Replace with the brand's logo files. Keep the same paths so code doesn't change.

## `corpus/*.md`

Every file gets rewritten with the brand's content. File names stay the same so the loader picks them up:

- `_README.md` — operator notes, NOT loaded into prompt
- `about-us.md` — who the brand is
- `chatbot-rules.md` — locked voice/tone/language rules for this brand
- `company.md` — founder, location, contact, mission
- `data-privacy-compliance.md` — compliance posture
- `faqs.md` — knowledge stash (not a script)
- `features-and-benefits.md` — F/B/V triads per product
- `home-page.md` — optional; the brand's homepage copy
- `pricing.md` — pricing or "contact us" framing
- `positioning.md` — market category, alternatives, unique attributes
- `privacy-policy.md` — optional; published policy text
- `process.md` — engagement steps
- `products.md` — concise product list

## `supabase/migrations/*.sql`

Migrations applied by hand. The chatbot needs the two original migrations:

- `20260430000001_initial_chatbot_schema.sql` — tenants, conversations, messages, leads, bookings, handoffs
- `20260509000001_chatbot_v1_features.sql` — anonymization columns + indexes

**Per client:** no code changes. After running them in the Supabase SQL editor, insert a `tenants` row with the brand's slug.

## `vercel.json`

Cron schedule.

**Per client:** adjust schedule cadence if needed. Keep `/api/cron/anonymize` for privacy compliance.

## `.env.local.example`

Template env file showing every variable the chatbot needs (with blank values).

**Per client:** copy to `.env.local` and fill in. **Never commit `.env.local`** — it's gitignored.

---

# Dashboard files

## `app/admin/layout.tsx`

The admin shell. Persistent header (logo, nav, theme toggle, command bar), main content slot, footer.

**Per client:**
- Logo path (typically same as chatbot)
- `NAV_LINKS` array — add/remove entries
- Footer brand strip text

## `app/admin/page.tsx`

The Insights home page. Server component that pulls counts + top-N + charts in parallel and renders the dashboard.

**Per client:** typically no changes. The page is read-only and works for any brand whose chatbot writes to the standard schema.

## `app/admin/conversations/page.tsx`

Filterable conversation list. URL-driven state via `searchParams`.

**Per client:** no changes.

## `app/admin/conversations/[id]/page.tsx`

Single conversation detail. Predates the dashboard's theme system, so uses hardcoded dark Tailwind classes.

**Per client:** no functional changes. If you want light theme support, refactor with theme variables (15-min job).

## `app/admin/leads/page.tsx`

Lead list with CSV export.

**Per client:** no changes.

## `app/admin/bookings/page.tsx`

Booking list.

**Per client:** no changes.

## `app/admin/reports/page.tsx`

Report list + Generate Report dropdown.

**Per client:** no changes.

## `app/admin/reports/GenerateReportButton.tsx`

Client component for the generate-with-range dropdown.

**Per client:** no changes.

## `app/admin/reports/[id]/page.tsx`

Single report detail. Uses `StatusPoller` while running, `ReportViewer` when complete.

**Per client:** no changes.

## `app/admin/query/page.tsx`

The Ask page (chart builder). Empty state with examples when no `q` param; renders `<QueryRunner>` when `q` is set.

**Per client:** update the example prompts in the empty state to match the brand's vocabulary.

## `app/admin/query/QueryRunner.tsx`

Client component that posts to `/api/admin/insights/chart` and renders `<ChartResultView>`.

**Per client:** no changes.

## `app/admin/guide/page.tsx`

The user guide. Static sections with anchors. Renders `<GuideAsker>` above when `q` param is set.

**Per client:** rewrite the static sections to use the brand's vocabulary and feature set.

## `app/admin/guide/GuideAsker.tsx`

Client component that posts to `/api/admin/help/ask` and renders the AI answer card.

**Per client:** no changes.

## `app/admin/components/AdminCommandBar.tsx`

The natural-language command bar at the top of every admin page. Detects help/chart intent, falls through to the Haiku classifier, handles voice input.

**Per client:**
- Placeholder text
- Help-intent regex if the brand uses different vocabulary
- Chart-intent regex if you support fewer/more chart types

## `app/admin/components/ChartResultView.tsx`

Renders chart + breakdown for the Ask page. Handles pie, donut, bar, line. Includes a Print-to-PDF button.

**Per client:** colors come from CSS variables, so brand swap is automatic. No code changes unless you want to add a new chart type.

## `app/admin/components/ChartTile.tsx`

Reusable chart wrapper for the Insights home page. Exports `VolumeLine`, `PagesBar`, `FunnelPie`.

**Per client:** no changes.

## `app/admin/components/EmptyState.tsx`

Empty-state primitive. Title, description, optional action.

**Per client:** no changes.

## `app/admin/components/MetricTile.tsx`

Clickable metric card. Label + value + hint + optional link.

**Per client:** no changes.

## `app/admin/components/RangePicker.tsx`

Today / This week / Last week / This month / Last 7d / Last 30d button row.

**Per client:** add or remove range tokens if the brand has different time horizons.

## `app/admin/components/ReportViewer.tsx`

Full report rendering with stats grid, summary, top questions, top unanswered, page engagement table, suggested action cards, sentiment. Includes DOCX/CSV/Print-to-PDF buttons.

**Per client:** no changes.

## `app/admin/components/SectionCard.tsx`

Bordered card primitive with title + subtitle + action slot + body.

**Per client:** no changes.

## `app/admin/components/StatusPoller.tsx`

Polls report generation status every 3.5s, calls `router.refresh()` when complete.

**Per client:** no changes.

## `app/admin/components/ThemeToggle.tsx`

Dark / light toggle. Persists to `localStorage`.

**Per client:** no changes.

## `app/api/admin/insights/generate/route.ts`

POST kicks off async report generation. Inserts pending row, calls `after()` to run Sonnet pass in the background.

**Per client:** no changes.

## `app/api/admin/insights/[id]/status/route.ts`

GET polls report status.

**Per client:** no changes.

## `app/api/admin/insights/command/route.ts`

POST runs the Haiku command classifier. Audit-logged to `ai_query_log`.

**Per client:** no changes.

## `app/api/admin/insights/chart/route.ts`

POST orchestrates: classify → run recipe → narrate. Audit-logged.

**Per client:** no changes.

## `app/api/admin/export/conversations/route.ts`

CSV stream of filtered conversations.

**Per client:** no changes.

## `app/api/admin/export/leads/route.ts`

CSV stream of leads.

**Per client:** no changes.

## `app/api/admin/export/report/[id]/docx/route.ts`

DOCX stream of a generated report.

**Per client:** no changes.

## `app/api/admin/export/report/[id]/csv/route.ts`

Workbook-style CSV of a generated report with section dividers.

**Per client:** no changes.

## `app/api/admin/help/ask/route.ts`

POST routes a help question to Sonnet with the dashboard guide as system context.

**Per client:** update the `GUIDE_CONTEXT` constant inside `lib/insights/help-answer.ts` if the dashboard's feature surface differs.

## `app/api/cron/weekly-insights/route.ts`

GET cron entry point. Generates a `weekly` report over `lastWeek()` range.

**Per client:** adjust the range function (`lastWeek` → `last30Days`?) if the cadence differs.

## `lib/insights/queries.ts`

The safe SQL query primitives.

**Per client:** add new primitives if the brand has additional dimensions you want chartable.

## `lib/insights/dates.ts`

Monday-Sunday week helpers + `parseRange` token resolver.

**Per client:** flip Mon-Sun ↔ Sun-Sat if needed.

## `lib/insights/report-generator.ts`

The Sonnet-driven structured report pipeline.

**Per client:** update the system prompt with brand-specific phrasing. The structure (summary / top_questions / top_unanswered / top_pages / suggested_actions / sentiment) stays.

## `lib/insights/command-classifier.ts`

Haiku-backed command bar intent classifier.

**Per client:** typically no changes. Update intent enumeration only if you add new dashboard features.

## `lib/insights/chart-recipes.ts`

10 deterministic chart data fetchers.

**Per client:** add or remove recipes. Each recipe is ~30 lines.

## `lib/insights/chart-classifier.ts`

Haiku-backed chart request classifier.

**Per client:** update recipe list in the system prompt to match what you exposed in `chart-recipes.ts`.

## `lib/insights/chart-narrator.ts`

Sonnet-backed breakdown generator. Server-side double-checks segment percentages.

**Per client:** typically no changes.

## `lib/insights/help-answer.ts`

Sonnet-backed help Q&A. System prompt contains the full dashboard guide as context.

**Per client:** update `GUIDE_CONTEXT` to match this brand's dashboard surface.

## `lib/insights/exporters.ts`

CSV writer + DOCX builder.

**Per client:** typically no changes. Update the DOCX color tokens (priority badges, headings) if the brand has specific style guides.

## `lib/insights/theme.ts`

Theme init script for the `<head>`.

**Per client:** update `THEME_STORAGE_KEY` if you want a brand-specific localStorage key.

## `lib/insights/types.ts`

Shared TypeScript types.

**Per client:** typically no changes.

## `supabase/migrations/20260606000001_insights_reports.sql`

The `reports` + `ai_query_log` migration.

**Per client:** run as-is in the brand's Supabase SQL editor.

## `vercel.json`

Cron schedule (now also includes weekly-insights).

**Per client:** keep both cron entries (anonymize + weekly-insights). Adjust times if needed.

---

## Environment variables reference

| Variable | Required by | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | chatbot + dashboard | Anthropic API key |
| `SUPABASE_URL` | chatbot + dashboard | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | chatbot + dashboard | Service-role key — server only |
| `RESEND_API_KEY` | chatbot | Resend API key |
| `RESEND_FROM_EMAIL` | chatbot | Verified sending address |
| `HANDOFF_RECIPIENT` | chatbot | Where booking + lead emails go |
| `CALCOM_WEBHOOK_SECRET` | chatbot | HMAC secret for Cal.com webhook |
| `NEXT_PUBLIC_SITE_URL` | chatbot | Brand chatbot URL (e.g., `https://chat.brand.com`) |
| `CRON_SECRET` | dashboard (optional) | Bearer auth for the weekly cron route |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | not currently used | Reserved for any future browser-side Supabase reads |

---

## Common customizations cheat sheet

### Change the brand accent color
Update `--admin-accent` in `globals.css` (light + dark themes). Update teal references in `Chat.tsx` (e.g., `text-[#1ae0cb]` → `text-[var(--admin-accent)]` or a brand var). Update `TEAL` constant in `public/embed.js`.

### Change the chatbot greeting
`lib/greetings.ts` → `DEFAULT_GREETING.text` and `DEFAULT_CHIPS`.

### Change the pricing answer
`lib/system-prompt.ts` → the "Pricing template" section inside `BEHAVIOR_RULES`. Also `corpus/pricing.md`. Also `corpus/chatbot-rules.md` pricing rule.

### Add a new chart recipe
1. Add the function in `lib/insights/chart-recipes.ts`
2. Add the recipe name to the union `RecipeName`
3. Add a case in `runRecipe`
4. Update the chart classifier system prompt in `lib/insights/chart-classifier.ts` to mention the new recipe

### Add SMS hot-lead notification
1. New env vars: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM`, `HOT_LEAD_RECIPIENT_PHONE`
2. New file `lib/sms-notify.ts`
3. Hook into `persistAndEmailChatLead` in `app/api/chat/route.ts` to fire SMS when the lead's qualification matches a "hot" pattern
4. Optional: add a `hot_lead_flagged_at` column to `conversations`

### Wire a CRM
1. New `lib/crm/<provider>.ts` adapter
2. Hook into the same lead-capture point
3. Map fields explicitly (don't blindly forward `raw_payload`)

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `/admin/reports` errors with `relation does not exist` | Migration not applied | Paste `supabase/migrations/20260606000001_insights_reports.sql` into Supabase SQL editor |
| Dashboard shows zeros across the board | No chatbot data yet | Wait for traffic or seed dummy rows |
| Theme toggle does nothing | Browser cached old CSS | Hard-reload (Ctrl + Shift + R) |
| `/admin` returns "Tenant not found" | No `tenants` row | Insert `{ slug: 'brand-slug', name: 'Brand Name' }` into `tenants` |
| Cal.com webhook returns 401 | `CALCOM_WEBHOOK_SECRET` mismatch | Verify env value matches Cal.com webhook settings |
| Resend emails fail with "domain not verified" | Sending domain not verified in Resend | Verify the brand domain at resend.com/domains |
| Chatbot says "I'm having trouble right now" | Anthropic API call failed | Check `ANTHROPIC_API_KEY` and Vercel runtime logs |
| Visitor sees `<<<SUBMIT_LEAD>>>...` in chat | Model emitted marker mid-response instead of last line | Tighten the system prompt rule about marker placement |
| Generated report fails with "JSON parse failed" | Sonnet returned non-JSON | Check `lib/anthropic.ts` `parseClaudeJSON` is being called; check fallback in `report-generator.ts` |
| Mic button doesn't appear | Browser doesn't support Web Speech API | Expected on Firefox; show typed input only |

---

## When you're stuck

Read SESSIONS.md. Every load-bearing decision and edge case in this codebase is documented there. If the answer isn't in SESSIONS, it's in one of the two scaffold reference docs:
- `OUTPUT-CHATBOT-SCAFFOLD-REFERENCE.md`
- `OUTPUT-CHATBOT-DASHBOARD-SCAFFOLD-REFERENCE.md`

If it's not in any of those, ask the next Claude Code session and document the answer back into SESSIONS so the third session inherits it.

output.systems
