# Reconcilr — Build & Launch Plan

**App:** Reconcilr
**Tagline:** Stripe + Square + PayPal → bank reconciliation, no QuickBooks required.
**Target user:** SMB owners, bookkeepers, and founders handling $5K–$100K/month in payment-processor revenue who reconcile manually or pay for QuickBooks just to match deposits.
**Category on Product Hunt:** Developer Tools (9.2% top-5 rate — ~6x more efficient than Productivity)
**Date drafted:** December 26, 2026

---

## 1. Overview

### One-line pitch
Reconcilr connects Stripe, Square, and PayPal to bank deposits, automatically matching transactions and flagging discrepancies — no QuickBooks, no Xero, no spreadsheet hacks, no $52/month prerequisite.

### Target user
SMB owners and bookkeepers who:
- Process $5,000–$100,000/month through two or more payment processors
- Spend 2–10 hours/month manually matching processor transactions to bank deposits
- Don't want to pay for or learn a full accounting platform just to reconcile payments
- May or may not use QuickBooks/Xero (Reconcilr works either way)

### Category and Product Hunt positioning
- **Primary category tag:** Developer Tools (9.2% top-5 rate in 2026)
- **Secondary tag:** AI Agents (6.8% top-5 rate, 6x better than Productivity)
- **Positioning:** Delegation-first — "Your AI agent that reconciles payments across Stripe, Square, and PayPal to your bank — no accounting software required"
- The "delegation" framing outperforms "tool" framing per 2026 Product Hunt data

### Why this app can win
Evidence from source analysis:

| Signal | Detail |
|---|---|
| Integration gap is structural | 43% of burdened SMBs cite "tools that do not connect" as their biggest challenge (PYMNTS SMB Growth Monitor) |
| 94% of U.S. SMBs with physical locations use outside providers for at least one financial task; 73% use two or more | PYMNTS SMB Growth Monitor |
| Existing solutions require a prerequisite accounting subscription | MicroGaps Blog: "Spreadsheet tax or overpriced SaaS niches" |
| 63% of SMB tools lack an official MCP server or AI-agent connector | Incredible Open Research |
| ROI is self-evident | Manual reconciliation for a $50K/month business costs ~$1,200/month in founder/bookkeeper time; Reconcilr at $19/month = **63x ROI** |
| Developer Tools is the most efficient PH category | 9.2% top-5 rate, ~6x better than Productivity at 1.5% |
| Fintech is in a comeback cycle | First quarter above $10B since 2022; vertical AI for specific job functions is the next wave a16z/Sequoia are funding |
| Incumbent gap | QuickBooks/Xero have reconciliation features but require the full stack; no standalone, accounting-agnostic reconciler exists at this price point |
| Clear comment-generation hook | The manual-reconciliation pain is visceral — "I spent 6 hours matching Stripe deposits to my bank statement this month" is the kind of comment that drives algorithmic weight |

---

## 2. Build Plan

### Tech stack recommendation

| Layer | Choice | Rationale |
|---|---|---|
| **Frontend** | Next.js 14 (App Router) + Tailwind CSS + shadcn/ui | Fast iteration, great DX, polished default UI. shadcn gives professional components without a component library dependency. |
| **Backend** | Next.js API Routes (or separate Fastify service if scaling) | Keep it simple initially — monolith is fine for MVP. Move to separate service if background jobs grow. |
| **Database** | Supabase (PostgreSQL) | Managed Postgres with built-in auth, row-level security, and realtime. Eliminates infra management for a solo dev. |
| **Auth** | Supabase Auth (email + OAuth) | Built-in, handles magic links, session management. |
| **Hosting** | Vercel (frontend + API) + Supabase (database) | Zero-config deploy, edge functions, preview deploys per branch. |
| **Payment processor APIs** | Stripe REST API, Square Connect API, PayPal REST API v2 | All have mature, well-documented APIs with webhook support. |
| **Bank connection** | Plaid (US/CA) + direct CSV/OFX import fallback | Plaid covers 12,000+ US/CA institutions. CSV/OFX fallback handles banks without Plaid support and avoids per-connection fees for power users. |
| **Matching engine** | Custom TypeScript service running in API routes / background worker | Rule-based matching (amount, date range ±2 days, reference number) + LLM-assisted fuzzy match for edge cases. |
| **Background jobs** | Supabase pg_cron + edge functions, or Vercel Cron | For polling processor APIs, running daily reconciliation, generating reports. |
| **LLM / AI** | OpenAI API (GPT-4o-mini for classification, GPT-4o for edge-case reasoning) | Used for fuzzy matching, discrepancy categorization, and the "explain this discrepancy" feature. |
| **Observability** | Vercel Analytics + Sentry | Error tracking and performance monitoring. |
| **Email** | Resend or Supabase's built-in email | Transactional emails (welcome, weekly reconciliation reports). |
| **File storage** | Supabase Storage | Store uploaded bank statements, export PDFs. |

### Architecture diagram (text)

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER'S BROWSER                            │
│  Next.js frontend (Tailwind + shadcn/ui)                        │
│  - Dashboard, reconciliation view, settings                      │
└──────────────────────┬──────────────────────────────────────────┘
                       │ HTTPS
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    VERCEL (EDGE RUNTIME)                         │
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ API Routes  │  │  Auth Guard  │  │  Background Cron      │   │
│  │ (REST + WS) │  │  (Supabase)  │  │  (Vercel Cron)        │   │
│  └──────┬──────┘  └──────────────┘  └──────────────────────┘   │
│         │                                                        │
│  ┌──────▼──────────────────────────────────────────┐            │
│  │           MATCHING ENGINE (TypeScript)           │            │
│  │  1. Fetch transactions from processors           │            │
│  │  2. Fetch bank deposits                         │            │
│  │  3. Rule-based match (amount ± date ± ref)       │            │
│  │  4. LLM-assisted fuzzy match for edge cases      │            │
│  │  5. Flag discrepancies                            │            │
│  │  6. Generate reconciliation report                │            │
│  └──────────────────────────────────────────────────┘            │
│                                                                  │
└──────┬──────────────────┬──────────────────┬────────────────────┘
       │                  │                  │
       ▼                  ▼                  ▼
