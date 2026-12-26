# AppHunt Suite

> 4 AI-first SaaS apps, built to win Product Hunt. One shared brain.

**Status:** Active development | **Stack:** Next.js 16 · Supabase · OpenAI GPT-4o · Stripe · Tailwind CSS

---

## The Portfolio

| Repo | App | Tagline | PH Category | Status |
|---|---|---|---|---|
| [taskflow-ai](https://github.com/anoophabib01-bit/apphunt-taskflow) | **Taskflow AI** | AI task agent that breaks down goals into steps — from voice, photo, or plain English | AI Agents | ✅ Live on Railway |
| [subscriptionguard](https://github.com/anoophabib01-bit/apphunt-subscriptionguard) | **SubscriptionGuard** | AI subscription manager that detects, negotiates, and cancels subscriptions autonomously | AI Agents | 🚧 Scaffolded |
| [repostr](https://github.com/anoophabib01-bit/apphunt-repostr) | **Repostr** | One long-form video → a week of short-form clips, in your voice, ready to post | AI Content Creation | 🚧 Scaffolded |
| [reconcilr](https://github.com/anoophabib01-bit/apphunt-reconcilr) | **Reconcilr** | AI payment reconciler — matches Stripe, Square, PayPal to bank deposits. No QuickBooks required | Developer Tools | 🚧 Scaffolded |

---

## Quick Start for a New Agent

If you're an AI agent (or human) picking up a project:

1. **Clone just the app repo** — `git clone https://github.com/anoophabib01-bit/apphunt-<appname>.git`
2. **Read the app's `AGENTS.md`** — it has the handoff context: what's built, what's missing, key decisions
3. **Read the plan** in `plans/<AppName>.md` — full vision, architecture, file structure, MVP features, week-by-week timeline
4. **Read the repo's README** for setup instructions, env vars, and architecture
5. **Check `research/`** for Product Hunt strategy notes, competitor analysis, and market data

> **Tip:** The suite repo is reference only — it has no runnable code. Clone an individual app repo to start building.

---

## Shared Intelligence

### Plans (`plans/`)

Full build-and-launch plans for each app:

- **Taskflow AI.md** — Voice-first task management, PWA, 8-week solo dev timeline, complete file structure, and PH launch strategy.
- **SubscriptionGuard.md** — Email-based subscription detection via Gmail API, LLM-powered negotiation, Stripe billing, complete architecture with matching engine.
- **Repostr.md** — Long-to-short video repurposing, Whisper transcription, GPT-4o clip selection, FFmpeg rendering pipeline, R2 storage.
- **Reconcilr.md** — Payment processor reconciliation (Stripe/Square/PayPal → bank), Plaid integration, rule-based + LLM fuzzy matching engine.

### Research (`research/`)

Product Hunt strategy research and market analysis:

```
research/
├── Product Hunt alternatives/
│   ├── discovery_curation_sites.md    # Sites like PH for discovery
│   ├── maker_startup_communities.md   # Communities for indie hackers
│   └── alternatives_launch_platforms.md
└── Top Product Hunt strategy/
│   ├── ranking_algorithm.md           # How PH ranking works (2026 data)
│   ├── launch_strategies.md           # Tactical launch playbook
│   └── post_launch_growth.md          # Sustaining momentum after launch
└── Top app patterns 2026/
    ├── app_store_trends.md            # What's winning in 2026
    ├── ph_winners_analysis.md         # Pattern analysis of top PH launches
    ├── funding_trends.md              # Where VC money is flowing
    └── market_gaps.md                 # Underserved niches
```

### Reports (`reports/`)

Synthesized analysis documents:

- **Product Hunt alternatives.md** — Full report on alternative launch platforms
- **Top Product Hunt strategy.md** — Strategy guide for winning PH
- **App opportunity analysis.md** — Cross-app market analysis

---

## Tech Stack (Shared Across All Apps)

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 16 (App Router) | RSC, PWA support, Vercel-optimized |
| UI | Tailwind CSS 4 + shadcn/ui | Fast, minimal, consistent |
| Backend | Next.js API Routes | Monolith for MVP, no infra overhead |
| Database | Supabase (PostgreSQL) | Auth + DB + RLS in one |
| Auth | Supabase Auth | Email + OAuth, built-in |
| AI | OpenAI GPT-4o | Multimodal (text + vision), strong reasoning |
| Payments | Stripe | Industry standard, usage metering |
| Email | Resend | Transactional emails |
| Monitoring | Sentry | Error tracking from day one |
| Hosting | Vercel + Supabase | Zero infra, generous free tiers |

---

## How the Apps Relate

All 4 apps share the same DNA — they're **delegation-first AI agents** built for Product Hunt:

- **Same auth pattern** — Supabase Auth with auto-confirmed email
- **Same UI shell** — Next.js + Tailwind + shadcn, consistent component library
- **Same AI approach** — GPT-4o for core intelligence, structured JSON output
- **Same billing pattern** — Stripe with free/pro tier structure
- **Same launch playbook** — Agent framing, narrow PH category, comment-driven ranking

The key difference is the **AI's job**:
- Taskflow: *breaks down vague goals into steps*
- SubscriptionGuard: *scans emails, negotiates bills*
- Repostr: *extracts clips from long videos*
- Reconcilr: *matches transactions across systems*

---

## Deployment Status

| App | Platform | URL | Project ID | Region | Status |
|---|---|---|---|---|---|
| **Taskflow AI** | Railway | https://taskflow-ai-production-aea695e7.up.railway.app | `e4b49014` | sfo | ✅ Online |
| **SubscriptionGuard** | — | — | — | — | 🚧 Not deployed |
| **Repostr** | — | — | — | — | 🚧 Not deployed |
| **Reconcilr** | — | — | — | — | 🚧 Not deployed |

> **Taskflow AI deployment details:** See the [apphunt-taskflow README](https://github.com/anoophabib01-bit/apphunt-taskflow#railway-deployment) for full Railway config (project ID, service ID, domain, env vars, deployment commands).
---

## Reproducibility Checklist

To run any app locally:

```bash
# 1. Clone the repo
git clone https://github.com/anoophabib01-bit/apphunt-<appname>.git
cd apphunt-<appname>

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.local.example .env.local
# Fill in Supabase URL, anon key, service role key, OpenAI key, Stripe keys

# 4. Run database migrations (if Supabase project exists)
npx supabase db push

# 5. Start dev server
npm run dev
```

### Required Environment Variables

| Variable | Source | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase Dashboard | Database connection |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Dashboard | Client-side auth |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Dashboard | Server-side admin operations |
| `OPENAI_API_KEY` | platform.openai.com | GPT-4o access |
| `STRIPE_SECRET_KEY` | Stripe Dashboard | Payment processing |
| `STRIPE_WEBHOOK_SECRET` | Stripe Dashboard | Webhook verification |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe Dashboard | Client-side Stripe |
| `RESEND_API_KEY` | Resend Dashboard | Transactional emails |

---

## Agent Handoff Notes

### Current State (Dec 2026)

**Taskflow AI** is the furthest along — live on Railway with working auth (signup, login, email auto-confirm via DB trigger). The dashboard is scaffolded but the core AI breakdown feature (text → structured tasks) needs the LLM integration wired up.

**SubscriptionGuard, Repostr, Reconcilr** are all at the scaffolding stage — landing pages, auth, dashboard shell, pricing pages exist but core features are not yet built.

### Known Issues

- `.env.local` files are git-ignored across all repos — secrets need to be configured per deployment
- Supabase `.temp/` directories are git-ignored — run `supabase link` to reconnect
- All apps use `--yes` flags for non-interactive CLI commands
- Email confirmation is disabled via DB trigger for development — enable for production

### Next Steps

1. **Taskflow AI** — Wire up GPT-4o task breakdown API, add voice input (Web Speech API), add image upload (GPT-4o Vision)
2. **SubscriptionGuard** — Gmail API integration, email scanning pipeline, LLM negotiation engine
3. **Repostr** — Video upload, Whisper transcription, FFmpeg clip extraction pipeline
4. **Reconcilr** — Stripe/Square/PayPal connectors, Plaid bank integration, matching engine

---

## License

MIT — do whatever you want with this code.
