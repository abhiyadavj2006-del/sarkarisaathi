# SarkariSaathi — Sarkari Scheme Eligibility Checker

**Rack It Up 2026** (48-hour online hackathon by Rack'Em × Karma Enterprises) · Theme: **AI for Everyday India** · Team: **abhiyadavj2006** (solo)

Crores of Indians miss government welfare schemes simply because they don't know the schemes exist, or can't understand eligibility rules written in complex English. SarkariSaathi fixes that in Hindi, in two minutes.

## What it does

Answer simple questions — age, gender, state, occupation, income, family — in a friendly step-by-step wizard, and SarkariSaathi matches you against **34 real government schemes** (central + state) using a rule-based eligibility engine. For every matched scheme you get:

- The benefit in clear, big text (e.g. PM-KISAN ₹6,000/year, Ladli Behna ₹1,500/month)
- **"Aap kyun eligible hain"** — the exact answers that matched you
- A tickable **documents checklist** + a combined "Documents ki taiyaari" list across all your schemes
- 3–4 simple **apply steps** (CSC centre, portal, bank, anganwadi) with the official website link
- **WhatsApp share** of your results, and a print/PDF-friendly view

## Features

- **Hindi-first UI** with Hindi/English toggle, big tap targets, mobile-first
- **Adaptive wizard** — irrelevant questions are skipped (land question only for farmers, etc.)
- **Browse mode** — search/filter all 34 schemes by category (Kisan, Mahila, Student, Swasthya, Awas, Pension, Rozgar)
- **3 one-tap demo personas** (UP kisan, MP grihini, student ladki) for instant demos
- Honest totals — the yearly benefit total is computed only from verified cash schemes
- Clear Hindi disclaimer: guidance only, confirm on the official website/CSC before applying

## Tech

Single self-contained HTML file, vanilla JavaScript rule engine (eligibility rules as data, matched with human-readable reasons), zero backend, zero login, works offline after load. Deployed on GitHub Pages.

## Live demo

https://abhiyadavj2006-del.github.io/sarkarisaathi/

*Benefit amounts and eligibility verified from official sources (myscheme.gov.in and scheme portals) at build time. Always confirm on the official website before applying.*