┌─────────────┐  ┌──────────────┐  ┌──────────────────┐
│  SUPABASE    │  │   PLAID      │  │  3RD-PARTY APIs  │
│  (Postgres)  │  │  (Banking)   │  │  - Stripe        │
│             │  │              │  │  - Square        │
│  - Users     │  │ - Link bank  │  │  - PayPal        │
│  - Accounts  │  │ - Transactions│  │                  │
│  - Txs       │  │ - Auth       │  └──────────────────┘
│  - Matches   │  └──────────────┘
│  - Reports   │
│  - Sessions   │
└─────────────┘
```

### Data flow

1. **Onboarding:** User signs up → connects Stripe/Square/PayPal via OAuth → optionally links bank via Plaid or uploads CSV
2. **Sync:** Reconcilr pulls recent transactions from each connected processor and bank account (triggered on connect + on a schedule)
3. **Match:** The matching engine runs:
   - Exact match: same amount, date within ±2 business days, matching reference
   - Near match: same amount, date within ±5 days, similar reference (fuzzy)
   - LLM-assisted match: amounts within tolerance, requires reasoning to confirm
4. **Flag:** Unmatched transactions, duplicates, and discrepancies are flagged with suggested actions
5. **Report:** A reconciliation report is generated (matched, unmatched, discrepancies)
6. **Notify:** User receives email digest + in-app notification

### File/folder structure

```
reconcilr/
├── apps/
│   └── web/                          # Next.js app
│       ├── src/
│       │   ├── app/
│       │   │   ├── (auth)/
│       │   │   │   ├── login/
│       │   │   │   ├── signup/
│       │   │   │   └── onboarding/
│       │   │   ├── dashboard/
│       │   │   ├── reconciliations/
│       │   │   ├── settings/
│       │   │   ├── api/
│       │   │   │   ├── connections/     # CRUD for processor/bank connections
│       │   │   │   ├── sync/            # Trigger + poll sync
│       │   │   │   ├── match/           # Run matching engine
│       │   │   │   ├── reports/         # Generate + export reports
│       │   │   │   └── webhooks/        # Processor webhook handlers
│       │   │   └── layout.tsx
│       │   ├── components/
│       │   │   ├── ui/                 # shadcn components
│       │   │   ├── ConnectionCard.tsx
│       │   │   ├── ReconciliationTable.tsx
│       │   │   ├── MatchBadge.tsx
│       │   │   ├── DiscrepancyFlag.tsx
│       │   │   ├── OnboardingWizard.tsx
│       │   │   └── ReportExporter.tsx
│       │   ├── lib/
│       │   │   ├── supabase/
│       │   │   │   ├── client.ts
│       │   │   │   ├── server.ts
│       │   │   │   └── migrations/     # SQL migrations
│       │   │   ├── matching/
│       │   │   │   ├── engine.ts       # Core matching logic
│       │   │   │   ├── rules.ts        # Match rules
│       │   │   │   └── fuzzy.ts        # Fuzzy matching
│       │   │   ├── connectors/
│       │   │   │   ├── stripe.ts
│       │   │   │   ├── square.ts
│       │   │   │   ├── paypal.ts
│       │   │   │   └── plaid.ts
│       │   │   ├── llm/
│       │   │   │   ├── classify.ts     # Discrepancy classification
│       │   │   │   └── explain.ts      # Generate human-readable explanations
│       │   │   └── email/
│       │   │       └── reports.ts      # Weekly report email templates
│       │   └── middleware.ts
│       ├── .env.local
│       ├── next.config.js
│       ├── tailwind.config.ts
│       ├── package.json
│       └── ...
├── supabase/
│   ├── config.toml
│   └── migrations/
│       ├── 001_initial_schema.sql
│       ├── 002_rls_policies.sql
│       └── ...
├── docs/
│   ├── API.md
│   ├── DEPLOYMENT.md
│   └── RUNBOOK.md
├── scripts/
│   ├── seed-data.ts
│   └── reconcile-batch.ts
├── .env.example
├── .gitignore
├── README.md
└── package.json
```

### MVP feature breakdown

#### P0 — Must-have (ship with v1.0)
1. **User auth** — Email/password signup, login, password reset
2. **Stripe connection** — OAuth connect + webhook for real-time transaction events
3. **Bank connection (Plaid)** — Link one bank account, pull deposit transactions
4. **Bank connection (CSV upload)** — Upload bank statement CSV as fallback for non-Plaid banks
5. **Core matching engine** — Match Stripe payouts to bank deposits by amount + date ±2 days
6. **Reconciliation dashboard** — Show matched, unmatched, and flagged transactions in a table
7. **Discrepancy flagging** — Identify and categorize unmatched items (pending, fee, refund, error)
8. **Reconciliation report export** — Export as PDF or CSV
9. **Basic settings** — Manage connections, notification preferences
10. **Onboarding flow** — Connect first processor + bank, run first reconciliation

#### P1 — Should-have (ship within 4 weeks of v1.0)
1. **Square connector** — Same flow as Stripe
2. **PayPal connector** — Same flow as Stripe
3. **Multi-account support** — Connect multiple bank accounts per business
4. **Scheduled reconciliation** — Auto-run daily/weekly reconciliation
5. **Email notifications** — Weekly reconciliation digest email
6. **Fuzzy matching** — LLM-assisted matching for edge cases (amounts close but not exact, partial deposits)
7. **Match confidence scoring** — Show confidence % on each match
8. **Manual override** — Allow users to confirm/reject/adjust matches
9. **Historical reconciliation** — Run reconciliation for past date ranges
10. **Basic analytics** — Month-over-month reconciliation stats (match rate, discrepancy count)

#### P2 — Nice-to-have (v2.0+)
1. **QuickBooks/Xero sync** — Push reconciled transactions to accounting software
2. **Multi-currency support** — Handle non-USD processors and bank accounts
3. **Multi-entity (businesses)** — Manage multiple businesses from one account
4. **API tier** — REST API for bookkeeping firms and developers to embed Reconcilr
5. **Team accounts** — Invite bookkeepers, role-based access
6. **Custom matching rules** — User-defined match tolerances, exclusion rules
7. **Advanced reports** — P&L impact reports, cash flow analysis
8. **Mobile app** — iOS/Android native or PWA
9. **White-label** — For bookkeeping firms to rebrand
10. **Bank feed direct import (non-Plaid)** — OFX, QIF, direct bank API integrations

### What to explicitly NOT build in v1
- QuickBooks/Xero sync (adds integration complexity; can be added later)
- Multi-currency (narrows TAM; add after USD market is validated)
- Mobile app (PWA is sufficient for MVP; native apps add 4–6 weeks per platform)
- Automated bank transfers or payment initiation (regulatory liability; Reconcilr is read-only)
- Invoicing or payment collection features (out of scope — Reconcilr reconciles, it doesn't process)
- Accounting report templates (leave to QuickBooks/Xero; Reconcilr is not a replacement)
- Real-time webhook-only matching (polling + webhook hybrid is fine for v1)
- Advanced fraud detection (future feature; scope creep for MVP)

### Detailed task list with time estimates

| # | Task | Estimate | Notes |
|---|---|---|---|
| **Setup** |||
| 1 | Project scaffolding (Next.js + Supabase + Tailwind) | 2 days | |
| 2 | Database schema design and migrations | 2 days | Users, connections, transactions, matches, reports tables |
| 3 | Auth setup (Supabase Auth) | 1 day | Signup, login, password reset, protected routes |
| 4 | Base UI shell + layout | 2 days | Nav, sidebar, responsive shell, dark mode |
| **Payment connectors** |||
| 5 | Stripe OAuth connect flow | 3 days | OAuth app setup, token exchange, webhook handler |
| 6 | Stripe transaction fetcher | 2 days | Pull payouts + balance transactions |
| 7 | Square OAuth connect flow | 3 days | Same pattern as Stripe |
| 8 | Square transaction fetcher | 2 days | Pull payouts + bank deposits |
| 9 | PayPal OAuth connect flow | 3 days | Same pattern as Stripe |
| 10 | PayPal transaction fetcher | 2 days | Pull transactions + balance |
| 11 | Webhook handlers for all three processors | 2 days | Real-time event ingestion for new transactions |
| **Bank connection** |||
| 12 | Plaid Link integration (frontend) | 2 days | Plaid Link widget, token exchange |
| 13 | Plaid transaction fetcher (backend) | 2 days | Pull deposit transactions via Plaid API |
| 14 | CSV upload + parsing | 2 days | File upload, CSV parsing, normalization |
| 15 | OFX/statement format support | 1 day | Basic OFX parsing as fallback |
| **Matching engine** |||
| 16 | Transaction normalization layer | 3 days | Normalize formats across processors + banks into common schema |
| 17 | Rule-based matching (exact + near) | 4 days | Amount + date + reference matching |
| 18 | Fuzzy matching (Levenshtein + LLM) | 3 days | Edge cases where amounts/dates are close but not exact |
| 19 | Discrepancy categorization | 2 days | Classify unmatched items (pending, fee, refund, partial, error) |
| 20 | Match confidence scoring | 1 day | Assign confidence % to each match |
| **UI** |||
| 21 | Onboarding wizard | 3 days | Step-by-step: create account → connect processor → connect bank → first reconciliation |
| 22 | Dashboard (home) | 3 days | Overview: connected accounts, last reconciliation, match rate, discrepancy count |
| 23 | Reconciliation table view | 4 days | Sortable, filterable table with match status, confidence, actions |
| 24 | Discrepancy detail view | 2 days | Show details, suggested resolution, manual override |
| 25 | Report generation + export (PDF + CSV) | 3 days | Generate reconciliation report, download |
| 26 | Settings page | 2 days | Manage connections, notifications, preferences |
| **LLM features** |||
| 27 | OpenAI integration setup | 1 day | API key, cost tracking, prompt templates |
| 28 | Discrepancy explanation generation | 2 days | "Why this didn't match" + suggested action |
| 29 | Smart categorization of unmatched items | 2 days | Auto-suggest category for unmatched transactions |
| **Notifications** |||
| 30 | Email notification system | 2 days | Welcome, weekly digest, discrepancy alerts |
| 31 | In-app notification system | 2 days | Toast + notification center |
| **Polish** |||
| 32 | Error handling + loading states | 3 days | Skeleton loaders, error boundaries, retry logic |
| 33 | Responsive design pass | 2 days | Mobile, tablet, desktop breakpoints |
| 34 | Security audit (RLS, input validation, secrets) | 2 days | Review all data access paths |
| 35 | Performance optimization | 2 days | Lazy loading, caching, API response times |
| 36 | Beta testing + bug fixes | 1 week | 5–10 beta users, iterate on feedback |
| **Total estimate** | | **~12–14 weeks** | Solo developer, 30–40 hrs/week |

### Total build timeline and team size

| Phase | Duration | Team |
|---|---|---|
| **Setup + scaffolding** | Week 1–2 | 1 developer |
| **Payment connectors** | Week 3–5 | 1 developer |
| **Bank connection** | Week 5–6 | 1 developer |
| **Matching engine** | Week 6–9 | 1 developer |
| **UI + onboarding** | Week 8–11 | 1 developer (parallel) |
| **LLM features** | Week 10–11 | 1 developer (parallel) |
| **Notifications + polish** | Week 12–13 | 1 developer |
| **Beta + bug fixes** | Week 13–14 | 1 developer |
| **Total** | **10–14 weeks** | **1 developer** |

**Recommendation:** 1 senior full-stack developer can ship the MVP. A second developer (frontend-focused) would cut the timeline to ~8 weeks by parallelizing UI work. Don't add more people — communication overhead on a small product outweighs the speed gain.

### Infrastructure and deployment plan

| Component | Service | Cost/month |
|---|---|---|
| Frontend hosting | Vercel Pro | $20 |
| Database | Supabase Pro | $25 |
| Auth | Supabase Auth (included) | $0 |
| Storage | Supabase Storage (included in Pro) | $0 |
| Background jobs | Vercel Cron | $0 (included in Pro) |
| LLM API | OpenAI GPT-4o-mini | ~$20–50 |
| Email | Resend | $0–10 |
| Monitoring | Sentry | $0 (free tier) |
| Domain | Namecheap/Google Domains | ~$12/year |
| **Total infrastructure** | | **~$75–115/month** |

**Deployment steps:**
1. Push code to GitHub → auto-deploy to Vercel preview
2. Run Supabase migrations on staging
3. Test all OAuth flows with test accounts
4. Deploy to production Vercel
5. Run production migrations
6. Configure custom domain + SSL
7. Set up monitoring + error alerts
8. Enable Vercel Cron for scheduled reconciliation

### Cost estimate for running the service

| Cost category | Month 1 | Month 6 (at scale) |
|---|---|---|
| Infrastructure (Vercel + Supabase + APIs) | $100 | $300 |
| Payment processing fees (Stripe/Square/PayPal subscriptions) | $0 | $0 (fees passed to Stripe) |
| LLM API costs (per reconciliation run) | $30 | $150 |
| Email | $10 | $30 |
| Support tools (Intercom/Crisp) | $0 | $49 |
| Legal/compliance (terms, privacy policy) | $200 (one-time) | $0 |
| **Total** | **~$340 one-time + $140/month** | **~$530/month** |

**Revenue at break-even:** At $19/month per user, you need **8 paying users** to cover Month 6 infrastructure costs. At $49/month multi-entity, you need **3 users**. This is an extremely favorable unit economics profile.

---

## 3. Product Hunt Launch Plan

### Pre-launch timeline (8 weeks before launch)

#### Week 8: Foundation
- [ ] **Create the Product Hunt listing** (draft, not published). Write the tagline, description, and first comment. Get feedback from 3–5 people.
- [ ] **Identify the hunter.** Research Product Hunt users with a track record of launching Developer Tools or Fintech products. Target someone with 5K+ followers who has hunted 10+ products. Reach out with a personalized pitch.
- [ ] **Set up analytics.** Product Hunt analytics, Vercel Analytics, Google Analytics 4. You need to track PH-referred traffic separately.
- [ ] **Create the demo.** A 60–90 second screen recording of the full user journey: sign up → connect Stripe → connect bank → first reconciliation. No voiceover needed — just clean screen recording with music.

#### Week 7: Community seeding
- [ ] **Start engaging on Product Hunt.** Comment on 5–10 launches per day in the Developer Tools and AI Agents categories. Add thoughtful comments — not "congrats!" but actual observations. This builds your PH reputation before launch.
- [ ] **Post in r/smallbusiness.** Share a "we built this" post about the reconciliation pain point. Don't promote yet — just tell the story. Target 200+ upvotes.
- [ ] **Post in Indie Hackers.** Share the problem you're solving. "We spent 8 hours reconciling Stripe to our bank last month. Built something to fix it." Target 50+ upvotes.
- [ ] **Start a waitlist.** Create a simple landing page with email capture. Target 200+ signups by launch.

#### Week 6: Content creation
- [ ] **Write the launch blog post.** Title: "We built a tool to reconcile Stripe, Square, and PayPal to bank deposits — no QuickBooks required." Include screenshots, the demo GIF, and a clear value prop. Publish on your domain.
- [ ] **Create social assets.** Twitter/X thread (8–10 posts) explaining the problem, the build, and the launch. LinkedIn post for professional audience.
- [ ] **Build comparison content.** Write a "Reconcilr vs QuickBooks reconciliation" comparison page (helps with SEO and positions you as an alternative).
- [ ] **Create demo GIF.** A 15-second looping GIF showing the core reconciliation flow for the PH listing.

#### Week 5: Amplification
- [ ] **Email the waitlist.** "We're launching on Product Hunt in 3 weeks. Here's what we built." Include the demo link. Target 30% open rate, 10% click-through.
- [ ] **Reach out to micro-influencers.** Identify 20–30 SMB/accounting/fintech Twitter/X accounts (1K–50K followers). Send personalized DMs with the demo. Offer early access.
- [ ] **Post in SMB subreddits.** r/smallbusiness, r/Bookkeeping, r/QuickBooks — share the problem story (not the product yet).
- [ ] **Engage in accounting Twitter/X.** Reply to posts about reconciliation pain. Tag relevant accounts.

#### Week 4: Final preparations
- [ ] **Finalize PH listing.** Tagline, description, gallery (screenshots + demo GIF), first comment, maker's comment.
- [ ] **Identify the hunter.** Confirm who will hunt you. Brief them on the product and the story.
- [ ] **Prepare the launch day team.** Who responds to comments? Who posts on social? Who monitors analytics?
- [ ] **Set up the PH upvote tracker.** Use Hunted.Space or similar to monitor ranking in real-time.
- [ ] **Prepare social posts for launch day.** Draft all Twitter, LinkedIn, Reddit, and email posts in advance.

#### Week 3: Community push
- [ ] **Send personal DMs to 30–50 high-value contacts.** Your network, beta users, micro-influencers, fellow founders. Message template: "We're launching [product] on PH on [date]. Would love your support — here's what it does: [one sentence]. Link: [link]. No pressure at all."
- [ ] **Post in HN Show.** "Show HN: Reconcilr — We built a Stripe/Square/PayPal → bank reconciliation tool that doesn't need QuickBooks"
- [ ] **Activate the waitlist.** Send the final reminder email 48 hours before launch.
- [ ] **Post on your personal social channels.** The week before, start teasing the launch.

#### Week 2: Final push
- [ ] **Final DM blast** to the 30–50 contacts (target 30–60% conversion rate).
- [ ] **Post in relevant communities** with the launch date announced.
- [ ] **Coordinate with the hunter** on timing and messaging.
- [ ] **Prepare all assets** — screenshots, demo video, comparison page, social posts.

#### Week 1: Last-minute prep
- [ ] **Final technical check.** All OAuth flows working, all connectors tested, onboarding smooth.
- [ ] **Final content review.** All social posts, emails, and PH listing copy reviewed.
- [ ] **Prepare for launch day.** Calendar blocked, team ready, monitoring dashboards set up.
- [ ] **Pricing finalized.** Make sure the upgrade flow works end-to-end.

### Launch day schedule (hour by hour)

**Launch at 12:01 AM Pacific Time on a Sunday.**

| Time (PT) | Action |
|---|---|
| **12:01 AM** | Product goes live on PH. Hunter publishes. Maker posts the first comment (within 60 seconds — critical). |
| **12:05 AM** | Post the launch link to Twitter/X (pinned tweet + new post). |
| **12:10 AM** | Post the launch link to HN Show (if not already posted). |
| **12:15 AM** | Send the launch email to the waitlist + newsletter. |
| **12:30 AM** | Post in r/smallbusiness: "After months of building, we just launched our payment reconciliation tool on Product Hunt." Include the link. |
| **1:00 AM** | Post in Indie Hackers launch thread. |
| **1:30 AM** | Send personal DMs to the 10 highest-value contacts who haven't upvoted yet. |
| **2:00 AM** | Post in r/Bookkeeping, r/QuickBooks. |
| **2:00 AM – 8:00 AM** | **Monitor and respond to every PH comment.** This is the highest-leverage activity. The eventual #1 has ~75 comments; you need to be in that conversation. Respond to every question within 30 minutes. |
| **6:00 AM** | Post LinkedIn launch announcement. |
| **8:00 AM** | Target: 100–150 upvotes. Post in 3–5 additional relevant subreddits (r/SmallBiz, r/Accounting, r/startups). |
| **10:00 AM** | Post Twitter/X thread breaking down the problem we solved. |
| **12:00 PM** | Target: 200–300 upvotes. 40% of day's total should be secured by now. Post in relevant Discord communities (Indie Hackers, SMB groups). |
| **2:00 PM** | Monitor PH ranking. Respond to comments. Engage with other launches in your category. |
| **4:00 PM** | Target: 300–400 upvotes. If ranking top 5, push harder. If not, identify what's working and double down. |
| **6:00 PM** | Share a "behind the scenes" tweet — team photo, build story, stats. |
| **8:00 PM** | Target: 400–500 upvotes. This is the final push window. Remind people one more time. |
| **10:00 PM** | Final social push. Thank early supporters. |
| **11:30 PM** | Prepare the launch retrospective for the next day. |

**Launch day rules:**
- Every PH comment gets a response within 30 minutes for the first 8 hours, then within 1 hour for the rest of the day.
- No automated responses — every reply should be personal.
- If someone asks a technical question, link to the relevant docs or offer to jump on a quick call.
- If someone reports a bug, thank them and fix it live if possible.

### Post-launch 30-day plan

#### Days 1–3: The momentum window
- Daily PH ranking check (every 2 hours)
- Respond to all remaining PH comments
- Publish the launch retrospective blog post: "How our Product Hunt launch went — the numbers, the lessons, what we'd do differently"
- Follow up with every beta user and early signup personally
- Send "thanks for upvoting" DMs to 20–30 key supporters

#### Days 4–7: Content amplification
- Publish comparison pages: "Reconcilr vs QuickBooks reconciliation," "Reconcilr alternatives"
- Publish a "how we built Reconcilr" post on your blog
- Submit to relevant directories: AlternativeTo, SaaSHub, Slashdot
- Reach out to 5–10 accounting/SMB newsletters for coverage
- Post the demo video on Twitter/X and LinkedIn

#### Days 8–14: Review platform seeding
- Set up G2 and Capterra profiles
- Email early users asking for reviews (make it easy — pre-written review they can post)
- Target: 10–15 reviews with 4.5+ average
- Publish case study #1: "How [beta user] saved 8 hours/month on reconciliation"

#### Days 15–21: SEO + content
- Publish "How to reconcile Stripe to bank deposits without QuickBooks" — target the exact search query
- Publish "Stripe reconciliation guide for SMBs"
- Start a weekly newsletter: "Reconcilr Digest" — reconciliation tips, product updates, community highlights
- Guest post on 2–3 SMB/accounting blogs

#### Days 22–30: Retention + iteration
- Analyze launch data: where did users come from? What did they do after signup?
- Fix top 3 friction points identified in user feedback
- Plan v1.1 based on launch feedback
- Set up the next relaunch calendar (see below)

### Specific ranking signals to optimize for

Per PHBench data (9,306 launches analyzed):

| Signal | Weight | Reconcilr strategy |
|---|---|---|
| **Hunter (38%)** | 38% | Find a hunter with 5K+ followers in Developer Tools or Fintech. Personal relationship matters more than follower count. |
| **Category (18%)** | 18% | Tag as Developer Tools + AI Agents. Avoid "Productivity" or "Finance" — both are lower-efficiency. |
| **Launch day (17.7%)** | 17.7% | Sunday, 12:01 AM PT. Non-negotiable. |
| **Makers (10.7%)** | 10.7% | Build in public. Share your story. The "solo dev building in public" narrative is compelling on PH. |
| **Copy (5.2%)** | 5.2% | Lead with the pain: "SMBs spend 2–10 hours/month manually matching Stripe/Square/PayPal to bank deposits. Reconcilr does it in 2 minutes." |
| **Links (5.1%)** | 5.1% | Link to demo, blog post, and comparison page — not just the product. |
| **Media (3.7%)** | 3.7% | Demo GIF, 3–4 screenshots, 60-second video. Keep it tight. |
| **First comment (1.6%)** | 1.6% | Maker's first comment within 60 seconds of launch. Tell the build story. |

### Content and messaging strategy

**Tagline (appears in search results and listings):**
> "Stripe + Square + PayPal → bank reconciliation, no QuickBooks required."

**One-line pitch:**
> "Reconcilr is the payment reconciliation layer SMBs have been begging for — connect your processors, connect your bank, and let AI match transactions in minutes."

**First comment (maker's comment on launch day):**
> "Hey PH — I'm [name], and I built Reconcilr because I spent 6 hours last month manually matching Stripe payouts to my bank statement. I knew there had to be a better way, but every solution I found required QuickBooks, cost $50+/month, or was designed for enterprise finance teams.
>
> Reconcilr connects Stripe, Square, and PayPal directly to your bank account and matches transactions automatically — no accounting software required. $19/month, 2-minute setup.
>
> We're launching today and I'd love your feedback — especially on the matching algorithm and the UI. What would make this indispensable for your workflow?
>
> Demo video: [link]"

**Comment strategy to drive engagement:**
- Ask specific questions in the first comment to prompt discussion
- Respond to every comment within 30 minutes for the first 8 hours
- If someone asks a technical question, give a real answer, not a marketing response
- Share a specific metric or story in replies: "Our beta users have saved an average of 6.3 hours/month"
- Never be defensive — if someone points out a limitation, acknowledge it and share the roadmap

**The 40+ comment strategy:**
- The data is clear: products with 40+ comments reach the daily top 5 at 82.8%
- Your first comment should be structured to generate responses (ask a question, share a specific number, invite feedback)
- Every response begets more responses — the algorithmic weight compounds

### Community preparation plan

| Community | Action | Timing |
|---|---|---|
| **r/smallbusiness** | Share problem story + launch announcement | Week 8, Week 5, Launch day |
| **r/Bookkeeping** | Share reconciliation pain + tool | Week 8, Launch day |
| **r/QuickBooks** | "Alternative to QuickBooks for reconciliation" post | Week 6 |
| **Indie Hackers** | Build in public + launch post | Week 8, Launch day |
| **HN Show** | Show HN post | Week 7 |
| **Twitter/X** | Build in public thread + launch | Weeks 8–1, Launch day |
| **SMB Twitter circles** | Engage with accounting/fintech creators | Weeks 8–2 (daily) |
| **Discord (Indie Hackers, SMB groups)** | Share demo + launch | Launch day |
| **Email waitlist** | Weekly update → launch email | Weeks 8–1 (weekly), Launch day |
| **Product Hunt (engagement)** | Comment on 5+ launches/day | Weeks 6–2 (daily) |

### Relaunch cadence

Per the data: **97% of solo founders never relaunch within 12 months.** This is your unfair advantage.

| Launch | Timing | What's new | Target |
|---|---|---|---|
| **v1.0 — "The Reconciliation Engine"** | Sunday, [date] | Stripe + Plaid core matching | Top 10 |
| **v1.1 — "Now with Square + PayPal"** | 6–8 weeks later | Added Square + PayPal connectors | Top 5 |
| **v2.0 — "AI-Powered Matching"** | 4 months later | LLM-assisted fuzzy matching, discrepancy explanations | Top 3 |
| **v2.1 — "API for Bookkeepers"** | 6 months later | REST API, team accounts | Top 3 |
| **v3.0 — "The Full Stack"** | 10 months later | QuickBooks sync, multi-currency, mobile app | Top 1 |

Each relaunch follows the same playbook: new feature as the headline, updated demo, fresh waitlist, new angle on the problem. By v2.0, you'll have user testimonials and real metrics ("Our users have reconciled $2.4M in payments with zero manual matching").

### Success metrics and targets

| Metric | Target |
|---|---|
| **PH rank** | Top 10 (v1.0), Top 5 (v1.1), Top 3 (v2.0) |
| **Upvotes (Day 1)** | 150+ (top 10), 300+ (top 5), 500+ (top 3) |
| **Comments (Day 1)** | 30+ (top 10), 50+ (top 5), 75+ (top 3) |
| **PH-referred signups (Day 1)** | 100+ |
| **PH-referred signups (Week 1)** | 300+ |
| **Email waitlist (pre-launch)** | 500+ |
| **Beta users (pre-launch)** | 20+ paying |
| **Reddit/HN upvotes (launch day)** | 200+ combined |
| **Twitter impressions (launch day)** | 50K+ |
| **Press mentions (Week 1)** | 2–3 |

---

## 4. User Experience Plan

### User journey from signup to first reconciliation

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: LANDING PAGE                                             │
│ User arrives from PH, Twitter, or search.                        │
│ Sees: "Reconcilr — No QuickBooks required."                      │
│ CTA: "Start free trial" → email signup                            │
│ Time: 30 seconds                                                  │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: ONBOARDING WIZARD — Step 1                              │
│ "What payment processors do you use?"                            │
│ Checkboxes: Stripe, Square, PayPal                               │
│ User selects processors.                                         │
│ Time: 15 seconds                                                  │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: CONNECT STRIPE                                          │
│ "Connect your Stripe account"                                    │
│ Click → OAuth redirect → authorize → redirect back               │
│ "Connected ✓"                                                    │
│ Time: 60 seconds                                                  │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: CONNECT BANK                                            │
│ "Link your bank account"                                         │
│ Option A: Plaid Link (select bank, authenticate)                 │
│ Option B: Upload bank statement (CSV)                            │
│ Time: 60–90 seconds                                               │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 5: FIRST RECONCILIATION                                     │
│ "Running your first reconciliation..."                           │
│ Progress: "Fetching Stripe transactions... 100 transactions"     │
│ Progress: "Fetching bank deposits... 45 deposits"                │
│ Progress: "Matching transactions... 38 matched, 7 unmatched"     │
│ Time: 10–30 seconds (depending on transaction volume)            │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 6: RESULTS + AHA MOMENT                                    │
│ Dashboard shows:                                                 │
│ - 38/45 matched (84% match rate)                                 │
│ - 7 unmatched items, 3 flagged as "likely pending"               │
│ - "You just saved ~6 hours of manual work"                       │
│ CTAs: "Review unmatched items" / "Export report" / "Upgrade"     │
│ Time: User explores results                                       │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 7: FIRST VALUE MOMENT                                       │
│ User reviews the 7 unmatched items                                │
│ Reconcilr suggests: "3 are likely pending Stripe settlements"    │
│ User clicks "Confirm" on each one                                 │
│ Report exports successfully                                      │
│ Time: 2–5 minutes                                                 │
└─────────────────────────────────────────────────────────────────┘

**Total time from landing page to first reconciliation result: < 5 minutes.**
**This is the critical metric.** If users don't complete their first reconciliation in 5 minutes, they won't convert.
```

