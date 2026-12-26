# Raay (राय)

> Your users already told you what to fix.

![Next.js 16](https://img.shields.io/badge/Next.js-16-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8)

**App review intelligence for Indian apps.** Raay reads the latest Google Play and App Store reviews of your app and your competitors' (in English, Hinglish, Hindi, Tamil, Marathi and more) and turns them into the problems your team should fix this week. It flags bad releases and drafts replies in each user's own language.

**Live site:** https://raay.pushpanjali.fun · try [Zepto](https://raay.pushpanjali.fun/app/play/com.zeptoconsumerapp) or [Zepto vs Blinkit vs BigBasket](https://raay.pushpanjali.fun/compare?apps=play:com.zeptoconsumerapp,play:com.grofers.customerapp,play:com.bigbasket.mobileapp)

## Contents

- [Why it exists](#why-it-exists)
- [Features](#features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [Accounts, limits and plans](#accounts-limits-and-plans)
- [Status and roadmap](#status-and-roadmap)
- [Author](#author)

## Why it exists

Indian consumer apps get thousands of reviews a week, and a large share are code-mixed Hinglish or written in Indian scripts. Existing review tools are priced in dollars and built for English. Pasting reviews into a chatbot gives you a one-off answer on a sample you picked by hand.

Raay fetches the data itself, labels every review, tracks complaint rates per release, and compares you against competitors.

## Features

**Reports**

- **Search any app** on Google Play or the App Store (India) by name, link or app ID. No SDK to install.
- **Multilingual labelling.** Each review gets a topic (payments, delivery, login/OTP, crashes, fraud and others), a sentiment, a severity and a language. With AI on, it also gets a one-line English summary.
- **"Fix these first" brief** with real quotes and a concrete action for each issue.
- **Release health.** Negative-review share per app version, with automatic spike detection.
- **Did the release fix it?** Each topic's complaint rate in the latest version against earlier ones, with a verdict (new, getting worse, improving, gone).
- **Reply drafts** in the reviewer's own language and script (Hinglish to Hinglish, Hindi to Hindi). Needs AI.
- **Ask Raay (AI chat).** Ask anything about an app's reviews ("Why are people angry about refunds?") and get an answer backed by the exact reviews, plus follow-up questions. Needs AI.

**Analysis**

- **Where your stars go.** A rating-impact waterfall showing how much each problem costs you in stars.
- **Churn and rivals.** Users who say they'll uninstall or switch, and which competitors they name, with the quotes.
- **Analytics dashboard.** Review volume by sentiment, rating trend, a topic-by-release heatmap, sortable topic and language tables, and the words behind 1–2★ and 4–5★ reviews.
- **Support and marketing.** Feature requests and quotable 5★ reviews. For Google Play apps, also reply rate by star, median reply time and unanswered unhappy reviews.
- **Reviews table.** Search, filter by topic, language and sentiment, sort any column, and download as CSV.

**Across apps**

- **Competitor comparison.** Key metrics, sentiment split and a complaint-mix heat table for up to 4 apps.
- **[India App Pulse](https://raay.pushpanjali.fun/pulse).** A sortable leaderboard of 18 popular Indian apps ranked by share of unhappy reviews, refreshed about every 6 hours with no AI calls of its own.
- **Share and export.** Copy a Slack-ready digest, print the report to PDF, or download reviews as CSV.

## Screenshots

Taken from an earlier version, so small details such as the free allowance may differ from the live site.

![Raay landing page](docs/hero.jpg)

![Raay report for Zepto: AI summary, top issues and actions](docs/report.jpg)

![Raay analytics dashboard: sentiment volume and rating trend](docs/analytics.jpg)

![Ask Raay: AI answers about payment complaints, with the reviews behind them](docs/ask.jpg)

## How it works

```
Google Play (google-play-scraper) ─┐
App Store RSS + iTunes lookup ─────┼─► fetch the latest ~250 reviews
                                   │
                                   ▼
             ┌─────────────── Claude (structured outputs) ───────────────┐
             │ 1. label reviews in parallel chunks of 50                 │
             │    → category · sentiment · language · gist · severity    │
             │ 2. write the brief → insights · actions · reply drafts    │
             └───────── falls back to the built-in classifier ──────────┘
                                   │
                                   ▼
        stats: complaint mix · language mix · per-version spikes · trends
                                   │
                                   ▼
   cached (Vercel CDN + Vercel Runtime Cache + in-memory) → Next.js report UI
```

- **Reviews.** Google Play reviews are fetched in English and Hindi; App Store reviews come from Apple's public RSS feed.
- **AI labelling.** Claude labels the newest 200 reviews. The rest, and any chunk that fails, go through the built-in classifier.
- **No API key needed.** A built-in keyword classifier for English, Hinglish and Indic scripts (`src/lib/lexicon.ts`) runs when no key is set. Claude takes over when `ANTHROPIC_API_KEY` is present.
- **Shared reports.** Each app's AI report is computed once and reused by every visitor through three caches: the CDN (6 hours), Vercel Runtime Cache and in-memory (12 hours by default).
- **Untrusted input.** Review text is treated as data in the prompts, and links, emails and phone numbers are stripped from what the model writes.

Built with Next.js 16 (App Router), TypeScript, Tailwind CSS 4, Recharts, the Claude API (`@anthropic-ai/sdk` with Zod schemas), Clerk and Dodo Payments. Deployed on Vercel.

## Project structure

```
src/
├── app/
│   ├── app/[store]/[id]/   report page for one app
│   ├── compare/  pulse/    competitor comparison, India App Pulse
│   ├── pricing/  account/  plans, usage and cancellation
│   ├── sign-in/  sign-up/  Clerk pages
│   ├── privacy/  terms/    legal pages
│   └── api/                analyze, ask, search, pulse, featured, me, billing/*
├── components/             report tabs, charts, tables, pricing
├── data/                   saved snapshot for the landing page
├── lib/                    review fetching, AI calls, classifier, stats, limits, billing
└── proxy.ts                Clerk middleware
docs/                       screenshots
```

## Run locally

Needs Node.js 20.9 or later.

```bash
git clone https://github.com/pushpanjalishukla/Raay.git
cd Raay
npm install
cp .env.example .env.local   # every value is optional
npm run dev
```

Open http://localhost:3000 and search for any app. Other scripts: `npm run build`, `npm start`, `npm run lint`.

### Environment variables

With nothing set, Raay runs with the built-in classifier and no accounts or payments. With an Anthropic key but no Clerk keys, the free allowance applies per visitor per day.

**AI**

| Variable | Default | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | none | Turns on AI labelling, insights, reply drafts and Ask Raay |
| `RAAY_MODEL` | `claude-opus-5-5` | Claude model for briefs and answers (`claude-haiku-5-5` is much cheaper) |
| `RAAY_LABEL_MODEL` | `RAAY_MODEL` | Model for bulk review labelling, the most token-heavy step |
| `RAAY_AI_DISABLED` | off | Set to `1` to turn AI off without removing the key |
| `RAAY_CACHE_HOURS` | 12 | How long an AI report is reused |

**Limits**

| Variable | Default | Purpose |
|---|---|---|
| `NEXT_PUBLIC_FREE_REPORTS` / `NEXT_PUBLIC_FREE_QUESTIONS` | 3 / 5 | One-time free allowance per account |
| `RAAY_AI_DAILY_LIMIT` / `RAAY_ASK_DAILY_LIMIT` | 40 / 300 | Free AI reports and questions per day across all free accounts |
| `RAAY_MAX_CONCURRENT_AI` / `RAAY_MAX_CONCURRENT_ASK` | 4 / 6 | AI reports and questions running at once per server instance |
| `RAAY_HASH_SALT` | derived | Secret used to hash visitor IPs for rate limits |

**Accounts, payments and site**

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Sign-in with Clerk. Both are needed |
| `DODO_PAYMENTS_API_KEY` | Dodo Payments subscriptions. Also needs Clerk |
| `DODO_PAYMENTS_WEBHOOK_KEY` | Verifies Dodo webhooks at `/api/billing/webhook` |
| `DODO_PAYMENTS_ENVIRONMENT` | `test_mode` (default) or `live_mode`; must match the API key |
| `DODO_PRODUCT_STARTER`, `DODO_PRODUCT_GROWTH` | Existing Dodo product IDs. When empty, "Raay Starter" and "Raay Growth" are found or created |
| `NEXT_PUBLIC_CONTACT_URL` | Link for the "Talk to us" button. When empty, it becomes "See plans" |
| `NEXT_PUBLIC_CONTACT_EMAIL` | Contact email on the privacy and terms pages |
| `NEXT_PUBLIC_SITE_URL` | Public site address, used for page metadata and the checkout return link |

## Accounts, limits and plans

These rules apply when Clerk and Dodo Payments are configured.

1. Anyone can view cached reports for free. Fresh AI reports and Ask Raay need a free account.
2. Every account gets **3 fresh AI reports and 5 Ask Raay questions, one-time**. The count is kept on the account, so it never resets.
3. After that, a paid plan is needed. Checkout is hosted by **Dodo Payments** (UPI and cards), the merchant of record. The server reads the subscription from Dodo before switching a plan on, and signed webhooks keep renewals, failed payments and cancellations in sync.
4. `/account` shows usage, opens Dodo's customer portal for invoices and payment methods, and lets users cancel at the end of the paid month.

| Plan | Price | Fresh AI reports | Ask Raay questions |
|---|---|---|---|
| Free | ₹0 | 3, one-time | 5, one-time |
| Starter | ₹2,999/month | 150 a month | 1,000 a month |
| Growth | ₹9,999/month | 600 a month | 5,000 a month |

Plans are defined in `src/lib/plans.ts`. Free use also has a daily cap per visitor and across the site. When an AI report is not available, the visitor gets a report from the built-in classifier instead of an error.

## Status and roadmap

Raay is live as an early version. Each report covers a sample of the latest reviews, not an app's full review history.

- [x] Accounts (Clerk) and Dodo Payments subscriptions
- [ ] Saved apps per account
- [ ] Daily refresh with Vercel Cron, plus a review history database
- [ ] Slack and email weekly digest, plus spike alerts
- [ ] Public "India App Pulse" monthly report (e.g. quick-commerce complaints by category)

## Author

Built by **Pushpanjali Shukla** · [Website](https://www.pushpanjali.fun) · [LinkedIn](https://www.linkedin.com/in/pushpanjali-shukla-92a287226/) · [GitHub](https://github.com/pushpanjalishukla)

Raay is an independent project and is not affiliated with Google, Apple or any app it analyses.
