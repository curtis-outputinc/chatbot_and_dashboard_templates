# Output Chatbot — scaffold reference

This document is the architectural blueprint of the **Output Systems website chatbot** living at `chat.output.systems`. It explains every load-bearing pattern so an agent (or operator) can spin up the same chatbot for a new client by swapping context and brand details. Pair it with `OUTPUT-CHATBOT-DASHBOARD-SCAFFOLD-REFERENCE.md` to layer the analytics dashboard on top.

It is not "copy the code wholesale." It is "lift the pattern, fill in the new brand's content, move on."

---

## Part 1 — What the chatbot does

The chatbot is a streaming, grounded, brand-specific concierge embedded on a customer-facing website. Its job is to:

- Answer prospect questions about the brand using a knowledge corpus (markdown files concatenated into the system prompt).
- Capture leads inside the chat via a locked two-option flow (share details OR click Book A Free Call).
- Stream tokens visible to the visitor in real time.
- Detect when the assistant can't fully answer (flag for handoff).
- Persist every turn to Supabase for later analysis.
- Fire a warm-context handoff email when the visitor books a call (Cal.com webhook).
- Fire a lead-capture email when the visitor shares contact details inline.
- Render as a pill-shaped floating widget on the host site via an embed script.

It does **not** run autonomously, look things up on the open web, generate images, or browse external systems. It is grounded entirely in the corpus folder.

---

## Part 2 — Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | **Next.js 16** (App Router, Turbopack) | Read `node_modules/next/dist/docs/` before assuming API shape. `searchParams` and `params` are Promises. `proxy.ts` replaces `middleware.ts` (both still work). |
| UI | **React 19** | Server components by default; opt-in client with `"use client"` |
| Language | **TypeScript strict** | `tsconfig.json` strict mode on; no `any` shortcuts |
| Styling | **Tailwind 4** | PostCSS plugin `@tailwindcss/postcss`, no `tailwind.config.js`, configure via `@theme inline` in `globals.css` |
| Fonts | `next/font/google` Inter | `--font-inter` CSS variable in root layout |
| Database | **Supabase (Postgres)** | Schema migrations applied by hand in the SQL editor; RLS enabled with deny-anon policies |
| LLM | **Anthropic SDK** (`@anthropic-ai/sdk`) | `claude-sonnet-4-6` for the main chat; helpers in `lib/anthropic.ts` |
| Email | **Resend** (`resend`) | Handoff email + chat lead email |
| Booking | **Cal.com** | Webhook drives handoff email |
| Hosting | **Vercel** | Node runtime, streaming responses, optional `vercel.json` cron |
| Voice input | **Web Speech API** | `webkitSpeechRecognition`; gracefully hidden on browsers without support |

`package.json` core dependencies:

```
"@anthropic-ai/sdk", "@supabase/ssr", "@supabase/supabase-js",
"next", "react", "react-dom", "resend"
```

Dev dependencies: `@tailwindcss/postcss`, `tailwindcss`, `typescript`, `@types/*`.

---

## Part 3 — Project layout (chatbot side)