### Key UX principles specific to this app

1. **Speed is the product.** The entire onboarding-to-first-result flow must complete in under 5 minutes. Every extra step drops conversion by 20–30%.

2. **Show the math.** Users need to see *why* each match was made and *why* something was flagged. Transparency builds trust — "Matched because amount $1,250.00 matches bank deposit $1,250.00 on 2026-12-20 (±1 day)" is infinitely better than a green checkmark.

3. **No accounting jargon.** Users are SMB owners, not accountants. "Deposit" not "credit memorandum." "Matched" not "reconciled." "Flagged" not "exception item."

4. **The "aha moment" is the first match.** Design the UI so that the moment transactions match, there's a visible, satisfying confirmation. Green checkmark, subtle animation, "You just saved 6 hours" — something that makes the user feel the value immediately.

5. **Graceful degradation for edge cases.** Bank connections fail, OAuth tokens expire, CSV formats vary. Every error state should have a clear next action, not a dead end.

6. **The manual override is a feature, not a failure.** Users should feel smart for overriding a match, not like the system failed. "Good catch — that was a partial deposit, not a full match. I've updated the record."

### Onboarding flow

The onboarding is a 4-step wizard:

1. **Connect your first processor** — One click OAuth. No forms to fill out.
2. **Connect your bank** — Plaid Link or CSV upload. Both options presented equally.
3. **Pick your reconciliation period** — "Last 30 days" is pre-selected (most useful default).
4. **Run it** — One button. Watch the progress. See results.

