# Karensi — MVP Design Package

Karensi is a personal celestial strategy application integrating BaZi 八字, Yi Jing 易經, Tong Shu 通書 and QiMen Dun Jia 奇門遁甲 into one decision framework.

> Know the season. Read the situation. Choose the timing. Take the action.

## Contents

| File | What it is |
|---|---|
| [`PRD.md`](PRD.md) | Full product requirements document (source of truth, §1–§28) |
| [`docs/screen-map.md`](docs/screen-map.md) | MVP screen inventory — every screen (S-00…S-96) with components, states and navigation structure |
| [`docs/user-flows.md`](docs/user-flows.md) | Clickable user-flow specification — flows F1–F8 with click-by-click steps, mermaid diagrams, edge cases and guardrails |
| [`prototype/index.html`](prototype/index.html) | Self-contained clickable HTML prototype — open in any browser, no build step |
| [`app/index.html`](app/index.html) | **Working daily app** (manual-data mode) — key in each day's almanac data yourself; the framework, guardrails, journal and reviews all function and persist in your browser (localStorage, with JSON export/import backup) |

## Daily use (app/index.html)

1. Save `app/index.html` somewhere permanent and open it in your everyday browser (bookmark it — data lives in that browser's storage).
2. **Evening before:** Today tab → "Key in tomorrow" — enter day pillar, energy summary, best-use category, caution, one Earthly action, optional QiMen window (from your own Tong Shu / QiMen references).
3. **Morning (2–3 min):** read the briefing, then during the day mark the action done (auto-journals) and rate relevance.
4. **As needed:** Oracle (frames your question, enforces the 7/14-day repetition cooldown, tracks review dates), Calendar (key in shortlisted Tong Shu dates), Battle Room (clear-goal gate, checklist, reflection → journal).
5. **Weekly:** Journal tab → Weekly review → produces your three priorities, date task, conversation and self-care action.
6. **Backup:** gear icon on Today → Export backup (JSON). Import restores on any device.

## How to use the prototype

Open `prototype/index.html` in a browser. The left panel links each flow:

- **F1** Onboarding → Blueprint reveal (with boundaries acknowledgement gate)
- **F2** Daily loop on the Today screen (mark the Earthly action done)
- **F3** Oracle with the repetition guardrail and material-change unlock
- **F4** Tong Shu date search → Recommended/Usable/Avoid results → date card
- **F5** Battle Room goal definition (vague goals are bounced) → Battle Plan → reflection
- **F6** Journal and guided weekly review
- **F7** Decision Router (compass button, bottom right)
- **F8** Auto-guided end-to-end proposal journey: Blueprint → Oracle → Calendar → Battle Room → Journal

Sample data reflects the primary user's profile — born 26 August 1972, 19:45, Kuala Lumpur: Four Pillars 壬子 year · 戊申 month · 己丑 day · 甲戌 hour (Ji Earth 己土 Day Master); QiMen Destiny attributes Open Door 開門, Heart Star 天心, Chief Deity 值符; Life Gua 6 Qian 乾 (West group); favourable directions SW / NW / W / NE. Pillars are hand-calculated and should be confirmed by the production BaZi engine, which must also apply the local solar-time correction (the 1972 Malaysia UTC+7:30 zone places the birth hour near the You–Xu boundary).

## Design language

Midnight blue, deep jade, warm ivory, muted gold (PRD §26). Calm, spacious, symbolic without being ornate. No fear-based UI; guardrails are wired into the flows, not bolted on.