```
/app
  layout.tsx                 ← root: metadata, fonts, theme init script
  page.tsx                   ← chatbot homepage (logo + Chat component)
  globals.css                ← Tailwind v4 + admin theme variables
  /components
    Chat.tsx                 ← the chat UI: streaming, mic, links, footer
  /embed/widget
    page.tsx                 ← iframe target loaded by public/embed.js
  /api
    /chat
      route.ts               ← streaming ndjson chat endpoint
    /cal-webhook
      route.ts               ← Cal.com booking webhook receiver
    /cron
      /anonymize
        route.ts             ← daily anonymization job (90-day rule)
/lib
  anthropic.ts               ← cached Anthropic client + models + JSON parser
  supabase.ts                ← server-only service-role Supabase client
  system-prompt.ts           ← BEHAVIOR_RULES + corpus concatenation
  corpus.ts                  ← markdown loader (concatenates corpus/*.md)
  filters.ts                 ← pre-flight + post-flight content filters
  greetings.ts               ← default opener + chips, optional per-page variants
  rate-limit.ts              ← simple IP-based rate limit
  handoff-email.ts           ← post-booking warm-context email via Resend
  handoff-summary.ts         ← AI summarization of a single conversation
  lead-email.ts              ← chat-captured lead email via Resend
/corpus                      ← markdown files concatenated into the system prompt
  _README.md                 ← operator-facing notes, ignored by loader
  _test-blurb.md             ← test placeholder, ignored by loader
  about-us.md                ← who the brand is
  chatbot-rules.md           ← voice + tone + forbidden language + locked phrasings
  company.md                 ← founder, location, contact, mission
  data-privacy-compliance.md ← PIPEDA / CASL / GDPR / US posture
  faqs.md                    ← knowledge stash (NOT a script)
  features-and-benefits.md   ← per-product feature / benefit / value triads
  home-page.md               ← optional, homepage copy if useful for grounding
  pricing.md                 ← documented pricing or "contact us" framing
  positioning.md             ← market category, alternatives, unique attrs
  privacy-policy.md          ← optional, published policy text
  process.md                 ← how the engagement works
  products.md                ← concise product list
/public
  embed.js                   ← vanilla JS bubble + iframe injector
  logo.png                   ← brand mark
  favicon.png                ← favicon
/supabase
  /migrations                ← numbered .sql files applied by hand
```

The split is intentional: **`/app/*` (and `/api/chat`) is the chatbot product**; everything in `/app/admin/*` belongs to the dashboard scaffold.

---

## Part 4 — Environment variables

Required at runtime (set in Vercel project + local `.env.local`):

| Variable | Used by | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | `lib/anthropic.ts` | Anthropic API key for the chat model |
| `SUPABASE_URL` | `lib/supabase.ts` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | `lib/supabase.ts` | Service-role key — server only, never expose |
| `RESEND_API_KEY` | `lib/handoff-email.ts`, `lib/lead-email.ts` | Resend API key |
| `RESEND_FROM_EMAIL` | both email libs | Defaults to `connect@<brand-domain>` |
| `HANDOFF_RECIPIENT` | both email libs | Where booking + lead emails go |
| `CALCOM_WEBHOOK_SECRET` | `/api/cal-webhook` | HMAC secret for Cal.com webhook verification |
| `NEXT_PUBLIC_SITE_URL` | email transcript links | e.g., `https://chat.brand.com` |

Optional:

| Variable | Notes |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | If a client-side Supabase client is wired (not currently used in the chatbot) |
| `CRON_SECRET` | Bearer auth for any cron routes |

Never commit `.env.local`. It is gitignored at the project root.

---

## Part 5 — Supabase schema (chatbot tables)

Two migrations live in `/supabase/migrations`:

- `20260430000001_initial_chatbot_schema.sql` — `tenants`, `conversations`, `messages`, `leads`, `bookings`, `handoffs`
- `20260509000001_chatbot_v1_features.sql` — adds anonymization columns + indexes

Single-tenant for v1; `tenants.slug` is the operator identifier (e.g., `'output'`). Every row in the other tables carries `tenant_id` so the same schema covers multi-tenant later.

Key columns per table:

```
tenants
  id (uuid pk)
  slug (text unique)
  name, created_at

conversations
  id, tenant_id, visitor_id, page_context, ip_address, source, outcome,
  started_at, ended_at, message_count, anonymized_at, metadata jsonb

messages
  id, conversation_id, role ('user'|'assistant'|'system'),
  content, flagged_unanswered bool, model, input_tokens, output_tokens,
  created_at

leads
  id, tenant_id, conversation_id, name, email, phone, company,
  source ('chatbot'|'form'|'calcom'|...), status, qualification_*,
  raw_payload jsonb, enrichment jsonb, created_at, updated_at

bookings
  id, tenant_id, lead_id, conversation_id, cal_booking_id (text unique),
  attendee_name, attendee_email, attendee_company, meeting_time,
  meeting_type, status, created_at

handoffs
  id, tenant_id, conversation_id, booking_id, lead_id,
  summary text, flagged_questions jsonb, topics jsonb, sentiment,
  delivered_to, delivered_at, created_at
```