After the first reconciliation:
- Show a celebration state: "You just saved ~6 hours of manual work."
- Show the match rate prominently: "84% of your transactions matched automatically."
- Guide the user to review unmatched items: "7 items need your review — most are pending settlements."
- Prompt to connect additional processors: "Want to add Square? It takes 30 seconds."
- Never ask for payment info during onboarding. Let the user experience the value first.

### What makes users stay (retention mechanics)

1. **The habit loop:** Weekly reconciliation becomes a habit. Users run it every Monday morning. The email digest reinforces this — "Your weekly reconciliation is ready."
2. **Match rate improvement over time:** As users add more processors and longer history, the match rate improves, creating a "the more I use it, the better it gets" dynamic.
3. **Discrepancy resolution as engagement:** Flagged items create a to-do list that users come back to. Each resolved discrepancy is a small win.
4. **Export + share:** Users export reports and share them with their bookkeeper or accountant. This creates a second user (the bookkeeper) who becomes an advocate.
5. **Time savings compound:** Each week, the user saves more time. The "time saved" counter on the dashboard is a powerful retention tool — "You've saved 24 hours this month."
6. **Notification rhythm:** Weekly email + real-time in-app notification for new discrepancies. Not too frequent, not too sparse.

### What makes users churn and how to prevent it

