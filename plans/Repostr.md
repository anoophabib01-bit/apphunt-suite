# Repostr: Build & Launch Plan

> **App:** Repostr — AI Content Repurposing Tool
> **Plan Version:** 1.0
> **Date:** December 2026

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

### App Name & One-Line Pitch

**Repostr** — *One long-form video → a week of short-form clips, in your voice, ready to post.*

### Target User

Long-form content creators who want to grow on short-form platforms without spending hours editing:

- **Primary:** Podcasters and YouTubers (10K–500K subscribers) with a back catalog of episodes
- **Secondary:** Coaches, consultants, and thought leaders who record webinars, client calls, or interviews
- **Tertiary:** Social media managers and small agencies managing multi-channel content for clients

The ideal user already creates long-form video (30–120 minutes) and wants to extract 3–5 clips per video to post on TikTok, Instagram Reels, and YouTube Shorts — but lacks the time, editing skill, or budget to hire a video editor ($500–$2,000/month for a professional).

### Category & Product Hunt Positioning

- **Product Hunt Category:** AI Content Creation (5.6% top-5 rate on Product Hunt — roughly 4x better than generic Productivity)
- **Narrow tag:** AI Content Creation / Video Tools
- **Framing:** "AI agent that repurposes your long-form videos" — delegation framing, not tool framing
- **Positioning statement:** *"Drop a podcast episode. Get 7 days of Reels, Shorts, and TikToks — hooks, captions, and titles included."*

### Why This App Can Win

**Category momentum.** AI content creation is the fastest-growing consumer AI subcategory by funding, with $1.9B in Q1 2026 revenue across the space. Consumer content creation apps draw roughly 75% of consumer AI capital in 2026. AI apps overall grew from 47% of Product Hunt monthly top-10 placements in 2024 to 68% in 2026.

**The gap is real and documented.** Short-form video downloads exploded 278% in 2026, and studios (Disney, Fox, Amazon, Netflix) are building short-form serialized strategies. But the repurposing workflow is broken: creators with 100 hours of podcast footage face hours of manual editing per video. Opus Clip exists but is priced for the creator economy elite (agencies and top-tier creators). CapCut has AI features but does not automatically find compelling moments in long-form content. Repostr fills that gap.

**Competitive differentiation:**
- **Opus Clip:** Targets top-tier creators and agencies, priced out of reach for most. Repostr targets the 80% of long-form creators who can't afford a dedicated editor.
- **CapCut:** A short-form editor with AI features. Has a 66% 1–3 star review share — users complain about complexity and bloat. Repostr is purpose-built for one job: long-to-short repurposing.
- **Canva:** General design tool. AI video features are an add-on, not the core.
- **Manual editing / hiring editors:** $500–2,000/month. Repostr at $29/month is a 17x–69x cost reduction.

**Retention is structurally strong.** Creators who form a content pipeline dependency — uploading one video per week and getting a week of clips — become sticky immediately. The switching cost is not just the $29/month, but the editorial workflow that builds around the tool.

---

## 2. Build Plan

### Tech Stack Recommendation

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | Next.js 14 (App Router) + Tailwind CSS + ShadCN UI | Fast iteration, excellent DX, built-in API routes, server components for auth/payment flows |
| **Backend** | Next.js API Routes (Edge Runtime for lightweight handlers) | Keep it simple — monorepo, no separate backend service needed for MVP |
| **Video Processing** | FFmpeg (server-side, via fluent-ffmpeg) + Remotion (optional, for preview generation) | Industry standard, battle-tested, handles all codecs |
| **Transcription** | OpenAI Whisper API (whisper-1 model) | Best-in-class accuracy, handles accents and background noise well |
| **AI / LLM** | OpenAI GPT-4o or GPT-4o-mini for clip selection + caption generation | gpt-4o-mini for routine tasks (cheap, fast), gpt-4o for complex clip selection |
| **Voice Cloning** | ElevenLabs API (or Play.ht) for voice-cloned captions | Best voice cloning quality; starts at $5/month |
| **Video Storage** | S3-compatible (Cloudflare R2 or AWS S3) | R2 for zero egress fees (huge for video-heavy app); S3 for broader ecosystem |
| **Auth** | Clerk or NextAuth.js (GitHub + Google + Email) | Clerk for fastest setup with great UX; NextAuth for zero-cost |
| **Database** | PostgreSQL via Supabase or Neon | Serverless, generous free tiers, easy to scale |
| **Queue / Background Jobs** | Inngest or BullMQ + Redis | For async video processing jobs (transcription, clipping, export) |
| **Payments** | Stripe (subscription billing + usage metering) | Standard for SaaS; usage-based billing via Stripe Meters |
| **Hosting** | Vercel (frontend + API routes) + separate worker for video processing | Vercel for easy deploy; video processing should be on a separate worker or container |
| **Email** | Resend or Postmark | Transactional emails, welcome flows |
| **Monitoring** | Vercel Analytics + Sentry (errors) + OpenTelemetry (video job tracking) | Essential for debugging async video jobs |
| **CI/CD** | GitHub Actions | Automated tests, deploy on merge to main |

### Architecture Diagram (Text)

