# King Edward Hall — Redesign & Modern Web Platform

[![Live Site](https://img.shields.io/badge/Live_Site-GitHub_Pages-2e7d32?style=for-the-badge&logo=github)](https://terrykell-byte.github.io/king-edward-hall-website/)
[![Charity](https://img.shields.io/badge/Registered_Charity-No._249649-b45309?style=for-the-badge)](https://www.kingedwardhall.org.uk/)
[![Build & Test](https://img.shields.io/badge/Vitest-Passing-success?style=for-the-badge&logo=vitest)](https://github.com/terrykell-byte/king-edward-hall-website/actions)

Modern, accessible, mobile-first web platform and interactive venue hire engine for **King Edward Hall**, an iconic 1911 Edwardian landmark situated in the heart of Lindfield, West Sussex (opposite the village duck pond).

---

## 🌐 Live Website & Mobile Preview

* **Public Web & Mobile URL**: [https://terrykell-byte.github.io/king-edward-hall-website/](https://terrykell-byte.github.io/king-edward-hall-website/)
* **GitHub Repository**: [terrykell-byte/king-edward-hall-website](https://github.com/terrykell-byte/king-edward-hall-website)
* **Default Branch**: `main` (auto-deploys via GitHub Actions)

---

## 🏛️ The Three Pillars Architecture

The redesign resolves the historical identity tension between room hire commercial operations, village tradition stewardship, and charitable heritage:

```mermaid
flowchart TD
    KEH["King Edward Hall (Charity No. 249649)"]
    P1["Pillar 1: Transparent Room Hire"]
    P2["Pillar 2: Community Events Hub"]
    P3["Pillar 3: Heritage & Charity"]

    KEH --> P1
    KEH --> P2
    KEH --> P3

    P1 --> R1["Newcombe Hall (200 capacity)"]
    P1 --> R2["Jubilee Room (60 capacity)"]
    P1 --> R3["The Library (30 capacity)"]
    P1 --> K1["Main & Jubilee Kitchens"]
    P1 --> Calc["Interactive Quote Builder & Email Generator"]

    P2 --> E1["Lindfield Village Day (June)"]
    P2 --> E2["Village Run 5K / 10K (May)"]
    P2 --> E3["Community Film Nights (£9 Tickets)"]
    P2 --> E4["Local Business Sponsors Archive"]

    P3 --> H1["1911 Edwardian Heritage Timeline"]
    P3 --> H2["Lindfield Social Club Separation FAQ"]
    P3 --> H3["Gift Aid Boost (+25%) Calculator"]
    P3 --> H4["Verified Community Reviews Carousel"]
```

---

## 🚀 Key Features

### 1. Instant Pricing Engine & Booking Inquiries
- **Interactive Quote Calculator**: Live calculation based on room capacity, duration, day of week, and time of day.
- **Accurate Rate Logic**: Automatically applies weekend peak rates (£38/hr Newcombe, £24/hr Jubilee, £18/hr Library) for Friday evenings ($\ge$ 18:00 or sessions extending past 18:00) and all-day Saturday/Sunday; weekday rates apply Monday–Friday daytime.
- **Add-on Facilities**: Main catering kitchen (£25/session), Jubilee Kitchen (£15/session), PA sound system with induction hearing loop (£20), and AV multimedia projector (£15).
- **Automated Mailto Inquiry Generator**: Instant pre-filled booking draft and clipboard summary formatted directly for the Hall Booking Administrator with exact quote breakdown, requested date/time, guest count, and client details.

### 2. Village Events Hub & Live Countdowns
- **Lindfield Village Day (05/06/2027)**: 49th annual village celebration info, parade overview, and interactive stallholder inquiry submission (`villageday@kingedwardhall.org.uk`).
- **Lindfield Village Run (23/05/2027)**: 5K & 10K road/cross-country event details with interactive runner registration form (`run@kingedwardhall.org.uk`) and live countdown ticker.
- **Film Nights Cinema**: Monthly village screenings in Newcombe Hall with clickable film selection and ticket reservation builder (`secretary@kingedwardhall.org.uk`).
- **Community Sponsors**: Transparent recognition of local High Street partners and King Edward Hall sponsors.

### 3. Edwardian Heritage & Charitable Trust
- **1911 Timeline**: Interactive archival journey from the 1911 opening ceremony and WWI Red Cross hospital to WWII evacuees, the 1977 Jubilee Room, and present-day stewardship.
- **Lindfield Club Separation FAQ**: Clear delineation explaining that the first-floor Lindfield Club (with private snooker tables and member bar) is legally and operationally distinct from King Edward Hall Charitable Trust.
- **Gift Aid Donation Calculator**: Demonstrates the real-world value of charitable donations, automatically computing the 25% HMRC Gift Aid uplift and preparing a donation pledge email.
- **Community Reviews**: Filterable review carousel featuring verified Lindfield wedding couples, party organizers, cinema attendees, and regular class instructors.

---

## 🛠️ Technology Stack & Engineering Standards

- **Core**: React 19, TypeScript 5.7, Vite 6
- **Styling**: Tailwind CSS 3 with custom heritage design system (`brand-forest`, `brand-brass`, `brand-cream`)
- **Icons**: Lucide React
- **Testing**: Vitest 3 with comprehensive domain seam test coverage (11 tests)
- **CI/CD**: GitHub Actions automated workflow running unit tests and deploying to GitHub Pages
- **Engineering Standards**: Developed following Matt Pocock's agentic engineering skills (TDD on pricing seams, tracer-bullet ticketing under `.scratch/`, domain glossary compliance).

---

## 💻 Local Development Setup

### Prerequisites
- **Git**
- **Node.js 20+** and **npm**

```bash
# Clone the repository
git clone https://github.com/terrykell-byte/king-edward-hall-website.git
cd king-edward-hall-website

# Install locked dependencies (or `npm install`)
npm ci

# Start local development server (http://localhost:3000)
npm run dev

# Run Vitest test suite
npm test

# Build production bundle
npm run build

# Preview production build locally
npm run preview
```

> **Note**: `env-setup.sh` is optional and only used to install AI coding agent skills — it is not required to run, test, or build the website.

---

## 📚 Documentation & Wiki

All project documentation and wiki pages live inside this repository so they are automatically included when you clone it locally:

- **[Knowledge Base & Wiki Index](docs/wiki/Home.md)** — Full developer, trustee, and operations documentation
- **[Calendar Integration Strategy (Phase 2)](docs/wiki/Calendar-Integration-Strategy.md)** — Dual Room Availability & Public "What's On" design
- **[ADR-0001: Calendar Integration Strategy](docs/adr/0001-calendar-integration-strategy.md)** — Architectural decision record & option evaluation
- **[Session Handoff](docs/HANDOFF.md)** — Project status, milestones, and recommended next steps
- **[Domain Glossary](GLOSSARY.md)** — Canonical terminology for King Edward Hall

---

## 📂 Project Structure

```
king-edward-hall-website/
├── .github/workflows/deploy.yml   # GitHub Pages automated test & deploy
├── .scratch/website-redesign/     # Tracer-bullet tickets & spec
│   ├── spec.md                    # Formal redesign specification
│   └── issues/                    # KEH-001 through KEH-007 tickets
├── docs/                          # Architecture, wiki, ADRs & agent docs
│   ├── adr/                       # Architecture Decision Records
│   │   └── 0001-calendar-integration-strategy.md
│   ├── agents/                    # Domain, issue-tracker, triage standards
│   ├── wiki/                      # Complete system documentation wiki
│   │   ├── Home.md
│   │   ├── Architecture-and-Design.md
│   │   ├── Pricing-and-Booking-Domain.md
│   │   ├── Community-Events-Hub.md
│   │   ├── Charity-and-Heritage.md
│   │   ├── Deployment-and-Operations.md
│   │   ├── UAT-Test-Plan.md
│   │   └── Calendar-Integration-Strategy.md
│   └── HANDOFF.md                 # Project summary & next steps
├── public/
│   └── images/                    # Local fallback & cinema illustration assets
├── src/
│   ├── components/                # React UI components
│   │   ├── Header.tsx             # 3-pillar navigation & mobile drawer
│   │   ├── Footer.tsx             # Charity registration, pillars, links
│   │   ├── FrontPageSlideDeck.tsx # Hero photo carousel & thumbnail strip
│   │   ├── BookingCalculator.tsx  # Quote builder & inquiry generator
│   │   ├── RoomShowcases.tsx      # Room details, floor plans, comparison
│   │   ├── EventHubs.tsx          # Village Day, Run, Film Nights, Sponsors
│   │   ├── AboutAndCharity.tsx    # 1911 timeline, FAQ, Gift Aid, reviews
│   │   ├── SmartImage.tsx         # Multi-URL image loader with local fallback
│   │   ├── SubNavPills.tsx        # Horizontal scroll-snap section pills
│   │   └── BrandIcons.tsx         # Signature KEH logo & pillar SVG icons
│   ├── domain/                    # Pure business logic & seam tests
│   │   ├── pricing.ts             # Pricing engine, rules, rates, date helpers
│   │   └── __tests__/pricing.test.ts # Vitest unit tests (11 tests)
│   ├── App.tsx                    # Root routing & layout container
│   ├── main.tsx                   # React root entry point
│   └── index.css                  # Tailwind styles & theme variables
├── AGENTS.md                      # Agent rules & skills index
├── GLOSSARY.md                    # Canonical domain glossary
└── package.json
```

---

## 📄 License & Charity Information

Operated and maintained for the benefit of the Lindfield community by the **King Edward Hall Charitable Trust** (Registered Charity No. 249649).
24 High Street, Lindfield, West Sussex RH16 2HH.