| Churn cause | Prevention |
|---|---|
| **Low match rate (< 60%)** | Invest in matching engine quality. A 60% match rate feels broken. Target 85%+ out of the gate. Improve with LLM matching in v1.1. |
| **OAuth token expiry / connection failures** | Proactive token refresh + clear re-auth flow. Email the user before tokens expire. |
| **Too many false flags** | Tune the discrepancy detection. If 90% of flagged items are "not actually discrepancies," users will ignore the feature and churn. |
| **Can't connect their specific bank** | CSV upload must be a first-class option. Support 10+ CSV formats. |
| **"I don't need this anymore"** (seasonal businesses) | Offer quarterly plans. Don't fight seasonality. |
| **Found a workaround** (spreadsheet macro, bookkeeper) | The email digest and time-saved counter must be compelling enough to overcome inertia. |
| **Price sensitivity at $19/month** | The 63x ROI framing must land in the first session. Show "Time saved: 6.3 hours × your hourly rate = $X saved." |

---

## 5. Monetization Plan

### Pricing tiers

| Tier | Price | Target user | Features |
|---|---|---|---|
| **Starter** | **$19/month** | Solo SMB, 1 business | 1 Stripe + 1 Square + 1 PayPal, 1 bank account, 90 days history, basic matching, PDF/CSV export, email support |
| **Business** | **$49/month** | Growing SMB, multi-account | 3 of each processor, 3 bank accounts, unlimited history, LLM-assisted matching, discrepancy explanations, priority support, team member (1) |
| **Pro** | **$99/month** | Bookkeeping firms, agencies | Unlimited everything, API access (1K calls/day), white-label reports, 5 team members, custom matching rules, dedicated Slack channel |
| **API** | **$199/month** | Developers, embedded finance | Full REST API, 10K calls/day, webhook support, SDK, dedicated support, SLA |

