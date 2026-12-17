# Customer Focus Copy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Lead the portfolio with customer focus, keeping the AI work visible.

**Architecture:** Copy edits only. No layout, style or script changes.

**Tech Stack:** Jekyll on GitHub Pages, static HTML.

**Spec:** `docs/superpowers/specs/2026-12-17-customer-focus-design.md`

## Global Constraints

- Never solo or founder; "sitter", not "owner"; 8 years; no "Senior".
- No invented anecdotes or numbers; no em-dashes in new copy.
- Page `<title>`, eyebrow and resume PDF unchanged.
- No commit or push until Brad asks.

## Review Focus

- A link preview showing the old headline (image or meta text).
- The hours figure repeated in the Portal tagline and description.
- The About or Total Brain sentences duplicated instead of replaced.
- Invalid JSON-LD after editing.
- The longer H1 wrapping badly on a phone.

---

### Task 1: Apply the copy

**Files:** `index.html`, `llms.txt`, `assets/og/card.html`, `og-card.png`, `GITHUB_PAGES_CONTENT.md`

- [ ] **Step 1:** In `index.html`, apply every item under the spec's "Copy" heading verbatim: H1, hero paragraph (keep the existing `<strong>` on Pawservation), About, cards 01 and 02, Portal tagline, both Experience entries.
- [ ] **Step 2:** Apply the secondary text:
  - meta description: "Brad Burch, full-stack software and product engineer in San Francisco, open to the Midwest. Digs into what customers need, then builds it: Claude agents, MCP servers, and Stripe payments."
  - og and twitter descriptions: "I dig into what customers need, then build it. Booking, payments, and a Claude agent, used by 30+ active clients."
  - JSON-LD Person description: "Full-stack and product engineer in San Francisco with 8 years of experience. Digs into what customers need, then builds it, including Claude agents, MCP servers with OAuth 2.1 + PKCE, and Stripe Connect payments in TypeScript, Python, and PostgreSQL."
  - JSON-LD `dateModified`: `2026-12-17`
  - Summary, new second sentence: "At Pawservation that work starts with talking to customers and potential clients."
  - "Copy this" blurb, after "ex-Salesforce and Front.": "Digs into what customers need, then builds it."
  - `llms.txt` blockquote, after the first sentence: "Digs into what customers need, then builds it."
  - `assets/og/card.html` `.sub`: `I dig into what customers need, <em>then build it.</em>`
- [ ] **Step 3:** Mirror the same wording into `GITHUB_PAGES_CONTENT.md` and add a dated changelog entry.
- [ ] **Step 4:** Re-render the preview image:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars --window-size=1200,630 --screenshot="$PWD/og-card.png" "file://$PWD/assets/og/card.html"`
  Open it: 1200×630, new line, nothing clipped.

### Task 2: Verify

- [ ] `grep -rn -E "production AI systems|what comes out of it" index.html llms.txt assets/og/card.html GITHUB_PAGES_CONTENT.md` finds nothing outside changelog entries.
- [ ] Parse the JSON-LD block with `python3 -m json.tool`: exit 0.
- [ ] `bundle exec jekyll build -d <scratchpad>/site` succeeds; view the page at 1280px and 375px wide and check the H1 and hero.
- [ ] `git diff --stat` lists only the five files above (spec and plan are untracked).
