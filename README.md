<div align="center">

<img src="public/assets/HerLaunch%20Logo.png" width="110" alt="HerLaunch logo">

# HerLaunch

<h3>One place for women founders to find funding, mentors and a better pitch.</h3>

<p>A startup incubator prototype built in 24 hours at HackHers 2026, Rutgers University.</p>

<p>
<a href="https://hack-hers-2026.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Live%20demo-1f6feb?style=for-the-badge" alt="Live demo" height="36"></a>
&nbsp;
<a href="https://devpost.com/software/herlaunch"><img src="https://img.shields.io/badge/Devpost-57606a?style=for-the-badge" alt="Devpost" height="36"></a>
</p>

<p>
<img src="https://img.shields.io/badge/HackHers-2026-ec4899?style=flat-square" alt="HackHers 2026">
<img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Tailwind_CSS-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Supabase-3fcf8e?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
<img src="https://img.shields.io/badge/Fiserv-ff6600?style=flat-square" alt="Fiserv">
<img src="https://img.shields.io/badge/Figma-f24e1e?style=flat-square&logo=figma&logoColor=white" alt="Figma">
</p>

<a href="https://hack-hers-2026.vercel.app"><img src="docs/images/preview.gif" width="80%" alt="HerLaunch: landing page, founder dashboard, pitch feedback, pitch deck and organizations"></a>

<sub>
<a href="#the-problem">The problem</a> &nbsp;·&nbsp;
<a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
<a href="#run-it">Run it</a> &nbsp;·&nbsp;
<a href="#team">Team</a>
</sub>

</div>

<br>


## The problem

A first-time founder has to find money, mentors and honest pitch practice in different places, usually without a network
that already knows how it works. HerLaunch brings those steps together for women starting companies.

## What it does

- **Raise.** Create campaigns, follow them on a founder dashboard, and let supporters find and donate to organizations.
- **Practice.** Record a pitch, review feedback on gaze, expression and movement, and rehearse investor questions.
- **Get matched.** Browse mentors with a compatibility score and the reasons behind it.
- **Find opportunities.** Search grants, accelerators and competitions, and track a funding-readiness score.
- **Be seen.** Add your story to a world map of women founders.

## Screenshots

| Landing page | Founder dashboard |
|---|---|
| ![Landing page: discover the future of female-led innovation](docs/images/landing.webp) | ![Founder dashboard with sample fundraising data](docs/images/dashboard.webp) |
| **Pitch feedback** | **Pitch deck and investor Q&A** |
| ![Pitch feedback on gaze, expression and movement](docs/images/pitch-feedback.webp) | ![Pitch deck canvas beside an investor Q&A assistant](docs/images/pitch-deck.webp) |
| **Mentor matching** | **Global success stories** |
| ![Mentor cards with compatibility scores](docs/images/mentors.webp) | ![World map of founder stories](docs/images/global-reach.webp) |

<sub>All people, organizations and amounts shown are sample data.</sub>

## How it works

![The React app uses Supabase for sign-in and an Edge Function that signs Fiserv payment requests; coaching screens are prototypes](docs/images/how-it-works.svg)

- **Accounts** run on Supabase Auth with email or OAuth. A database trigger creates each profile, and row-level security
  limits people to their own.
- **Donations** go through a Supabase Edge Function that signs each Fiserv request with HMAC-SHA256, so the API secret
  never reaches the browser.
- **Pitch feedback, investor chat and mentor scores are prototypes.** In this repository they show scripted sample content
  to demonstrate the experience, and do not call an AI model.

## Run it

Needs Node.js 20+.

```bash
git clone https://github.com/aryanpatel142006/HackHers-2026.git
cd "HackHers-2026/Apply Pink Theme Landing Page"
npm install
npm run dev        # http://localhost:5173
```

Every screen can be browsed without a backend. For sign-in, copy `.env.example` to `.env`, add your Supabase URL and anon
key, and run `supabase/schema.sql` in the SQL editor. Payments also need the Fiserv secrets listed in
[VAULT_KEYS.md](Apply%20Pink%20Theme%20Landing%20Page/supabase/functions/fiserv-payment/VAULT_KEYS.md).

## Project structure

```
HackHers-2026/
├── Apply Pink Theme Landing Page/    the app
│   ├── src/app/pages/                19 screens
│   ├── src/app/contexts/             auth state
│   └── supabase/                     schema and the payment function
├── new-figma-changes/                an alternate export from Figma
└── docs/images/                      README images
```

## Team

Built at **HackHers 2026** by Aryan Patel, Princess-Awa Diakhite and teammates. See the
[Devpost page](https://devpost.com/software/herlaunch) for the full team.
