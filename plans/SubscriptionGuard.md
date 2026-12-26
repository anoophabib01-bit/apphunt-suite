# SubscriptionGuard — Build & Launch Plan

> Comprehensive plan for building and launching SubscriptionGuard, an AI subscription manager that detects, negotiates, and cancels subscriptions autonomously.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Build Plan](#2-build-plan)
3. [Product Hunt Launch Plan](#3-product-hunt-launch-plan)
4. [User Experience Plan](#4-user-experience-plan)
5. [Monetization Plan](#5-monetization-plan)
6. [Risk Analysis & Mitigations](#6-risk-analysis--mitigations)
7. [Success Metrics](#7-success-metrics)

---

## 1. Overview

### 1.1 App Identity

| Field | Detail |
|---|---|
| **Name** | SubscriptionGuard |
| **Tagline** | "Your AI agent that manages subscriptions, negotiates bills, and cancels what you don't use" |
| **Target User** | Privacy-conscious consumers (25–45) who are tired of subscription creep, price-gouging, and forgetting trials. Secondary: small-business owners managing SaaS stacks. |
| **Category** | AI Agents (Product Hunt); Personal Finance / Subscription Management (App Store) |
| **PH Positioning** | Delegation-first AI agent — not a finance dashboard, not a tracker. An autonomous billing concierge. |

### 1.2 Why This App Can Win

The evidence is stacked in SubscriptionGuard's favor across four dimensions:

**Market pain is documented and quantified.**
The average American maintains 12–15 active subscriptions and leaks $200+ monthly to forgotten trials, zombie subscriptions, and unnoticed price increases ([Clutch](https://clutch.co/resources/app-fatigue-what-means-businesses)). Rocket Money, the category incumbent, holds a **73.7% 1–3 star review share** — users hate it because it *shows* problems but does not *solve* them ([AppGripes](https://appgripes.com/leaderboard)). A high-upvoted Reddit post captured the frustration precisely: *"I need a 'subscription incinerator' that cancels all free trials before they charge you."* Hacker News users have explicitly offered to pay for this: *"I'd pay for a 'Digital Life Concierge' app. Something that audits all my subscriptions, passwords, cloud accounts."* ([HN](https://news.ycombinator.com/item?id=43772295)). These are not hypothetical — they are documented "I'd pay" signals across multiple platforms and multiple years.

**The Product Hunt algorithm rewards exactly this positioning.**
In 2026, **68% of monthly top-10 launches were AI-first**, and "agent" framing appeared in **38%** of top-10 launches versus 6% in 2024 ([Zan Digital](https://zandigital.in/product-hunt-ai-launch-share)). The winning positioning formula has become: *[specific job] + [AI implied] + [narrow category tag] + [agent/delegation framing]*. SubscriptionGuard maps perfectly: the specific job is "manages subscriptions," the AI is implied by "agent," the narrow category is AI Agents (6.8% top-5 rate, 6× more efficient than Productivity at 1.5%), and the framing is delegation from the first sentence ([PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)).

**Comment volume is the strongest predictor of ranking, and this product generates comments.**
Products with 40+ comments reach the daily top 5 at **82.8%** — a 6× gap versus products ranked #6–10 ([PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)). SubscriptionGuard's "How much did we save you?" metric is exactly the kind of shareable, relatable outcome that drives genuine discussion rather than polite praise.

**The funding tailwind validates the model.**
Consumer AI agents drew **$4B in 2026** (9× 2025), and outcome-based AI apps — those that capture value by doing the job, not just monitoring it — are exactly the model VCs are rewarding ([PitchBook Q4 2026](https://pitchbook.com/news/reports/q4-2026-ai-personal-assistants-who-wins-when-the-platforms-build-their-own); [a16z](https://a16z.com/newsletter/big-ideas-2026-part-1/)).

### 1.3 Competitive Landscape

| Competitor | What They Do | Why Users Hate Them | SubscriptionGuard's Edge |
|---|---|---|---|
| **Rocket Money** | Subscription tracking, cancellation help | 73.7% 1–3 star reviews; shows problems, doesn't solve them; aggressive upsell | Agent framing, autonomous cancellation navigation, no upsell |
| **Copilot Money** | Personal finance + subscription tracking | Not focused on subscription optimization; requires manual input | Narrow focus on subscriptions only; email scanning is automatic |
| **Truebill / Trim** | Bill negotiation, subscription cancellation | Takes a cut of savings; opaque; limited to specific providers | User keeps 100% of savings; transparent; email-based, not provider-partnership-based |
| **Bobby** | Subscription tracking | Read-only dashboard; no action layer | Action layer: navigates, negotiates, alerts |

**Defensive moat:** SubscriptionGuard's architecture is built around email-based detection and LLM-powered negotiation from day one — not retrofitted onto a tracking dashboard. This creates a fundamentally different user expectation and a different product architecture that incumbents cannot copy without rebuilding.

---

## 2. Build Plan

### 2.1 Tech Stack Recommendation

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 14 (App Router) + Tailwind CSS + shadcn/ui | Fast to build, excellent DX, PWA-capable out of the box, great SEO |
| **Mobile** | PWA (Progressive Web App) via Next.js | Skip native mobile in v1. Use `next-pwa` for install prompt, offline support, push notifications |
| **Backend** | Next.js API Routes (serverless) | Unified codebase, no separate backend needed for MVP. Migrate to dedicated backend if scaling demands it |
| **Database** | Supabase (PostgreSQL) | Built-in auth, generous free tier, Row Level Security for multi-tenant data isolation, real-time for notifications |
| **Auth** | Supabase Auth (OAuth + email) | Native Gmail OAuth integration via Supabase's OAuth providers; handles token refresh automatically |
| **AI / LLM** | OpenAI GPT-4o (primary) + Claude Sonnet 4.5 (negotiation fallback) | GPT-4o for email classification, entity extraction, and summarization. Claude for longer negotiation conversations where nuance matters. Use OpenRouter for fallback routing |
| **Email Processing** | Gmail API (read-only OAuth) + Resend (outbound) | Gmail API for inbox scanning. Resend for outbound negotiation emails sent from the user's behalf with their consent |
| **Email Parsing** | LLM-based (no regex hacks) | Use GPT-4o with structured output to parse subscription emails — it handles the vast variety of receipt formats better than regex |
| **Scheduling** | Inngest or Vercel Cron | Inngest for reliable, retry-aware scheduled jobs (price-change monitoring, trial expiry alerts). Vercel Cron for simpler periodic tasks |
| **Hosting** | Vercel (frontend + API routes) + Supabase (database + auth) | Zero infrastructure management, generous free tiers, scales automatically |
| **Monitoring** | Sentry (errors) + PostHog (product analytics) | Sentry for error tracking. PostHog for funnel analysis (signup → connect email → first scan → first alert) |
| **Email Notifications** | Resend | Transactional emails: weekly savings reports, price-change alerts, trial expiring warnings |
| **Payments** | Stripe | Industry standard, excellent docs, supports both individual and family subscription tiers |
| **DNS / Email Domain** | Resend domain or custom domain | For sending negotiation emails from `negotiate@subscriptionguard.app` or similar |

### 2.2 Architecture Diagram (Text)

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER'S BROWSER                              │
│                    (Next.js PWA — Tailwind)                         │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  Onboarding   │  │  Dashboard   │  │  Subscription Detail     │  │
│  │  Flow         │  │  (savings,   │  │  (timeline, alerts,      │  │
│  │               │  │  alerts,     │  │   cancel/navigate)        │  │
│  │               │  │   actions)   │  │                          │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────────┘  │
│         │                 │                     │                  │
│         └─────────────────┴─────────────────────┘                  │
│                           │                                        │
└───────────────────────────┼────────────────────────────────────────┘
                            │ HTTPS
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    VERCEL — Next.js API Routes                      │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  Auth Routes │  │  Email Scan  │  │  Negotiation Engine      │  │
│  │  (Supabase)  │  │  (Gmail API) │  │  (OpenAI/Claude +        │  │
│  │              │  │  → LLM parse │  │   Resend send)            │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────────┘  │
│         │                 │                     │                  │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────────▼───────────────┐  │
│  │  Alert Routes│  │  Pricing     │  │  User Preferences API     │  │
│  │  (Inngest)   │  │  (Stripe)    │  │  (approval settings)      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└───────────────────────────┬────────────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
┌──────────────────┐ ┌──────────────┐ ┌──────────────────┐
│   SUPABASE       │ │   OPENAI /   │ │   RESEND         │
│   (PostgreSQL)   │ │   ANTHROPIC  │ │   (Email Send)   │
│                  │ │   (LLM API)  │ │                  │
│  • Users         │ │              │ │  • Price alerts   │
│  • Subscriptions │ │  • Email     │ │  • Weekly reports │
│  • Alerts        │ │    parsing   │ │  • Negotiation    │
│  • Transactions  │ │  • Price     │ │    emails         │
│  • Preferences   │ │    extraction│ │                  │
│                  │ │  • Negotiate  │ │                  │
│                  │ │    drafts    │ │                  │
└──────────────────┘ └──────────────┘ └──────────────────┘

                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                                 │
│                                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐ │
│  │ Gmail API   │  │ Sentry      │  │ PostHog     │  │ Inngest   │ │
│  │ (read-only  │  │ (error      │  │ (product    │  │ (job      │ │
│  │  inbox scan)│  │  tracking)  │  │  analytics) │  │  queue)   │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.3 File / Folder Structure

```
subscriptionguard/
├── .env.example                      # Environment variable template
├── .env.local                        # Local secrets (git-ignored)
├── .gitignore
├── next.config.js                    # Next.js + PWA config
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── vercel.json                       # Vercel deployment config
│
├── app/                              # Next.js App Router
│   ├── (marketing)/
│   │   ├── page.tsx                  # Landing page
│   │   ├── pricing/page.tsx          # Pricing page
│   │   └── layout.tsx
│   ├── (app)/
│   │   ├── dashboard/
│   │   │   ├── page.tsx              # Main dashboard
│   │   │   ├── subscriptions/
│   │   │   │   ├── page.tsx          # Subscription list
│   │   │   │   └── [id]/page.tsx     # Individual subscription detail
│   │   │   ├── alerts/
│   │   │   │   └── page.tsx          # Price alerts & trial warnings
│   │   │   ├── settings/
│   │   │   │   └── page.tsx          # User preferences, approval settings
│   │   │   └── layout.tsx            # App shell with sidebar nav
│   │   ├── auth/
│   │   │   ├── signin/page.tsx
│   │   │   └── callback/route.ts     # OAuth callback handler
│   │   └── layout.tsx                # Authenticated layout
│   ├── onboarding/
│   │   ├── step-1/page.tsx           # Connect email
│   │   ├── step-2/page.tsx           # First scan preview
│   │   ├── step-3/page.tsx           # Review detected subscriptions
│   │   └── layout.tsx
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts
│   │   ├── scan/route.ts             # Trigger email scan
│   │   ├── subscriptions/route.ts    # CRUD for subscriptions
│   │   ├── negotiate/route.ts        # Initiate negotiation for one sub
│   │   ├── cancel/route.ts           # Navigate to cancellation page
│   │   ├── alerts/route.ts           # CRUD for user alerts
│   │   ├── webhooks/stripe/route.ts  # Stripe webhook handler
│   │   └── webhooks/resend/route.ts  # Resend inbound webhook (for replies)
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # Root redirect
│   └── globals.css
│
├── src/
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts             # Browser Supabase client
│   │   │   ├── server.ts             # Server Supabase client
│   │   │   └── middleware.ts         # Auth middleware
│   │   ├── gmail/
│   │   │   ├── scanner.ts            # Gmail API scan logic
│   │   │   ├── parser.ts             # LLM-based email parsing
│   │   │   └── types.ts              # Email/subscription types
│   │   ├── ai/
│   │   │   ├── classify.ts           # Classify emails as subscription-related
│   │   │   ├── extract.ts            # Extract subscription details (name, amount, date)
│   │   │   ├── negotiate.ts          # Generate negotiation email drafts
│   │   │   └── detect-price-change.ts # Detect price increase emails
│   │   ├── stripe/
│   │   │   ├── client.ts             # Stripe SDK wrapper
│   │   │   └── webhooks.ts           # Webhook event handlers
│   │   ├── email/
│   │   │   ├── resend.ts             # Resend client wrapper
│   │   │   ├── templates/
│   │   │   │   ├── weekly-report.ts  # Weekly savings email
│   │   │   │   ├── price-alert.ts    # Price increase notification
│   │   │   │   ├── trial-warning.ts  # Free trial expiring
│   │   │   │   └── negotiation-reply.ts # Negotiation confirmation
│   │   │   └── sender.ts             # Email send orchestration
│   │   ├── inngest/
│   │   │   ├── client.ts             # Inngest client
│   │   │   └── functions/
│   │   │       ├── scan-inbox.ts     # Periodic inbox scan job
│   │   │       ├── check-trials.ts    # Trial expiry checker
│   │   │       └── price-monitor.ts   # Price change monitor
│   │   └── utils/
│   │       ├── categories.ts         # Subscription category taxonomy
│   │       ├── pricing.ts            # Price extraction and normalization
│   │       └── dates.ts              # Date parsing for billing cycles
│   ├── components/
│   │   ├── ui/                       # shadcn/ui components
│   │   ├── dashboard/
│   │   │   ├── SubscriptionCard.tsx
│   │   │   ├── SavingsCounter.tsx    # "You saved $X this month"
│   │   │   ├── AlertFeed.tsx         # Recent alerts list
│   │   │   └── QuickActions.tsx      # Scan, negotiate, cancel buttons
│   │   ├── subscriptions/
│   │   │   ├── SubscriptionList.tsx
│   │   │   ├── SubscriptionDetail.tsx
│   │   │   ├── CancelFlow.tsx        # Guided cancellation flow
│   │   │   └── NegotiationModal.tsx  # Review & approve negotiation
│   │   ├── onboarding/
│   │   │   ├── EmailConnect.tsx      # Gmail OAuth button
│   │   │   ├── ScanProgress.tsx      # Animated scan progress
│   │   │   └── ReviewDetected.tsx    # Approve/reject detected subscriptions
│   │   └── shared/
│   │       ├── Header.tsx
│   │       ├── Sidebar.tsx
│   │       ├── PricingToggle.tsx     # Monthly/annual switch
│   │       └── EmptyState.tsx
│   └── types/
│       ├── subscription.ts
│       ├── alert.ts
│       ├── user.ts
│       └── api.ts
│
├── supabase/
│   ├── migrations/
│   │   ├── 001_initial_schema.sql
│   │   ├── 002_add_alerts.sql
│   │   ├── 003_add_transactions.sql
│   │   └── 004_add_preferences.sql
│   └── config.toml
│
├── scripts/
│   ├── seed-categories.ts            # Seed subscription categories
│   ├── test-email-parser.ts          # Test LLM parsing on sample emails
│   └── scan-sample.ts                # Test Gmail scan with sample user
│
├── __tests__/
│   ├── lib/
│   │   ├── gmail/
│   │   │   ├── parser.test.ts
│   │   │   └── scanner.test.ts
│   │   ├── ai/
│   │   │   ├── classify.test.ts
│   │   │   └── extract.test.ts
│   │   └── email/
│   │       └── templates.test.ts
│   └── components/
│       ├── dashboard/
│       │   └── SavingsCounter.test.tsx
│       └── subscriptions/
│           └── CancelFlow.test.tsx
│
├── public/
│   ├── images/
│   │   ├── logo.svg
│   │   ├── og-image.png              # Social sharing
│   │   └── ph-thumbnail.png          # Product Hunt listing image
│   ├── manifest.json                 # PWA manifest
│   └── sw.js                         # Service worker (PWA)
│
├── middleware.ts                     # Auth middleware (Supabase)
├── .eslintrc.json
├── .prettierrc
└── README.md
```

### 2.4 MVP Feature Breakdown

#### P0 — Must-Have (Ship With)

| # | Feature | Description |
|---|---|---|
| 1 | **Email Connect (OAuth)** | User connects Gmail via OAuth. One-click flow. Read-only access — no email sending yet. |
| 2 | **Inbox Scan Engine** | Scan inbox for subscription-related emails. LLM classifies each email as subscription receipt, trial confirmation, renewal notice, price increase, or cancellation confirmation. |
| 3 | **Subscription Detection** | Extract subscription name, amount, billing cycle, next billing date, and category from email receipts. De-duplicate and merge duplicates. |
| 4 | **Dashboard** | Show all detected subscriptions with amount, frequency, next billing date, annual cost. Show total monthly/annual spend. |
| 5 | **Price-Change Alerts** | Detect emails about price increases. Alert user before the new price hits. |
| 6 | **Trial Expiry Warnings** | Detect free trial start dates. Alert user 3 days and 1 day before trial converts to paid. |
| 7 | **Guided Cancellation Flow** | User clicks "Cancel" → SubscriptionGuard opens the provider's cancellation page in a new tab and provides step-by-step instructions (phone number, chat link, what to expect). Does NOT execute cancellation autonomously. |
| 8 | **User Accounts & Auth** | Supabase Auth. Email/password and Google OAuth. |
| 9 | **Pricing & Billing** | Stripe integration for $5/month (individual) and $12/month (family). Free tier: 14-day trial with full features. |
| 10 | **Weekly Savings Report Email** | Resend-delivered email showing money saved, subscriptions at risk, and upcoming charges. |

#### P1 — Should-Have (Ship in v1.1–v1.2, within 4 weeks of launch)

| # | Feature | Description |
|---|---|---|
| 11 | **Negotiation Email Drafts** | LLM generates a personalized negotiation email for subscription renewals. User reviews, edits, and sends. (Full autonomous sending comes later.) |
| 12 | **Category Organization** | Auto-categorize subscriptions (Streaming, Software, SaaS, Fitness, News, etc.) with filterable dashboard. |
| 13 | **Savings Tracking** | Track money saved from cancelled subscriptions and successful negotiations. Leaderboard-style "Total Saved" counter. |
| 14 | **Family Plan** | Up to 5 accounts, shared dashboard, family-level savings total. |
| 15 | **PWA Install Prompt** | "Add to Home Screen" prompt for mobile users. Offline dashboard viewing. Push notifications for alerts. |
| 16 | **Gmail Inbox Tabs Filtering** | Allow users to exclude Promotions / Social tabs from scan scope. |

#### P2 — Nice-to-Have (v2.0+)

| # | Feature | Description |
|---|---|---|
| 17 | **Bank Integration (Plaid)** | Connect bank accounts to detect subscription charges that don't send email receipts. |
| 18 | **Autonomous Negotiation** | After the draft-send pattern is validated, add one-click "send for me" for negotiation emails. |
| 19 | **Autonomous Cancellation** | After guided cancellation is validated and legal review is complete, add automated cancellation for low-risk providers. |
| 20 | **Mobile Native Apps** | iOS and Android apps once PWA retention data justifies it. |
| 21 | **Provider-Specific Templates** | Pre-built negotiation scripts per provider (Netflix, Spotify, Adobe, etc.) optimized by community feedback. |
| 22 | **Subscription Health Score** | Composite score per subscription (usage likelihood, price fairness, competitor alternatives). |
| 23 | **Referral Program** | "Refer a friend, both get 1 month free." Built-in referral codes and tracking. |
| 24 | **API Access** | Developer API for programmatic subscription management (v2 monetization). |

### 2.5 What to Explicitly NOT Build in v1

These are deliberate exclusions, not forgotten features:

1. **Bank/credit card integration (Plaid, etc.)** — Adds significant compliance surface area. Email detection covers 80%+ of the use case. Bank integration is a v2 feature validated by demand.
2. **Autonomous cancellation execution** — Legal/regulatory risk. State-level autopay laws (California, New York, others) require specific cancellation flows. Guided cancellation (open page + instructions) is the safe starting point. Autonomous execution comes after v1 validation.
3. **Autonomous negotiation sending** — Same legal risk profile as autonomous cancellation. Draft-and-review is the safe pattern. Autonomous send is v1.1+ after 500+ successful manual sends.
4. **Native mobile apps** — PWA covers the mobile use case. Build native only if PWA retention data shows it's needed. Development cost is ~3× for native vs. PWA.
5. **Multi-currency / international billing** — Start with USD. Expand only when user demand is documented.
6. **Bank-account-linked subscription detection via Open Banking** — Same as Plaid exclusion. Not needed for MVP.
7. **Team/enterprise plans** — Focus on consumer/family. Enterprise is a separate product line.
8. **AI chatbot for general finance questions** — Narrow scope. SubscriptionGuard manages subscriptions, not finances. Don't become a general finance assistant.

### 2.6 Detailed Task List with Time Estimates

**Assumptions:**
- 1 full-stack developer (this plan)
- Part-time: 1 designer (first 4 weeks only), 1 copywriter/marketer (pre-launch weeks)
- Tech stack: Next.js + Supabase + OpenAI + Stripe + Resend + Gmail API

#### Phase 1: Foundation (Weeks 1–2)

| Task | Est. Time | Dependencies |
|---|---|---|
| Project scaffolding: Next.js, Tailwind, shadcn/ui, TypeScript | 1 day | None |
| Supabase project setup, schema design, migrations | 2 days | None |
| Auth system: email/password + Google OAuth | 1.5 days | Supabase setup |
| Stripe account setup, product/price creation, webhook handler | 1 day | None |
| Resend account setup, domain verification, email template system | 1 day | None |
| Environment config, CI/CD (Vercel preview deploys) | 0.5 days | None |
| **Phase 1 total** | **7 days** | |

#### Phase 2: Core Backend — Email Engine (Weeks 2–4)

| Task | Est. Time | Dependencies |
|---|---|---|
| Gmail OAuth integration (read-only scope) | 2 days | Auth system |
| Gmail API scan: fetch recent emails, filter by date range | 1 day | Gmail OAuth |
| LLM email classification prompt (receipt, trial, renewal, price-up, cancel) | 2 days | OpenAI API key |
| LLM entity extraction prompt (name, amount, date, cycle, provider URL) | 2 days | LLM classification |
| Subscription de-duplication logic (merge same-provider entries) | 1.5 days | Entity extraction |
| Subscription category taxonomy and auto-tagging | 1 day | Entity extraction |
| Database models: subscriptions, scans, alerts tables | 1 day | Supabase schema |
| API routes: POST /api/scan, GET /api/subscriptions | 2 days | All above |
| **Phase 2 total** | **12.5 days** | |

#### Phase 3: Core Frontend — Dashboard (Weeks 4–6)

| Task | Est. Time | Dependencies |
|---|---|---|
| Landing page (marketing): hero, how-it-works, social proof placeholders | 2 days | None |
| Pricing page with Stripe Checkout integration | 1.5 days | Stripe setup |
| Authenticated app shell: sidebar, header, responsive layout | 1.5 days | Auth system |
| Onboarding flow: connect email → scan → review detected subs → done | 3 days | Email engine |
| Dashboard: subscription cards, total spend counter, alert feed | 3 days | API routes |
| Subscription detail page: timeline, billing history, actions | 2 days | Dashboard |
| Guided cancellation flow: open provider URL, step-by-step instructions | 2 days | None |
| Price-change alert detection + notification display | 1.5 days | LLM price-change detection |
| Trial expiry warning: detect trial start, countdown display | 1 day | Entity extraction |
| User settings page: notification preferences, approval rules | 1 day | None |
| **Phase 3 total** | **18.5 days** | |

#### Phase 4: AI Features — Negotiation Engine (Weeks 6–8)

| Task | Est. Time | Dependencies |
|---|---|---|
| Negotiation email prompt design (tone, personalization, provider-specific) | 2 days | LLM API |
| Negotiation API route: generate draft, store in DB, allow user review | 1.5 days | API routes |
| Negotiation modal: review draft, edit, send via Resend or copy | 2 days | Frontend |
| Email template: weekly savings report | 1 day | Resend |
| Email template: price-change alert | 0.5 days | Resend |
| Email template: trial expiry warning | 0.5 days | Resend |
| Inngest setup: scheduled jobs for periodic inbox scans | 2 days | Inngest account |
| Scan scheduler: scan user inbox every 24h for new subscriptions | 1 day | Inngest + Gmail API |
| Price monitor: check for price increase emails daily | 1 day | Inngest |
| Trial monitor: check for upcoming trial expiries daily | 0.5 days | Inngest |
| Savings tracker: track money saved (cancellations + negotiated discounts) | 1.5 days | Database |
| **Phase 4 total** | **13 days** | |

#### Phase 5: Polish, Testing & Launch Prep (Weeks 9–12)

| Task | Est. Time | Dependencies |
|---|---|---|
| Error handling & edge cases (no email found, parse failures, auth expiry) | 2 days | All above |
| Sentry error tracking integration | 0.5 days | Sentry account |
| PostHog analytics integration (funnel, activation tracking) | 1 day | PostHog account |
| End-to-end testing of core flows | 2 days | All above |
| Unit tests for email parser, LLM extraction, pricing logic | 2 days | All above |
| PWA config: manifest, service worker, install prompt | 1 day | Frontend |
| Performance optimization (image optimization, lazy loading, bundle size) | 1.5 days | Frontend |
| Accessibility audit (keyboard nav, screen reader, color contrast) | 1 day | Frontend |
| Legal: Terms of Service, Privacy Policy, Data Processing Agreement | 1.5 days | None (use template + customize) |
| Security review: OAuth scopes, data encryption, RLS policies | 1 day | Supabase |
| Landing page copy refinement for Product Hunt | 1 day | None |
| Product Hunt listing assets (thumbnail, description, tags) | 1 day | None |
| Beta testing with 20–50 friends/beta users | 3 days | Live deploy |
| Bug fixes from beta | 2 days | Beta feedback |
| **Phase 5 total** | **19.5 days** | |

### 2.7 Build Timeline Summary

| Phase | Weeks | Duration | Cumulative |
|---|---|---|---|
| Foundation | 1–2 | 7 working days | Day 7 |
| Email Engine | 2–4 | 12.5 working days | Day 19.5 |
| Dashboard | 4–6 | 18.5 working days | Day 38 |
| Negotiation Engine | 6–8 | 13 working days | Day 51 |
| Polish & Launch Prep | 9–12 | 19.5 working days | Day 70.5 |

**Total: ~10 weeks (70 working days) with one full-stack developer.**

**With a 2-person team** (1 full-stack + 1 designer/frontend), compress to **7–8 weeks** by parallelizing Phase 3 (designer does frontend while developer builds the email engine).

**Recommended team composition:**
- Solo developer: 10–12 weeks, full build
- 2-person team (dev + designer/frontend): 7–8 weeks
- 3-person team (dev + frontend + part-time marketer): 6–7 weeks

### 2.8 Infrastructure & Deployment Plan

**Hosting & Deployment:**

| Component | Service | Plan | Monthly Cost |
|---|---|---|---|
| Frontend + API | Vercel | Pro | $20 |
| Database + Auth | Supabase | Pro | $25 |
| LLM API | OpenAI | Pay-as-you-go | ~$40–80 |
| Email (outbound) | Resend | Pro | $20 |
| Email (inbound scan) | Gmail API | Free tier | $0 |
| Job Scheduler | Inngest | Free tier (up to 10k steps/mo) | $0 |
| Error Tracking | Sentry | Team | $26 |
| Product Analytics | PostHog | Free tier (up to 1M events/mo) | $0 |
| CDN / Images | Vercel Image Optimization | Included in Pro | $0 |
| **Total infrastructure** | | | **~$131–171/mo** |

**Deployment Pipeline:**
1. Every PR → Vercel preview deployment
2. Main branch → Vercel production (auto-deploy)
3. Supabase migrations run via `supabase db push` in CI
4. Stripe webhooks point to production API route
5. Resend webhooks point to production API route

**Data Security:**
- All data encrypted at rest (Supabase default) and in transit (HTTPS)
- Gmail OAuth tokens stored encrypted in Supabase (use `pgcrypto`)
- Row Level Security (RLS) policies on all tables — users can only access their own data
- LLM API calls strip PII (email body sent to OpenAI, but email addresses and names are redacted in the prompt context unless needed for entity extraction)
- No data sold to third parties — explicit in Privacy Policy

### 2.9 Cost Estimate for Running the Service

| Cost Category | Monthly (Month 1–3) | Monthly (Month 4–12, at 500 users) | Notes |
|---|---|---|---|
| Infrastructure (Vercel + Supabase + Sentry) | $131 | $250 | Scales with API route invocations |
| LLM API (email parsing + negotiation) | $40–80 | $200–400 | ~1,000 scans/mo × 50 emails/scan = 50K LLM calls |
| Resend (outbound email) | $20 | $50 | Weekly reports + alerts + negotiations |
| Stripe fees (2.9% + $0.30 per transaction) | ~$10 | ~$125 | Revenue-dependent; at 500 users × $5 = $2,500/mo |
| Domain, misc | $5 | $5 | |
| **Total fixed costs** | **~$196–236** | **~$625–830** | |
| **Total variable costs** | | | |
| Support tools (Intercom or similar) | $0 | $50 | Add when support volume warrants |
| **Grand total** | **~$200–250/mo** | **~$700–900/mo** | |

**Break-even at 500 users paying $5/month:**
- Revenue: 500 × $5 = $2,500/month
- Total costs (month 6): ~$800/month
- Net: ~$1,700/month
- With 1,000 paying users: $5,000 revenue, ~$900 costs = $4,100/mo

---

## 3. Product Hunt Launch Plan

### 3.1 Pre-Launch Timeline: 8 Weeks Before Launch

SubscriptionGuard's launch is treated as a data-gathering exercise for relaunches. The first launch validates the pitch, the second refines it, and by v3.0 the product is positioned to win top-5 consistently. **97% of solo founders never relaunch within 12 months** — this plan breaks that pattern by design ([ZeroCrew Blog](https://zerocrew.ai/learn/product-hunt-launch)).

#### Week 8 (8 weeks before launch) — Foundation

- [ ] **Set a launch date:** Sunday, 12:01 AM Pacific Time. This is non-negotiable. Weekend launches need **377 upvotes** for #1 versus **417** on a weekday — a 10% lower threshold ([Hunted.Space](https://hunted.space/product-hunt-in-data/2026)). Sunday has a 6.9% top-5 success rate versus Tuesday's 2.9% ([PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)).
- [ ] **Pick the hunter:** The PHBench model shows the hunter accounts for **38% of predicted rank** — more than copy, media, or the first comment combined. Choose someone with a track record in AI Agents, fintech, or productivity. A featured hunter increases featuring probability from 3.2% baseline ([PHBench Analytics](https://phbench.com/analytics)).
- [ ] **Category selection:** AI Agents (primary tag). If API is live at launch, add Developer Tools as secondary. Avoid generic "Productivity" (1.5% top-5 rate) or "AI" (flooded).
- [ ] **Build the waitlist landing page** with email capture. Copy: "Your AI agent that manages subscriptions. Join 2,000+ on the waitlist." Include a demo GIF or Loom of the core flow.
- [ ] **Begin Product Hunt community engagement:** Comment on 5–10 launches per week in AI Agents, Developer Tools, and Productivity categories. Build visibility without being promotional. Answer questions in the Forums.

#### Week 7 — Content & Community

- [ ] **Write the Product Hunt launch post draft.** Structure for comments, not features:
  - Problem: "I found $312/month in subscriptions I forgot about. Most tools just show you the problem. We solve it."
  - How it works: 3-step flow (connect email → AI scans → agent negotiates/cancels)
  - The "ask": "What subscription should we negotiate next? Drop it in the comments."
  - This structure generates genuine discussion, which drives the algorithm. Products with 40+ comments reach the daily top 5 at **82.8%** ([PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)).
- [ ] **Produce demo assets:**
  - 60-second demo GIF showing: connect email → scan → see subscriptions → cancel a trial
  - Screenshot carousel: dashboard, alert, cancellation flow, savings counter
  - Optional: 2-minute Loom walkthrough (makers who post a video get algorithmic favor)
- [ ] **Start building the Supporter Network:**
  - Target: 200 warm supporters by launch day
  - Post in relevant subreddits (r/selfhosted, r/personalfinance, r/startups, r/SideProject) with value-first posts, not promotional ones
  - Share on Indie Hackers, Hacker News Show HN, Dev.to
  - Each post includes a link to the waitlist (not PH — save PH traffic for launch day)
- [ ] **Build an email list:** Target 500+ subscribers before launch. Each subscriber is a potential launch-day upvote from an established PH member ([Uprows Hub Blog](https://uprowshub.com/blog/email-list-product-hunt-launch)).

#### Week 6 — Outreach & Amplification

- [ ] **Identify 30–50 high-value contacts** who will be genuinely interested: founders, indie hackers, journalists, influencers in the AI/fintech space.
- [ ] **Send personal DMs the week before launch.** A personal message to 30–50 people converts at **30–60%** — the single highest-ROI action of the entire launch ([LaunchBuff Blog](https://launchbuff.com/blog/how-to-get-traction-before-product-hunt)).
- [ ] **Engage with potential hunters:** If the selected hunter has a following, engage their content on PH and Twitter to warm up the relationship.
- [ ] **Create a "launch team" Discord/Slack channel** for the 30–50 contacts. Coordinate the launch day. This is not a "vote exchange" — it's a community of people who genuinely want to see the product succeed.
- [ ] **Write 3 teaser tweets/X posts** about the problem space (subscription waste, price-gouging) without mentioning SubscriptionGuard yet. Build context.

#### Week 5 — Final Push

- [ ] **Send the "heads up" email** to the waitlist: "We're launching on Product Hunt this Sunday. Here's the link." Include a clear ask: "If you have a Product Hunt account, an upvote would mean the world. If not, sharing with someone who does helps too."
- [ ] **Email list launches see 2.3× more upvotes** than social-only launches ([IndieLaunch Club](https://indielaunch.club/blog/how-to-get-upvotes-product-hunt)).
- [ ] **Finalize all PH listing assets:**
  - Thumbnail: clean, readable on mobile. Show the savings number prominently.
  - Description: Problem → Solution → "Try it" CTA. Under 200 characters for the teaser.
  - Tags: AI Agents (primary), Developer Tools (secondary if API is live), SaaS (tertiary).
- [ ] **Finalize the maker comment.** This is the highest-leverage action on launch day. Products with a strong first comment show **~166% more upvotes** ([GenerateIdeas.app Blog](https://www.generateideas.app/blog/product-hunt-launch-guide)). The comment should:
  - Introduce yourself and the team
  - Tell the origin story (why you built this)
  - Share one specific metric ("In beta, we saved users $47K in subscriptions last month")
  - Ask a specific question to spark comments ("What's the most annoying subscription you're stuck with?")
- [ ] **Prepare the launch day schedule** (see Section 3.2 below).
- [ ] **Announce the launch date on Twitter/X and LinkedIn.** Include the countdown.

#### Week 4 — Final Week

- [ ] **Send personal DMs** to the top 10–15 contacts 48 hours before launch. Not a mass email — personalized.
- [ ] **Post a "launching tomorrow" reminder** to the waitlist email list.
- [ ] **Post a teaser tweet:** "Tomorrow, we launch SubscriptionGuard on Product Hunt. The AI agent that cancels subscriptions so you don't have to. Link in bio at midnight PT."
- [ ] **Ensure the product is production-ready:**
  - No broken flows
  - Error pages are styled
  - Stripe test mode works end-to-end
  - Onboarding completes successfully with a fresh account
- [ ] **Prepare launch day support:** Have 1–2 team members available to respond to comments in real-time during the first 4–6 hours.

#### Weeks 1–3 — Extended Warm-Up (If Starting from Zero)

If the team has no existing audience:
- [ ] Post "build in public" content on Twitter/X and LinkedIn showing progress
- [ ] Write 2–3 blog posts about the subscription waste problem (SEO + audience building)
- [ ] Engage in r/selfhosted, r/personalfinance, r/startups with genuine contributions
- [ ] Target: by launch day, have at least 500 email subscribers and 200 PH community interactions

### 3.2 Launch Day Schedule — Hour by Hour (First 24 Hours)

**Launch: 12:01 AM Pacific Time (Saturday night / Sunday morning)**

The first 4 hours are decisive. By 4 AM PT, the eventual #1 already has approximately **40% of its end-of-day upvotes** (Hunted.Space). By 8 AM, median is 216. By noon, median is 267.

| Time (PT) | Time (UTC) | Action | Notes |
|---|---|---|---|
| **12:01 AM** | 8:01 AM | Submit listing to Product Hunt | Wait for approval (usually < 15 min). PH team reviews within hours, not instantly. |
| **12:05 AM** | 8:05 AM | Post the maker comment | This is #1 priority. Do not delay. 70% of winners posted one ([GenerateIdeas.app Blog](https://www.generateideas.app/blog/product-hunt-launch-guide)). |
| **12:05 AM** | 8:05 AM | Tweet: "🚀 We just launched on @ProductHunt! SubscriptionGuard — the AI agent that manages your subscriptions, negotiates bills, and cancels what you don't use. Link in bio. Would love your upvote if you're on PH." | Tag Product Hunt, use #buildinpublic #AI #SaaS |
| **12:10 AM** | 8:10 AM | Notify the launch team channel | "We're live! Here's the link: [PH URL]. Upvote + comment appreciated. Please don't mass-DM people — just share organically." |
| **12:15 AM** | 8:15 AM | Post to waitlist email list | Subject: "🚀 We just launched on Product Hunt" with direct PH link. Clear ask: upvote if you have a PH account. |
| **12:30 AM** | 8:30 AM | Post on Indie Hackers | "After 10 weeks of building, we just launched SubscriptionGuard on Product Hunt..." |
| **1:00 AM** | 9:00 AM | Post on Hacker News (Show HN) | "Show HN: SubscriptionGuard – AI Agent That Manages and Cancels Your Subscriptions" |
| **2:00 AM** | 10:00 AM | Post in r/SideProject, r/startups | Value-first post: "I built an AI that found $312/month in subscriptions I forgot about" |
| **3:00 AM** | 11:00 AM | Check PH comments. Respond to every one. | Early comments set the tone. Be genuine, not promotional. |
| **4:00 AM** | 12:00 PM | First velocity check | Are upvotes arriving? Is the comment count growing? If below pace, send 5–10 personal DMs to high-value contacts. |
| **5:00 AM** | 1:00 AM+1 | Respond to HN comments | HN traffic drives early upvotes. Engage earnestly. |
| **6:00 AM** | 2:00 AM+1 | Check-in with launch team | Coordinate organic sharing from their networks. |
| **8:00 AM** | 4:00 AM+1 | Second wave: Twitter thread | "We launched on @ProductHunt last night and already saved beta users $47K in subscriptions. Here's what we learned..." |
| **9:00 AM** | 5:00 AM+1 | LinkedIn post from founder | Personal story + PH link. Founders posting personally drives higher-quality upvotes. |
| **10:00 AM** | 6:00 AM+1 | Reply to all new PH comments | Aim for < 30 min response time on each comment. |
| **12:00 PM** | 8:00 AM+1 | Mid-day push: share on relevant Discord servers | Self-hosted communities, indie hacker groups, fintech communities. Value-first, not spam. |
| **2:00 PM** | 10:00 AM+1 | Check ranking position | If in top 5: reinforce with additional sharing. If not yet visible: send 10 more personal DMs. |
| **4:00 PM** | 12:00 PM+1 | Respond to all new comments, including negative ones | Negative comments are opportunities. Address concerns publicly and honestly. |
| **6:00 PM** | 2:00 PM+1 | Share 2–3 tweets from users (if any early users exist) | Social proof compounds. "Just cancelled my forgotten Spotify sub thanks to @SubscriptionGuard — saved me $10/month." |
| **8:00 PM** | 4:00 PM+1 | Respond to every remaining comment | Exhaust the comment queue. Every reply keeps the product in algorithmic consideration. |
| **10:00 PM** | 6:00 PM+1 | Final push: notify anyone who hasn't yet upvoted | Gentle reminder to launch team and email list. |
| **11:30 PM** | 7:30 PM+1 | Final comment responses | Keep engaging until the 24-hour window closes. |
| **12:00 AM** | 8:00 AM+2 | **24 hours complete.** Record final rank, upvotes, comments. | Begin the post-launch plan immediately. |

**Key principles for launch day:**
- **First comment is non-negotiable.** Post it within 5 minutes of listing approval.
- **Respond to every comment.** The algorithm weights comment engagement. Every reply is a signal.
- **Quality > quantity of upvotes.** 63% of upvotes should come from existing PH users, not new accounts created on launch day ([IndieLaunch Club](https://indielaunch.club/blog/how-to-get-upvotes-product-hunt)). A well-timed upvote from an established member (orange/red/green icon) carries more weight than 10 from new accounts.
- **Spread, don't spike.** Distribute sharing across the 24-hour window. Pacing beats spike-dumping.

### 3.3 Post-Launch 30-Day Plan

The 80–90% traffic drop after 72 hours is normal — it's physics, not failure ([dev.to](https://dev.to/iris1031/after-product-hunt-launch-7-ways-to-keep-the-momentum-going-1120)). The products that convert a launch into lasting growth treat launch day as **Day 1 of a 30-day campaign**.

| Week | Actions | Goals |
|---|---|---|
| **Week 1 (Days 1–7)** | • Write and publish the retrospective blog post ("How we ranked #X on Product Hunt and what we learned") — ranks fast for "SubscriptionGuard on Product Hunt" searches. • Respond to all remaining PH comments. • Send a "thank you" email to the launch team. • Post on Twitter/LinkedIn: launch results, "we're live, come try it." • Begin onboarding new users from PH traffic. | Convert PH traffic to signups. Target 20–30% activation rate from PH visitors. |
| **Week 2 (Days 8–14)** | • Publish the retrospective on Indie Hackers, Dev.to, Medium. • Begin content marketing: "The $200/month subscription tax — how I found and cancelled mine" (SEO article). • Reach out to 10–15 micro-influencers in the personal finance / AI space for reviews. • Post on r/personalfinance with a genuine story (not promotional). • A/B test the PH listing: try different description copy and observe CTR. | Build organic traffic. Target 100–200 new signups from content. |
| **Week 3 (Days 15–21)** | • Build a comparison page: "SubscriptionGuard vs. Rocket Money vs. Truebill" — converts **10× better than blog posts** once the product has a category ([PHLaunchKit](https://phlaunchkit.com/seo-for-saas-after-launch)). • Publish on G2 and Capterra (free listings). Target: 25+ reviews with 4.5+ average. • Submit to Directories: SaaSHub, AlternativeTo, Slashdot. • Begin Reddit distribution: post helpful content in r/personalfinance, r/frugal. | Establish review presence. Target 25 G2 reviews. |
| **Week 4 (Days 22–30)** | • Publish a "pillar post": "The Complete Guide to Subscription Management in 2026" (3,000+ words, SEO-optimized). • Launch referral program: "Refer a friend, both get 1 month free." • Begin planning the v1.1 features based on PH feedback. • Analyze PH comments for feature requests and objections — these shape v1.1 messaging. | Build SEO foundation. Launch referral program. |

### 3.4 Specific Ranking Signals to Optimize For

Based on the PHBench model (9,306 launches) and PandorLabs data:

| Signal | Weight | Optimization Strategy |
|---|---|---|
| **Hunter (38%)** | Highest | Choose a hunter with a track record in AI Agents or fintech. Provide them with a compelling story and demo in advance. |
| **Category/Topic (18%)** | High | Tag as AI Agents (primary). Add Developer Tools if API ships. Narrow tags outperform generic ones. |
| **Launch Day (17.7%)** | High | Sunday launch. 12:01 AM PT start. Weekend top-5 rate is 47.9% (Saturday) / 53.2% (Sunday) vs. 21–34% on weekdays ([LaunchPact](https://www.launchpact.io/product-hunt-statistics)). |
| **Makers (10.7%)** | Medium | Complete founder profiles on PH. Include relevant background. Multiple makers increase credibility. |
| **Copy (5.2%)** | Medium | Lead with the outcome, not the feature. "Saved users $47K last month" > "AI-powered subscription management." |
| **Links (5.1%)** | Medium | Include a live demo link, not just a website. PH embeds previews — make it count. |
| **Media (3.7%)** | Low | A demo GIF or 60-second video embedded in the listing. |
| **First Comment (1.6%)** | Low (but high practical impact) | Post the maker comment within 5 minutes. It sets the tone and drives engagement. |
| **Comments (indirect)** | Very high | Products with 40+ comments reach top 5 at 82.8%. Every comment is a ranking signal. |

**The counterintuitive insight:** Founders overinvest in launch-day copy polish while underinvesting in the hunter — the factor that accounts for 38% of predicted rank ([PHBench Analytics](https://phbench.com/analytics)). Spending time finding the right hunter and building a pre-launch audience is worth more than any amount of tagline refinement.

### 3.5 Content & Messaging Strategy

**Launch post structure (copy that drives comments):**

```
SubscriptionGuard — Your AI Agent for Subscriptions

The average person has 12-15 active subscriptions and forgets about $200/month in 
zombie charges. Most tools show you the problem. We solve it.

Connect your Gmail. Our AI scans for every subscription, detects price increases 
before they hit your statement, and negotiates with providers on your behalf — 
all without you lifting a finger beyond the initial approval.

In beta with 200 users, we've saved $47,000 in unnecessary subscriptions and 
negotiated $12,000 in discounts.

→ Try it free for 14 days
→ Demo video: [embedded]
→ What subscription should we negotiate next? Drop it below 👇

#AI_Agents #SaaS #PersonalFinance
```

**What makes this copy work:**
1. Opens with a specific number ("$200/month in zombie charges") — concrete, not abstract
2. Names the competitor failure mode ("shows you the problem" vs "solves it")
3. Provides social proof with a specific dollar figure ("$47,000 saved")
4. Ends with a specific ask ("What subscription should we negotiate next?") — this generates comments

**Post-launch content pillars:**
- **Problem content:** "I found $312 in forgotten subscriptions in 2 minutes" — shareable, relatable
- **How-to content:** "How to cancel any subscription without calling customer service"
- **Social proof:** User testimonials, savings screenshots, negotiation success stories
- **Comparison content:** "SubscriptionGuard vs. Rocket Money: which actually saves you money?"
- **Newsjacking:** When a provider raises prices (Netflix, Spotify, Adobe), publish "How to fight back" content

### 3.6 Community Preparation Plan

**Weeks 8–4 before launch:**

| Community | Action | Timeline |
|---|---|---|
| **Product Hunt** | Comment on 5–10 launches/week in AI Agents, fintech, productivity. Build name recognition. | Weeks 8–4 |
| **Indie Hackers** | Post "building in public" updates weekly. Share learnings. | Weeks 8–4 |
| **Hacker News** | Post 1–2 relevant comments/week. Engage in AI/fintech threads. Avoid self-promotion until launch. | Weeks 8–4 |
| **Reddit** | Engage in r/personalfinance, r/startups, r/SideProject with genuine contributions (not links). 1–2 posts/week. | Weeks 6–4 |
| **Twitter/X** | Post "build in public" content 3x/week. Share screenshots, milestones, learnings. Engage with AI/fintech accounts. | Weeks 8–4 |
| **Discord** | Join AI Agents, Indie Hackers, SaaS-focused Discord servers. Contribute before promoting. | Weeks 8–4 |
| **Email list** | Send 2–3 "behind the scenes" emails. Build anticipation for the launch. | Weeks 4–1 |

**Launch day community activation:**
- **Launch team (30–50 people):** Coordinated organic sharing. Not a mass-DM campaign — a genuine community of early believers.
- **Beta users (200+):** Email them directly. "We're live. Here's the link. Your feedback shaped this."
- **Warm list (500+ email subscribers):** Launch-day email with direct PH link and clear ask.

### 3.7 Relaunch Cadence

**The first launch is a data-gathering exercise.** Don't expect to rank #1 on the first try. Use the feedback to refine the pitch, then relaunch at strategic intervals.

| Launch | Timing | What Changes | Expected Rank |
|---|---|---|---|
| **v1.0 — Launch** | Week 1 | Initial product, basic positioning | Top 5–10 (best case), Top 10–15 (realistic) |
| **v1.1 — First Relaunch** | 4–6 weeks after v1.0 | New feature (negotiation emails, or family plan), refined copy based on feedback, improved demo | Top 3–5 (improved from v1.0 data) |
| **v1.5 — Second Relaunch** | 3–4 months after v1.1 | Mobile PWA launch, savings milestone ("We've now saved users $200K"), new integrations | Top 1–3 |
| **v2.0 — Major Relaunch** | 6–9 months after v1.5 | Autonomous negotiation, bank integration, native mobile apps. Treat as a new product launch. | #1 contender |
| **Annual relaunches** | Every 12 months | Feature milestone, growth milestone, or new product line | Compounding visibility |

**Critical data to collect from each launch:**
- Which comment generated the most upvotes? (Use that angle in the next pitch)
- What objections appeared repeatedly? (Address them in v1.1 copy)
- Which feature did users ask for most? (Prioritize it for v1.1)
- How did the ranking compare to predicted rank? (Refine the hunter/category strategy)

**Why this works:** A fourth launch reaches the top 5 at **6× the rate of a first launch** ([PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)). 97% of solo founders never relaunch — being in the 3% who do creates a compounding advantage.

### 3.8 Success Metrics & Targets

**Launch Day Targets:**

| Metric | Realistic | Target | Stretch |
|---|---|---|---|
| Upvotes | 100–150 | 200 | 310+ (Saturday #1 median) |
| Comments | 15–25 | 40+ | 75+ (#1 median) |
| PH Rank | Top 10 | Top 5 | #1–3 |
| Traffic to site | 500–1,000 visits | 1,500–2,000 visits | 3,000+ visits |
| Signups from PH | 30–60 | 80–120 | 200+ |

**30-Day Post-Launch Targets:**

| Metric | Target |
|---|---|
| Total signups (all channels) | 500–1,000 |
| Activated users (completed onboarding) | 200–400 |
| Free-to-paid conversion | 8–12% |
| Paying customers | 40–100 |
| MRR | $200–500 |
| PH product page visits (organic) | 500–1,000/month (sustained) |
| G2 reviews | 25+ reviews, 4.5+ average |
| Branded search ("SubscriptionGuard") | 100+/month |

**The permanent value:** Even if the first launch doesn't hit #1, the PH product page will rank permanently for brand and "alternatives to" searches, providing a reliable trickle of warm signups for years ([EveryDebut](https://everydebut.com/guides/is-product-hunt-worth-it-2026)).

---

## 4. User Experience Plan

### 4.1 User Journey: Signup to "Aha Moment"

The "aha moment" for SubscriptionGuard is: *"Oh my god, I had no idea I was paying for all of this."* The journey to that moment must be as short and frictionless as possible.

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Land on  │    │  Create  │    │  Connect │    │  See All │    │  "Oh     │
│  homepage │───▶│  account │───▶│  Gmail   │───▶│  my subs │───▶│  my god" │
│          │    │          │    │          │    │          │    │  moment   │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
    5 sec            30 sec           15 sec           10 sec           ← Total: < 2 min

┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Review   │───▶│  Set up  │───▶│  Get     │───▶│  Renew /  │
│  & approve│    │  alerts  │    │  weekly  │    │  expand   │
│  detected │    │          │    │  report  │    │  plan     │
│  subs     │    │          │    │  email   │    │           │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

**Step-by-step flow:**

| Step | Screen | What Happens | Time |
|---|---|---|---|
| 1 | Landing page | User sees value prop: "Find $200/month in hidden subscriptions." CTA: "Start Free Scan." | — |
| 2 | Sign up | Email/password or Google OAuth via Supabase. No credit card required for trial. | 15 seconds |
| 3 | Connect Gmail | "Connect your Gmail" button with clear privacy assurance: "Read-only access. We never send emails without your approval. You can revoke access anytime." OAuth flow. | 10 seconds |
| 4 | Scanning animation | Animated progress: "Scanning your inbox for subscriptions..." with a pulsing animation and status text ("Found receipt from Netflix...", "Detected trial for Adobe..."). Duration: 5–10 seconds. | 8 seconds |
| 5 | Results screen | **THE AHA MOMENT.** Shows a card for each detected subscription: name, logo, monthly cost, next billing date. Total monthly cost prominently displayed. "You're spending $X/month on subscriptions." | — |
| 6 | Review & approve | User reviews each detected subscription, can dismiss false positives (e.g., a one-time purchase misclassified). Approves the rest. | 20–30 seconds |
| 7 | First action | "Your first free trial expires in 3 days — want me to alert you?" User clicks "Yes." Or: "This subscription raised its price by $5 — want us to negotiate?" | 5 seconds |
| 8 | Dashboard | Full dashboard: all subscriptions, total spend, recent alerts, savings counter ("You've saved $0 so far"). This is the recurring view. | — |

**Total time to aha moment: under 2 minutes.**
Users who experience the aha moment within 2 minutes of signup are **3× more likely to convert to paid** than those who take longer ([UXCam](https://uxcam.com/blog/mobile-app-retention-benchmarks)).

### 4.2 Key UX Principles

| Principle | Application |
|---|---|
| **Outcome over process** | Always show the money saved, never just "scanned 50 emails." The dashboard opens with "You're spending $X/month" — not "You have 12 subscriptions." |
| **Frictionless scanning** | The scan should require zero user input beyond connecting Gmail. No "select your email provider" dropdown with 10 options — just "Connect Gmail." Other providers come later. |
| **Actionable alerts** | Every alert includes a one-click action: "Negotiate," "Cancel," "Dismiss." Alerts without actions are ignored. |
| **No dark patterns** | Cancellation must be easy. No "Are you sure?" popups with guilt-tripping copy. If a user wants to cancel, they cancel. Trust > retention. |
| **Transparent AI** | Show which emails were detected, how they were classified, and what the AI found. Users should trust the AI's judgment — trust requires transparency. |
| **Progressive disclosure** | Don't overwhelm the dashboard. Show total spend and recent alerts first. Subscription list, negotiation history, and settings are one click away. |
| **Mobile-first PWA** | 60%+ of users will access from mobile. The PWA must feel native: bottom navigation, swipeable cards, pull-to-refresh. |

### 4.3 Onboarding Flow Details

The onboarding is a 3-step flow embedded in the app, not a separate page:

**Step 1: Connect (The Hook)**
- Big CTA: "Connect your Gmail — takes 10 seconds"
- Subtext: "Read-only access. We never see your password."
- Trust signals: "256-bit encryption," "Your data is never sold," "Revoke access anytime"
- OAuth popup → redirect → success state with checkmark animation

**Step 2: Scan (The Anticipation)**
- Full-screen animated scanner
- Status messages cycle through: "Scanning inbox...", "Found receipts...", "Detecting price changes...", "Classifying subscriptions..."
- Progress bar with estimated time: "About 5 seconds..."
- Completion: "Found 12 subscriptions" with a celebration animation

**Step 3: Review (The Payoff)**
- List of detected subscriptions with:
  - Provider name + logo
  - Monthly cost (highlighted in red if > $20)
  - Next billing date
  - Category badge (Streaming, Software, Fitness, etc.)
  - Confidence indicator (green = high, yellow = medium)
  - Dismiss button (for false positives)
- Total spend banner at top: "You're spending $X/month ($X/year)"
- CTA: "Looks good → Take me to my dashboard"

**Post-onboarding first action:**
- Show one high-priority alert immediately: "Your Spotify trial expires in 2 days. Want me to remind you?"
- This creates the first value moment before the user even reaches the dashboard.

### 4.4 Retention Mechanics

**What makes users stay (and what makes them stay permanently):**

| Retention Lever | How It Works | Why It Works |
|---|---|---|
| **Recurring value discovery** | Every scan finds something new: a forgotten subscription, a price increase, a trial expiring. There's always a new "aha moment." | Variable reward schedule — like slot machines. Each scan is a new opportunity for discovery. |
| **Savings counter** | Persistent "Total Saved" counter visible on every page. Grows with each cancellation and negotiation. | Users are motivated by measurable progress. A growing number creates investment. |
| **Weekly email report** | Every Monday: "This week, SubscriptionGuard saved you $X. Here's what changed." | Out-of-app touchpoint that re-engages users. Email is 40× more effective than social for retention. |
| **Price-change alerts** | "Your Netflix plan just went up $3/month. We can negotiate." | Reactive value — the app does something the user couldn't do themselves. |
| **Trial expiry warnings** | "Your Canva Pro trial expires in 2 days." | Prevents the #1 source of subscription creep (forgotten trials). |
| **Negotiation wins** | "We successfully negotiated your Adobe bill down by 20% ($48/year saved)." | Social proof + personal benefit. Users share these wins. |
| **Habit formation** | Every billing cycle (monthly) is a natural touchpoint. The user expects the app to alert them. | Fixed-interval reinforcement — the most reliable habit-forming pattern. |

**Weekly engagement cycle:**
- Monday: Weekly savings email
- Daily: Price-change and trial-expiry alerts (as needed)
- Monthly: Subscription review reminder — "Take 2 minutes to review your subscriptions"
- Quarterly: "Quarterly subscription audit" — deep scan with recommendations

### 4.5 Churn Prevention

**Why users churn and how to prevent it:**

| Churn Reason | Prevention Strategy |
|---|---|
| "I don't have many subscriptions" | Position the value as "preventing future creep," not just fixing current waste. The app pays for itself by catching just one unwanted renewal. |
| "I forgot about it" | Weekly email reports re-engage users who go quiet. The email includes a specific savings number — impossible to ignore. |
| "It didn't find anything" | Improve scanning accuracy. Add bank integration as a second data source. Show users what *would* happen if they didn't have the app (projected annual waste). |
| "I cancelled everything already" | The job is never done. New subscriptions appear, trials expire, prices increase. The app's value is persistent, not one-time. |
| "I don't trust it with my email" | Transparent privacy policy, OAuth (never store passwords), clear data deletion process. Security badges on the site. |
| "The cancellation didn't work" | Improve guided cancellation instructions. Add provider-specific guidance. Track success rates and surface them. |
| "Too expensive" | At $5/month, the app pays for itself by catching one $5/month subscription the user forgot about. The ROI is self-evident after the first scan. |
| "I use [competitor]" | Differentiate on action vs. tracking. "Rocket Money shows you the problem. We solve it." Position as complementary, not competitive. |

---

## 5. Monetization Plan

### 5.1 Pricing Tiers

**Pricing philosophy:** The app pays for itself by catching one forgotten subscription. Price it so the ROI is self-evident in the first session.

| Tier | Price | Features |
|---|---|---|
| **Free Trial** | $0 for 14 days | Full feature access. Unlimited scans, alerts, negotiations, cancellations. No credit card required. |
| **Individual** | **$5/month** ($4/month billed annually) | • Unlimited Gmail scanning<br>• Unlimited subscription detection<br>• Price-change alerts<br>• Trial expiry warnings<br>• Guided cancellation<br>• Negotiation email drafts<br>• Weekly savings report<br>• 1 email account |
| **Family** | **$12/month** ($9.60/month billed annually) | • Everything in Individual<br>• Up to 5 email accounts<br>• Shared family dashboard<br>• Family-level savings total<br>• Priority support |

**Annual discount incentive:**
- Individual: $48/year (20% off = $4/month)
- Family: $115.20/year (20% off = $9.60/month)
- Annual pricing increases LTV by ~30% and reduces churn (annual subscribers churn at 2–3× lower rate than monthly).

**Pricing psychology:**
- $5/month is below the cost of one forgotten subscription — the value proposition is trivially self-evident
- $12/month for families is below the cost of one family streaming plan upgrade
- No hidden fees, no usage limits, no "pro" feature gating — the pricing is the gating

### 5.2 Unit Economics

| Metric | Target (Month 3) | Target (Month 6) | Target (Month 12) |
|---|---|---|---|
| **CAC** (Customer Acquisition Cost) | $15–25 | $10–15 | $8–12 |
| **LTV** (Lifetime Value) | $60–80 | $100–150 | $150–250 |
| **LTV/CAC ratio** | 3–5× | 6–10× | 12–20× |
| **Monthly churn** | 8–10% | 5–7% | 3–5% |
| **Free-to-paid conversion** | 10–15% | 15–20% | 20–25% |
| **Activation rate** (complete onboarding) | 30–40% | 40–50% | 50–60% |
| **MRR churn** | 10% | 7% | 5% |

**How the economics work:**
- Average user saves $25–50/month (conservative estimate based on average 12–15 subscriptions with some waste)
- SubscriptionGuard costs $5/month
- User ROI: 5–10× — they save 5–10× what they pay
- This ROI ratio makes churn structurally low: a user who saves $200/month on a $5 subscription is not going to churn over a bad UI
- Word-of-mouth is high because savings are shareable: "SubscriptionGuard saved me $37 last month"

**CAC channels and costs:**
| Channel | CAC | Volume |
|---|---|---|
| Product Hunt launch | $5–10 | Spike at launch, then trickle |
| Organic (SEO, content) | $0–5 | Growing over time |
| Referrals | $3–5 | From month 3 onward |
| Reddit / community | $5–10 | Ongoing |
| Paid social (test) | $20–40 | Only after organic channels are validated |

### 5.3 Payment Integration Plan

**Stripe integration (Phase 1 — Month 1):**
1. Create Stripe account and verify business
2. Set up two products in Stripe: Individual ($5/month) and Family ($12/month)
3. Create prices: monthly and annual for each
4. Integrate Stripe Checkout (hosted page) for signup
5. Implement Stripe webhooks for:
   - `checkout.session.completed` → activate subscription, grant access
   - `customer.subscription.deleted` → downgrade to free tier
   - `invoice.payment_failed` → send dunning email, hold access after 3 days
   - `customer.subscription.updated` → update plan access
6. Build the pricing page with Stripe Checkout integration
7. Add a billing portal (Stripe Customer Portal) for users to manage their subscription

**Stripe integration (Phase 2 — Month 3+):**
1. Add usage-based billing if a "negotiation fee" model is explored (e.g., "We keep 10% of what we save you" — controversial but tested by Truebill/Trim)
2. Add coupon/promotion code support for referral discounts and launch promotions
3. Add annual plan with proration handling for upgrades/downgrades

### 5.4 Free-to-Paid Conversion Strategy

The free trial must demonstrate enough value that the paid conversion feels obvious.

**Conversion triggers (in order of effectiveness):**

| Trigger | Implementation | Expected Impact |
|---|---|---|
| **1. First scan results** | After the initial scan, show: "You found $X/month in subscriptions. Keep scanning and saving with a paid plan." | Highest conversion moment — user just saw concrete value |
| **2. Trial expiry warning** | When the 14-day trial is 3 days from expiring: "Your trial ends in 3 days. You've saved $X so far. Continue saving with a plan." | Second-highest conversion moment — specific savings number |
| **3. Price increase detected** | "We detected a price increase on your Netflix plan. Negotiate it with a paid plan." | Reactive conversion — user has immediate need |
| **4. Weekly email CTA** | Every Monday email includes: "Upgrade to keep saving" with a Stripe Checkout link | Nurture touchpoint — 30% of conversions come from email |
| **5. Feature gate on negotiation** | After 5 successful negotiation drafts in the trial, show: "Unlimited negotiations with a paid plan" | Creates habit before gating |

**Conversion funnel optimization:**

```
Visit → Signup → Connect Gmail → Complete Scan → First Alert → Trial End → Paid

Optimization at each step:
• Visit → Signup: Clear value prop, single CTA, social proof
• Signup → Connect Gmail: Minimize friction, show trust signals
• Connect → Complete Scan: Under 10 seconds, animated progress
• Scan → First Alert: Immediate first-value moment within 30 seconds of scan
• First Alert → Trial End: Daily engagement via email alerts
• Trial End → Paid: Multiple CTAs across 3-day warning period
```

**Target conversion rates:**
- Signup rate from landing page: 8–12%
- Gmail connect rate (from signup): 70–80%
- Scan completion rate: 90%+
- Free-to-paid conversion: 15–20% by month 6
- Annual plan adoption: 30–40% of paying users

---

## 6. Risk Analysis & Mitigations

### Risk 1: Regulatory / Legal (Highest Priority)

**Risk:** Automated cancellation of financial services and subscriptions can run afoul of state-level autopay laws (California's Autopay Law, New York's Automatic Renewal Law, and 20+ other state laws). These laws mandate specific cancellation flows, notice periods, and disclosure requirements. Automated cancellation without compliance opens the company to regulatory action, fines, and class-action lawsuits.

**Mitigation (multi-layered):**
- **v1.0:** Guided cancellation only. SubscriptionGuard opens the provider's cancellation page, provides the phone number / chat link / steps, and walks the user through it. No automated form filling or account access.
- **v1.1:** Add provider-specific cancellation guidance. Research each major provider's legal requirements and build compliant step-by-step instructions.
- **v2.0:** After legal review, add automated cancellation for low-risk providers (streaming, SaaS) with explicit user consent and full audit trail.
- **Legal infrastructure from day one:**
  - Terms of Service drafted by a lawyer familiar with consumer fintech
  - Privacy Policy with explicit data handling disclosures
  - Data Processing Agreement (DPA) for EU users if operating in EU
  - Clear user consent flow: "I authorize SubscriptionGuard to open the cancellation page and guide me through the process"
  - Audit log of all cancellation actions (timestamp, provider, user action)
- **Insurance:** Consider errors & omissions insurance once revenue exceeds $10K/month

### Risk 2: Email Provider Restrictions

**Risk:** Gmail, Outlook, and other email providers may restrict programmatic inbox access through API changes, rate limits, or policy updates. Google has a history of tightening Gmail API scopes (see: the 2019 Gmail API scandal).

**Mitigation:**
- Design the product to work with **any IMAP-connected inbox**, not just Gmail
- Use standard OAuth 2.0 — never store user passwords
- Build a graceful degradation path: if Gmail scan fails, offer manual email forwarding (user forwards receipts to a dedicated address)
- Monitor Gmail API changelog for breaking changes
- Diversify: support Outlook/Microsoft Graph API and IMAP as secondary options in v1.1
- Store scan results locally (in Supabase) so a temporary API outage doesn't lose historical data

### Risk 3: Incumbent Competitive Response

**Risk:** Rocket Money, Copilot Money, or Truebill could add similar AI-powered cancellation/negotiation features. These companies have 10–100× more users, funding, and brand recognition.

**Mitigation:**
- **Differentiation is structural, not feature-based:** SubscriptionGuard is built as an *agent* from day one — the architecture, user expectations, and brand are built around autonomous action. Rocket Money is built as a *dashboard* — adding agent features requires rebuilding, not adding.
- **Speed to market:** Ship the agent feature before incumbents can pivot. v1.0's guided cancellation + negotiation drafts establish the pattern.
- **Community moat:** Build a community around the product (Discord, waitlist) that incumbents cannot replicate quickly. Community loyalty is the strongest defense.
- **Niche focus:** Serve the "AI-first, privacy-conscious, action-oriented" user segment that incumbents alienate with their ad-supported, upsell-heavy models.
- **Integration moat:** Build integrations (Gmail, bank APIs, provider-specific templates) that create switching costs. Each integration makes the product more valuable and harder to replicate.

### Risk 4: LLM Cost & Quality

**Risk:** Email parsing and negotiation are LLM-dependent. Costs scale with usage (50K+ LLM calls/month at 500 users). LLM quality may not be consistent enough — misclassified emails or poor negotiation drafts erode trust.

**Mitigation:**
- **Cost control:**
  - Use GPT-4o-mini for classification (10× cheaper than GPT-4o, sufficient for classification tasks)
  - Use GPT-4o for entity extraction (higher accuracy needed)
  - Cache parsed results — re-scanning the same email should not re-call the LLM
  - Implement rate limiting per user to prevent abuse
  - Set monthly LLM budget cap with alerts
- **Quality control:**
  - Implement a confidence threshold: if LLM confidence < 70%, flag for user review instead of auto-classifying
  - Allow users to correct misclassifications — use corrections to fine-tune the prompt
  - A/B test prompts weekly and track classification accuracy
  - Build a fallback: if LLM fails, fall back to regex-based extraction (lower accuracy, but functional)
- **LLM diversity:** Use both OpenAI and Anthropic APIs. If one has an outage, the other covers. This also gives leverage on pricing.

### Risk 5: User Trust & Privacy Concerns

**Risk:** Users are handing over their email inbox — the most sensitive personal data source. A privacy breach, data misuse, or even the perception of one, would destroy the brand instantly.

**Mitigation:**
- **Privacy-first architecture:**
  - Read-only OAuth — never request send permissions in v1
  - Email content sent to LLM for parsing is stripped of PII (names, addresses) in the prompt context unless needed for entity extraction
  - No data sold to third parties — explicit in Privacy Policy
  - Users can delete all their data with one click
  - GDPR-compliant data deletion within 30 days
- **Transparency:**
  - Public security page explaining exactly what data is accessed, how it's used, and how it's stored
  - Open-source the email parser logic (or at least the prompts) for community audit
  - Regular security audits (annual third-party penetration test)
- **Communication:**
  - Every onboarding step includes a privacy explanation ("We read receipts to find subscriptions. We don't read your personal emails.")
  - If there's a data incident, communicate within 24 hours per GDPR requirements

### 6.1 Legal & Compliance Considerations

| Area | Requirement | Status |
|---|---|---|
| **Terms of Service** | Draft by lawyer. Cover: acceptable use, limitation of liability, dispute resolution. | Phase 5 (Week 10) |
| **Privacy Policy** | Cover: data collection, data use, data sharing, data deletion, cookies. | Phase 5 (Week 10) |
| **Data Processing Agreement** | Required for EU users under GDPR. | v1.1 (post-launch, if EU users sign up) |
| **State Autopay Laws** | Research CA, NY, and other state laws for cancellation requirements. | Ongoing — build compliance into guided cancellation flow |
| **CAN-SPAM / Email Compliance** | All outbound emails must include unsubscribe link and physical address. | Implement in Resend templates |
| **PCI DSS** | Not applicable (Stripe handles all card data). Confirm Stripe's PCI compliance covers our integration. | Stripe handles this — confirm in Stripe docs |
| **SOC 2** | Not required for v1. Pursue Type II once you have enterprise customers. | v2.0+ |
| **LLM Data Handling** | OpenAI and Anthropic's data handling policies: confirm they don't train on API inputs (use enterprise API tiers with data deletion guarantees for sensitive data). | Review API terms; add data processing addendum |

### 6.2 Competitive Landscape & Defense Strategy

| Competitor | Strength | Weakness | SubscriptionGuard's Defense |
|---|---|---|---|
| **Rocket Money** | 5M+ users, brand recognition, bank integration | 73.7% 1–3 star reviews; shows problems, doesn't solve them; aggressive upsell; privacy concerns | Better UX, agent framing, no upsell, transparent pricing, Gmail-first |
| **Truebill / Trim** | Negotiation service, proven model | Takes a cut of savings (60% for first year); only works with specific providers; acquired by Rocket Money | User keeps 100% of savings; email-based, not provider-partnership-based |
| **Copilot Money** | Beautiful UI, AI-powered insights | Not focused on subscription optimization; requires manual input; read-only | Narrow focus on subscriptions only; automatic email scanning |
| **Bobby** | Subscription tracking, clean UI | Read-only; no action layer; limited to what user enters manually | Action layer: navigates, negotiates, alerts — automatically |
| **Notion / Excel templates** | Free, customizable | Manual work; no automation; no alerts | Fully automated — zero manual input beyond connecting email |

**Defensive moat (building over time):**
1. **Data moat:** Every negotiation email and cancellation flow improves the AI model. Provider-specific negotiation templates get better with more data.
2. **Integration moat:** Gmail OAuth, Stripe billing, Resend email — each integration is a switching cost.
3. **Community moat:** A Discord community of users sharing savings tips and provider-specific hacks creates network value.
4. **Brand moat:** "The AI agent that cancels subscriptions" is a position incumbents can't easily copy without admitting their existing product is insufficient.

---

## 7. Success Metrics

### 7.1 Week 1 Targets

| Metric | Target | How to Measure |
|---|---|---|
| Signups | 100–200 | Supabase auth count |
| Activated users (completed onboarding) | 30–60 | PostHog funnel event |
| Subscriptions detected | 500–1,000 total across users | Database count |
| Price-change alerts triggered | 10–30 | Database count |
| Product Hunt rank | Top 10 | PH homepage |
| Product Hunt upvotes | 100–200 | PH listing |
| Product Hunt comments | 20–40 | PH listing |
| Site visits | 500–1,000 | Vercel Analytics |
| Free trial starts | 50–100 | Stripe checkout completions |

### 7.2 Month 1 Targets

| Metric | Target | How to Measure |
|---|---|---|
| Total signups | 300–600 | Supabase |
| Activated users | 120–250 | PostHog |
| Paying customers | 20–50 | Stripe active subscriptions |
| MRR | $100–250 | Stripe |
| Total subscriptions tracked | 2,000–5,000 | Database |
| Money saved (self-reported) | $5,000–15,000 | User actions |
| Weekly email open rate | 30–40% | Resend analytics |
| PH organic traffic | 100–200/month | Vercel Analytics (referrer = producthunt.com) |
| NPS (Net Promoter Score) | 40–50 | In-app survey |
| Churn (monthly) | < 10% | Stripe cancellations / active users |

### 7.3 Month 3 Targets

| Metric | Target | How to Measure |
|---|---|---|
| Total signups | 1,000–2,000 | Supabase |
| Activated users | 400–800 | PostHog |
| Paying customers | 80–200 | Stripe |
| MRR | $400–1,000 | Stripe |
| ARR (Annual Recurring Revenue) | $5,000–12,000 | Stripe × 12 |
| Money saved (cumulative) | $30,000–80,000 | User actions |
| G2 reviews | 25+ reviews, 4.5+ average | G2 profile |
| Organic traffic (SEO) | 500–1,000/month | Google Analytics |
| Referral rate | 5–10% of new signups from referrals | Referral tracking |
| Product Hunt rank (v1.1 relaunch) | Top 5 | PH homepage |
| Churn (monthly) | < 7% | Stripe |

### 7.4 Month 6 Targets

| Metric | Target | How to Measure |
|---|---|---|
| Total signups | 3,000–8,000 | Supabase |
| Activated users | 1,200–3,000 | PostHog |
| Paying customers | 200–500 | Stripe |
| MRR | $1,000–2,500 | Stripe |
| ARR | $12,000–30,000 | Stripe × 12 |
| Money saved (cumulative) | $100,000–250,000 | User actions |
| G2 reviews | 50+ reviews, 4.5+ average | G2 profile |
| G2 category rank | Top 10 in Subscription Management | G2 profile |
| Organic traffic | 2,000–5,000/month | Google Analytics |
| Referral rate | 10–15% of new signups | Referral tracking |
| Product Hunt v2.0 relaunch | Top 3 | PH homepage |
| LTV/CAC ratio | 6–10× | LTV model / actual CAC |
| Churn (monthly) | < 5% | Stripe |

### 7.5 Product Hunt Rank Target by Launch

| Launch | Timing | Target Rank | Rationale |
|---|---|---|---|
| v1.0 | Month 3 | Top 10 | First launch — validate positioning, gather feedback. Top 10 is excellent for a first launch. |
| v1.1 | Month 4–5 | Top 5 | Refined copy, new feature, improved demo. Data from v1.0 informs the pitch. |
| v1.5 | Month 7–8 | Top 3 | Savings milestone, mobile PWA, improved UX. |
| v2.0 | Month 9–12 | #1 | Autonomous negotiation, bank integration, native mobile apps. Major feature release justifies a fresh #1 campaign. |

**The compounding strategy:** Each launch builds on the last. The PH product page accumulates comments, upvotes, and backlinks that compound over time. By v2.0, the product has 6+ months of social proof, review presence, and organic traffic — making the #1 push credible rather than aspirational.

---

## Appendix A: LLM Prompt Templates (High-Level)

### Email Classification Prompt

```
You are an email classifier for a subscription management app. Given an email, classify it into exactly one category:

- "receipt": A payment receipt or confirmation for a recurring subscription
- "trial": A free trial confirmation or signup email
- "renewal": A subscription renewal notice
- "price_increase": An email notifying the user of a price increase
- "cancellation": A subscription cancellation or refund confirmation
- "other": Not subscription-related

Email:
From: {sender}
Subject: {subject}
Body: {body}

Respond with JSON: {{ "category": "...", "confidence": 0.0-1.0, "reasoning": "..." }}
```

### Subscription Extraction Prompt

```
You are a subscription data extractor. From this email receipt, extract:
- subscription_name: The name of the service
- amount: The charge amount (number only)
- currency: USD, EUR, etc.
- billing_cycle: monthly, yearly, weekly, or one-time
- next_billing_date: The next payment date (ISO format if possible)
- category: streaming, software, fitness, news, productivity, other
- provider_url: The URL to manage/cancel this subscription (if present)

Email:
{email_content}

Respond with JSON.
```

---

## Appendix B: Database Schema (Core Tables)

```sql
-- Users (extends Supabase auth.users)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT,
  full_name TEXT,
  plan TEXT DEFAULT 'free', -- 'free', 'individual', 'family'
  stripe_customer_id TEXT,
  stripe_subscription_id TEXT,
  family_group_id UUID, -- for family plans
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Detected subscriptions
CREATE TABLE subscriptions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  currency TEXT DEFAULT 'USD',
  billing_cycle TEXT, -- monthly, yearly, weekly
  next_billing_date DATE,
  category TEXT,
  provider_url TEXT,
  source_email_id TEXT, -- Gmail message ID
  confidence DECIMAL(3, 2), -- 0.0-1.0, LLM classification confidence
  status TEXT DEFAULT 'active', -- active, cancelled, paused
  user_confirmed BOOLEAN DEFAULT FALSE, -- did user confirm this is real?
  cancelled_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Alerts (price changes, trial warnings)
CREATE TABLE alerts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  subscription_id UUID REFERENCES subscriptions(id) ON DELETE CASCADE,
  alert_type TEXT, -- 'price_increase', 'trial_expiry', 'renewal'
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  action_url TEXT,
  action_label TEXT,
  status TEXT DEFAULT 'unread', -- unread, read, dismissed, actioned
  metadata JSONB, -- flexible field for alert-specific data
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Negotiation records
CREATE TABLE negotiations (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  subscription_id UUID REFERENCES subscriptions(id) ON DELETE CASCADE,
  draft_email TEXT,
  sent_at TIMESTAMPTZ,
  outcome TEXT, -- 'pending', 'success', 'failed', 'no_response'
  savings_amount DECIMAL(10, 2),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Savings log
CREATE TABLE savings (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  subscription_id UUID REFERENCES subscriptions(id) ON DELETE CASCADE,
  amount DECIMAL(10, 2) NOT NULL,
  type TEXT, -- 'cancellation', 'negotiation'
  description TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Scan history (for rate limiting and debugging)
CREATE TABLE scans (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  new_subscriptions_found INTEGER,
  alerts_generated INTEGER,
  scan_duration_ms INTEGER,
  status TEXT, -- 'success', 'partial', 'failed'
  error_message TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Appendix C: Key Decision Log

| Decision | Choice | Rationale | Revisit |
|---|---|---|---|
| Framework | Next.js 14 App Router | Unified frontend/backend, excellent DX, PWA support | If backend needs to scale independently |
| Database | Supabase | Auth + DB + RLS in one, generous free tier | If we need more complex queries or higher throughput |
| LLM | GPT-4o primary, Claude Sonnet fallback | Best classification accuracy + cost efficiency | Revisit quarterly as new models release |
| Email scan | Gmail API (read-only OAuth) | 80%+ of subscriptions send email receipts; Gmail is dominant | Add Outlook/IMAP in v1.1 |
| Cancellation | Guided (not autonomous) | Legal risk mitigation; validates the flow before automating | Evaluate for autonomous in v2.0 after legal review |
| Mobile | PWA first | 3× cheaper than native; validate demand before building native | If PWA retention is < 30% at month 3 |
| Payments | Stripe | Industry standard, excellent docs, global support | No reason to switch |
| Hosting | Vercel | Zero infra management, scales automatically | If costs exceed $500/mo, consider self-hosted |
| Launch day | Sunday 12:01 AM PT | 53.2% top-5 rate vs. 21–34% weekdays | Consistent across all data sources |
| Hunter weight | Invest heavily in hunter selection | 38% of predicted rank vs. 5.2% for copy | Non-negotiable |

---

*Document version: 1.0 — December 2026*
*Based on: App opportunity analysis.md, Top Product Hunt strategy.md*
*Next review: After v1.0 launch (incorporate PH feedback)*
