# SarkariSaathi — Sarkari Scheme Eligibility Checker

**Rack It Up 2026 — Semi-finalist (Top 10, AI for Everyday India; 164 teams, 50 semi-finalists)** · Team: **abhiyadavj2006** (solo)

▶ **Live demo:** https://abhiyadavj2006-del.github.io/sarkarisaathi/
🎬 **Demo video (1:41, Hindi, captions):** https://youtu.be/3o8GurKoPvw

![SarkariSaathi home screen](screenshot.png)

Crores of Indians miss government welfare schemes simply because they don't know the schemes exist, or can't understand eligibility rules written in complex English. Even for Ayushman Bharat, only 62% of eligible families had heard of it (11,618-household study, *Health Policy and Planning*, 2019–20 data). myScheme lists 4,700+ schemes but asks 9+ profile fields and gives no match reasons. SarkariSaathi fixes that in Hindi, in two minutes.

## What it does

Answer simple questions — age, gender, state, occupation, income, family — in a friendly step-by-step wizard (type, tap, or **speak in Hindi**), and SarkariSaathi matches you against **98 real government schemes** (central + state) using a rule-based eligibility engine. For every matched scheme you get:

- The benefit in clear, big text (e.g. PM-KISAN ₹6,000/year, Ladli Behna ₹1,500/month, Ayushman ₹5 lakh cover)
- **"Aap kyun eligible hain"** — the exact answers that matched you, with honest **Pakka milega / Shayad milega** verdicts
- A tickable **documents checklist**, readiness %, and **"Pehle ye kagaz banwao"** — which single document unlocks the most schemes
- **Apply-route label** (Online / Camp / College / Bank / CSC), 3–4 simple steps, helpline, official link, and **common mistakes** to avoid
- Benefit summary split by type (cash/year, insurance cover, loan, subsidy), a **"kab paisa aayega" calendar**, near-miss guidance, and overlap warnings
- **WhatsApp share** of results or documents list, printable one-page **CSC kagaz** with QR, and a poster view for panchayat/CSC walls

## Built for real users

- **Hindi-first** with English toggle; **"Suno" read-aloud** on every question and card; **voice answers** with read-back confirmation
- **"Apni baat apne shabdon me likho"** — write about yourself in Hinglish/Hindi/English; a deterministic on-device parser fills answers and a mandatory confirmation screen lets you check/correct/remove each one before only the remaining questions are asked
- **Official quote chips** — major scheme cards show a verbatim line from the official portal with source link and checked date
- **Family mode** — check spouse, parents and children in one flow, combined family documents
- **Scam checker** — paste an SMS/WhatsApp message; flags OTP/fee asks, .apk links and fake domains; fraud helpline 1930
- **Offline PWA** — installable, works without internet after first load; no login; tap/type answers stay on the phone (voice uses the browser speech service)
- Font-size toggle (A−/A/A+/A++), Hinglish search ("vidhwa", "budhapa", "beti"), big tap targets, mobile-first
- **Honesty by design:** amounts checked against official sources (scheme portals, PIB, myScheme); 17 major schemes carry a verbatim official quote with source link; unverified figures are softened with "official portal par confirm karein"; every card shows last-checked date; clear Hindi disclaimer. This is not a government website.

## How it works

```mermaid
flowchart LR
    A[Hindi wizard<br/>tap / type / voice] --> B[Rule engine<br/>118 schemes, rules as data]
    B --> C[Matched schemes<br/>why-you-match reasons]
    B --> D[Near-miss<br/>one condition to fix]
    C --> E[Documents readiness<br/>+ unlock ranking]
    C --> F[Apply steps, helpline<br/>official link]
    E --> G[WhatsApp share /<br/>print CSC kagaz]
```

Single self-contained HTML file, vanilla JavaScript, zero backend, zero login, no CDN libraries. Deployed on GitHub Pages with a network-first service worker so scheme data never goes stale.

## Data & verification

Scheme amounts, eligibility, documents and helplines were verified scheme-by-scheme against official sources (myscheme.gov.in, ministry/state portals, PIB) in Dec 2026 — including corrections like PMJJBY ₹436 / PMSBY ₹20 premiums, Mudra Tarun Plus ₹20 lakh, SVANidhi ₹15k/25k/50k tiers, Ayushman for all 70+ (helpline 14555), and VB-G RAM G replacing MGNREGA. Engine boundary tests (age 59 vs 60, income at cap, state-only triggers, double-count guards) pass in CI-style Node tests during development.

*Guidance only — always confirm on the official .gov.in website or at a CSC centre before applying. Never share OTP, PIN or money with anyone claiming to help with a scheme.*

## What changed since Round 2 (semi-final refinement, 16 Dec 2026)
- New: Hinglish/Hindi/English free-text profile prefill with confirmation gate (on-device, deterministic parser; typed text stays on the phone)
- New: Official quote chips with source links on major scheme cards (verbatim official lines, verified 16 Dec 2026)
- New: In-app "Semi-final me kya naya hai" changelog + semi-finalist badge
- Improved: Parser hardened against negation/relative-fact mistakes (37-case regression suite, personas unchanged)
- Improved: Scheme data re-checked against official sources; unverified figures remain softened
- Coverage: 118 schemes (62 central/all-India + 56 state, 30 states/UT), no login, offline PWA, family mode, scam checker, tap/type answers stay on the phone (voice uses browser speech service)