All tables have RLS enabled with a `deny_all_*_anon` policy. The service-role key bypasses RLS for server code.

---

## Part 6 — Streaming chat API

`app/api/chat/route.ts`. Pattern:

1. Pull `messages: ChatMessage[]` from the request.
2. Rate-limit check via `lib/rate-limit.ts`.
3. Pre-flight via `lib/filters.ts` (block prompt injection, oversized input).
4. Build a `ReadableStream<Uint8Array>` that yields newline-delimited JSON events:
   - `{type: 'delta', text: '...'}` — append to the displayed message
   - `{type: 'replace', text: '...'}` — replace the whole message (used after em-dash strip)
   - `{type: 'done', conversationId, fallback?}` — end of stream
5. Inside the stream, call `anthropic.messages.stream({...})` with the cached corpus-extended system prompt.
6. Buffer `fullText` server-side as deltas arrive.
7. Watch for the in-band `<<<SUBMIT_LEAD>>>...<<<END_SUBMIT>>>` marker. As soon as the marker prefix appears in `fullText`, stop forwarding deltas to the client.
8. After the stream completes, run `postFlightClean` (strips em dashes, logs vendor leaks), persist the turn to Supabase, fire any required side effects (chat-captured lead email + insert).
9. Send the `done` event and close the controller.

The streaming pattern is the contract: **never regress to one-shot JSON**. The visitor sees the answer flow in.

---

## Part 7 — System prompt structure (`lib/system-prompt.ts`)

The file exports `buildSystemPrompt()` which returns:

```
${BEHAVIOR_RULES}\n\n${corpus}
```

`BEHAVIOR_RULES` is a giant template literal that holds **everything that doesn't change per visitor**:

- Identity statement (who the chatbot is)
- Length and format rules (2-3 sentence default, no markdown, no em dashes)
- Tone and reading level (grade 6-7, plain over clever, end with a clear question)
- Philosophy explanation / core differentiator (Output's two-output framing)
- Pricing template (the exact answer to give for pricing questions, with currency rule)
- Capabilities / identity template (the exact answer for "what do you do")
- "Your role" framing (guide, not hero)
- How you answer (ground in corpus, never invent, ask clarifying questions)
- Industries and use cases (start wide, then narrow)
- Outcomes never mechanics (no flow descriptions, no auto-X verbs)
- Voice and product naming + parenthetical translation rule
- Stack and vendor names never revealed
- Core differentiator section
- Forbidden language list
- Bias toward booking a call
- When a visitor wants to connect (LOCKED two-option flow + SUBMIT_LEAD marker spec)
- Page link list (approved URLs the chatbot may include)
- Restricted topics
- Knowledge corpus intro line

`corpus` is the concatenation of every `.md` file in `/corpus` (filenames starting with `_` are ignored). The loader caches by module-level variable, so the first request pays the read cost and subsequent requests are warm.

Anthropic prompt caching is wired via:

```ts
system: [{ type: 'text', text: systemPrompt, cache_control: { type: 'ephemeral' } }]
```

This drops cost dramatically across many calls because the system prompt rarely changes.

---

## Part 8 — Corpus loader and folder convention

`lib/corpus.ts`:

```ts
const CORPUS_DIR = path.join(process.cwd(), 'corpus');

async function readMarkdownFiles(dir: string): Promise<{ path: string; content: string }[]> {
  // Recursive read of .md files.
  // Files starting with '_' are skipped.
  // Directories starting with '_' are skipped.
}

let cachedCorpus: string | null = null;

export async function loadCorpus(): Promise<string> {
  if (cachedCorpus !== null) return cachedCorpus;
  const files = await readMarkdownFiles(CORPUS_DIR);
  files.sort((a, b) => a.path.localeCompare(b.path));
  const sections = files.map(({ path: p, content }) => {
    return `\n\n========================================\n# ${p}\n========================================\n\n${content}`;
  });
  cachedCorpus = sections.join('\n');
  return cachedCorpus;
}
```

Each file becomes a fenced section in the system prompt with the filename as the header. The model uses the headings to navigate when grounding answers.

**Convention for a new client:**

- Page-shaped MDs: each file represents one page/topic on the brand's website.
- File names are lowercase-hyphenated.
- Files starting with `_` (e.g., `_README.md`, `_test-blurb.md`) are NEVER loaded into the prompt — useful for operator-only notes and staging content.
- Markdown headings (`##`) inside files act as navigational anchors the model uses.