```
┌─────────────────────────────────────────────────────────────────────┐
│                           USER                                       │
│                   (Creator, via browser)                             │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js on Vercel)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐    │
│  │  Upload   │  │  Preview  │  │  Editor   │  │  Export / Share  │    │
│  │  Screen   │  │  Clips    │  │  Layer    │  │  Dashboard       │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘    │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  API LAYER (Next.js API Routes / Edge)               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐    │
│  │ Auth /   │  │ Upload   │  │ Clip     │  │  Stripe Billing  │    │
│  │ Session  │  │ Handler  │  │ Manage   │  │  + Usage Meter    │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘    │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│              VIDEO PROCESSING PIPELINE (Background Workers)           │
│                                                                        │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────────────────┐   │
│  │ 1. DOWN  │──▶│ 2. TRANS │──▶│ 3. CLIP  │──▶│  4. ENHANCE    │   │
│  │  LOAD    │   │ SCRIBE   │   │  SELECT  │   │  (captions,    │   │
│  │ (S3/R2)  │   │ (Whisper)│   │  (LLM)   │   │   titles, etc) │   │
│  └──────────┘   └──────────┘   └──────────┘   └────────────────┘   │
│                                                         │            │
│                                              ┌──────────▼──────────┐   │
│                                              │  5. RENDER + ZIP   │   │
│                                              │  (FFmpeg + assets)  │   │
│                                              └──────────┬──────────┘   │
│                                                         │            │
└─────────────────────────────────────────────────────────┼────────────┘
                                                          │
                                                          ▼
                                             ┌──────────────────────┐
                                             │  EXPORT (ZIP / DL)   │
                                             │  Stored in R2/S3     │
                                             └──────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     DATA LAYER                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐      │
│  │  PostgreSQL   │  │  Redis Cache │  │  S3 / R2 Storage     │      │
│  │  (Supabase)   │  │  (job state) │  │  (videos + exports)  │      │
│  └──────────────┘  └──────────────┘  └──────────────────────┘      │
└─────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   EXTERNAL SERVICES                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐    │
│  │  OpenAI   │  │ ElevenLabs│  │  Stripe  │  │  Resend/Postmark │    │
│  │ (Whisper, │  │ (voice   │  │ (billing │  │  (email)         │    │
│  │   GPT-4o) │  │  clone)  │  │   + metering)│  │                │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

**Data Flow Summary:**
1. User uploads a video (file or YouTube URL — downloaded via ytdl-core or yt-dlp)
2. Video is stored in R2/S3; a background job is queued
3. Whisper transcribes the video → timestamped transcript with speaker diarization
4. LLM analyzes the transcript for compelling moments (pattern breaks, audience reactions, topic shifts, emotional peaks)
5. LLM generates clip boundaries (start/end timestamps), titles, captions, and hashtags per clip
6. FFmpeg extracts clips from the source video, burns in captions (optional), and exports each as a separate file
7. User receives a preview with all clips, can adjust boundaries/captions
8. User exports a ZIP of all clips ready for upload

### File / Folder Structure

```
repostr/
├── .claude/                          # Claude config (if applicable)
├── .github/
│   └── workflows/
│       └── ci.yml                     # CI pipeline
├── apps/
│   ├── web/                          # Next.js frontend
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   ├── login/
│   │   │   │   └── signup/
│   │   │   ├── (dashboard)/
│   │   │   │   ├── page.tsx          # Dashboard: past projects
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx      # New project / upload
│   │   │   │   ├── [projectId]/
│   │   │   │   │   ├── page.tsx      # Project detail / clip review
│   │   │   │   │   └── editor/
│   │   │   │   │       └── page.tsx  # Manual clip editor
│   │   │   │   └── settings/
│   │   │   │       └── page.tsx
│   │   │   ├── pricing/
│   │   │   │   └── page.tsx
│   │   │   ├── layout.tsx
│   │   │   └── globals.css
│   │   ├── components/
│   │   │   ├── ui/                   # ShadCN components
│   │   │   ├── upload-zone.tsx       # Drag-and-drop upload
│   │   │   ├── clip-card.tsx         # Individual clip preview
│   │   │   ├── clip-player.tsx       # Video player with clip timeline
│   │   │   ├── project-card.tsx      # Dashboard project card
│   │   │   ├── voice-profile-setup.tsx
│   │   │   └── ...
│   │   ├── lib/
│   │   │   ├── auth.ts               # Auth helpers
│   │   │   ├── db.ts                 # Supabase client
│   │   │   ├── storage.ts            # R2/S3 helpers
│   │   │   ├── stripe.ts             # Stripe client + webhooks
│   │   │   └── utils.ts
│   │   ├── hooks/
│   │   │   ├── use-clips.ts
│   │   │   └── use-project.ts
│   │   ├── actions/                  # Server actions
│   │   │   ├── upload.ts
│   │   │   ├── process.ts
│   │   │   └── export.ts
│   │   ├── middleware.ts
│   │   └── .env.local
│   │   ├── next.config.js
│   │   ├── tailwind.config.ts
│   │   └── package.json
│   │
│   └── workers/
│       └── video-processor/          # Separate worker for video processing
│           ├── src/
│           │   ├── index.ts          # Entry point
│           │   ├── jobs/
│           │   │   ├── transcribe.ts
│           │   │   ├── select-clips.ts
│           │   │   ├── render.ts
│           │   │   └── enhance.ts
│           │   ├── ffmpeg/
│           │   │   ├── extract.ts
│           │   │   ├── caption.ts
│           │   │   └── export.ts
│           │   ├── ai/
│           │   │   ├── transcript-analyzer.ts
│           │   │   └── caption-generator.ts
│           │   └── queue/
│           │       └── processor.ts
│           ├── wrangler.toml          # Cloudflare Workers config
│           │   # OR Dockerfile + docker-compose for containerized worker
│           └── package.json
│
├── packages/
│   ├── shared/                       # Shared types, utilities
│   │   ├── src/
│   │   │   ├── types.ts
│   │   │   ├── schemas.ts            # Zod schemas
│   │   │   └── constants.ts
│   │   └── package.json
│   └── prompts/                      # AI prompt templates
│       ├── src/
│       │   ├── clip-selection.ts
│       │   ├── caption-generation.ts
│       │   └── voice-profile.ts
│       └── package.json
│
├── supabase/
│   ├── migrations/
│   │   ├── 001_initial_schema.sql
│   │   ├── 002_add_projects.sql
│   │   └── 003_add_usage_tracking.sql
│   └── config.toml
│
├── scripts/
│   ├── seed-voice-profiles.ts        # Seed test data
│   └── benchmark-whisper.ts
│
├── .env.example
├── .gitignore
├── package.json                      # Root monorepo
├── turbo.json                        # Turborepo config
└── README.md
```

### MVP Feature Breakdown

#### P0 — Must-Have (Ship with these)

| Feature | Description |
|---------|-------------|
| **Video Upload** | Drag-and-drop or URL paste (YouTube). Accept MP4, MOV, AVI, MKV up to 2 hours. |
| **Whisper Transcription** | Transcribe uploaded video with timestamped output. |
| **AI Clip Selection** | LLM analyzes transcript to identify 3–7 compelling 30–90 second moments based on engagement heuristics (topic shifts, pattern breaks, audience reaction cues, emotional peaks). |
| **Clip Boundary Editor** | Users can adjust start/end timestamps for each selected clip via a simple timeline UI. |
| **Caption Generation** | LLM generates engaging captions and titles for each clip, optimized per platform (TikTok, Instagram Reels, YouTube Shorts). |
| **Clip Export (ZIP)** | FFmpeg extracts clips and bundles them into a downloadable ZIP with platform-optimized filenames. |
| **Voice Profile (Basic)** | User uploads 3–5 sample clips of their voice; LLM uses these as style reference for caption generation (text-based "voice profile," not actual voice cloning). |
| **Project Dashboard** | Users see past projects, reprocess videos, and download previous exports. |
| **Auth (Email + Google)** | Basic authentication to save projects and track usage. |
| **Usage Metering** | Track minutes processed per user against their plan limit. |
| **Stripe Billing** | Subscription tiers (Free, Creator $29/mo, Agency $99/mo). |

#### P1 — Should-Have (Ship within 2–4 weeks post-launch)

| Feature | Description |
|---------|-------------|
| **Voice-Cloned Captions** | ElevenLabs integration to generate captions in the creator's cloned voice (TTS, not just written text). |
| **YouTube URL Import** | Direct YouTube URL → download via yt-dlp → process. |
| **Multi-Platform Export** | Platform-specific export presets (TikTok 9:16, Reels 9:16, Shorts 9:16) with platform-optimized caption formatting. |
| **Batch Processing** | Upload multiple videos at once; process them in queue. |
| **Project History** | Full project history with re-processing option. |
| **Onboarding Tutorial** | 60-second interactive onboarding showing the upload → preview → export flow. |
| **Email Notifications** | "Your clips are ready" email with download link. |
| **Usage Dashboard** | Show remaining minutes, current plan, billing date. |

#### P2 — Nice-to-Have (Version 2.0+)

| Feature | Description |
|---------|-------------|
| **Direct Publishing** | One-click post to TikTok/Instagram/YouTube Shorts (requires platform API integrations). |
| **Content Calendar** | Schedule clips for future posting dates. |
| **Team / Agency Features** | Multi-user workspaces, client management, white-label exports. |
| **Template Library** | Pre-built caption templates, hook libraries, hashtag sets per niche. |
| **Analytics Integration** | Pull performance data from connected platforms to show which clips performed best. |
| **AI Thumbnail Generation** | Auto-generate thumbnails for YouTube Shorts from clip frames. |
| **Mobile App (iOS/Android)** | Native mobile app for on-the-go processing. |
| **Custom Voice Cloning** | Full voice cloning with user's own voice model (ElevenLabs Instant Clones). |
| **Video Remixing** | Auto-add B-roll, transitions, background music. |
| **API Access** | REST API for agencies and developers to integrate Repostr programmatically. |
| **Webhooks** | Notify external systems when clips are ready. |

### Detailed Task List with Time Estimates

#### Phase 1: Foundation (Weeks 1–2) — ~80 hours

| Task | Hours | Notes |
|------|-------|-------|
| Project setup (Next.js, monorepo, Turbo) | 4 | Initial scaffolding |
| Database schema design + Supabase setup | 6 | Users, projects, clips, usage tracking |
| Authentication (Clerk or NextAuth) | 8 | Email + Google sign-up/sign-in |
| Auth middleware + protected routes | 4 | Route guards, session management |
| File upload infrastructure (R2/S3) + presigned URLs | 8 | Chunked upload for large files |
| Upload UI (drag-and-drop, YouTube URL input) | 10 | Polished upload experience |
| Basic project creation flow | 6 | Create project, associate video |
| Stripe integration (checkout + webhooks) | 12 | Subscription tiers, usage metering |
| **Phase 1 Total** | **58** | |

#### Phase 2: Video Processing Pipeline (Weeks 3–5) — ~120 hours

| Task | Hours | Notes |
|------|-------|-------|
| Whisper transcription integration | 10 | Whisper API, timestamp formatting, error handling |
| Background job queue setup (Inngest or BullMQ) | 12 | Job state management, retries, progress tracking |
| Transcript analysis engine (LLM prompt + parsing) | 16 | Clip selection logic, engagement heuristics |
| Clip boundary calculation + validation | 8 | Ensure clips are 30–90 seconds, don't overlap |
| FFmpeg clip extraction | 12 | Timestamp-based extraction, codec handling |
| Clip preview UI (video player + timeline) | 16 | Seekable timeline, clip markers, preview playback |
| Manual clip editor (adjust start/end, delete clips) | 12 | Timeline scrubbing, add/remove clips |
| Caption generation (LLM) | 10 | Per-platform caption optimization |
| Project status / progress UI | 8 | Real-time status updates during processing |
| Error handling + retry UX | 6 | Failed jobs, retry button, error messages |
| **Phase 2 Total** | **110** | |

#### Phase 3: Export + Polish (Weeks 6–7) — ~80 hours

| Task | Hours | Notes |
|------|-------|-------|
| FFmpeg export pipeline (ZIP generation) | 10 | Batch export, format optimization |
| Download flow + storage cleanup | 6 | R2/S3 signed URLs, TTL cleanup |
| Dashboard UI (project list, history) | 12 | Grid view, search, filter |
| Basic voice profile setup | 10 | Upload samples, generate style profile |
| Usage tracking + meter enforcement | 8 | Hard limits on free tier, soft warnings |
| Pricing page + upgrade flow | 8 | Comparison table, checkout integration |
| Settings page (profile, billing, voice) | 8 | Account management |
| Email notifications (Resend) | 6 | Ready email, quota warnings |
| Responsive design + mobile polish | 8 | Critical paths work on mobile |
| Onboarding flow (first-time user) | 6 | Welcome screens, first upload tutorial |
| Legal pages (Terms, Privacy, Acceptable Use) | 6 | Platform policy compliance |
| **Phase 3 Total** | **88** | |

#### Phase 4: QA + Pre-Launch (Weeks 8–10) — ~60 hours

| Task | Hours | Notes |
|------|-------|-------|
| E2E testing (Playwright or Cypress) | 12 | Critical user journeys |
| Performance testing (large file uploads, long videos) | 8 | Load testing video processing |
| Video processing cost testing | 8 | Verify costs against projections |
| Bug fixes from testing | 16 | Squash critical bugs |
| Beta recruitment (20–50 users) | 8 | Reddit, Indie Hackers, creator communities |
| Beta feedback collection + iteration | 8 | Fix top pain points |
| PH launch prep (hunter outreach, assets) | 8 | See PH section below |
| **Phase 4 Total** | **68** | |

**Total Estimated Hours: ~336 hours (~8 weeks at 42 hrs/week) for a solo developer.**

With 2 developers, this is **4–5 weeks** of real-time building.

### What to Explicitly NOT Build in v1

| Not Building | Why |
|-------------|-----|
| **Direct publishing to social platforms** | Requires platform API integrations (TikTok, Instagram Graph, YouTube) that add 4–8 weeks. Manual download + upload is fine for v1 and reduces platform policy risk. |
| **Real-time collaboration** | Not needed for solo creators or small teams. v1.5+ feature. |
| **Mobile native app** | PWA is sufficient. Native apps add 3–4 months of platform-specific work. |
| **Video editing (trimming, effects, transitions)** | Repostr is a repurposing tool, not an editor. Users who want to edit can use CapCut. |
| **Team workspaces / multi-user** | Individual creator focus for v1. Agency tier (P1) gets multi-user later. |
| **Custom B-roll / stock footage insertion** | Complex, expensive, and not the core value prop. |
| **Multi-language transcription** | English-only for v1. Add other languages post-launch based on demand. |
| **Analytics / performance tracking** | Add in v2.0 once publishing integrations exist. |
| **White-label / agency branding** | v2.0 feature. |
| **API access** | v2.0 for agency tier. |
| **Voice cloning (actual TTS)** | Text-based voice profile for v1. ElevenLabs TTS is a P1 feature. |
| **Custom branding on exported videos** | Not in MVP scope. |

### Infrastructure & Deployment Plan

**Environment Setup:**

```
Development:
  - Next.js dev server (localhost:3000)
  - Supabase local dev or remote dev branch
  - R2 bucket for dev uploads
  - Inngest dev server for background jobs

