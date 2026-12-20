# bespoke-travel-compiler
A decoupled 3-stage AI travel planning &amp; auditing workflow (SKILL.md) separating dynamic preferences from physical &amp; booking-risk guardrails.

# bespoke-travel-compiler

A decoupled **3-stage AI travel planning & auditing workflow** (`SKILL.md`).

Instead of forcing one rigid travel style on everyone, it separates **dynamic personal preferences** from **universal physical & booking-risk guardrails**—turning vague ideas or rough AI drafts into conflict-checked itineraries, official-site booking trackers, and print-ready A4 summaries.

---

## Why This Exists

Most AI travel planners fail at the last mile for two reasons:
1. They mix up **personal taste** (fast-paced vs. relaxed, budget vs. luxury) with **physical reality** (transit duration, luggage transfers, closing days).
2. They generate plausible-sounding text without giving you **verifiable official venue names**, **booking-window awareness**, or **clean hand-off tables** you can actually travel with.

## Architecture: Config vs. Engine

- **Stage 1 — Dynamic Profiler (`Config Layer`)**
  Collects changeable trip parameters in one quick pass:
  - Pace: `Fast-paced (特种兵)` / `Balanced (均衡)` / `Relaxed (松弛)`
  - Budget: `Budget (穷游)` / `Value (性价比)` / `Comfort/Luxury (高定)`
  - Custom dietary restrictions (off by default unless explicitly requested)
  - Anchor events (concerts, matches, key landmarks), hotel/transfer preferences, and deliverable format
- **Stage 2 — Sanity Checker (`Physical & Risk Engine`)**
  Runs universal checks across all styles (transit feasibility, multi-leg transfer splitting, luggage storage nodes, accommodation continuity, date/closing-day consistency) **plus** dynamic thresholds based on your Stage 1 pace and budget.
- **Stage 3 — Official Booking & Delivery Executor (`Output Layer`)**
  Outputs two ready-to-use tables:
  1. **Official Booking Tracker**: Chinese/English + official local venue names, direct-booking cues to avoid inflated third-party resellers, release-window reminders, and passenger/ticket-count checks.
  2. **A4 Landscape Print-Ready Summary**: compact daily matrix with exact transit legs, hotel anchors, optional skip items, and reminders.

---

## Quick Start

1. Open [`SKILL.md`](./SKILL.md) and copy its contents.
2. Paste it into any modern AI assistant or Agent platform that supports custom skills/instructions:
   - **Gemini Skills** (save as a new Skill and invoke via `@bespoke-travel-compiler`)
   - **ChatGPT Projects / Custom GPTs** or **Claude Projects**
   - Any Markdown-based agent workflow (e.g., Dify, Cursor, or local prompt runners)
3. Start from whichever stage fits you:
   - **Vague idea** → Triggers **Stage 1** (Profiler)
   - **Existing itinerary draft** → Triggers **Stage 2** (Audit & Fix)
   - **Finalized plan** → Triggers **Stage 3** (Tracker & A4 Table)

## Example

See [`examples/demo-audit.md`](./examples/demo-audit.md) for a anonymized before/after itinerary audit showing how the engine catches real transit and scheduling conflicts while respecting the user's chosen pace.

---

## Notes & Disclaimer

- Ticket prices, release schedules, museum closing days, and rail timetables change frequently. Always verify live details on official venue and carrier websites before purchasing.
- This repository contains structured prompt workflows only (no proprietary booking data or external API keys required).

## License

[MIT](./LICENSE)


Note: SKILL.md is currently written in Chinese.
