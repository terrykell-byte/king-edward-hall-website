# Calendar Integration Strategy (Phase 2)

> **Architectural Decision**: See [ADR-0001: Calendar Integration Strategy](../adr/0001-calendar-integration-strategy.md) for the full rationale and trade-offs.

---

## Overview

The King Edward Hall (KEH) calendar must serve **both** primary audiences at **£0 ongoing cost**:

1. **Room Availability (Pillar 1 — Room Hire)**: Show when **Newcombe Hall**, **Jubilee Room**, and **The Library** are free or booked, and connect open slots directly into the interactive [`BookingCalculator`](../../src/components/BookingCalculator.tsx).
2. **Public "What's On" Events (Pillar 2 — Community Events)**: Showcase **Lindfield Village Day**, **Lindfield Village Run**, **Film Nights**, and open weekly community classes with titles, descriptions, room locations, and `.ics` "Add to Calendar" downloads.

To keep volunteer administration simple and hosting free on GitHub Pages, the agreed Phase 2 architecture uses **Google Calendar as the backend source of truth**, synced via a **sanitizing GitHub Action** into a static `availability.json` consumed by two tailored React views.

---

## Option Comparison

| Option | Cost | Styling & UX | Secretary Effort | Integrates with `BookingCalculator`? | Dual Purpose (Availability + "What's On")? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google Calendar + custom React UI** *(Selected)* | **£0** | Matches Sussex Heritage design | Low (Google Calendar app) | **Yes** — pre-fills room/date/time & warns on clashes | **Yes** — masks private hires, shows rich public events |
| **Teamup (Free Basic Plan)** | **£0** | Generic widget + `"Powered by Teamup"` badge | Low (5 sub-calendars, 5 users) | No (standalone iframe) | Limited |
| **Plain Google Calendar iframe** | **£0** | Dated, clunky on mobile | Low | No (standalone iframe) | Limited |
| **Calendly (Free Plan)** | **£0** | Fixed 1:1 appointment UI + branding | Low | No (wrong booking model) | No — capped at 1 active event type & 1 calendar |
| **Custom full-stack DB/API** | Free-tier hosting, high dev cost | Full control | Requires custom admin UI | Yes | Yes (overkill for volunteers) |
| **Hallmaster / LemonBooking** *(Future paid upgrade)* | ~£185–£265/yr | Hosted venue portal | Managed SaaS | Replaces calculator with full invoicing/deposits | Yes |

> **Note on appointment links**: If KEH ever wants a standalone *"Book a 15-minute hall viewing"* link, **Cal.com's free plan** is preferred over Calendly because it allows unlimited event types and calendar connections for one user.

---

## Data Flow Architecture

```mermaid
flowchart LR
    subgraph GCal["Google Calendar (4 Free Calendars)"]
        C1["Newcombe Hall (Private)"]
        C2["Jubilee Room (Private)"]
        C3["The Library (Private)"]
        C4["What's On / Events (Public)"]
    end

    subgraph Sync["GitHub Actions (Every 15–30 min)"]
        Fetch["Fetch .ics Feeds via Secrets"]
        Strip["Sanitize Private Fields (GDPR)"]
        JSON["Generate static availability.json"]
    end

    subgraph Site["KEH Website (GitHub Pages)"]
        P1["Pillar 1: Room Availability Grid"]
        Calc["BookingCalculator (Pre-fill & Clash Check)"]
        P2["Pillar 2: What's On Events Hub (.ics download)"]
    end

    C1 & C2 & C3 --> Fetch
    C4 --> Fetch
    Fetch --> Strip --> JSON
    JSON --> P1 --> Calc
    JSON --> P2
```

*(Optional alternative for instant updates: replace the scheduled GitHub Action with a free Cloudflare Worker or Google Apps Script endpoint performing the same sanitized `.ics` transform on demand.)*

---

## Four-Calendar Google Setup Guide

As a registered charity (No. 249649), KEH qualifies for **Google Workspace for Nonprofits** (£0), or can use a single free hall Google account. Create four distinct calendars:

| Calendar Name | Visibility | What to Enter | Public Website Display |
| :--- | :--- | :--- | :--- |
| **Newcombe Hall** | Private details, public free/busy | Confirmed & recurring room hires (including **Main Kitchen** notes internally) | `"Booked HH:MM–HH:MM"` only |
| **Jubilee Room** | Private details, public free/busy | Confirmed & recurring room hires (including **Jubilee Kitchen** notes internally) | `"Booked HH:MM–HH:MM"` only |
| **The Library** | Private details, public free/busy | Confirmed & recurring meetings/classes | `"Booked HH:MM–HH:MM"` only |
| **What's On / Community Events** | Public | **Lindfield Village Day**, **Lindfield Village Run**, **Film Nights**, open classes | Full title, time, description, room, link, `.ics` download |

---

## Privacy & GDPR Stripping Rules

For the three room-booking calendars (`Newcombe Hall`, `Jubilee Room`, `The Library`), the sync script **must discard** all personal or sensitive fields before writing `availability.json`:
- Strip `SUMMARY`, `DESCRIPTION`, `ORGANIZER`, `ATTENDEE`, `LOCATION` notes, and any email addresses or phone numbers.
- Output only:
  - `roomId`: `'newcombe' | 'jubilee' | 'library'`
  - `date`: `YYYY-MM-DD` (Europe/London local time)
  - `startTime` / `endTime`: `HH:MM`
  - `status`: `'booked'`

For the `What's On / Community Events` calendar, only intentionally public event metadata (title, description, room, start/end time, public URL) is published.

---

## Website Integration Points

1. **Pillar 1 — [`src/components/BookingCalculator.tsx`](../../src/components/BookingCalculator.tsx)**:
   - Render a compact Room Availability Calendar filterable by `roomId`.
   - Clicking an open date/slot passes `roomId`, `date`, and `startTime` directly into the quote builder.
   - Surface a non-blocking warning banner when the selected date/duration overlaps an existing `"booked"` slot (remembering that final booking confirmation remains manual via the booking secretary).
2. **Pillar 2 — [`src/components/EventHubs.tsx`](../../src/components/EventHubs.tsx)**:
   - Render upcoming events from the `What's On / Community Events` feed alongside the existing dedicated hubs for **Lindfield Village Day**, **Lindfield Village Run**, and **Film Nights**.
   - Provide a one-click `.ics` download link for visitors to add individual public events to Apple, Google, or Outlook calendars.
3. **Domain & Testing Seam**:
   - Place `.ics` sanitization, overlap detection, and `Europe/London` GMT/BST date handling in pure TypeScript modules under `src/domain/` with Vitest unit tests, matching the pattern in [`src/domain/pricing.ts`](../../src/domain/pricing.ts).