Staging:
  - Vercel preview deployment (GitHub PR previews)
  - Staging Supabase project
  - Staging R2 bucket
  - Separate Stripe test mode keys

Production:
  - Vercel production deployment
  - Production Supabase project
  - Production R2 bucket (Cloudflare)
  - Video processing worker (Cloudflare Worker or separate container)
  - Stripe live mode
```

**Deployment Pipeline:**

1. Push to `main` → automated tests (lint, typecheck, unit tests) → Vercel production deploy
2. Push to any branch → Vercel preview deploy with PR comment
3. Database migrations run via Supabase CLI in CI
4. Video processing worker deployed separately (Cloudflare Workers or Fly.io container)

**Video Processing Worker Architecture Decision:**

- **Option A: Cloudflare Workers + Durable Objects** — Good for low-latency, but Workers have CPU time limits (400ms on free, 30s on paid) which constrains video processing. Not ideal for FFmpeg.
- **Option B: Fly.io container** — Better for CPU-intensive video processing. Can run FFmpeg freely. ~$5–15/month for idle, scales with usage.
- **Option C: AWS Lambda + ffmpeg-static** — Works but cold starts are slow for video processing. Egress costs add up.
- **Recommended: Fly.io** for MVP. Move to dedicated GPU container (RunPod, Lambda Labs) when processing volume justifies it.

### Cost Estimate

#### Monthly Infrastructure Costs (at moderate scale: 100 active users, 500 videos/month)

| Service | Usage | Cost |
|---------|-------|------|
| **Vercel (frontend)** | Pro plan, ~100K page views/mo | $20/month |
| **Supabase (database)** | Pro plan, ~5M rows | $25/month |
| **Cloudflare R2 (storage)** | ~500GB stored + 2TB egress | ~$15/month (R2 is generous — storage free, egress $0.015/GB, but most downloads are via presigned URLs which are cheap) |
| **Fly.io (video worker)** | 1 shared-cpu-1x, ~100 hrs processing/mo | $15–35/month |
| **OpenAI Whisper API** | ~500 videos × avg 60 min = 300 hours audio | ~$54/month (whisper-1 is $0.006/min) |
| **OpenAI GPT-4o-mini** | ~500 projects × ~3K tokens/clip selection + captions | ~$10/month |
| **ElevenLabs (voice cloning, P1)** | ~1,500 clips × avg 30 sec = 12.5 hrs audio | ~$22/month (Starter plan $5 + overages) |
| **Stripe (payments)** | No monthly fee, 2.9% + $0.30/transaction | Variable with revenue |
| **Resend (email)** | ~5K emails/mo | Free tier |
| **Sentry (monitoring)** | Hobby plan | $0/month |
| **GitHub Actions (CI)** | ~200 min/mo | Free tier |
| **Total Infrastructure (excluding OpenAI overages)** | | **~$141–171/month** |

#### Video Processing Cost Per Video

| Step | Cost per 60-min video |
|------|-----------------------|
| Whisper transcription (60 min audio) | $0.36 |
| GPT-4o-mini clip selection + captions (~3K tokens) | $0.02 |
| ElevenLabs voice TTS (7 clips × 60 sec) | $0.07 |
| FFmpeg processing (CPU time) | ~$0.05 (Fly.io amortized) |
| Storage (1 source video + 7 clips = ~800MB) | ~$0.01 |
| **Total cost per video** | **~$0.51** |

**At 500 videos/month:** ~$255 in API costs + ~$140 infrastructure = **~$395/month total** for 500 active videos.

**At scale (5,000 videos/month):** ~$2,550 API costs + ~$400 infrastructure = **~$2,950/month** — still well within the range of a profitable SaaS.

**Unit economics at $29/month Creator tier:** Even at 500 videos/month, the cost per video is $0.79. A single Creator subscriber paying $29/month who processes 10 videos generates $29 in revenue against $5.10 in costs. **LTV:CAC target of 5:1 is achievable if CAC stays below $5.80.**

---

## 3. Product Hunt Launch Plan

### Pre-Launch Timeline (8 Weeks Before Launch)

#### Week -8: Foundation
- [ ] **Identify and secure a hunter.** Research top hunters in AI Content Creation / Video Tools. Target someone who has hunted AI/creator tools before. Send a concise, personal pitch. Having the right hunter accounts for 38% of predicted rank. Budget: $500–$2,000 for a sponsored hunt, or build a genuine relationship with an active hunter.
- [ ] **Start PH presence.** Create your Product Hunt account. Begin commenting on 2–3 launches per day in AI Content Creation, AI Video, and Creator Tools categories. Add genuine value — don't spam. Build toward a visible track record.
- [ ] **Waitlist landing page.** Build a simple landing page at repostr.ai with email capture. Target 500–1,000 signups before launch.

#### Week -7: Community Building
- [ ] **Creator community outreach.** Identify 20–30 long-form creators in your target demographic (podcasters, YouTubers). Engage with their content on YouTube, Twitter/X, Instagram. Build relationships, not just lists.
- [ ] **Reddit presence.** Post value-first content in r/podcasting, r/VideoEditing, r/Creator, r/smallytchannel. Comment on threads where creators are asking about repurposing workflows. Avoid self-promotion until you have established credibility.
- [ ] **Beta access list.** Start a private beta list with the most engaged signups from the waitlist. Target 200 people.

#### Week -6: Content & Asset Preparation
- [ ] **Create launch assets:**
  - Hero image: 1270×760px — "One video → a week of clips" with a side-by-side before/after visual
  - Demo GIF/video: 30-second walkthrough of the core flow (upload → clips appear → export)
  - Gallery images (3–5): Upload flow, clip preview, export screen, voice profile setup, dashboard
  - Maker comment draft: First-person story of why you built it
- [ ] **Write the Product Hunt launch post.** Draft 3 versions:
  - Version A: Problem-first — "I spent 12 hours editing clips last month. So I built a tool to do it in 12 minutes."
  - Version B: Feature-first — "Repostr turns a 60-minute podcast into 7 days of short-form clips with AI-generated hooks and captions."
  - Version C: Outcome-first — "One YouTuber uploaded 3 podcast episodes and got 47 Shorts ready to post — in 45 minutes."
- [ ] **Demo video.** Record a polished 60–90 second demo video showing the actual product processing a real video. Host on Loom or YouTube.

#### Week -5: Beta Launch
- [ ] **Open private beta to first 50 users.** Personal outreach to the 20–30 creators identified earlier. Offer free Creator tier access in exchange for feedback.
- [ ] **Collect testimonials.** After each beta user processes their first video, ask for a 1-sentence testimonial. Screenshot the "clips ready" moment for social proof.
- [ ] **Iterate on product.** Fix the top 3 pain points from beta feedback.

#### Week -4: Waitlist Activation
- [ ] **Publicize the waitlist.** Post on Twitter/X, LinkedIn, relevant Reddit threads: "Building an AI tool that turns podcasts into short-form clips. Opening waitlist — first 500 get early access."
- [ ] **Creator collabs.** Reach out to 5–10 micro-creators (10K–100K subs) with a personalized offer: early access in exchange for a post/thread about Repostr when it launches.
- [ ] **Hunt confirmation.** Lock in your hunter. Share the product, demo, and launch post draft. Get their feedback and alignment on messaging.

#### Week -3: Content Ramp
- [ ] **Build in public on Twitter/X.** Post 3–4 times per week showing progress: "Day 47 of building Repostr: just shipped the clip boundary editor." Tag creators who have engaged with the product.
- [ ] **Podcast / YouTube appearances.** Guest on creator-focused podcasts or YouTube channels. Topic: "How I'm building a tool to solve the content repurposing problem."
- [ ] **Launch post refinement.** Finalize the Product Hunt post. Get feedback from 3–5 people. Polish the first comment (maker's story).
- [ ] **Ph lo list building.** Create a list of 200–500 people to notify on launch day. Categorize:
  - Tier 1 (30–50): Close contacts, beta users, collaborators — personal DM the night before
  - Tier 2 (150–200): Waitlist signups, engaged followers — email blast morning of
  - Tier 3 (200–500): General audience, social followers — tweet/thread morning of

#### Week -2: Final Prep
- [ ] **Email blast to waitlist.** "We're launching on Product Hunt this Sunday. Here's the link — we'd love your support."
- [ ] **Personal DMs to Tier 1.** Send personalized messages to the 30–50 highest-value contacts. Ask them to upvote and comment. A personal message converts at 30–60%.
- [ ] **Coordinate with collaborators.** Brief the 5–10 micro-creators who agreed to post about Repostr. Give them pre-written posts they can customize.
- [ ] **Schedule social posts.** Draft tweets, LinkedIn posts, and Instagram Stories for launch day. Use a scheduler (Buffer, Hypefury) or post manually.
- [ ] **Final product polish.** Ensure no critical bugs. Test the upload flow end-to-end. Verify the demo works.

#### Week -1: Final Countdown
- [ ] **Day -3:** Final check of all launch assets. Verify the Product Hunt listing is ready.
- [ ] **Day -2:** Brief reminder to Tier 1 contacts. Post "launching soon" content.
- [ ] **Day -1:** Final reminder emails. Prepare launch-day monitoring setup (dashboard for upvotes, comments, traffic).
- [ ] **Launch Day -1 evening:** Hunter submits the product to Product Hunt. Verify it goes live at 12:01 AM PT.

### Launch Day Schedule (First 24 Hours)

**Critical success factor: Every minute in the first 4 hours matters.** By 4 AM PT, the eventual #1 has approximately 40% of its end-of-day upvotes. The first 4 hours are when the homepage shuffles and every product gets equal airtime.

| Time (PT) | Action | Owner |
|-----------|--------|-------|
| **12:01 AM** | Product goes live. Post the **maker's first comment immediately** — personal story of why you built it, what problem it solves, and a specific ask for feedback. | Founder |
| **12:05 AM** | Send launch notification to Tier 1 (30–50 people) via DM/email with direct PH link. | Founder |
| **12:15 AM** | Post launch tweet/thread on Twitter/X with PH link. | Founder |
| **12:30 AM** | Post on LinkedIn. | Founder |
| **1:00 AM** | Post on relevant subreddits (r/podcasting, r/VideoEditing, r/Creator) — check each sub's self-promotion rules first. | Founder |
| **2:00 AM** | Respond to every comment on PH so far. Ask questions to spark discussion. | Founder |
| **4:00 AM** | Check upvote count. Should have 50–150 at this point. If below 50, activate Tier 2 via email. | Founder |
| **6:00 AM** | Post Instagram Story / TikTok showing the product. | Founder |
| **7:00 AM** | Activators go live: micro-creators post their pre-written content about Repostr. | Collaborators |
| **8:00 AM** | Respond to all new PH comments. Upvote count should be 150–250. | Founder |
| **9:00 AM** | Email blast to Tier 2 (waitlist signups, engaged followers). | Automated |
| **10:00 AM** | Post in relevant Discord/Slack communities (Podcast Movement, Creator Economy groups). | Founder |
| **11:00 AM** | Engage with comments on social posts. Share interesting PH comments as tweets. | Founder |
| **12:00 PM (noon)** | Midday check: should have 200–350 upvotes. If strong, post a "we're trending" update on social. If slower, activate Tier 3 via tweet. | Founder |
| **1:00 PM** | Respond to all PH comments. Start seeding discussion topics: "What's the hardest part of repurposing your content?" | Founder |
| **3:00 PM** | Share PH page link in relevant newsletters or podcasts if any lined up. | Founder |
| **4:00 PM** | Engage with upvoters on Twitter/X — thank people who shared. | Founder |
| **6:00 PM** | Evening social push: post a "day 1 update" showing upvote count and key comments. | Founder |
| **8:00 PM** | Respond to all remaining PH comments. Upvote count target: 300–500+ | Founder |
| **10:00 PM** | Thank the community publicly. Prepare for the final push. | Founder |
| **11:30 PM** | Final comment responses. Last-hour engagement push. | Founder |

**Targets for launch day:**
- Upvotes: 400–600 (median #1 needs 406; #5 needs 172; #10 needs 107)
- Comments: 40+ (products with 40+ comments reach daily top 5 at 82.8%)
- Traffic: 2,000–5,000 unique visitors to repostr.ai

### Post-Launch 30-Day Plan

#### Days 2–3: Immediate Follow-Through
- Post a "We made it to [rank] on Product Hunt" update on Twitter/X, LinkedIn
- Respond to every remaining PH comment
- Publish a retrospective thread on Twitter/X about the launch experience
- Send a thank-you email to all signups from launch day
- Fix any bugs surfaced during launch

#### Days 4–7: Momentum Maintenance
- Publish a "Product Hunt Launch Retrospective" blog post at repostr.ai/blog/ph-launch (ranks fast for branded searches)
- Publish a comparison page: "Repostr vs Opus Clip vs CapCut for Long-Form Repurposing" (10x better conversion than a blog post)
- Follow up with beta users who haven't activated — help them process their first video
- Engage with users who signed up — ask about their use case

#### Days 8–14: Content & SEO
- Publish pillar content: "How to Repurpose a Podcast Episode into 30 Short-Form Clips (Complete Guide)" at repostr.ai/blog
- Post 3–5 clips generated by Repostr to social media as social proof ("This 90-second clip came from our 40-minute team meeting — processed in 3 minutes with Repostr")
- Reach out to 10–15 additional creators for case studies / testimonials
- Monitor G2, Capterra — set up profiles (even with 0 reviews, the listing helps)

#### Days 15–30: Conversion Optimization
- Analyze activation funnel: upload rate → process rate → export rate → signup rate
- A/B test onboarding flow (where are users dropping off?)
- Run a limited-time launch discount: "Launch pricing locked in at $19/month for the first 90 days"
- Publish 2–3 more blog posts targeting creator SEO keywords
- Begin planning v1.1 features based on user feedback

### Specific Ranking Signals to Optimize For

Based on the PHBench model (9,306 launches analyzed), here's where to invest effort:

| Signal | Weight | What to Do |
|--------|--------|-----------|
| **Hunter** | 38% | Choose a hunter with a track record in AI/creator tools. This is the #1 lever. |
| **Category** | 18% | Tag as "AI Content Creation" — 5.6% top-5 rate, 4x better than Productivity. Avoid generic "Productivity" or "AI" tags. |
| **Launch Day** | 17.7% | Sunday launch at 12:01 AM PT. Sunday has 6.9% top-5 rate vs 2.9% for Tuesday. |
| **Makers** | 10.7% | Show real faces. Founder story matters. Have 2–3 team members visible. |
| **Comments** | (0.66 correlation to rank) | Generate 40+ genuine comments. Post thoughtful first comment. Ask specific questions. Respond to every comment. |
| **Upvote Velocity** | (dominant practical factor) | Front-load upvotes in the first 4 hours. Personal DMs to 30–50 people the night before convert at 30–60%. |
| **Copy** | 5.2% | Specific job framing: "One long-form video → a week of short-form clips" beats generic AI pitch. |
| **Media** | 3.7% | Hero image + demo GIF + 3–5 gallery screenshots + optional demo video. |
| **First Comment** | 1.6% | Still matters: personal story, not a feature list. |

### Content & Messaging Strategy

**Core messaging pillars:**
1. **The pain:** "You spent 12 hours editing clips last month. Your audience wants daily short-form content. Something has to give."
2. **The solution:** "Upload one video. Get 7 days of clips — hooks, captions, titles — ready to post."
3. **The proof:** "Beta users report saving 10+ hours per week on content repurposing."
4. **The differentiation:** "Opus Clip is for agencies. CapCut is for editors. Repostr is for creators who just want the clips."

**Messaging to avoid:**
- Generic "AI-powered" claims without specifics
- "Revolutionary" or "game-changing" — be specific about outcomes
- Feature lists in the launch post (show the demo, tell the story)

### Community Preparation Plan

**Target communities (sorted by priority):**

| Community | Approach | Timeline |
|-----------|----------|----------|
| **r/podcasting** | Comment on repurposing threads. Share value. Self-promote only after establishing credibility. | Weeks -8 to -1 |
| **r/VideoEditing** | Same approach. Post a "how I automated my clip workflow" tutorial post. | Weeks -6 to -1 |
| **r/Creator** | Share results. Post a "I turned a 60-min podcast into 47 Shorts" showcase. | Weeks -4 to -1 |
| **Indie Hackers** | Post the build-in-public story. Share revenue and growth numbers. | Weeks -6 to -1 |
| **Twitter/X creator circles** | Engage with 20–30 long-form creators. Build relationships. | Weeks -8 to -1 |
| **Discord: Podcast Movement** | Engage in #video-editing and #social-media channels. | Weeks -6 to -1 |
| **YouTube creator communities** | Comment on videos about content repurposing. | Weeks -8 to -1 |
| **LinkedIn creator groups** | Share insights on the creator economy. | Weeks -4 to -1 |

**Target 200 beta users before launch.** These become your first upvotes, comments, and testimonials on Product Hunt.

### Relaunch Cadence

| Launch | Timing | Theme |
|--------|--------|-------|
| **v1.0** | Week 0 | Core product: upload → AI clips → export |
| **v1.1** | 6–8 weeks post-launch | Voice-cloned captions (ElevenLabs), YouTube URL import, batch processing |
| **v1.5** | 3 months post-launch | Direct publishing to TikTok/Instagram/YouTube |
| **v2.0** | 6 months post-launch | Content calendar, team features, API access |

**Why relaunch:** Fourth launches reach the top 5 at 6x the rate of first launches. Each relaunch gives you a fresh PH audience, press coverage, and SEO momentum. 97% of solo founders never relaunch — be in the 3% that does.

### Success Metrics & Targets

| Metric | Target |
|--------|--------|
| Product Hunt rank | Top 5 (target #1) |
| Upvotes | 400–600+ |
| Comments | 40+ |
| Signups from PH | 500–1,000 |
| Waitlist before launch | 500–1,000 emails |
| Press / blog mentions from launch | 5–10 |
| Twitter/X mentions on launch day | 50–100+ |

---

## 4. User Experience Plan

### User Journey: Upload to Download

```
┌─────────────────────────────────────────────────────────────────────┐
│  STEP 1: SIGN UP                                                    │
│  ─────────────────                                                   │
│  User lands on repostr.ai → clicks "Start for Free"                │
│  → Signs up with Google or Email                                    │
│  → Sees 3-step onboarding:                                          │
│     "Upload → Review → Export"                                      │
│  → 60-second product tour (tooltips, not a modal)                   │
│  Time to value: < 30 seconds                                         │
└─────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STEP 2: UPLOAD                                                     │
│  ─────────────────                                                   │
│  Drag-and-drop zone OR paste YouTube URL                           │
│  → Video starts uploading immediately                               │
│  → Progress bar with estimated time                                 │
│  → "What's this video about?" optional context field                │
│  → "Generate clips" button                                          │
│  Time to value: < 2 minutes (upload depends on file size)           │
└─────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STEP 3: PROCESSING (background)                                    │
│  ─────────────────────────────────                                 │
│  "We're analyzing your video..."                                    │
│  → Progress steps shown:                                            │
│     ✓ Downloading / Uploading                                       │
│     ⟳ Transcribing with Whisper...                                  │
│     ○ Finding the best moments...                                   │
│     ○ Generating captions...                                        │
│     ○ Rendering clips...                                            │
│  → User can navigate away — email notification when ready           │
│  Time to process: ~3–5 minutes per 60-min video                    │
└─────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STEP 4: REVIEW CLIPS                                               │
│  ─────────────────                                                   │
│  Grid of generated clips, each showing:                            │
│  ┌────────────────────────────┐                                     │
│  │ [Video thumbnail with play] │                                     │
│  │ Clip 1: 0:45                │                                     │
│  │ "Why most people fail at..." │ ← caption                         │
│  │ #podcasting #creators       │ ← hashtags                         │
│  │ [▶ Play] [✏ Edit] [↓ Save]  │ ← actions                         │
│  └────────────────────────────┘                                     │
│  → Click "Edit" to adjust start/end on a timeline                   │
│  → Regenerate caption with one click                                │
│  → Preview each clip individually                                    │
│  → Re-run AI analysis with different parameters                     │
│  Time to review: 5–10 minutes for a full set of clips               │
└─────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STEP 5: EXPORT                                                      │
│  ─────────────────                                                   │
│  Select clips to export (all by default)                            │
│  → Choose platform: TikTok / Instagram Reels / YouTube Shorts / All │
│  → "Export All" button                                               │
│  → ZIP downloads with:                                               │
│     - Individual clip files (MP4, 1080×1920, platform-optimized)   │
│     - Captions file (CSV: clip #, platform, caption, hashtags)     │
│     - Thumbnail images per clip                                      │
│  Time to download: < 30 seconds                                      │
└─────────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STEP 6: ITERATE                                                     │
│  ─────────────────                                                   │
│  User uploads next video → gets next week's clips                    │
│  → Project history shows all past videos and their clips             │
│  → Repostr learns from user's voice profile over time               │
│  → Retention loop: creator forms a "Monday morning clip workflow"   │
└─────────────────────────────────────────────────────────────────────┘
```

### Key UX Principles

1. **Speed to first clip.** The entire flow from signup to first export must be under 10 minutes. If a user hasn't downloaded their first ZIP within 10 minutes of signing up, they're unlikely to return.

2. **No blank slates.** Pre-fill captions and titles — never show an empty text box. Users should be editing AI-generated content, not creating from scratch.

3. **Progressive disclosure.** The upload screen has one button. The processing screen has a progress bar. The review screen shows clips. Don't overwhelm users with options upfront.

4. **Generous free tier.** 30 minutes of processing/month (roughly 3 videos). Let users experience the full value before asking for payment. The conversion trigger is when they need more than 3 videos/month.

5. **Manual override always available.** Every AI-generated decision (clip boundaries, captions, titles) must be editable. Trust is built through control, not automation.

6. **Mobile-first review.** Many creators review clips on their phones while commuting. The clip review interface must be fully functional on mobile.

7. **Delight in the details.** Confetti animation when clips are ready. Copy-to-clipboard for captions. Keyboard shortcuts for the editor. Small touches that make the tool feel polished.

### Onboarding Flow

**First-time user flow (5 screens, ~60 seconds):**

1. **Welcome:** "Repostr turns your long-form videos into short-form clips" + illustration
2. **How it works:** "1. Upload a video → 2. AI finds the best moments → 3. Review and export"
3. **Quick demo:** 15-second animated preview of the clip review screen
4. **Voice profile (optional):** "Upload 3–5 clips of yourself speaking so we match your voice in captions" — skip button prominent
5. **Ready:** "Let's upload your first video" → takes you directly to the upload screen

**First-video tutorial (overlay tooltips, dismissible):**
- "Drop a video here or paste a YouTube URL" → highlights upload zone
- "Click here when your video is ready" → highlights generate button
- "Review your clips, then export" → highlights export button

### Retention Mechanics

**What makes users stay:**

1. **Content pipeline dependency.** Once a creator has uploaded 3+ videos and built a backlog of clips, the switching cost is the time to rebuild that pipeline elsewhere. "I have 2 weeks of clips already in Repostr — I can't leave."

2. **Voice profile lock-in.** The voice profile gets better with more data. Starting over with a competitor means losing the profile calibration.

3. **Habit formation.** Weekly rhythm: upload Monday's podcast → get clips → post throughout the week. The app becomes part of the content calendar.

4. **Export format trust.** Creators get used to Repostr's caption style, hashtag selection, and clip lengths. Switching means re-educating another tool on their voice.

5. **Community & content.** Blog content, templates, and a growing library of platform-specific best practices create value beyond the tool itself.

### Churn Prevention

| Churn Risk | Prevention Strategy |
|-----------|-------------------|
| "I only have 1–2 videos/month" | Free tier covers this. Nurture toward higher usage with content tips. |
| "The AI doesn't get my style" | Voice profile (P1) + manual override always available + easy-to-use editor |
| "Processing takes too long" | Set expectations upfront. Show processing queue. Email notification when ready. Target: <5 min per video. |
| "I need more than 10 hours/month" | Clear upgrade prompts at 80% quota. Offer Creator tier at $29/mo — price is below 1 hour of a video editor. |
| "A competitor has better AI" | Focus on workflow, not AI superiority. "We're not the smartest AI — we're the easiest workflow." |
| "The clips aren't good enough" | Editor quality is table stakes. Manual override + editing tools close the gap. Better clips beat better AI. |

---

## 5. Monetization Plan

### Pricing Tiers

| | **Free** | **Creator** | **Agency** |
|---|---|---|---|
| **Price** | $0/month | $29/month | $99/month |
| **Video processing** | 30 min/month (3 videos) | 10 hours/month | 50 hours/month |
| **Max video length** | 60 minutes | 2 hours | 3 hours |
| **Clip duration** | 30–90 seconds | 15–120 seconds | 15–180 seconds |
| **Max clips per video** | 5 | 15 | 30 |
| **Export format** | MP4 + captions CSV | MP4 + captions + thumbnails | MP4 + captions + thumbnails + white-label |
| **Voice profile** | Basic (text-based) | Basic + voice cloning (ElevenLabs) | Basic + voice cloning + custom voice |
| **YouTube URL import** | 5/month | Unlimited | Unlimited |
| **Batch upload** | No | Yes (up to 5 at once) | Yes (up to 20 at once) |
| **Team seats** | 1 | 1 | 5 (add $15/seat) |
| **White-label exports** | No | No | Yes |
| **Priority processing** | Standard | Fast queue | Fastest queue |
| **API access** | No | No | Yes |
| **Support** | Community | Email (48h) | Priority (24h) + onboarding call |

**Annual pricing (2 months free):**
- Creator: $290/year ($24/month effective)
- Agency: $990/year ($83/month effective)

### Usage-Based Billing Strategy

**Why usage-based beats flat-rate for this product:**
- Value is directly proportional to usage. A creator processing 10 hours/month generates ~50 clips — enough to post daily on 3 platforms.
- Usage-based pricing eliminates the "I'm not getting my money's worth" objection. Users pay for what they consume.
- It scales naturally: heavy users pay more, casual users pay less.

**Stripe Meters implementation:**
- Meter on "minutes of video processed" — the clearest unit of value
- Hard cap at plan limit (e.g., Creator plan = 600 minutes/month)
- At 80% of quota, send email warning
- At 100%, pause processing with upgrade prompt
- Allow overage at $0.05/minute for Creator tier (optional, controlled)

**Why NOT per-clip billing:** Clips are the output, but the input is the video. Billing per clip encourages gaming (demanding more clips per video). Minutes processed is a cleaner proxy for cost.

### Free-to-Paid Conversion Strategy

**Conversion funnel:**

| Stage | Metric | Target |
|-------|--------|--------|
| Visitor → Signup | Landing page conversion | 8–12% |
| Signup → First upload | Activation rate | 60–70% |
| First upload → First export | Completion rate | 80–90% |
| Free user → Paid (within 14 days) | Conversion rate | 15–20% |
| Free user → Paid (within 30 days) | Conversion rate | 25–35% |

**Conversion triggers (built into the product):**

1. **Quota exhaustion at the right moment.** When a free user tries to upload their 4th video (over the 3-video free limit), show a modal: "You've used all your free minutes. Upgrade to Creator ($29/mo) for 10 hours of processing." The timing is critical — show it *after* they've experienced value, not before.

2. **"Paywall at the moment of need."** Don't gate features arbitrarily. Gate at moments where the user has already decided they need more.

3. **Feature-driven upgrade prompts.** Voice cloning (ElevenLabs) is a Creator-tier feature. When a free user tries to use it: "Voice cloning is available on Creator ($29/mo)."

4. **Launch pricing urgency.** "Launch pricing locked in at $19/month for the first 90 days" creates urgency. After 90 days, price moves to $29/month.

5. **Social proof in the upgrade modal.** "Join 1,200+ creators saving 10+ hours/week on content repurposing."

### Unit Economics

| Metric | Target |
|--------|--------|
| Customer Acquisition Cost (CAC) | < $25 |
| Lifetime Value (LTV) | > $125 (5x CAC) |
| LTV:CAC ratio | > 5:1 |
| Monthly churn | < 5% |
| Annual churn | < 40% |
| Gross margin | > 85% (most costs are variable API costs) |
| Time to payback CAC | < 2 months |

**CAC channels by cost:**
- Product Hunt: $5–15 per signup (organic + minimal spend)
- Twitter/X organic: $0–5 per signup
- Content SEO: $0–3 per signup (long-term)
- Creator referrals: $0 (referral program — "Give 1 month free, get 1 month free")
- Paid ads (if needed): $20–40 per signup (last resort)

---

## 6. Risk Analysis & Mitigations

### Top 5 Risks

#### Risk 1: Video Processing Costs Explode (HIGH probability, MEDIUM impact)

**Risk description:** Video processing is expensive at scale. Whisper costs $0.006/min, FFmpeg CPU time adds up, and storage/egress costs grow with each exported clip. At 10,000 users processing 5 videos/month each, API costs alone could reach $15,000+/month.

**Mitigation:**
- Implement hard usage limits at every tier. No unlimited processing.
- Cache processed results. If a user re-processes the same video, serve from cache.
- Use R2 for storage (zero egress fees on the origin, only pay for downloads).
- Batch Whisper API calls and optimize token usage in LLM prompts.
- Monitor processing cost per user in real-time. Set alerts at 2x projected cost.
- At scale (1,000+ concurrent jobs), move video processing to a GPU-accelerated worker (RunPod, Lambda Labs) which reduces processing time and cost per minute.
- Build a cost dashboard that shows real-time processing spend.

#### Risk 2: Platform Policy Changes (MEDIUM probability, HIGH impact)

**Risk description:** YouTube, Instagram, or TikTok could change their Terms of Service to restrict automated repurposing of content, require licensing agreements, or limit API access for clip distribution.

**Mitigation:**
- Repostr processes content the user owns or has rights to. Clear Terms of Service: "You represent that you own or have permission to use all content you upload."
- Do NOT scrape YouTube content without user direction. The user provides the URL or uploads the file — Repostr is a tool, not a content distributor.
- Do NOT auto-publish to platforms in v1. Manual download + upload puts the distribution decision in the user's hands.
- Monitor platform policy changes via RSS feeds and industry newsletters (Tubefilter, The Creator's Ink).
- If YouTube restricts URL-based downloading, pivot to upload-only model (user downloads their own video, then uploads to Repostr).
- Platform partnerships: if Repostr grows, pursue official API integrations that legitimize the workflow.

#### Risk 3: CapCut Adds Equivalent Features (MEDIUM probability, HIGH impact)

**Risk description:** CapCut (ByteDance) has 66% 1–3 star review share but a massive existing user base. If CapCut adds "auto-repurposing from long-form video" as a feature, it could dominate the market overnight.

**Mitigation:**
- Repostr targets long-form creators specifically — a different workflow and audience than CapCut's short-form editor. The Venn diagram overlap is smaller than it appears.
- Creator-specific features (voice cloning, multi-platform export with platform-specific optimization, batch processing) are not on CapCut's roadmap. CapCut builds for short-form creators; Repostr builds for long-form creators who want short-form output.
- Community and brand. Build a creator community around Repostr. Trust and relationships are harder to replicate than features.
- Speed of iteration. As a focused tool, Repostr can move faster on the repurposing workflow than CapCut's team, which has a much broader product to maintain.
- If CapCut does add this feature, pivot to the next differentiator: AI-generated series/clip collections, analytics integration, or white-label agency features.

#### Risk 4: AI-Generated Clips Lack Quality (HIGH probability, MEDIUM impact)

**Risk description:** AI-selected clips may miss the best moments, generate generic captions, or fail to match the creator's voice and style. Poor quality clips damage the creator's brand and erode trust in the tool.

**Mitigation:**
- **Manual override is non-negotiable.** Every AI decision (clip boundaries, captions, titles) must be editable. The product is an augmentation tool, not a replacement.
- Voice profile system (even the basic text-based version) helps align captions with the creator's style.
- Transparent AI reasoning: show the user *why* a clip was selected ("Detected audience reaction at 12:34" or "Topic shift from X to Y") so they can understand and override.
- Iterative prompt engineering. Continuously refine the clip selection prompt based on user edits — track which clips users keep vs. discard to improve the model.
- Human-in-the-loop feedback: when a user edits a clip boundary, log the edit and use it to improve the selection algorithm.
- Show confidence scores: "We're 85% confident this clip will perform well" — manages expectations.

#### Risk 5: Competitive Crowding in AI Content Creation (HIGH probability, LOW-MEDIUM impact)

**Risk description:** AI content creation is the most-funded consumer AI subcategory. Opus Clip, Descript, Podium, ChatLongVideo, and dozens of new entrants are all competing for the same creator audience.

**Mitigation:**
- Narrow positioning. Repostr is for long-form → short-form repurposing. Not for transcription, not for editing, not for podcast hosting. One job, done well.
- Price discipline. Opus Clip charges $30+/month for their basic tier with usage limits. Repostr at $29/month for 10 hours of processing undercuts them on value.
- Distribution advantage. Build a creator community and content engine (blog, templates, guides) that compounds over time. Competitors can copy features; they can't copy a community.
- Platform moat. If Repostr integrates with YouTube, TikTok, and Instagram for direct publishing, the switching cost increases. Each integration is a new moat.
- Speed. Ship faster than incumbents. Focus on the repurposing workflow while incumbents are distracted by feature bloat.

### Copyright & Rights Considerations

| Issue | Mitigation |
|-------|-----------|
| User uploads content they don't own | Terms of Service: "You represent that you own or have rights to all content you process." DMCA takedown process. |
| AI-generated clips infringe on original content | Repostr creates derivative clips from the user's own content. The user owns the source; the clips are transformative works created by the user. |
| Voice cloning misrepresentation | Voice profile is created only from the user's own voice samples. Clear disclosure when TTS voice is used. |
| Captions contain copyrighted material | LLM generates original captions based on transcript content. No scraping of third-party content. |
| Platform ToS violations (re-uploading clips) | Repostr provides the tools; the user controls distribution. Clear guidance on fair use and platform policies. |
| Music in original video | Repostr should flag copyrighted music in source videos (via content ID check if possible) and advise users on platform music policies. |

---

## 7. Success Metrics

### Week 1 Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Product Hunt rank | Top 5 (target #1) | Based on 400–600 upvotes, 40+ comments |
| Total signups | 800–1,500 | From PH + organic |
| Activated users (uploaded first video) | 400–800 | 50–60% activation rate |
| Videos processed | 300–500 | |
| Free → Paid conversions | 30–50 | 7–10% conversion rate |
| Revenue | $870–1,450 | 30–50 × $29 |
| PH badge | Product of the Day | |

### Month 1 Targets

| Metric | Target |
|--------|--------|
| Total users | 2,000–4,000 |
| Monthly active users (MAU) | 1,000–2,000 |
| Activation rate | 50–60% |
| Videos processed | 2,000–4,000 |
| Free → Paid conversions | 150–300 |
| MRR | $4,350–8,700 (150–300 × $29) |
| Churn | < 8% monthly |
| NPS | > 40 |
| Organic signups (% of total) | > 40% |

### Month 3 Targets

| Metric | Target |
|--------|--------|
| Total users | 5,000–10,000 |
| MAU | 3,000–6,000 |
| MRR | $15,000–35,000 |
| Paid users | 500–1,200 |
| Churn | < 5% monthly |
| NPS | > 50 |
| Organic signups (% of total) | > 50% |
| Second PH relaunch completed | Yes (v1.1 features) |
| Content published | 10+ blog posts, 20+ social posts |
| Backlinks | 20+ |

### Month 6 Targets

| Metric | Target |
|--------|--------|
| Total users | 15,000–30,000 |
| MAU | 8,000–15,000 |
| MRR | $50,000–100,000 |
| Paid users | 1,500–3,500 |
| Churn | < 4% monthly |
| NPS | > 55 |
| Organic signups (% of total) | > 60% |
| PH relaunches | 2–3 (v1.0, v1.1, v1.5) |
| G2 reviews | 25–50 (targeting 4.5+ average) |
| Direct publishing integrations | TikTok + Instagram + YouTube Shorts |
| Content published | 30+ blog posts, 100+ social posts |
| Backlinks | 50+ |
| Team size | 2–4 people (founder + 1–3 hires) |

### Key Health Metrics (Weekly Monitoring)

| Metric | Healthy | Warning | Critical |
|--------|---------|---------|----------|
| Activation rate | > 50% | 40–50% | < 40% |
| Day-7 retention | > 35% | 25–35% | < 25% |
| Day-30 retention | > 20% | 15–20% | < 15% |
| Free → Paid conversion (D30) | > 25% | 15–25% | < 15% |
| Monthly churn | < 5% | 5–8% | > 8% |
| Processing cost per user | < $3/mo | $3–5/mo | > $5/mo |
| Support ticket rate | < 2% of users | 2–5% | > 5% |
| Crash/error rate | < 0.5% | 0.5–2% | > 2% |

---

## Appendix: Key Evidence Summary

The following market signals from the source documents underpin this plan:

1. **AI content creation is the #1 consumer AI funding subcategory** — $1.9B in Q1 2026 revenue. 68% of Product Hunt monthly top-10 launches are AI-first.
2. **Delegation framing outperforms tool framing** — "AI agent that repurposes" beats "AI video tool." Agent framing appeared in 38% of 2026 PH top-10 launches vs 6% in 2024.
3. **Narrow categories win** — AI Content Creation has 5.6% top-5 rate on PH (4x better than generic Productivity).
4. **Comments predict rank** — Products with 40+ comments reach the daily top 5 at 82.8%. The #1 product averages 75 comments.
5. **Timing is the easiest lever** — Sunday launches reach the top 5 at 53.2% rate vs 21–34% on weekdays.
6. **Short-form video is durable** — 2.3B downloads globally in 2025, $2.98B IAP revenue. Studios are investing in short-form strategies.
7. **The repurposing gap is real** — Creators spend 10–15 hours/week manually editing clips, or pay $500–2,000/month for editors. No tool serves the long-form → short-form workflow well.
8. **Relaunching compounds** — 97% of solo founders never relaunch. Fourth launches reach the top 5 at 6x the rate of first launches.
9. **Usage-based pricing aligns with value** — A creator processing 10 hours/month generates enough clips to post daily, making the $29/month price easy to justify.
10. **Unit economics work** — At $0.51/video processing cost and $29/month subscription, even 10 videos/month generates $5.70 in revenue per $5.10 cost.

---

*Plan version 1.0 — December 2026*

*Next review: After beta feedback (Week 4) and Product Hunt launch (Week 8)*