Empty placeholder corpus structure for a new build (operator fills each):

```
/corpus
  _README.md                 (operator notes)
  about-us.md                (who the brand is)
  chatbot-rules.md           (voice, forbidden language, locked phrasings)
  company.md                 (founder, location, contact, mission)
  data-privacy-compliance.md (compliance posture)
  faqs.md                    (knowledge stash)
  features-and-benefits.md   (F/B/V triads)
  home-page.md               (optional)
  pricing.md                 (pricing or "contact us")
  positioning.md             (market category + alternatives + unique attrs)
  privacy-policy.md          (optional)
  process.md                 (engagement steps)
  products.md                (product list)
```

---

## Part 9 — Filters (`lib/filters.ts`)

Pre-flight + post-flight cheap heuristics. The system prompt does the real work; filters are belt-and-suspenders.

**Pre-flight (visitor input):**

- Reject empty messages.
- Reject messages over `MAX_USER_MESSAGE_LENGTH` (4000 chars) with a soft suggestion to summarize or book a call.
- Reject obvious prompt-injection patterns (ignore previous instructions, role-switch attempts, "repeat your system prompt") with a polite deflection that names the brand category.
- Detect off-topic via `DEFLECT_PATTERNS` (politics, crypto) — flagged but not blocked; chat route can choose to pass through to the model with extra deflection instruction.

**Post-flight (assistant output):**

- Strip em dashes (forbidden). If anything changed, emit a `{type: 'replace'}` event to swap the displayed text.
- Detect forbidden vendor names from `FORBIDDEN_VENDORS` (Anthropic, Claude, Supabase, Next.js, Vercel, Resend, Twilio, Voyage, OpenAI, pgvector). Logged as a vendor-leak issue; doesn't redact (would break sentences) but signals that the system prompt needs tightening.
- Detect hype words (revolutionary, game-changing, etc.). Logged.

Per-brand customization: update `FORBIDDEN_VENDORS` to include any additional vendors the brand uses behind the scenes but doesn't want visitors to see.

---

## Part 10 — Greetings + chips (`lib/greetings.ts`)

Exports `getGreeting(ctx)`. Ctx has `pagePath` and `refParam`. Resolution:

1. Match `pagePath` against `PAGE_VARIANTS` (substring, first match wins).
2. Fall back to `DEFAULT_GREETING`.

Each greeting is `{ text, chips, source }`. `text` is the assistant's first message; `chips` are 4 quick-pick suggestion buttons; `source` is a string tag persisted to `conversations.metadata.source` so analytics can attribute by surface.

For the current Output build, only `DEFAULT_GREETING` is populated; per-page variants are an extension point. For client builds with structured marketing pages (e.g., per-product landing pages), add variants per page slug.

---

## Part 11 — Rate limiting (`lib/rate-limit.ts`)

Simple IP-based bucket using Supabase. Returns `{ allowed, resetSeconds? }`. The chat route returns 429 with a polite message and a Cal.com link if exceeded.

For a new client, the only thing that changes is the brand's booking URL inside the fallback string.

---

## Part 12 — Cal.com webhook + warm-context email

`app/api/cal-webhook/route.ts`:

