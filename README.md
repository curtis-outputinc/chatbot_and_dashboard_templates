# Output Systems — Chatbot + Dashboard Templates

Architectural blueprints for spinning up the Output Systems chatbot and admin insights dashboard for any new client. Mirrored from the live build at `output-systems-website-chatbot` and turned into reusable reference docs.

## What's here

Three documents. Read them in this order.

### 1. `OUTPUT-CHATBOT-SCAFFOLD-REFERENCE.md`

The chatbot half (Part 1). Streaming concierge, Supabase persistence, Cal.com handoff, embed widget, lead-capture marker, corpus-grounded system prompt, the works.

Eighteen numbered sections covering:
- What the chatbot does
- Stack (Next 16, React 19, Tailwind 4, Supabase, Anthropic SDK, Resend)
- Project layout
- Environment variables
- Supabase schema (tenants, conversations, messages, leads, bookings, handoffs)
- Streaming chat API pattern
- System prompt structure
- Corpus loader and folder convention
- Filters (pre + post-flight)
- Greetings + chips
- Rate limiting
- Cal.com webhook + warm-context handoff email
- Chat-captured lead email + `SUBMIT_LEAD` marker pattern
- Embed widget
- Chat UI
- 15-step "customizing for a new client" checklist
- Things that bit us
- Future features to wire (SMS hot-lead, CRM, Slack, multilingual, voice output, knowledge admin UI, A/B testing, inline product browser)

### 2. `OUTPUT-CHATBOT-DASHBOARD-SCAFFOLD-REFERENCE.md`

The dashboard half (Part 2). Internal admin insights surface that reads the chatbot's Supabase tables and writes AI-generated reports.

Nineteen numbered sections covering:
- What the dashboard does
- Stack additions (recharts + docx)
- Project layout (`/app/admin`, `/api/admin`, `/lib/insights`)
- Dependency on the chatbot
- Theme system (dark/light)
- Admin layout shell + persistent command bar
- Query primitives (safe SQL layer)
- Date helpers (Monday-Sunday weeks)
- AI report generator (Sonnet)
- Command bar classifier (Haiku)
- Chart recipes + classifier + narrator
- Help AI (Sonnet, with full dashboard guide as system context)
- Export endpoints (CSV + DOCX + print-to-PDF)
- Schema additions (reports, ai_query_log)
- Vercel cron weekly insights
- 10-step "customizing for a new client" checklist
- Things that bit us
- Future features to wire (native PDF, XLSX, multi-tenant + Clerk, real-time updates, custom dashboards, cohort analysis, sentiment over time, A/B testing, per-page heatmap)

### 3. `OUTPUT-SCAFFOLD-USER-GUIDE.md`

Per-client onboarding checklist and a file-by-file walkthrough of every source file in both scaffolds. For each file: path, purpose, what to change per client.

Includes:
- Per-client onboarding checklist (the short version)
- File-by-file (chatbot side): ~25 files
- File-by-file (dashboard side): ~35 files
- Environment variables reference table
- Common customizations cheat sheet
- Troubleshooting matrix

## How to use these for a new client

1. Make a new GitHub repo for the client (copy the live build's structure or fork from a template).
2. Hand a fresh Claude Code session the three scaffold docs.
3. Tell the session which parts to implement ("Part 1 only" for chatbot-only, both parts for the full product).
4. Give the session the client's brand context (about us, positioning, pricing, products, voice rules).
5. Walk through the per-client onboarding checklist in the user guide.
6. Ship.

## Updating these templates

When the live `output-systems-website-chatbot` build gains a new feature that should be ported into the template, update the corresponding section in the relevant scaffold doc and the file-by-file walkthrough in the user guide. Commit and push.

These templates are intentionally **not source code**. They are documentation. The agent implementing for a new client lifts patterns and writes new code from scratch using these docs as the blueprint.