**Annual pricing:** 2 months free (pay for 10 months)

**Free trial:** 14 days, no credit card required. This is critical — the value must be self-evident within the first session, and requiring a credit card before that value is proven kills conversion.

### Pricing rationale
- **$19/month** is deliberately below the cost of 30 minutes of a bookkeeper's time (~$40–60/hour). The value proposition is self-evident in the first session.
- The jump from $19 → $49 reflects the move from "solo user with one bank" to "business with multiple accounts and team access."
- The $99 Pro tier targets bookkeeping firms — a high-LTV segment that pays for API access and team features.
- The $199 API tier targets developers building on top of Reconcilr — a small but high-margin segment.

### Unit economics

| Metric | Target | Notes |
|---|---|---|
| **CAC (Customer Acquisition Cost)** | < $50 | PH launch + organic content should keep CAC low. Paid acquisition is a v2 experiment. |
| **LTV (Lifetime Value)** | > $500 | At $19/month with 24-month average lifespan = $456. At $49/month = $1,176. |
| **LTV:CAC ratio** | > 10:1 | Healthy for bootstrapped SaaS. |
| **Monthly churn** | < 3% | Low churn because the value is structural (reconciliation is a permanent need). |
| **Free-to-paid conversion** | 25–35% | Users who complete their first reconciliation and see results convert at this rate. |
| **Time to convert** | < 7 days | Users who don't convert within 7 days of signup are unlikely to convert. |

