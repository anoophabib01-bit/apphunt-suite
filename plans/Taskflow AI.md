# Taskflow AI — Build & Launch Plan

> **App:** Taskflow AI  
> **Tagline:** "The AI task agent that breaks down your goals into steps — from voice, photo, or plain English."  
> **Target User:** Knowledge workers, students, and side-project builders who have tried dozens of todo apps, kept none, and want AI to do the thinking — not just the storage  
> **Category on Product Hunt:** AI Agents (narrow tag: "Task Management")  
> **Source documents:** `reports/App opportunity analysis.md`, `reports/Top Product Hunt strategy.md`

---

## 1. Overview

### One-Line Pitch

Taskflow AI is a voice-first, image-aware task agent that takes a photo of a whiteboard, a voice memo from a meeting, or a typed sentence like "what I want to do today" and converts it into a structured, actionable task list — with the AI proactively breaking down vague intentions into concrete next steps.

### Target User

**Primary:** Knowledge workers and students (22–40) who keep switching todo apps, have a "vibe coding" setup, and want AI to think for them. They already use AI tools daily but spend more time organizing tasks than completing them.

**Secondary:** Side-project builders and indie hackers who need to break ambitious projects into manageable steps without opening a project management tool.

### Category and Product Hunt Positioning

- **Primary category:** AI Agents — 6.8% top-5 rate (6x better than Productivity's 1.5%)  
- **Narrow tag:** "Task Management" or "Vibe Coding"  
- **Positioning:** Delegation framing, not tool framing — "Your AI agent that breaks down goals into steps" rather than "An AI-powered todo list"

### Why Taskflow AI Can Win

**Market signal density** is high across every axis:

1. **Product Hunt structural tailwinds.** AI-first products captured 68% of 2026 monthly top-10 placements (up from 47% in 2024). "Agent" framing appeared in 38% of 2026 monthly top-10 launches vs. 6% in 2024. The winning formula in 2026 is: [specific job] + [AI implied] + [narrow category tag] + [agent/delegation framing]. Taskflow AI fits all four.

2. **Demand is documented, not imagined.** HN thread from October 2026: "I do really want a good tasks app that is self hostable, end to end encrypted, with great client side apps." Similar "I'd pay for this" threads appear across Reddit and HN across multiple years. The category's top apps (Todoist, Things, Notion) have barely innovated in years, and users have tried dozens and stuck with none.

3. **Voice-first AI has already proven Product Hunt viability.** Wispr Flow scored ~2,427 points as 2025's top Product of the Day. The voice AI dictation category went from near-zero to category leader in under 18 months. Taskflow AI extends that exact pattern — voice input → AI output — into the adjacent task management category.

4. **Category inefficiency is extreme.** Productivity is the most oversaturated category on Product Hunt (1.5% top-5 rate), but the *winning products within it* are consistently ones that delegate thinking, not just recording. The Productivity pool is flooded with tools; the AI Agents pool above it is not.

5. **Retention flywheel potential.** Products that create a habit-forming first-session experience ("plan a trip to Japan" → 12-step structured plan with deadlines) structurally resemble Duolingo's habit model (42% DAU/MAU ratio) rather than a transactional utility, which is the difference between a spike-and-forget launch and sustained growth.

---

## 2. Build Plan

### Tech Stack Recommendation

| Layer | Choice | Rationale |
|---|---|---|
| **Frontend Framework** | Next.js 14 (App Router) | React Server Components for fast initial load, App Router for clean routing, PWA support via `next-pwa`. Single repo. |
| **UI** | Tailwind CSS + shadcn/ui | Rapid, minimal UI that avoids the "card-bloat" complaint. Easy to maintain solo. |
| **Backend** | Next.js API Routes (serverless) | No separate backend needed at MVP stage. Can extract to a dedicated service later. |
| **AI / LLM** | OpenAI GPT-4o (or GPT-4o-mini for free tier) | Strong multimodal capabilities (text + image in one API call). Use gpt-4o-mini for cost control on basic breakdowns; gpt-4o for voice/image inputs. |
| **Voice Processing** | Web Speech API (browser-native) for MVP; OpenAI Whisper API as fallback | Web Speech API is free, no API key needed, works in Chrome/Edge/Safari. Whisper as fallback for browsers that don't support it or for higher accuracy. |
| **Image Processing** | GPT-4o Vision (built into the same API call) | No separate image pipeline needed. Send image + text prompt together. |
| **Auth** | Clerk (free tier up to 5,000 MAU) or NextAuth.js with GitHub/Google | Clerk is fastest for solo dev. NextAuth.js if you want zero dependency. |
| **Database** | Supabase (PostgreSQL, free tier) | Built-in auth, row-level security, generous free tier. Stores tasks, user preferences. |
| **Hosting** | Vercel (Next.js optimized) + Supabase for DB | Vercel free tier for dev; $20/month Pro for production. Supabase free for early users. |
| **Email / Notifications** | Resend (free tier: 100 emails/day) | For onboarding emails and task reminders. |
| **Error Monitoring** | Sentry (free tier) | Error tracking from day one. |

**Why this stack:** Minimal moving parts, everything has a free tier, and the entire backend fits in Next.js API routes. No infrastructure to manage. A solo developer can ship in 6–10 weeks.

### Architecture Diagram (Text)

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERACTION                         │
│                                                                   │
│   Voice Input ──┐  Text Input ──┐  Image Upload ──┐              │
│   (Web Speech   │  (textarea)  │  (camera/file)  │              │
│    API/Whisper) │             │                 │              │
│                 └──────┬──────┴──────┬──────────┘              │
│                        └──────┬──────┘                          │
│                               ▼                                  │
│                   ┌─────────────────┐                            │
│                   │   Next.js App   │                            │
│                   │   (Frontend)    │                            │
│                   └────────┬────────┘                            │
│                            │                                     │
│                    API Route / Server Action                      │
│                            │                                     │
│              ┌─────────────┼─────────────┐                        │
│              ▼             ▼             ▼                        │
│       ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│       │  Clerk /  │ │   LLM    │ │  Supabase│                    │
│       │  NextAuth │ │ (GPT-4o) │ │ (Postgres)│                   │
│       └──────────┘ └────┬─────┘ └────┬─────┘                    │
│                          │            │                           │
│                  Prompt: "Break this vague goal into 8–12       │
│                  actionable tasks with suggested deadlines."     │
│                          │            │                           │
│                  ┌───────┘            │                           │
│                  ▼                    │                           │
│         ┌────────────────┐            │                           │
│         │ Structured Task│            │                           │
│         │ List (JSON)    │            │                           │
│         │ [title,        │            │                           │
│         │  description,  │            │                           │
│         │  priority,     │            │                           │
│         │  deadline,     │            │                           │
│         │  subtasks[]]   │            │                           │
│         └───────┬────────┘            │                           │
│                 └──────────┬───────────┘                           │
│                            ▼                                      │
│                   Render in Task List View                        │
│                   (regenerate, edit, complete, delete)            │
└─────────────────────────────────────────────────────────────────┘
```

### Project File/Folder Structure

```
taskflow-ai/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── signup/
│   │       └── page.tsx
│   ├── (app)/
│   │   ├── dashboard/
│   │   │   └── page.tsx           # Main task list view
│   │   ├── tasks/
│   │   │   └── [id]/
│   │   │       └── page.tsx       # Individual task detail
│   │   ├── settings/
│   │   │   └── page.tsx           # Preferences, voice settings
│   │   └── layout.tsx
│   ├── api/
│   │   ├── tasks/
│   │   │   ├── route.ts           # CRUD for tasks
│   │   │   └── [id]/
│   │   │       └── route.ts
│   │   ├── ai/
│   │   │   ├── breakdown/
│   │   │   │   └── route.ts       # Core AI: text → task breakdown
│   │   │   ├── voice/
│   │   │   │   └── route.ts       # Whisper fallback endpoint
│   │   │   └── image/
│   │   │       └── route.ts       # Image → task breakdown
│   │   └── regenerate/
│   │       └── route.ts           # Regenerate a task breakdown
│   ├── layout.tsx
│   ├── page.tsx                   # Landing / redirect to dashboard
│   └── globals.css
├── components/
│   ├── ui/                        # shadcn/ui base components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   └── ...
│   ├── task/                      # Task-specific components
│   │   ├── TaskInput.tsx          # Voice + text + image input bar
│   │   ├── TaskList.tsx           # Rendered task list
│   │   ├── TaskCard.tsx           # Individual task with subtasks
│   │   ├── VoiceRecorder.tsx      # Mic button, waveform, transcript
│   │   ├── ImageUploader.tsx      # Camera/file upload, preview
│   │   └── RegenerateButton.tsx
│   ├── layout/
│   │   ├── Header.tsx
│   │   └── Sidebar.tsx
│   └── onboarding/
│       ├── WelcomeWizard.tsx
│       └── FirstBreakdown.tsx      # Guided first-task flow
├── lib/
│   ├── ai/
│   │   ├── prompts.ts             # System prompts, task breakdown logic
│   │   ├── breakdown.ts           # Core function: call LLM, parse output
│   │   ├── voice.ts               # Web Speech API wrapper
│   │   └── image.ts               # Image preprocessing, Vision API call
│   ├── db/
│   │   ├── queries.ts             # Supabase queries (CRUD)
│   │   ├── schema.ts              # TypeScript types for tasks table
│   │   └── migrations/
│   │       └── 001_initial.sql    # Create tasks table
│   ├── auth/
│   │   └── middleware.ts          # Route protection
│   └── utils/
│       ├── cn.ts                  # classNames utility
│       └── constants.ts           # Token limits, pricing tiers, etc.
├── public/
│   ├── manifest.json              # PWA manifest
│   ├── icons/
│   │   ├── icon-192.png
│   │   └── icon-512.png
│   └── og-image.png
├── middleware.ts                  # Auth middleware for Next.js
├── .env.local.example
├── next.config.js
├── tailwind.config.ts
├── package.json
├── tsconfig.json
└── README.md
```

### MVP Feature Breakdown

#### P0 — Must-Have (Ship with these)

| Feature | Description |
|---|---|
| **Text-based goal breakdown** | Type "plan a trip to Japan" → AI returns 8–12 actionable tasks with priorities and deadlines. This is the core. |
| **Voice input** | Browser-native Web Speech API. Record a voice memo → transcript → AI breakdown. Works offline-ish (browser handles transcription). |
| **Image upload + vision** | Upload a photo (whiteboard, physical note, screenshot) → GPT-4o Vision parses it → task breakdown. |
| **Task list view** | Minimal list view. Tasks with title, priority badge, due date, completion checkbox. Nothing else. |
| **Regenerate button** | If the AI breakdown sucks, one click to regenerate. Critical for trust. |
| **User accounts** | Sign up / log in (Clerk or NextAuth). Tasks are persisted per user. |
| **PWA** | Installable on desktop and mobile. Works offline for task viewing. |

#### P1 — Should-Have (Add within 2 weeks of launch)

| Feature | Description |
|---|---|
| **Task editing** | Edit task titles, descriptions, priorities, due dates. |
| **Task completion** | Checkbox to mark done. Subtask progress tracking. |
| **Subtasks** | AI breakdowns include nested subtasks. Users can add/remove subtasks manually. |
| **Task categories/tags** | Auto-categorized by AI (Work, Personal, Health, etc.). User can reassign. |
| **Onboarding flow** | First-time user experience: guided input ("Tell us your first goal") → AI breakdown → aha moment. |
| **Email reminders** | Daily digest of open tasks. Simple Resend integration. |
| **Whisper fallback** | For browsers without Web Speech API, fall back to OpenAI Whisper. |

#### P2 — Nice-to-Have (Version 2)

| Feature | Description |
|---|---|
| **Team workspaces** | Shared task lists, assignment, admin controls. |
| **Calendar integration** | Google Calendar / Outlook sync for task deadlines. |
| **Project management integrations** | Notion, Linear, Todoist export. |
| **Mobile native apps** | React Native or Flutter. PWA is fine for v1. |
| **Local model inference** | WebLLM for privacy-conscious users (Pro tier). |
| **Recurring tasks** | Daily standup, weekly review patterns. |
| **Keyboard shortcuts** | Power-user features. |

### What to Explicitly NOT Build in v1

- **No mobile native apps.** PWA covers 80% of the use case. Build native only if PWA retention proves the demand.
- **No team workspaces.** Single-user product. Team features are v2.
- **No calendar sync.** Task management is the core; calendar integration is a distraction.
- **No integrations with project management tools.** Export to CSV/JSON at most. Notion/Linear sync is v2.
- **No automated task scheduling.** AI suggests deadlines; user accepts or moves them. No automatic calendar placement.
- **No social features.** No sharing, no collaboration, no feed.
- **No complex project hierarchies.** Flat task list with subtasks. No epics, no sprints, no kanban boards.
- **No custom AI models.** Use GPT-4o throughout. Fine-tuning is a v2 consideration only if generic prompts prove insufficient.

### Detailed Task List with Time Estimates

Solo developer, assuming familiarity with Next.js and TypeScript. Timeline is **8 weeks** (40 hours/week).

#### Week 1–2: Foundation (40 hours)

| Task | Hours | Notes |
|---|---|---|
| Project scaffolding (Next.js + Tailwind + shadcn/ui) | 8 | Initialize repo, configure linting, set up CI |
| Auth setup (Clerk or NextAuth + GitHub/Google) | 6 | Sign-up, login, protected routes, middleware |
| Database schema + Supabase setup | 6 | `tasks` table, `profiles` table, RLS policies |
| Design system + layout shell | 8 | Minimal header, sidebar, task list container |
| Onboarding flow (welcome + first input) | 6 | Welcome screen, first-task guided input |
| **Week 1–2 Total** | **34** | |

#### Week 3–4: Core AI Breakdown (40 hours)

| Task | Hours | Notes |
|---|---|---|
| LLM integration — text → task breakdown | 12 | Prompt engineering, structured JSON output parsing, error handling |
| Voice input — Web Speech API | 8 | Mic button, recording UI, transcript display |
| Voice fallback — Whisper API | 4 | Fallback for unsupported browsers |
| Image upload + GPT-4o Vision integration | 10 | Image resize/compress, Vision API call, prompt for parsing |
| Regenerate button + retry logic | 4 | Error states, loading states, "try again" UX |
| **Week 3–4 Total** | **38** | |

#### Week 5: Task Management & Polish (40 hours)

| Task | Hours | Notes |
|---|---|---|
| Task list rendering + state management | 8 | React Query or Zustand, optimistic updates |
| Task CRUD (edit, delete, complete) | 8 | Inline editing, subtask management |
| Subtask rendering + progress | 6 | Expandable subtasks, progress bar |
| Task categories/tags | 4 | AI-assigned, user-editable |
| PWA setup (manifest, service worker) | 4 | `next-pwa`, offline support |
| UI polish — loading states, empty states, transitions | 6 | The "minimal but polished" feel |
| **Week 5 Total** | **36** | |

#### Week 6: Onboarding, Testing & Bug Fixes (40 hours)

| Task | Hours | Notes |
|---|---|---|
| First-breakdown onboarding flow | 8 | Guided goal input → live AI breakdown → "wow" moment |
| Email setup (Resend) | 4 | Welcome email, daily digest template |
| Error monitoring (Sentry) | 3 | Setup, test errors, configure alerts |
| Comprehensive testing | 10 | Manual test flows, edge cases, error states |
| Bug fixes from testing | 8 | Fix what breaks |
| Performance optimization | 4 | Image optimization, lazy loading, bundle size |
| **Week 6 Total** | **37** | |

#### Week 7–8: Launch Preparation (40 hours)

| Task | Hours | Notes |
|---|---|---|
| Analytics setup (PostHog or Mixpanel) | 4 | Track key events: signup, first breakdown, task complete |
| Landing page / marketing site | 8 | Single page, product description, screenshots, waitlist CTA |
| Waitlist / email capture | 4 | Simple form, Resend integration |
| PH listing prep (screenshots, video, copy) | 8 | Product Hunt listing, media assets, description |
| Beta testing (20 users) | 8 | Recruit, onboard, collect feedback |
| Pricing page + Stripe integration | 6 | Free/Pro/Team tiers, payment flow |
| Final polish | 4 | Accessibility, responsive design, copy review |
| **Week 7–8 Total** | **42** | |

**Total estimated hours: ~227 hours (~6 weeks at 40 hrs/wk, with buffer). Plan 8 weeks to account for unknowns.**

### Total Build Timeline and Team Size

| Team Size | Timeline | Notes |
|---|---|---|
| **1 developer (solo)** | **8–10 weeks** | Realistic with prior Next.js experience. This plan. |
| **1 developer + 1 designer** | **6–8 weeks** | Designer handles UI; dev focuses on AI + backend. |
| **2 developers** | **5–7 weeks** | Split: one on frontend/UX, one on AI/backend. |

**Recommended for v1: Solo developer with a part-time design review.** The product's competitive advantage is the AI quality and the minimal UI, not design complexity. A solo builder who cares about the details can ship something indistinguishable from a small team's work in 8 weeks.

### Infrastructure and Deployment Plan

| Environment | Setup | Cost |
|---|---|---|
| **Development** | Vercel preview deployments (automatic per PR). Supabase local + cloud. | $0 |
| **Staging** | Vercel preview URL. Supabase production project (separate from prod). | $0 |
| **Production** | Vercel Pro ($20/mo). Supabase Pro ($25/mo). Resend Pro ($20/mo). Sentry Team ($26/mo). | **~$91/mo fixed** |
| **CDN / Assets** | Vercel Edge Network (included). Images via Next.js Image component. | $0 |
| **Domain** | taskflow.ai (or similar). ~$12/yr on Namecheap. | $1/mo amortized |

**Deployment flow:** Git push → Vercel auto-deploys to preview → manual promotion to production. Supabase migrations run via CLI before deploy. Zero-downtime deploys via Vercel.

### Cost Estimate for Running the Service

| Cost Category | Month 1–3 (0–1,000 users) | Month 3–12 (1,000–10,000 users) | Annual |
|---|---|---|---|
| **Hosting (Vercel + Supabase)** | $91/mo | $200/mo | $2,400 |
| **LLM API (GPT-4o)** | $50–150/mo* | $300–800/mo | $4,500 |
| **Whisper API (if used)** | $0–20/mo | $50–200/mo | $1,500 |
| **Email (Resend)** | $0–20/mo | $20–50/mo | $360 |
| **Error monitoring (Sentry)** | $26/mo | $26/mo | $312 |
| **Analytics (PostHog)** | $0 (free tier) | $0–45/mo | $300 |
| **Domain** | $1/mo | $1/mo | $12 |
| **Total** | **~$170–310/mo** | **~$600–1,200/mo** | **~$9,000/yr** |

*\*LLM costs depend heavily on breakdown frequency. With caching (store common breakdowns for repeated similar inputs) and gpt-4o-mini for simple cases, costs stay low. At 1,000 users doing 5 breakdowns/week each, that's ~20,000 API calls/month at ~$0.005/call = $100/mo. Double for gpt-4o on complex inputs.*

**Break-even at $9/month Pro tier:** 12 paying users covers all costs at month 3 scale. The unit economics are extremely favorable because the AI cost per user is near-zero at scale.

---

## 3. Product Hunt Launch Plan

### Pre-Launch Timeline (8 Weeks Before Launch)

**Week 8 (8 weeks out) — Foundation Building**

- [ ] Set up the Product Hunt maker profile with bio, avatar, past projects (if any)
- [ ] Create a waitlist landing page: "Notify me when Taskflow AI launches"
- [ ] Begin building in public on X/Twitter — post screenshots, "building in public" updates, design decisions
- [ ] Identify 3–5 potential hunters (not friends/family — actual PH users who cover AI/Productivity products)
- [ ] Join Product Hunt communities: comment on 3–5 launches per week, answer questions, establish presence in the Forums

**Week 7 (7 weeks out) — Community Engagement**

- [ ] Post 2–3 "behind the build" updates on X/Twitter
- [ ] Share the waitlist link in relevant communities: r/productivity, r/selfhosted, r/sideproject, Indie Hackers
- [ ] Post a demo GIF on the PH Forums in the AI Agents section
- [ ] Reach out to 2–3 micro-influencers in the AI/productivity space (1,000–10,000 followers) with early access

**Week 6 (6 weeks out) — Beta Recruitment**

- [ ] Open closed beta to 20 users from the waitlist
- [ ] Collect structured feedback: NPS survey, specific questions about AI breakdown quality
- [ ] Record 2–3 screen recordings showing the core flow (voice → task list)
- [ ] Start a "build log" email to the waitlist (weekly update)

**Week 5 (5 weeks out) — Content Preparation**

- [ ] Record launch video (60–90 seconds): show voice input, image input, and text input each producing a task breakdown
- [ ] Write Product Hunt listing: tagline, description, first comment (maker's story)
- [ ] Prepare screenshots and GIFs for the listing (6–8 assets minimum)
- [ ] Draft 3 social media posts for launch day
- [ ] Create comparison page draft: "Taskflow AI vs Todoist vs Notion vs Things"

**Week 4 (4 weeks out) — Hunter Confirmation**

- [ ] Confirm hunter from your shortlist (top priority factor — accounts for 38% of predicted rank)
- [ ] Brief the hunter: send them the product, the story, the demo. Ensure they understand the "agent" positioning
- [ ] Lock in launch date: Sunday at 12:01 AM Pacific (median #1 on Sunday needs only 310 upvotes vs. 377–417 on weekdays; Sunday top-5 rate is 53.2% vs. 21–34% on weekdays)
- [ ] Schedule a brief call with the hunter to align on messaging

**Week 3 (3 weeks out) — Amplification Prep**

- [ ] Send heads-up email to waitlist (1,000+ target): "We're launching on Product Hunt on [date]. Here's how you can help."
- [ ] Identify 200-person warm support list: beta users, HN commenters, Reddit engaged users, email subscribers
- [ ] Draft personal DMs for the 30–50 highest-value contacts (personal message converts at 30–60%)
- [ ] Prepare Reddit posts (r/productivity, r/selfhosted, r/sideproject) — schedule for launch day
- [ ] Prepare Hacker News Show HN post — draft but don't post until launch day

**Week 2 (2 weeks out) — Final Push**

- [ ] Send personal DMs to 30–50 people the night before launch (Tuesday/Wednesday before Sunday launch)
- [ ] Post "launching soon" on X/Twitter with countdown
- [ ] Finalize all launch assets (video, screenshots, GIFs)
- [ ] Brief beta users: "We're launching Sunday. Here's the link. Please upvote and leave a comment."
- [ ] Verify the product is production-ready: load tested, error monitoring active, payment flow tested

**Week 1 (1 week out) — Quiet Mode**

- [ ] No new content. Conserve energy for launch day.
- [ ] Final QA pass on the product
- [ ] Prepare launch day response templates for common comments (praise, feature requests, pricing questions)
- [ ] Block your calendar for the full 24-hour launch window

### Launch Day Schedule (Hour by Hour — Sunday)

**Day starts at 12:01 AM Pacific (12:01 PM Monday your time if you're in most of Europe/Asia).**

| Time (PT) | Action | Notes |
|---|---|---|
| **12:01 AM** | **SUBMIT.** Hunter publishes the listing. You post the maker's comment immediately. | The first comment is the highest-leverage action. Products with a strong first comment show ~166% more upvotes. Write a story, not a feature list: "I built this because..." |
| **12:05 AM** | Post the launch link in your waitlist email. Subject: "Taskflow AI is live on Product Hunt" | Every minute the maker comment is delayed is a minute of empty thread. |
| **12:15 AM** | Post to X/Twitter: "We just launched on Product Hunt. Would love your support." | Include link, one GIF showing the core flow. |
| **12:30 AM** | Post to your HN "Show HN" thread. | Don't title it "Show HN: Taskflow AI" — title it with the specific job: "Show HN: AI that turns a voice memo into a task list" |
| **1:00 AM** | Post in Reddit (r/productivity, r/selfhosted, r/sideproject) — one per sub, waitlisted approach | Follow each sub's rules. Don't spam. |
| **2:00 AM** | Check metrics: upvotes, comments. Respond to every comment personally. | The algorithm weights comments heavily (Spearman 0.66 correlation to final rank). |
| **4:00 AM** | **Critical milestone.** By 4 AM PT, the eventual #1 has ~40% of end-of-day upvotes. If you're not pacing, boost outreach now. | This is the vote-count reveal window. Check if you're in the top 10. |
| **6:00 AM** | Post in 2–3 Discord servers / Slack communities relevant to AI/productivity | Genuine engagement, not self-promo. |
| **8:00 AM** | Checkpoint. Target: 150+ upvotes if shooting for top 5 (median #5 has 172). | If pacing is behind, send follow-up DMs to the 30–50 list. |
| **10:00 AM** | Continue responding to comments. Post a "behind the scenes" update: "Here's what surprised us about building this..." | Keeps the thread active and invites more comments. |
| **12:00 PM** | Postnoon check: target 216+ upvotes for top-5 contention. | If you're in the top 5, double down on comment engagement. |
| **2:00 PM** | Share the Product Hunt link in any relevant LinkedIn groups or communities | Lower priority than earlier channels, but still worth it. |
| **4:00 PM** | Afternoon check. Target: 267+ upvotes at noon pace. | If you're #1 at this point, you likely hold it. |
| **6:00 PM** | Respond to new comments. Share a milestone update: "We just hit X upvotes — thank you." | Social proof in the thread itself drives more votes. |
| **8:00 PM** | Evening push: any remaining DMs, social posts. | Wind down aggressive outreach. |
| **10:00 PM** | Final comment round. Thank everyone. Plan tomorrow's retrospective. | The day is nearly over. |
| **11:59 PM** | **Launch day ends.** Note your final rank, upvote count, comment count. | Take a screenshot. Celebrate briefly. Then get to work on the 30-day plan. |

**Launch Day Rules:**
- Respond to every comment personally (within reason). The algorithm reads comment quality.
- Never delete negative comments — address them honestly.
- Pin a comment with the most frequently asked question (pricing, platform, mobile).
- Do not use bots or incentivized voting. Genuine engagement only.
- The hunter's job is to share; your job is to drive genuine early velocity.

### Post-Launch 30-Day Plan

**The PH traffic drop is 80–90% within 72 hours — this is normal. The winners convert it.**

#### Week 1 (Days 1–7) — Momentum Capture

| Day | Action |
|---|---|
| 1 | Publish retrospective blog post: "How we reached #X on Product Hunt" — ranks fast for "Taskflow AI Product Hunt" searches |
| 2 | Share key learnings on X/Twitter. Engage with every new user who signs up. |
| 3 | Send a "thank you" email to everyone on the waitlist and beta list. Include a personal note about what's next. |
| 4–5 | Collect feedback from new users. Identify the top 3 feature requests. |
| 6–7 | Fix the most urgent bugs. Push a quick follow-up update. Post "v1.0.1 is live" on PH. |

#### Week 2–3 (Days 8–21) — Content Engine

| Action | Details |
|---|---|
| Comparison page | "Taskflow AI vs Todoist vs Notion vs Things vs Wispr Flow" — converts 10x better than a blog post. SEO anchor for "Taskflow AI alternatives." |
| Category page | "Best AI Task Managers" — position Taskflow AI as the agent-first choice |
| Pillar post | "How to break down vague goals into actionable tasks (with AI)" — long-form, SEO-optimized, positions Taskflow AI as the solution |
| Reddit distribution | Post helpful content in r/productivity, r/selfhosted — not promotional, genuinely useful |
| G2 / Capterra | List the product. 25–50 reviews with 4.5+ average is the entry threshold. |

#### Week 4 (Days 22–30) — Retention & Optimization

| Action | Details |
|---|---|
| Analyze activation funnel | What % of signups complete their first AI breakdown? What % create a second task? |
| Email campaign | "7 tips for getting the most out of Taskflow AI" — re-engage users who signed up but haven't used the core feature |
| Feature announcement | Announce v1.1 based on top user feedback. Plan a PH relaunch for v1.1. |
| Review platform seeding | Ask engaged users for G2 reviews. Target 10 reviews in week 4. |

### Specific Ranking Signals to Optimize For

Based on PHBench data (9,306 launches analyzed):

| Signal | Weight in Rank Prediction | How to Optimize |
|---|---|---|
| **Hunter** | 38% | Choose a hunter with an engaged audience in AI/Productivity. This is the #1 lever. |
| **Topic/Category** | 18% | Use "AI Agents" primary, "Task Management" narrow tag. Avoid generic "Productivity." |
| **Launch day** | 17.7% | Sunday at 12:01 AM PT. Non-negotiable. |
| **Makers** | 10.7% | Have 2–3 team members visible on the listing. If solo, bring in a co-founder or advisor as a visible maker. |
| **Copy** | 5.2% | Specific job framing: "breaks down goals into steps" not "AI-powered productivity." |
| **Links** | 5.1% | Include a demo video and 6–8 screenshots. Links to working product, not just a landing page. |
| **Media** | 3.7% | Short launch video (60–90s) showing the core flow. GIFs in the description. |
| **First comment** | 1.6% | Post immediately. Tell a story, not a spec sheet. |

### Content and Messaging Strategy

**Tagline formula:** "[What it does] + [how it does it] + [specific outcome]"
- ✅ "The AI task agent that breaks down your goals into steps — from voice, photo, or plain English."
- ❌ "An AI-powered productivity app that helps you manage your tasks."

**First comment template (maker's story):**
> "I built Taskflow AI because I kept switching between Todoist, Things, and Notion, and none of them actually helped me get things done — they just gave me a better place to write down things I wasn't going to do.
> 
> The real problem wasn't 'how do I write this down' — it was 'how do I make this actually doable.' When I say 'plan a trip to Japan,' I don't want a row in a table. I want 12 steps with deadlines, priorities, and a clear next action.
> 
> Taskflow AI does exactly that. You speak, snap a photo, or type a vague goal, and the AI breaks it into structured tasks. No more blank-page paralysis.
> 
> This is v1.0. It's voice-first, image-aware, and deliberately minimal — one input, one list, nothing else. I'd love your feedback on what to build next."

**Key messaging pillars:**
1. **"The thinking, not the storage."** Taskflow AI does the thinking. Other apps just store it.
2. **"Voice-first, not text-first."** Talk to it like a person. The best interface is no interface.
3. **"Minimal by design."** One input, one list. No card bloat. No 50-feature overwhelm.
4. **"The AI breakdown is the product."** The task list is a side effect. The value is the AI understanding.

### Community Preparation Plan

| Community | Strategy | Timeline |
|---|---|---|
| **r/productivity** | Post helpful content (not launch posts) 3–4 weeks before launch. Build credibility. Launch post follows rules. | Weeks 5–8 pre-launch |
| **r/selfhosted** | Highlight local-model option as a differentiator. Privacy-first messaging. | Week 7 pre-launch |
| **r/sideproject** | "Built in 8 weeks" narrative. Honest about the journey. | Launch week |
| **Hacker News (Show HN)** | Technical angle: "I built an AI that uses GPT-4o Vision to parse whiteboard photos into task lists." | Launch day |
| **Indie Hackers** | Build-in-public thread. Revenue transparency. | Weeks 5–8 pre-launch + launch day |
| **X/Twitter** | Daily build logs. Screenshots. Before/after comparisons. Engage with AI/Productivity accounts. | Ongoing from Week 8 |
| **Discord (SaaS/Indie Hackers)** | Share progress in relevant channels. Don't promote — participate. | Ongoing |

### Relaunch Cadence

Per the source data: **97% of solo founders never relaunch within 12 months.** This is the biggest compounding opportunity.

| Launch | Timing | What's New | Target |
|---|---|---|---|
| **v1.0 — "The AI Task Agent"** | Week 0 | Core product: voice + text + image → task breakdown | Target: Top 10, establish baseline |
| **v1.1 — "Now with Teams"** | Week 6–8 post-launch | Team workspaces, shared lists | Target: Top 5 (4th launch reaches top 5 at 6x first-launch rate) |
| **v2.0 — "Mobile + Calendar"** | Month 4–5 post-launch | Native iOS/Android app, calendar sync, major new category | Target: Top 3 |
| **v2.1 — "Integrations"** | Month 7–8 post-launch | Notion, Linear, Slack integrations | Target: #1 |

**Each relaunch should feel like a significant step forward**, not a minor patch. The data shows that a fourth launch reaches the top 5 at 6x the rate of a first launch — this compounds.

### Success Metrics and Targets

| Metric | Target | Rationale |
|---|---|---|
| **PH Upvotes (Day 1)** | 300–500 | Median #1 on Sunday: 310. 500+ is a strong #1. |
| **PH Comments (Day 1)** | 40+ | Products with 40+ comments reach daily top 5 at 82.8%. |
| **PH Rank (Day 1)** | Top 5 | Realistic with proper prep. #1 is achievable with a strong hunter. |
| **PH Badge** | #1 or Top 5 | The "Product of the Day" badge is the credibility asset that compounds for years. |
| **Signups (Day 1)** | 500–1,000 | Median #1 products range from 50–2,073 signups (41x gap). Target the upper quartile. |
| **Waitlist (pre-launch)** | 1,000+ | 500 is practical minimum; 1,000+ required for top-3 contention. |
| **Email subscribers (pre-launch)** | 500+ | Same as above. This is your warm launch list. |

---

## 4. User Experience Plan

### User Journey: From First Interaction to Aha Moment

**Goal: The user experiences their first AI breakdown in under 30 seconds from signup.**

```
┌──────────────────────────────────────────────────────────────────────┐
│  0:00 — LANDING PAGE                                                   │
│  "What do you want to accomplish?" — single input field.              │
│  User types: "Plan a trip to Japan in April."                         │
│                                                                        │
│  ─── 2 second barrier. Most todo apps fail here. ───                 │
│                                                                        │
│  0:02 — AI BREAKDOWN BEGINS                                            │
│  Subtle loading state: "Breaking this down..."                        │
│  (No spinner. No modal. The tasks materialize in the list below.)     │
│                                                                        │
│  0:08 — AHA MOMENT                                                     │
│  12 tasks appear, structured:                                          │
│    □ Research visa requirements for Japan (priority: high)            │
│    □ Book flights — look at ANA, JAL, Delta (priority: high)          │
│    □ Book accommodation in Tokyo (priority: medium)                   │
│    □ Create packing list (priority: low)                              │
│    □ ... 8 more ...                                                    │
│                                                                        │
│  Each with a suggested deadline.                                      │
│                                                                        │
│  ─── The user's vague goal is now a concrete plan. ───               │
│                                                                        │
│  0:10 — FIRST ENGAGEMENT                                               │
│  User clicks "Complete" on 2 tasks.                                   │
│  Subtasks expand. User adjusts a deadline.                            │
│                                                                        │
│  0:15 — RETENTION HOOK                                                 │
│  "Add another goal?" prompt appears naturally.                        │
│  User types: "Learn basic Japanese before the trip."                  │
│  8 more tasks appear.                                                  │
│                                                                        │
│  0:30 — HABIT FORMATION BEGINS                                        │
│  User has 20 tasks across 2 goals. They return the next day.          │
│                                                                        │
│  Day 2 — User opens app, sees "Good morning, [name].                 │
│  3 tasks due today. 12 completed yesterday."                          │
│  (This is the daily active trigger — like Duolingo's streak.)         │
└──────────────────────────────────────────────────────────────────────┘
```

**Key insight:** The entire aha moment happens in 8 seconds. No tutorial, no walkthrough, no "here's how to use our app." The product teaches itself through use.

### Key UX Principles

1. **Minimalism is the feature.** The UI should be a single input field and a list. No sidebar navigation (v1). No dashboards. No widgets. The user's cognitive load should be on their goals, not on learning the app.

2. **Voice-first means voice-shaped.** The UI should feel like talking to a smart assistant, not filling out a form. The input field should say "What do you want to accomplish?" not "Enter task name."

3. **AI output should feel like a thoughtful assistant, not a robot.** The task breakdown should include context ("Book flights — look at ANA, JAL, Delta" not just "Book flights"). The AI should sound like a project manager, not a list generator.

4. **Every interaction should have a clear one-click alternative.** Regenerate. Complete. Delete. No multi-step flows. No "are you sure?" dialogs for routine actions.

5. **Speed is a feature.** The AI breakdown should complete in under 5 seconds for text input, under 10 seconds for voice/image. Show a thoughtful loading state, not a spinner.

6. **Empty states are content.** When the list is empty, don't show "No tasks yet." Show "What do you want to accomplish? Speak, type, or upload." Guide the user to the core action.

### Onboarding Flow

**Goal: First AI breakdown within 30 seconds of signup. Zero tutorial.**

```
Step 1: Sign Up (10 seconds)
  ┌─────────────────────────────┐
  │  Sign up with Google/GitHub │
  │  or enter your email        │
  └─────────────────────────────┘
         │
         ▼
Step 2: First Input (5 seconds)
  ┌────────────────────────────────────┐
  │  What do you want to accomplish?   │
  │  ┌─────────────────────────────┐   │
  │  │ Type, speak, or upload...   │   │
  │  └─────────────────────────────┘   │
  │                                    │
  │  💡 Try: "Plan a birthday party"    │
  └────────────────────────────────────┘
         │
         ▼ (user types/speaks/uploads)
Step 3: First Breakdown (8 seconds)
  ┌────────────────────────────────────┐
  │  Breaking this down...             │
  │                                    │
  │  ✅ 12 tasks appear magically       │
  │  □ Research visa requirements      │
  │  □ Book flights                    │
  │  □ Book accommodation              │
  │  □ ...                             │
  │                                    │
  │  [Regenerate] [Edit]               │
  └────────────────────────────────────┘
         │
         ▼
Step 4: Habit Established (immediate)
  ┌────────────────────────────────────┐
  │  "What's next?"                    │
  │  Input field is ready.             │
  │  Daily summary appears on revisit. │
  └────────────────────────────────────┘
```

**No welcome modal. No feature tour. No "here's what you can do" tooltips.** The user learns by using.

### Retention Mechanics — What Makes Users Stay

**Habit formation loop (based on Nir Eyal's Hook model):**

| Stage | Trigger | Action | Variable Reward | Investment |
|---|---|---|---|---|
| **Trigger** | Daily email digest: "3 tasks due today. 12 completed yesterday." | User opens app. | — | — |
| **Action** | User sees task list. Completes 1–2 tasks. | One-tap completion. | Dopamine from checking off tasks. | User edits a task, adds a subtask. |
| **Variable Reward** | AI generates new breakdowns. Each breakdown is slightly different. | User adds a new goal. | The AI breakdown quality varies — sometimes it's surprisingly good. This variability creates the "slot machine" effect. | User builds up a library of 50+ tasks across multiple goals. |
| **Investment** | User has accumulated tasks, customizations, completed history. | User returns to check progress, add more goals. | Sense of progress. "I've completed 47 tasks this month." | User's task history becomes more valuable the more they invest — switching cost increases. |

**Specific retention levers:**

1. **Daily email digest** (Resend). Sent every morning. "3 tasks due today. 12 completed yesterday. Keep your streak going." This is the external trigger that brings users back.

2. **Streak / consistency signal.** Show "X days active" or "X tasks completed this week." Not gamified (no badges, no points), but the number itself is motivating.

3. **The "regenerate" hook.** Even when the first breakdown is good, users will regenerate once just to see if the AI can do better. Each regeneration deepens engagement and demonstrates AI capability.

4. **Image input as a habit loop.** Taking a photo of a whiteboard, a notebook page, or a meeting scribble → getting a task list back → becomes a ritual. The camera button is the trigger.

5. **Voice as the fastest path.** Once a user has used voice input once, they'll default to it. The 2-second voice recording beats 10-second typing every time. Voice is the sticky habit.

### What Makes Users Churn and How to Prevent It

| Churn Reason | Mitigation |
|---|---|
| **AI gives bad breakdowns** (most critical) | Prominent "Regenerate" button. Prompt engineering as the #1 priority in v1. Show AI-generated tasks are editable — user always has control. |
| **"I could just use [Todoist/Notion] for free"** | Freemium must be generous enough that users form the habit before hitting the paywall. 50 free tasks is enough. The aha moment must happen before the paywall. |
| **Privacy concerns about voice/task data** | Data ownership messaging from day one (echo HN signal). Pro tier offers local inference option. Clear privacy policy. |
| **No mobile app** | PWA must be excellent. If PWA retention is strong, build native. If weak, the problem is the product, not the platform. |
| **Task list feels overwhelming** | Limit free tier to 50 tasks. AI should suggest 8–12 tasks per breakdown, not 50. Default to showing 5 tasks at a time with "show more." |
| **"I don't have vague goals"** | The onboarding flow should demonstrate value even for users who think they don't need AI breakdowns. The "plan a birthday party" example in the placeholder text should do this. |
| **Competitors copy the feature** | The moat is the AI quality + the user's accumulated task history + the habit. Speed of iteration keeps you ahead. |

---

## 5. Monetization Plan

### Pricing Tiers

| Tier | Price | Features | Target Audience |
|---|---|---|---|
| **Free** | $0 | 50 active tasks, basic AI breakdown (GPT-4o-mini), voice input, image upload, email reminders | New users, casual users |
| **Pro** | $9/month | Unlimited tasks, priority AI (GPT-4o), voice input, image understanding, advanced breakdowns, priority support | Power users, professionals |
| **Team** | $12/user/month | Everything in Pro + shared workspaces, admin controls, team analytics, SSO | Small teams, startups |

**Why these prices:**
- **$9/month Pro:** The "Netflix for your tasks" price point. Below the cost of a coffee. Easy yes. The average user saves 5–10x the subscription cost in time — the value proposition is self-evident in the first session.
- **50 free tasks:** Enough to form the habit. Not enough to replace the paid tier for power users.
- **$12/user Team:** Positioned below Slack ($7.25) and Notion ($8/user) — familiar, not premium-priced.

### Unit Economics

| Metric | Target | Rationale |
|---|---|---|
| **CAC (Customer Acquisition Cost)** | <$15 | PH launch drives organic acquisition. Paid channels (X/Twitter ads, Reddit) at $2–5 per signup for the waitlist. |
| **LTV (Lifetime Value)** | >$100 | Average subscription length: 12+ months at $9/month = $108. High retention expected (habit-forming product). |
| **LTV:CAC ratio** | >7:1 | Target. Healthy SaaS benchmark is 3:1; aim higher given organic acquisition. |
| **Monthly churn** | <5% | Habit-forming product should have low churn. Target is below industry average of 5–7% for SaaS. |
| **Free-to-paid conversion** | 10–15% | Industry benchmark for freemium SaaS. Target the upper quartile given the clear upgrade trigger (hit 50 tasks). |

### Free-to-Paid Conversion Strategy

**The conversion trigger must be self-evident, not gated.**

1. **At 45/50 tasks:** Soft nudge. "You're at 45/50 free tasks. Upgrade to Pro for unlimited." Non-blocking, non-modal.
2. **At 50/50 tasks:** The user hits the limit trying to add a 51st task. The upgrade prompt appears at that exact moment — when they're experiencing the need, not before.
3. **The "aha" happens before the paywall.** The free tier must deliver at least one genuinely useful AI breakdown before the user hits the limit. 50 tasks = roughly 5–10 goals broken down. That's enough.
4. **Pro feature tease:** Show "Upgrade to unlock" on advanced features (GPT-4o, image understanding) before the user hits the task limit. Creates desire before the friction.

**Conversion copy:**
> "You've broken down 47 goals with Taskflow AI. That's 47 times you didn't have to stare at a blank page. Upgrade to Pro ($9/month) for unlimited goals, voice input, and smarter AI breakdowns."

### How to Measure "Value Delivered" to Justify Pricing

| Signal | How to Track | What It Tells You |
|---|---|---|
| **First breakdown completion** | Event: user completes first AI-generated breakdown | Activation. If <60%, the AI quality or UX needs work. |
| **Tasks completed per session** | Event: user marks tasks complete | Engagement depth. More completions = higher perceived value. |
| **Days active (DAU)** | Daily active users / total users | Retention. Target DAU/MAU ratio of 30%+ (Duolingo is 42%). |
| **Regenerate rate** | % of breakdowns that get regenerated | AI quality signal. >30% regenerate rate = prompt engineering needs improvement. |
| **Time to first aha** | From signup to first completed breakdown | UX efficiency. Target: <30 seconds. |
| **Tasks per user** | Average tasks created per user | Product-market fit signal. Users who create 20+ tasks have high retention. |
| **Upgrade trigger timing** | At what task count do users hit the paywall | Conversion optimization. If most users hit it at 10 tasks, raise the free tier. |
| **NPS (Net Promoter Score)** | "How likely are you to recommend Taskflow AI?" | Product-market fit. Target NPS >40 within 3 months. |

---

## 6. Risk Analysis & Mitigations

### Top 5 Risks

#### Risk 1: AI Quality — Bad Breakdowns Kill Trust (Probability: High, Impact: Very High)

**The risk:** If the AI produces generic, obvious, or condescending task breakdowns, users will bounce and never return. The product's entire value proposition rests on AI quality.

**Mitigation:**
- **Prompt engineering is the #1 investment in v1.** Spend 40+ hours on prompt design before launch. Test 20+ prompt variations with 20+ beta users.
- **Regenerate button is prominent and frictionless.** One click, no confirmation dialog. Make it so easy that users regenerate 2–3 times per breakdown — each regeneration is an engagement event, not a failure.
- **Structured output with quality checks.** Parse the LLM output into a structured format. Validate each task: does it have a title? A description? A priority? A deadline? If not, regenerate automatically.
- **Show the AI's reasoning.** Optionally show "Here's how I broke this down..." to build trust and invite correction.

#### Risk 2: Big Player Enters the Market (Probability: Medium, Impact: High)

**The risk:** Apple, Notion, Todoist, or Things adds equivalent AI task breakdown features. They have distribution, brand, and resources.

**Mitigation:**
- **Moat is the AI quality, not the task storage.** The user relationship is with the agent, not the database. Even if Notion adds AI breakdowns, users who trust Taskflow AI's specific breakdown quality have switching costs (their task history, their habit).
- **Speed of iteration.** As a focused team, you can iterate on the AI experience 10x faster than a general-purpose tool. Voice-first, image-aware, minimal — these are specific design choices that a generalist app cannot replicate without committing to them.
- **Brand positioning around "agent" not "tool."** Once users think of Taskflow AI as their task-thinking agent, they don't compare it to storage tools. The mental model is different.
- **Community moat.** An engaged user base (HN, Reddit, PH community) creates word-of-mouth that big players cannot buy.

#### Risk 3: Privacy Concerns — Users Resist Cloud AI Processing (Probability: Medium, Impact: High)

**The risk:** Privacy-conscious users (a significant segment — evidenced by the HN thread requesting self-hostable, E2E encrypted task apps) resist sending their voice recordings and task data to a cloud API.

**Mitigation:**
- **Data ownership messaging from day one.** "Your data is yours. We never train on it. You can export or delete it anytime." This is not just a privacy policy — it's a marketing position.
- **Pro tier: local model inference.** Offer WebLLM (browser-based LLM inference) as an option in the Pro tier. "Run the AI entirely in your browser. No data leaves your device." This is a genuine differentiator.
- **Minimal data collection.** Only collect what's necessary. No third-party analytics cookies. No advertising pixels.
- **E2E encryption for paid tiers.** Encrypt tasks at rest. Even if the database is breached, user data is unreadable.

#### Risk 4: Voice/Image Processing Reliability (Probability: Medium, Impact: Medium)

**The risk:** Web Speech API doesn't work on all browsers/devices. Image upload fails on slow connections. The multimodal experience feels janky.

**Mitigation:**
- **Graceful fallbacks.** Web Speech API for Chrome/Edge/Safari → Whisper API fallback for others. If voice fails, the text input is always available.
- **Text input is the backbone.** Voice and image are accelerators, not requirements. The app works perfectly with text-only input. This ensures reliability even when voice/image fails.
- **Loading states for image processing.** GPT-4o Vision takes 2–5 seconds. Show a thoughtful state ("Analyzing your whiteboard...") not a spinner.
- **Image compression.** Resize/compress images client-side before upload to reduce API latency and cost.

#### Risk 5: Retention — Users Try It Once and Forget (Probability: Medium, Impact: High)

**The risk:** The aha moment is strong, but users don't return the next day. This is the most common reason solo apps fail.

**Mitigation:**
- **Daily email digest is the retention engine.** One email per day. 3 tasks due. 12 completed yesterday. That's the external trigger.
- **Onboarding sets the habit.** First session: user breaks down 2–3 goals. They leave with 15+ tasks. They have a reason to come back.
- **Push notifications (PWA).** "You have 3 tasks due today." Permission request is timed — ask after the user completes their first breakdown, not on signup.
- **Weekly review prompt.** "What did you accomplish this week? Here's your summary." Creates a weekly returning habit.

### Privacy Concerns (Detailed)

| Data Type | Sensitivity | Handling |
|---|---|---|
| **Voice recordings** | High | Processed via Web Speech API (browser-native) or Whisper (transient). Never stored. Transcript stored only as text task data. |
| **Images (whiteboard, notes)** | Medium | Processed via GPT-4o Vision (transient). Never stored on OpenAI servers. Original image stored encrypted in Supabase (optional — user can choose not to save). |
| **Task data** | Medium-High | Stored encrypted in Supabase. Row-level security. User can export or delete anytime. Never used for training. |
| **Email (for reminders)** | Medium | Used only for sending reminders. Not shared. Resend handles delivery; no email content stored. |
| **Usage analytics** | Low | PostHog or Mixpanel. Aggregated only. No PII. User can opt out. |

**Privacy-first messaging:**
- Landing page: "Your data stays yours. We never train on it."
- Pro tier: "Run the AI in your browser. Nothing leaves your device."
- Settings: "Export all your data" + "Delete everything" buttons, always visible.

### Competitive Landscape and Defense Strategy

| Competitor | What They Do Well | What They Don't | Taskflow AI's Advantage |
|---|---|---|---|
| **Todoist** | Reliable, fast, integrations | AI is an afterthought, not the product | Voice-first, AI-centric from the ground up |
| **Things 3** | Beautiful, fast, Apple ecosystem | No AI, no voice, Apple-only | Cross-platform, AI-driven |
| **Notion** | Flexible, powerful, collaborative | Overwhelming, slow, not task-native | Minimal, purpose-built for task breakdown |
| **Wispr Flow** | Voice-first AI dictation | Dictation only — doesn't break down tasks | Extends voice into task intelligence |
| **Otter.ai** | Meeting transcription | Transcription only, no task creation | Turns voice into actionable tasks, not just text |
| **Mem.ai** | AI-organized notes | Not task-focused, no voice | Task-first with voice + image |

**Defense strategy:**
1. **Speed of AI iteration.** The specific AI prompt engineering for task breakdown is a moat that takes months to replicate. You're already ahead.
2. **User's task history as switching cost.** Once a user has 100+ tasks across 20+ goals in Taskflow AI, migrating is painful. The habit + the data = retention.
3. **Community-driven development.** Build in public. Let users shape the roadmap. Community-built products are harder to displace than VC-built products.
4. **Niche positioning.** Don't compete on features. Compete on the specific job: "I need AI to think about my tasks for me." That job is underserved.

### AI Quality Risk (Detailed)

**The failure mode:** User says "Plan a trip to Japan." AI returns: "1. Research Japan. 2. Book flights. 3. Pack. 4. Go to Japan."

This is worse than useless — it's condescending. It tells the user you didn't understand their request. Trust is gone.

**Quality bar for v1:**
- 8–12 tasks per breakdown (not 3, not 30)
- Each task has a title, 1-sentence description, priority (high/medium/low), and suggested deadline
- Tasks cover pre-trip planning, logistics, activities, and preparation
- AI acknowledges context if provided (dates, budget, companions)
- Tone is practical, not patronizing

**Prompt engineering checklist:**
- [ ] Tested on 50+ real user goals (not synthetic test cases)
- [ ] Breakdown quality reviewed by 5+ beta users
- [ ] Regenerate rate <30% (lower = better quality)
- [ ] Output is structured JSON, not free text (prevents formatting failures)
- [ ] Handles edge cases: one-word goals, complex multi-part goals, goals with specific dates
- [ ] System prompt includes examples of good breakdowns (few-shot prompting)

---

## 7. Success Metrics

### Week 1 Targets

| Metric | Target | How to Track |
|---|---|---|
| **Signups** | 500–1,000 | Supabase auth count |
| **Activation rate** (first AI breakdown) | >60% | Mixpanel/PostHog: signup → first breakdown event |
| **Tasks per user** | 5+ | Average tasks created per user in first 24 hours |
| **PH Rank** | Top 10 | Product Hunt leaderboard |
| **PH Upvotes** | 300+ | Product Hunt analytics |
| **PH Comments** | 40+ | Product Hunt analytics |
| **DAU/MAU ratio** | >20% | Mixpanel/PostHog |

### Month 1 Targets

| Metric | Target | How to Track |
|---|---|---|
| **Total users** | 2,000–5,000 | Supabase auth count |
| **Weekly active users** | 800–2,000 | Mixpanel/PostHog |
| **Pro conversions** | 20–50 paying users | Stripe dashboard |
| **MRR** | $180–450 | Stripe MRR |
| **NPS** | >30 | In-app survey |
| **Retention (D7)** | >35% | Mixpanel/PostHog cohort analysis |
| **PH badge traffic** | 200–500 organic visits/week | Google Analytics / Vercel Analytics |

### Month 3 Targets

| Metric | Target | How to Track |
|---|---|---|
| **Total users** | 8,000–15,000 | Supabase auth count |
| **Monthly active users** | 3,000–7,000 | Mixpanel/PostHog |
| **Paying users** | 150–300 | Stripe dashboard |
| **MRR** | $1,350–2,700 | Stripe MRR |
| **ARR** | $16,200–32,400 | Annualized MRR |
| **NPS** | >40 | In-app survey |
| **Retention (D30)** | >25% | Mixpanel/PostHog cohort analysis |
| **DAU/MAU ratio** | >30% | Mixpanel/PostHog |
| **CAC** | <$15 | Total acquisition spend / new users |
| **LTV:CAC** | >5:1 | LTV / CAC |

### Month 6 Targets

| Metric | Target | How to Track |
|---|---|---|
| **Total users** | 20,000–40,000 | Supabase auth count |
| **Monthly active users** | 8,000–15,000 | Mixpanel/PostHog |
| **Paying users** | 400–800 | Stripe dashboard |
| **MRR** | $3,600–7,200 | Stripe MRR |
| **ARR** | $43,200–86,400 | Annualized MRR |
| **NPS** | >45 | In-app survey |
| **Retention (D30)** | >30% | Mixpanel/PostHog cohort analysis |
| **DAU/MAU ratio** | >35% | Mixpanel/PostHog |
| **CAC** | <$10 | Total acquisition spend / new users |
| **LTV:CAC** | >8:1 | LTV / CAC |
| **PH Relaunch** | Top 5 on v2.0 launch | Product Hunt leaderboard |

### Key Funnel Metrics (Ongoing)

| Funnel Stage | Metric | Healthy Target |
|---|---|---|
| **Landing → Signup** | Signup rate | >30% |
| **Signup → First breakdown** | Activation rate | >60% |
| **First breakdown → Second breakdown** | Second-session rate | >40% |
| **Second breakdown → Day 7 active** | Week 1 retention | >35% |
| **Day 7 → Day 30 active** | Month 1 retention | >25% |
| **Free user → Pro conversion** | Conversion rate | 10–15% |
| **Pro user → Team conversion** | Team conversion | 5–10% of Pro users |

---

## Appendix: Key Numbers from Source Evidence

| Data Point | Source | Relevance to Taskflow AI |
|---|---|---|
| AI-first = 68% of 2026 monthly top-10 PH placements | PandorLabs | Confirms AI Agents category opportunity |
| "Agent" framing in 38% of 2026 top-10 vs. 6% in 2024 | Zan Digital | Positioning as "agent" is the winning frame |
| 40+ comments → daily top 5 at 82.8% | PandorLabs | Comment strategy is critical |
| Median #1 on Sunday: 310 upvotes vs. 377–417 weekdays | Hunted.Space | Sunday launch cuts upvote requirement by ~20% |
| Hunter accounts for 38% of predicted rank | PHBench | Most overlooked factor — choose carefully |
| Wispr Flow: ~2,427 points (2025 #1 PH product) | BigIdeasDB | Voice-first AI apps can win at scale |
| Consumer AI agent funding: $4B in 2026 (9x 2025) | PitchBook Q4 2026 | Market is funding the exact category Taskflow AI is in |
| 23% of 1–2 star reviews cite subscription/pricing | AppTrendKit | Market is frustrated with incumbent apps' pricing |
| Duolingo DAU/MAU: 42% | Forasoft | Habit-forming benchmark for retention |
| 4+ integrations → 58% lower churn | ProfitWell | Integration roadmap drives retention long-term |
| 97% of solo founders never relaunch within 12 months | ZeroCrew | Relaunch cadence is the biggest compounding opportunity |
| Content published in 30-day post-launch window ranks 3–4x faster | PHLaunchKit | Post-launch content is a free SEO accelerator |

---

*Plan version: 1.0 | Created: December 2026 | Target launch: Q1 2027*