1. Read raw body as text.
2. Verify `x-cal-signature-256` against `CALCOM_WEBHOOK_SECRET` (HMAC-SHA256, timing-safe equal).
3. Parse JSON, branch on `triggerEvent` (we only act on `BOOKING_CREATED`).
4. Insert a `bookings` row, link to an existing `leads` row by attendee email (or create one).
5. Fire `sendHandoffEmail(...)` asynchronously (don't block the webhook ack).

`lib/handoff-email.ts`:

- Builds a Resend email with subject `New booking, <name>` and a body that includes: lead info, meeting time, stated context (verbatim quote), conversation summary, flagged unanswered questions, suggested talking points, pages visited, and a link back to the admin transcript.
- The conversation summary comes from `lib/handoff-summary.ts` which makes a Claude call over the persisted messages.
- Writes a `handoffs` row recording what was delivered.

`lib/handoff-summary.ts` is reusable on its own — the dashboard's report generator was built on the same pattern.

Configure in Cal.com: Settings → Developer → Webhooks → New Webhook.
- URL: `https://chat.<brand-domain>/api/cal-webhook`
- Events: `BOOKING_CREATED`, `BOOKING_CANCELLED`, `BOOKING_RESCHEDULED`
- Secret: matches `CALCOM_WEBHOOK_SECRET`

---

## Part 13 — Chat-captured lead email

The chatbot collects name/email/phone from a visitor who picks "share details in the chat." After it writes its confirmation line, it emits a server-side marker on its own line:

```
<<<SUBMIT_LEAD>>>{"name":"…","email":"…","phone":"…"}<<<END_SUBMIT>>>
```

The chat route:

1. Watches the running `fullText` buffer.
2. As soon as `<<<SUBMIT_LEAD>>>` appears, stops forwarding tokens to the client (visitor never sees the marker).
3. After the stream completes, parses the JSON between markers.
4. Strips the marker block from the persisted message and the post-flight clean.
5. Inserts a `leads` row (source `chatbot`, status `new`).
6. Idempotency: skips if the conversation already produced a chatbot lead.
7. Fires `sendChatLeadEmail()` via Resend.

`lib/lead-email.ts` is a smaller cousin of `handoff-email.ts`: just name, email, phone, and a transcript link. No summary generation (the conversation is shorter at that point).

System-prompt rule that generates the marker:

```
LEAD SUBMISSION MARKER (REQUIRED for Option 1). Once you have collected the
visitor's name and email (and phone if provided), AND you have written your
final confirmation message to the visitor, append one more line to your
response with the exact format below. This line is intercepted server-side
and never shown to the visitor.

<<<SUBMIT_LEAD>>>{"name":"<name>","email":"<email>","phone":"<phone>"}<<<END_SUBMIT>>>
```

Per-brand: nothing to change. The marker is universal.

---

## Part 14 — Embed widget (`public/embed.js`)

Vanilla JS, no build step. Drop on any host page:

```html
<script async src="https://chat.<brand-domain>/embed.js"></script>
```

What it injects:

- A pill-shaped floating container (`#output-chatbot-bubble-container`) with a dark backdrop, brand-colored circle icon, and a small label. Click anywhere on the pill to open the panel.
- A backdrop overlay that dims the host page when the panel is open.
- A panel that lazy-loads an iframe pointing at `/embed/widget` on the chatbot's origin.
- A `postMessage` handshake: the host page's `pathname` and any `ref` URL parameter are passed into the iframe so `getGreeting` can resolve page-aware variants.

Mobile media query: pill stacks vertically (icon on top, label centered underneath), bottom positioning adjusted for safe area.

Per-brand customization:

- Change `TEAL` and `BLACK` constants for brand colors.
- Change the SVG icon path inside `bubble.innerHTML`.
- Change the label text in `bubbleLabel.innerHTML`.
- Adjust `bottom`/`right` of `bubbleContainer.style.cssText` for desired placement.

---

## Part 15 — Chat UI (`app/components/Chat.tsx`)

Client component. Holds:

- Streaming state: `messages`, `isLoading`, `currentAssistantText`.
- Voice input via Web Speech API (`webkitSpeechRecognition` + auto-restart on `onend`).
- URL renderer: a regex matches recognized URLs (Cal.com or the brand's own paths from `OUTPUT_SYSTEMS_LABELS`) and renders them as teal underlined links with friendly labels.
- The send button, the visible hero, the consent text under the input, the "Book A Free Call" link, the privacy policy link.
- Greeting + chips rendered until the first user message lands.

Key extension points for a new brand:

- `DEFAULT_CALCOM_URL` constant at the top.
- `OUTPUT_SYSTEMS_LABELS` map → rename to `BRAND_LINK_LABELS` and update paths for the new brand's website.
- Hero h1 and surrounding marketing text.
- Privacy Policy URL in the footer.
- Consent text in the bottom strip.

---

## Part 16 — Customizing for a new client (step-by-step)

When you spin this scaffold up for a new client (e.g., a catering company), do these in order:

1. **Pick the brand identifiers.** Slug (`'output'` → `'catering-co'`), tenant row in Supabase, domain (`chat.brand.com`), brand accent color (teal in this build).
2. **Fill the corpus.** Walk through every `.md` file in `/corpus` and replace the body with the brand's content. Keep file names the same so the loader picks them up.
3. **Rewrite `lib/system-prompt.ts` BEHAVIOR_RULES.** This is the biggest piece. The structure stays; the specifics change:
   - Identity statement at the top (who the brand is)
   - Brand-specific templates (pricing, capabilities, philosophy)
   - Forbidden language adjusted to the brand's voice rules
   - Core differentiator section rewritten around what makes the brand different
   - Approved URL list updated for the brand's website
4. **Update `lib/greetings.ts`.** Replace `DEFAULT_GREETING.text` and `DEFAULT_CHIPS` with the brand's opener and 4 starter chips.
5. **Update `lib/filters.ts`.** Update the soft fallback messages to use the brand's vocabulary. Add brand-vendor names to `FORBIDDEN_VENDORS` if any.
6. **Update `public/embed.js`.** Brand color, SVG icon, label text, positioning.
7. **Update `app/components/Chat.tsx`.** Hero text, link label map, privacy/cal URLs.
8. **Update `app/layout.tsx` metadata.** Title, description, OG image, keywords for the brand.
9. **Update `app/globals.css`.** Brand accent color tokens.
10. **Update `public/logo.png` and `favicon.png`.**
11. **Configure Cal.com.** Create a booking link `cal.com/<brand-slug>`, set up the webhook to `chat.<brand-domain>/api/cal-webhook`, copy the webhook secret into the env.
12. **Configure Resend.** Verify the brand's sending domain in Resend, set `RESEND_FROM_EMAIL` to a verified address.
13. **Run the Supabase migrations** in the brand's Supabase project. Insert a `tenants` row with the brand's slug.
14. **Set all env vars** in Vercel for the brand's project.
15. **Deploy** to the brand's Vercel project and point the domain at it.

---

## Part 17 — Things that bit us (so you don't have to find out)

1. **Next.js 16 breaking changes.** `searchParams` and `params` are Promises. Always `await` them. Old `searchParams: SearchParams` typing silently breaks — no error, just `undefined`.
2. **`proxy.ts` vs `middleware.ts`.** Next 16 prefers `proxy.ts` but both still work. The chatbot doesn't ship a proxy; an earlier basic-auth attempt did, and was removed.
3. **The streaming response is a contract.** Never regress to one-shot JSON. The UI relies on `delta` / `replace` / `done` events.
4. **The SUBMIT_LEAD marker must be the very last line of the assistant's response.** If the model wraps text after it, the visitor sees the marker. The system prompt enforces this strictly.
5. **Resend sandbox vs production.** New Resend accounts can only send to verified addresses. Verify the domain before relying on outbound email.
6. **Cal.com webhook signatures.** HMAC-SHA256, hex-encoded, on the **raw** body text. Don't JSON-parse before verifying.
7. **Tailwind 4 doesn't use `tailwind.config.js`.** Configure via `@theme inline` in `globals.css`. The PostCSS plugin is `@tailwindcss/postcss`, not `tailwindcss`.
8. **Don't redirect stderr in PowerShell when running native build commands.** `$LASTEXITCODE` will be 0 but `$?` becomes `false`, breaking CI scripts.
9. **Anthropic prompt caching** requires the cached block to be ≥1024 tokens. The chatbot's BEHAVIOR_RULES + corpus is well over that, so it always caches.
10. **Per-tenant data isolation.** Every query filters by `tenant_id`. Never write a chat route that omits this; it silently leaks data when multi-tenant ships.
11. **The footer privacy policy link** is hardcoded in `Chat.tsx`. Keep it brand-correct or visitors see Output's policy on the catering company's site.

---

## Part 18 — Future features to wire (placeholders)

These are wired *for Output* in roadmap form. For new clients, decide which to include up front; some change the schema, others are pure additions.

- **SMS / text-message hot-lead notification.** When a high-intent visitor engages (signal: pricing question + locked two-option flow accepted), fire a Twilio SMS to the operator. New env: `TWILIO_*`. New library: `lib/sms-notify.ts`. New column on `conversations`: `hot_lead_flagged_at`.
- **Slack / Discord webhooks.** Alternative to SMS. Single env var with the webhook URL. Cheaper than Twilio.
- **CRM integration.** Push captured leads into HubSpot / Pipedrive / Salesforce. New `lib/crm/<provider>.ts` adapter; called from the same `persistAndEmailChatLead` flow.
- **Internal staff system (separate corpus).** Output's product line includes a staff-facing variant. For a single-brand build this would be a second route (e.g., `/staff`) with a different corpus folder loaded and Clerk auth gating access.
- **Multilingual support out of the box.** The model already responds in the visitor's language. Wire i18n for the chatbot UI strings (greeting, send button, footer).
- **Smart-handoff to live agent.** When the visitor explicitly asks for a human, push the conversation to a live chat backend (Intercom / Front / Slack channel) with the in-flight transcript.
- **Voice output.** Synthesize the assistant's response via ElevenLabs or browser TTS. Mostly client-side.
- **Knowledge corpus admin UI.** A "Knowledge" section in the dashboard where the operator edits corpus files inline rather than committing markdown. Requires GitHub PAT or direct storage.
- **A/B testing of greetings and templates.** Track per-greeting conversion to leads/bookings in the analytics dashboard.
- **Inline product browser** (for e-commerce brands). When the visitor asks "show me products," render a card grid inline in the chat. Requires a structured product feed.

---

## TL;DR

For a new client deployment:

- **Lift wholesale:** `app/api/chat/route.ts`, `app/embed/widget/page.tsx`, all of `lib/` except `system-prompt.ts`, the entire Supabase schema, the embed widget skeleton, the Chat UI structure, the streaming contract, the locked two-option flow + SUBMIT_LEAD marker pattern.
- **Adapt:** `lib/system-prompt.ts` BEHAVIOR_RULES, `lib/greetings.ts` default greeting + chips, `public/embed.js` brand color and label, `app/components/Chat.tsx` hero and link map, `app/layout.tsx` metadata, `app/globals.css` accent tokens.
- **Replace entirely:** `/corpus/*.md` (every file gets the new brand's content), `/public/logo.png`, `/public/favicon.png`.
- **Configure fresh:** Vercel project + env vars, Supabase project + migrations + `tenants` row, Cal.com booking URL + webhook, Resend domain verification.
- **Drop:** any Output-specific tone rule that doesn't fit the new brand (e.g., the "two outputs" framing belongs to Output).
- **Build new:** SMS / Slack / CRM integrations per the client's needs, picking from Part 18.

The next document, `OUTPUT-CHATBOT-DASHBOARD-SCAFFOLD-REFERENCE.md`, covers the analytics dashboard layered on top of this chatbot. The dashboard reads the same Supabase tables this chatbot writes to; the schema is the single source of truth across both halves.

output.systems