### Payment integration plan
- Use **Stripe** for all subscription billing (natural choice since the target audience already uses Stripe).
- Stripe handles: subscription creation, proration, dunning, invoicing, tax calculation (Stripe Tax).
- No need to integrate Square or PayPal for billing — Stripe is sufficient.
- Annual plans: Stripe handles the one-time invoice.

### Free-to-paid conversion strategy

1. **The 14-day trial** with full feature access — users experience the full product, not a crippled version.
2. **The "time saved" counter** on the dashboard — "You've saved 12.3 hours this month. That's $615 at your hourly rate." This number appears at the top of the dashboard and in every email.
3. **The report export gate** — free users can view reports but must upgrade to export PDF. This is a natural upgrade trigger.
4. **The "add another processor" gate** — free users get 1 of each processor. Adding Square or PayPal prompts an upgrade.
5. **The upgrade modal** — triggered when a user hits a limit. "You've connected your second processor. Upgrade to Business ($49/mo) to connect unlimited." Never a popup on first visit.
6. **The "upgrade to keep history" email** — 10 days into trial, email users: "Your 90-day history will be archived in 4 days. Upgrade to keep unlimited history."
7. **Win-back email** — for users who let their trial expire: "You saved 6.3 hours with Reconcilr. Your data is still here — reactivate for $19/month."

---

## 6. Risk Analysis & Mitigations

### Top 5 risks

#### Risk 1: QuickBooks or Xero builds this natively
**Likelihood:** Medium | **Impact:** High

**Mitigation:**
- Reconcilr is accounting-software-agnostic — it serves users who don't use QuickBooks/Xero, a segment that is entirely unserved by incumbents.
- QuickBooks adding this feature would actually validate the market and drive search traffic for "QuickBooks alternative" and "reconciliation without QuickBooks."
- Build integration with QuickBooks/Xero *after* the standalone product is profitable. If QuickBooks adds this feature, Reconcilr becomes the "better reconciliation layer" that works with everything, including QuickBooks.

#### Risk 2: Payment processor API changes or rate limits
**Likelihood:** Low | **Impact:** Medium

**Mitigation:**
- Build on top of well-documented, stable APIs (Stripe, Square, PayPal all have mature REST APIs with strong backwards compatibility).
- Implement graceful degradation: if an API call fails, queue it for retry. Don't break the user experience.
- Design the sync layer to be API-agnostic — a new processor is a new connector module, not a rewrite.
- Monitor API changelogs via RSS feeds. Have a 2-week buffer to adapt to breaking changes.

#### Risk 3: TAM is narrower than it appears
**Likelihood:** Medium | **Impact:** High

**Mitigation:**
- Validate with 20 paying beta users before the public launch.
- Recruit beta users from SMB-focused communities (r/smallbusiness, Indie Hackers, SMB-focused Discords).
- If < 20 people will pay $19/month, pivot the positioning or pricing before investing in the full launch.
- The $63x ROI framing means the TAM doesn't need to be enormous — even 1,000 paying users is $228K ARR at $19/month.

#### Risk 4: Plaid dependency / bank connection friction
**Likelihood:** Medium | **Impact:** Medium

**Mitigation:**
- CSV upload is a first-class feature, not a fallback. Design the UX so CSV and Plaid feel equally valid.
- Support OFX and QIF formats in addition to CSV.
- Don't require a bank connection to use the product — users can reconcile processor transactions alone (even though the core value is processor + bank matching).
- Monitor Plaid's pricing — if per-connection costs become prohibitive, negotiate enterprise pricing or explore alternatives (Finicity, Yodlee, direct bank APIs).

#### Risk 5: Matching accuracy doesn't meet expectations
**Likelihood:** Medium | **Impact:** High

**Mitigation:**
- Set the match tolerance explicitly: exact amount match within ±2 business days.
- Show match confidence scores so users understand why something matched or didn't.
- Manual override is always available — users can confirm, reject, or adjust any match.
- Invest heavily in the matching engine before launch. A 60% match rate feels broken; 85%+ feels like magic.
- Use the LLM for edge cases (fuzzy amount matching, reference number similarity) to push accuracy above 90%.

### API dependency risks

| API | Risk | Mitigation |
|---|---|---|
| **Stripe** | Rate limits (100 req/s standard) | Batch requests, cache results, implement exponential backoff |
| **Stripe** | OAuth token expiry | Proactive refresh, clear re-auth flow, email notification before expiry |
| **Square** | Sandbox vs. production differences | Test in both environments, document differences |
| **Square** | API version deprecation | Pin to a specific API version, monitor changelog |
| **PayPal** | OAuth complexity (two endpoints: sandbox + production) | Abstract auth layer, handle both environments |
| **PayPal** | Rate limits (varies by endpoint) | Request-based throttling, queue system |
| **Plaid** | Per-connection costs at scale | CSV fallback, negotiate volume pricing at 500+ connections |
| **Plaid** | Bank coverage gaps | CSV/OFX fallback covers institutions Plaid doesn't support |
| **OpenAI** | Cost escalation with volume | Use GPT-4o-mini for classification (cheaper), GPT-4o only for edge cases |
| **OpenAI** | API downtime | Fallback to rule-based matching when LLM is unavailable |

### Competitive landscape and defense strategy

| Competitor | What they do | Reconcilr's differentiation |
|---|---|---|
| **QuickBooks** | Full accounting platform with reconciliation | Reconcilr is standalone, $19/month, no accounting software required. QuickBooks is $30+/month for the reconciliation feature alone. |
| **Xero** | Full accounting platform with reconciliation | Same as QuickBooks — Reconcilr is lighter, cheaper, and faster to set up. |
| **Rocket Money (formerly Trim)** | Personal finance tracking, not reconciliation | Different market (consumer vs. SMB), different use case. |
| **DocuClipper / receipt scanners** | OCR-based document processing | Different workflow — Reconcilr connects to live APIs, doesn't process PDFs. |
| **Baremetrics / ChartMogul** | SaaS metrics for subscription businesses | Reconcilr works with any payment type, not just SaaS subscriptions. |
| **Spreadsheet hacks** | Manual CSV + VLOOKUP reconciliation | Reconcilr is automated, real-time, and integrated. The time savings are the moat. |
| **Enterprise R2R tools (BlackLine, Trintech)** | Enterprise reconciliation ($50K+/year) | Reconcilr targets the SMB segment that enterprise tools ignore entirely. |

