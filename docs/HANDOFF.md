# Session Handoff: King Edward Hall Website Platform

> **Date Prepared**: 2026-12-29  
> **Repository**: [terrykell-byte/king-edward-hall-website](https://github.com/terrykell-byte/king-edward-hall-website)  
> **Live Site (Mobile & Web)**: [https://terrykell-byte.github.io/king-edward-hall-website/](https://terrykell-byte.github.io/king-edward-hall-website/)  
> **Current Branch**: `main`  
> **Charity Reference**: Registered Charity No. 249649 (West Sussex, UK)

---

## 1. Executive Summary & Accomplishments

Across the redesign and follow-up iterations on `main`, we have completed the architecture, implementation, testing, documentation, and deployment of the **King Edward Hall** website platform:

1. **Discovery & Audit**: Reviewed existing `kingedwardhall.org.uk` website, identifying friction with PDF booking forms, identity tension between room hire and village festivals, and Lindfield Club confusion.
2. **Matt Pocock Skills Installed**: Installed and configured the Matt Pocock engineering skill suite (automated via `env-setup.sh`, optional for running the site locally) and synced to Google Drive (`1aKmZDSjzfWeORq7VQ7_LMWB6zO-wurZf`).
3. **Domain Specification & Tracer Bullets**: Authored formal specification [`.scratch/website-redesign/spec.md`](../.scratch/website-redesign/spec.md) and 7 tracer-bullet vertical slice tickets (`KEH-001` through `KEH-007`).
4. **Three-Pillar Implementation**:
   - **Pillar 1 (Room Hire)**: Built [`src/domain/pricing.ts`](../src/domain/pricing.ts) and [`src/components/BookingCalculator.tsx`](../src/components/BookingCalculator.tsx) with live instant quotes, Friday evening/weekend peak rates, equipment add-ons, and mailto inquiry generator.
   - **Pillar 2 (Community Events)**: Built [`src/components/EventHubs.tsx`](../src/components/EventHubs.tsx) featuring Lindfield Village Day stallholder expressions, Village Run 5K/10K registration with live countdowns, Film Nights cinema seat reservation, and Sponsors archive.
   - **Pillar 3 (Charity & Heritage)**: Built [`src/components/AboutAndCharity.tsx`](../src/components/AboutAndCharity.tsx) featuring the 1911 Edwardian timeline, 25% Gift Aid boost calculator, Lindfield Club separation FAQ, and verified reviews carousel.
5. **Dual-Axis Code Review & Refinements**:
   - Resolved Friday peak rate calculations, mailto subject schemas, canonical glossary terminology ("Jubilee Kitchen"), accessibility enhancements, and component deduplication.
   - Fixed the mobile menu zero-height bug caused by a `backdrop-filter` containing block in [`src/components/Header.tsx`](../src/components/Header.tsx).
   - Replaced placeholder imagery with actual Newcombe Hall photography and added a stylized vintage cinema illustration for Film Nights (`public/images/film-nights-cinema.jpg`).
6. **Remote GitHub & CI/CD**: Created repository `terrykell-byte/king-edward-hall-website`, configured relative asset paths in [`vite.config.ts`](../vite.config.ts), added GitHub Actions workflow [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml), and published live on GitHub Pages.
7. **UAT Plan & Phase 2 Calendar Strategy**:
   - Added [`docs/wiki/UAT-Test-Plan.md`](./wiki/UAT-Test-Plan.md) for committee sign-off.
   - Recorded [ADR-0001: Calendar Integration Strategy](./adr/0001-calendar-integration-strategy.md) and [`docs/wiki/Calendar-Integration-Strategy.md`](./wiki/Calendar-Integration-Strategy.md) detailing the agreed £0 4-Google-Calendar architecture serving both Room Availability and Public "What's On" events.

---

## 2. Current Environment & Project State

- **Repository**: `https://github.com/terrykell-byte/king-edward-hall-website`
- **Git Branch**: `main` (synchronized with `origin/main`)
- **Test Status**: 11/11 tests passing (`npm test` / Vitest).
- **Build Status**: Production bundle builds cleanly (`npm run build` / `tsc && vite build`).
- **Live URL**: Accessible globally on any phone or desktop at `https://terrykell-byte.github.io/king-edward-hall-website/`.

---

## 3. Key Artifacts & References

- **Formal Specification**: [`.scratch/website-redesign/spec.md`](../.scratch/website-redesign/spec.md)
- **Local Issue Tracker**: [`.scratch/website-redesign/issues/`](../.scratch/website-redesign/issues/) (`KEH-001` to `KEH-007`)
- **Canonical Domain Glossary**: [`GLOSSARY.md`](../GLOSSARY.md)
- **Agent Rules**: [`AGENTS.md`](../AGENTS.md)
- **Architecture Decision Records (ADRs)**:
  - [`docs/adr/0001-calendar-integration-strategy.md`](./adr/0001-calendar-integration-strategy.md)
- **Documentation Wiki**:
  - [`docs/wiki/Home.md`](./wiki/Home.md)
  - [`docs/wiki/Architecture-and-Design.md`](./wiki/Architecture-and-Design.md)
  - [`docs/wiki/Pricing-and-Booking-Domain.md`](./wiki/Pricing-and-Booking-Domain.md)
  - [`docs/wiki/Community-Events-Hub.md`](./wiki/Community-Events-Hub.md)
  - [`docs/wiki/Charity-and-Heritage.md`](./wiki/Charity-and-Heritage.md)
  - [`docs/wiki/Deployment-and-Operations.md`](./wiki/Deployment-and-Operations.md)
  - [`docs/wiki/UAT-Test-Plan.md`](./wiki/UAT-Test-Plan.md)
  - [`docs/wiki/Calendar-Integration-Strategy.md`](./wiki/Calendar-Integration-Strategy.md)
- **Google Drive Backup**: Folder `1MZJSvvTh-FEQNCpy3nzUyErj-Yza0wUI`

---

## 4. Objectives & Ideas for Next Sessions

1. **Stakeholder Feedback & UAT Review**: Walk through [`docs/wiki/UAT-Test-Plan.md`](./wiki/UAT-Test-Plan.md) on mobile and desktop with committee notes.
2. **Backend / Form Dispatch (Optional Phase 2)**:
   - While `mailto:` provides zero-maintenance, zero-dependency inquiry generation, consider adding a webhook/API fallback (e.g., Formspree, Resend, or Google Apps Script endpoint) for mobile users who do not have a default mail app configured.
3. **Phase 2 Calendar Implementation (Agreed Architecture)**:
   - Implement the 4-Google-Calendar setup (**Newcombe Hall**, **Jubilee Room**, **The Library**, and **What's On / Community Events**) per [ADR-0001](./adr/0001-calendar-integration-strategy.md).
   - Add a scheduled GitHub Action fetching private `.ics` feeds, stripping personal hirer data (GDPR-safe), and emitting static `availability.json`.
   - Build both React views: Pillar 1 Room Availability grid wired into `BookingCalculator` (pre-fill + clash warnings) and Pillar 2 Public "What's On" events view with `.ics` downloads.
4. **Real Photography & Assets**:
   - Replace remaining stock/fallback images with authentic high-resolution Lindfield Village Day and King Edward Hall historical photography.
5. **SEO & Social Metadata**:
   - Fine-tune OpenGraph / Twitter preview meta tags, `sitemap.xml`, and custom domain configuration (e.g., connecting `kingedwardhall.org.uk` to GitHub Pages).

---

## 5. Suggested Skills for the Next Agent

The next agent should utilize the following installed skills:

| Skill | When to Call |
| :--- | :--- |
| `grill-me` | To clarify new feature requirements or design decisions with the user. |
| `to-spec` | If formalizing a Phase 2 specification (e.g., Calendar integration or backend forms). |
| `to-tickets` | To slice new requirements into tracer-bullet tickets under `.scratch/`. |
| `tdd` & `implement` | For implementing any new domain logic with unit test coverage. |
| `code-review` | For validating changes against standards and specs before merging. |
| `diagnosing-bugs` | If any layout or browser compatibility quirks are reported from mobile testing. |
