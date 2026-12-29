# ADR-0001: Calendar Integration Strategy (Phase 2)

- **Status**: Accepted (Phase 2 Target Architecture)
- **Date**: 2026-12-29
- **Context**: King Edward Hall (KEH) — Registered Charity No. 249649

---

## Context

When rebuilding the King Edward Hall (KEH) website, the committee needs a **free (£0)** calendar solution that serves **both** core visitor journeys:

1. **Room Availability Checking (Pillar 1 — Room Hire)**: Prospective hirers need to see when **Newcombe Hall**, **Jubilee Room**, and **The Library** (plus optional **Main Kitchen** / **Jubilee Kitchen** pairings) are booked or free before sending a hire inquiry through `BookingCalculator`.
2. **Public "What's On" Calendar (Pillar 2 — Community Events)**: Residents need to browse public community events — including **Lindfield Village Day**, **Lindfield Village Run**, **Film Nights**, and open weekly classes — with event details and calendar downloads.

Constraints:
- The site is a static React/Vite application hosted at £0 on GitHub Pages (see [`docs/wiki/Deployment-and-Operations.md`](../wiki/Deployment-and-Operations.md)).
- The volunteer booking secretary requires a simple mobile- and desktop-friendly workflow with no custom database or server infrastructure to maintain.
- Per [`.scratch/website-redesign/spec.md`](../../.scratch/website-redesign/spec.md), room hire still requires manual verification and confirmation by the booking secretary prior to invoicing (no live card deposits on-site).
- Private hirer personal data (names, emails, phone numbers, private event details) must never be exposed publicly (GDPR compliance).

---

## Decision

Use **Google Calendar** as the free backend source of truth, paired with a lightweight **custom read-only React calendar UI** fed by a sanitized static JSON file.

### 1. Four-Calendar Google Setup
Maintain 4 calendars under one free hall Google account (or free **Google Workspace for Nonprofits**, for which KEH qualifies as Registered Charity No. 249649):

1. **Newcombe Hall** — Private details, public free/busy only.
2. **Jubilee Room** — Private details, public free/busy only.
3. **The Library** — Private details, public free/busy only.
4. **What's On / Community Events** — Public titles, descriptions, room location, and links (for **Film Nights**, **Lindfield Village Day**, **Lindfield Village Run**, and open classes).

### 2. Automated Sanitized Sync (Zero Secrets in Browser)
- Run a scheduled GitHub Action (e.g., every 15–30 minutes) that fetches the private `.ics` feeds for each calendar using GitHub Actions secrets.
- Strip all private hirer details (summary, description, organizer, attendee emails/names) from the three room calendars down to `"Booked"` blocks with start/end times only (GDPR-safe).
- Emit a small static `availability.json` bundled/published to GitHub Pages — zero API keys exposed in the browser, zero CORS issues, and £0 hosting.
- *(Optional future refinement)*: If instant updates without the 15–30 minute sync lag are ever needed, a free Cloudflare Worker or Google Apps Script endpoint can perform the same sanitized fetch live.

### 3. Two Tailored Frontend Views
- **Pillar 1 (Room Hire & `BookingCalculator`)**: A filterable Room Availability Calendar for **Newcombe Hall**, **Jubilee Room**, and **The Library** showing confirmed private bookings simply as `"Booked HH:MM–HH:MM"`. Clicking an open date/slot pre-fills `roomId`, `date`, and `startTime` inside `BookingCalculator` and surfaces clash warnings if a chosen slot overlaps an existing booking.
- **Pillar 2 (Community Events / "What's On")**: A public Events Calendar pulling from the `What's On / Community Events` calendar, displaying rich event cards with descriptions, room locations, and one-click `.ics` "Add to Calendar" downloads.

---

## Alternatives Considered & Rejected

| Option | Why Rejected / Deferred |
| :--- | :--- |
| **Calendly (Free Plan)** | Capped at **1 active event type** and **1 connected calendar** with Calendly branding. Built for fixed-length 1:1 appointments rather than multi-room, variable-duration venue hire with kitchen/equipment add-ons, recurring weekly bookings, peak/off-peak rates, and manual secretary approval. *(If KEH ever adds a standalone "Book a 15-minute hall viewing" link, **Cal.com Free** is preferable because it allows unlimited event types and calendars for one user.)* |
| **Teamup (Free Basic Plan)** | Generous zero-code fallback (5 sub-calendars, 5 users), but uses generic iframe styling with `"Powered by Teamup"` branding, cannot cleanly mask private hirer details while presenting rich public "What's On" cards, and cannot pass selected rooms/dates into `BookingCalculator`. |
| **Plain Google Calendar iframe** | Dated visual styling, poor mobile ergonomics, cannot blend masked private availability with branded public event cards, and cannot integrate with `BookingCalculator`. |
| **Custom Full-Stack Booking Backend** | Unnecessary cost and volunteer maintenance overhead (database, authentication, admin dashboard, recurrence rules, and UK GMT/BST daylight-saving edge cases). |

---

## Future Paid Upgrade Path

If the committee later outgrows email-confirmed inquiries and wants **automated invoicing, deposits, and direct online card bookings**, evaluate purpose-built UK village hall management platforms:
- **Hallmaster** (~£185–£265/year)
- **LemonBooking** (from ~£195/year)

---

## Consequences

- **Positive**:
  - £0 ongoing hosting and software cost.
  - Matches the Sussex Heritage design system and integrates directly with `BookingCalculator` and `EventHubs`.
  - GDPR-safe by construction (private booking details are stripped before reaching the public site).
  - Booking secretary manages everything in Google Calendar on desktop or mobile with zero custom admin UI to maintain.
- **Trade-offs**:
  - Scheduled GitHub Action sync introduces a 15–30 minute delay between updating Google Calendar and seeing the change on the live site (mitigable later with a Cloudflare Worker or Google Apps Script if instant updates are required).
  - Requires initial one-time setup of the 4 Google Calendars and GitHub Actions secret URLs.
  - Not intended for live credit card payment or automated invoicing (handled manually by the booking secretary).