**Defense strategy:**
- **Speed of setup** is the moat. QuickBooks takes 30+ minutes to set up for reconciliation. Reconcilr takes 2 minutes. Speed is a feature that's hard to copy.
- **Price positioning** creates a different competitive frame. At $19/month, Reconcilr is not competing with QuickBooks — it's competing with the time cost of manual reconciliation.
- **Integration-first architecture** means Reconcilr can add QuickBooks/Xero sync as a *feature* rather than requiring it as a *prerequisite*. When QuickBooks adds reconciliation, Reconcilr becomes the "better reconciliation layer" that works with everything.
- **Community and content** — the "how to reconcile without QuickBooks" content strategy creates a durable SEO moat.

### Security and compliance considerations

#### Data handling
- **All financial data is encrypted at rest** (Supabase encrypts the database) and **in transit** (TLS 1.3 everywhere).
- **OAuth tokens are stored encrypted** in the database. Never log or expose tokens.
- **API keys** are stored in environment variables and secrets managers, never in code or client-side code.
- **Row-level security (RLS)** in Supabase ensures users can only access their own data.

#### Compliance
- **SOC 2 Type I** — Start with a SOC 2 Type I report within 6 months of launch. This is table stakes for B2B SaaS handling financial data.
- **Privacy policy** — Clear, plain-language privacy policy. No selling user data. Ever.
- **Terms of service** — Explicit terms covering data handling, liability limits, and acceptable use.
- **Data retention** — Users can delete their data at any time. Full data export available.
- **No storage of sensitive bank credentials** — All bank authentication is handled by Plaid. Reconcilr never sees or stores bank passwords.

#### Regulatory considerations
- Reconcilr is a **read-only** tool — it connects to APIs and displays data. It does not initiate transfers, move money, or make payments. This significantly reduces regulatory burden.
- If adding payment initiation in the future (v3.0+), that requires money transmitter licenses and PCI compliance.
- **PCI DSS** — Reconcilr never handles credit card data directly (it uses Stripe/Square/PayPal APIs which handle PCI scope). No PCI compliance needed for v1.

---

## 7. Success Metrics

### Week 1 targets

| Metric | Target | Notes |
|---|---|---|
| **PH rank** | Top 10 | Requires ~172 upvotes |
| **PH upvotes** | 150+ | |
| **PH comments** | 25+ | Every comment gets a response |
| **Signups (all sources)** | 300+ | PH + social + organic |
| **Trial starts** | 200+ | |
| **First reconciliation completed** | 100+ | Activation metric |
| **Free-to-paid conversions** | 10+ | 5–10% conversion from trial |
| **Revenue (Week 1)** | $190–380 | 10–20 paying users × $19 |
| **Website visits** | 2,000+ | |
| **Bounce rate** | < 50% | |

### Month 1 targets

| Metric | Target |
|---|---|
| **Total signups** | 800+ |
| **Active users (logged in last 7 days)** | 300+ |
| **First reconciliation completed** | 400+ |
| **Paying users** | 50+ |
| **MRR** | $950+ ($19 × 50) |
| **Free-to-paid conversion rate** | 12–15% |
| **Weekly active users** | 200+ |
| **PH badge traffic (sustained)** | 50–100 signups/week from PH |

### Month 3 targets

| Metric | Target |
|---|---|
| **Total signups** | 2,500+ |
| **Paying users** | 150+ |
| **MRR** | $2,850+ ($19 × 150) |
| **ARR** | $34,200+ |
| **Weekly active users** | 500+ |
| **Free-to-paid conversion rate** | 15–20% |
| **Monthly churn** | < 5% |
| **NPS (Net Promoter Score)** | 40+ |
| **G2 reviews** | 25+ with 4.5+ average |
| **Integration additions** | Square + PayPal connectors shipped |

### Month 6 targets

| Metric | Target |
|---|---|
| **Total signups** | 6,000+ |
| **Paying users** | 350+ |
| **MRR** | $6,650+ (mix of $19, $49, $99 tiers) |
| **ARR** | $80,000+ |
| **Weekly active users** | 1,200+ |
| **Free-to-paid conversion rate** | 18–25% |
| **Monthly churn** | < 3% |
| **CAC** | < $50 |
| **LTV** | > $500 |
| **LTV:CAC** | > 10:1 |
| **API tier customers** | 5+ |
| **Total reconciled volume** | $50M+ |
| **Average match rate** | 87%+ |
| **Support tickets / user / month** | < 0.5 |
| **G2 reviews** | 50+ with 4.5+ average |
| **G2 Leader badge** | Achieved or in progress |

### Product Hunt rank target progression

| Launch | Timing | Expected rank | Upvote target |
|---|---|---|---|
| v1.0 — "The Reconciliation Engine" | Month 2 | Top 10 | 150–250 |
| v1.1 — "Now with Square + PayPal" | Month 4 | Top 5 | 300–450 |
| v2.0 — "AI-Powered Matching" | Month 6 | Top 5 | 400–600 |
| v2.1 — "API for Bookkeepers" | Month 8 | Top 3 | 500–750 |
| v3.0 — "The Full Stack" | Month 12 | Top 1–3 | 600–1,000 |

---

## Appendix: Key Decisions and Rationale

| Decision | Choice | Rationale |
|---|---|---|
| **Next.js vs. separate frontend/backend** | Next.js monolith | Faster to ship, less complexity. Separate service only if background jobs grow. |
| **Supabase vs. raw Postgres** | Supabase | Eliminates auth, RLS, and hosting management. 2-day setup vs. 2-week setup. |
| **Plaid vs. direct bank APIs** | Plaid + CSV fallback | Plaid covers 12K+ US/CA institutions. CSV fallback covers everything else without per-connection fees. |
| **Rule-based matching first, LLM later** | Rule-based v1, LLM in v1.1 | Rule-based matching achieves 80–85% accuracy. LLM adds cost and complexity — add it when the core product is stable. |
| **$19/month entry price** | $19 | Below the cost of 30 minutes of a bookkeeper. 63x ROI framing makes the value self-evident. |
| **Sunday PH launch** | Sunday 12:01 AM PT | 53.2% top-5 rate on Sundays vs. 21–34% on weekdays. Median #1 on Saturday needs only 310 upvotes vs. 377–417 on weekdays. |
| **Developer Tools category** | Developer Tools + AI Agents | 9.2% top-5 rate, ~6x better than Productivity. AI Agents is 6.8% top-5 rate. |
| **14-day free trial** | No credit card required | Maximizes activation. Users must experience the value before being asked to pay. |
| **Read-only, no payment initiation** | v1.0 | Eliminates regulatory burden (money transmitter licenses, PCI). Add in v3.0+ if justified. |

---

*Plan created: December 26, 2026*
*Next review: After beta validation (target: 20 paying users)*
