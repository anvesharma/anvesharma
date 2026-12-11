# Mind: peer-assessment platform for talent discovery

**[Try it live at discovermind.net](https://www.discovermind.net)** · Status: **Live** · Side project, designed and built solo

![Mind landing page](../assets/mind/landing.jpg)

## The problem

Companies from Series B up to enterprise scale have no reliable way to see who their real leaders, managers and specialists are. Self-reviews are inflated. Manager reviews show one person's view. Engagement surveys tell you how people *feel*, not what they can *do*.

## What Mind does

Mind asks colleagues to rate each other on **33 attributes** in short flashcard sessions. It then turns that peer signal into a talent profile across three dimensions:

| Dimension | What it captures |
|---|---|
| **Leader** | Vision, courage, judgement, inspiration: character-driven traits |
| **Manager** | Coaching, coordination, communication: people and operational traits |
| **Independent Contributor** | Problem solving, critical thinking, execution: analytical traits |

It ships as two products on one platform:

- **Mind for Work** (teal) is the B2B product: talent distribution, team culture trends and manager-quality signals for leadership teams.
- **Mind for You** (amber) is the consumer product: "find out who you really are, rated by people who know you best", with shareable results and paid peer invites.

## Product tour

| Rate someone: 33 attributes, one tap each | Mind for Work results |
|---|---|
| ![Assessment flashcard](../assets/mind/assessment.jpg) | ![Work results](../assets/mind/results-work.jpg) |

| Mind for You results | Sign-in with email one-time code |
|---|---|
| ![Personal results](../assets/mind/results-you.jpg) | ![Sign in](../assets/mind/sign-in.jpg) |

### Leadership dashboards (sample company report)

| Talent distribution | Team culture and health index | Manager quality index |
|---|---|---|
| ![Talent distribution](../assets/mind/report-talent.jpg) | ![Team culture](../assets/mind/report-culture.jpg) | ![Manager quality](../assets/mind/report-managers.jpg) |

> In-app screenshots use demo data. No real user data is shown.

## Nova: AI voice agent

![Nova](../assets/mind/nova.jpg)

Nova is a voice-first AI guide that explains Mind to people who've never heard of it. It came out of an unusual go-to-market experiment: **a live demo on a tablet in a Bay Area rideshare**, where passengers tap Nova, talk to it, and scan a QR code to try the product on their phone.

- Listens through the browser's speech recognition, thinks with a hosted LLM (Llama 3.3 70B via Groq), and speaks through Google Cloud Text-to-Speech
- Switches persona and tone between *Mind for You* (warm, personal) and *Mind for Work* (professional, data-driven)
- Built as a single, dependency-free HTML/Canvas page with an animated nebula orb UI

**[Talk to Nova](https://www.discovermind.net/nova.html)**

## Architecture

```mermaid
flowchart LR
    U[Browser / tablet] -->|HTTPS| FE[React SPA<br/>Vercel]
    U --> NV[Nova voice agent<br/>HTML + Canvas]
    FE -->|REST + JWT| API[Node.js / Express API<br/>Railway, Docker]
    NV -->|REST| API
    API --> DB[(PostgreSQL<br/>Supabase)]
    API --> EM[Resend<br/>email one-time codes]
    API --> PAY[Stripe<br/>checkout + webhooks]
    API --> LLM[Groq LLM]
    API --> TTS[Google Cloud TTS]
```

- **Frontend:** React 19 single-page app, React Router, and a custom design system (dark navy, teal/amber accents, Inter). Continuous deploys on Vercel.
- **Backend:** Node.js + Express REST API in Docker on Railway, with Helmet, CORS and layered rate limiting.
- **Data:** PostgreSQL on Supabase, with versioned SQL migrations and read-only diagnostic queries.
- **Auth:** passwordless email one-time codes (Resend), 7-day JWT sessions, plus frictionless anonymous guest entry via QR code.
- **Payments:** Stripe Checkout and webhooks for paid peer-rating invites.

## Engineering highlights

A few of the problems I worked through. These are design decisions, not code.

- **One scoring engine, one source of truth.** Early versions had results pages with drifting math, different scales and different percentile pools. I consolidated all scoring into a single tested module that every results view goes through, which removed that whole class of bug.
- **Fair multi-rater aggregation.** Each rater's submission is scored on its own and then averaged: one rater, one vote. Pooling raw answers would let a rater who answered more questions carry more weight. Re-rating someone overwrites your earlier vote, so nobody can inflate a colleague by rating them repeatedly.
- **Completion gate.** Only fully completed assessments count toward scores and percentiles. Partial ones are saved so the rater can pick up where they left off.
- **Ethics as a floor, not a bonus.** Ethical behaviour can't raise a score. A poor ethics rating reduces it, weighted most heavily on the Leader dimension.
- **Resume that survives shuffling.** Questions come in random order to fight rater fatigue, so "resume at question 17" would point at a different question next time. Progress is stored as the *set* of answered questions, and the client serves only what's left.
- **Rater reputation (internal).** Each rater gets a reliability score based on how closely they match the consensus of everyone else who rated the same people. It uses leave-one-out median consensus so one outlier can't skew things, and it's shrunk toward a prior until there's enough history. It's deliberately hidden from users so nobody is pushed to rate toward the middle.
- **Rate limits designed for offices.** An office shares one public IP, so limits are keyed on the session (and on email for one-time codes) instead of IP. The budget is sized from the real request cost of one assessment, with an IP backstop against scripted abuse.
- **Tests that guard the math.** A dependency-free test suite covers scoring, percentiles, rate-limit keying, caching and reputation calibration, including a check that a careful rater still scores above a random one.

## Tech stack

`React` `React Router` `JavaScript` `Node.js` `Express` `PostgreSQL` `Supabase` `Docker` `Railway` `Vercel` `Stripe` `Resend` `JWT` `Groq (Llama 3.3)` `Google Cloud TTS` `Web Speech API` `Canvas API`

## What's next

Customer roster onboarding (picking colleagues from a company directory instead of typing names), an admin dashboard, team and org structure, PDF exports, and B2B billing.

---

*The source code is private. Happy to walk through it in an interview.*
