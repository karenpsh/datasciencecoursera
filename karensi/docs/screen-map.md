# Karensi MVP — Screen Map

Companion to [`../PRD.md`](../PRD.md). Every screen below is in MVP scope (PRD §21). Screen IDs (`S-xx`) are referenced by the user-flow spec ([`user-flows.md`](user-flows.md)) and the clickable prototype ([`../prototype/index.html`](../prototype/index.html)).

## 1. Application structure

```mermaid
flowchart TD
    A[App launch] -->|no profile| OB[S-00 Onboarding stack]
    A -->|profile exists| T[S-10 Today]
    OB --> BPGEN[S-07 Blueprint reveal] --> T

    T --- NAV{{Bottom navigation — 6 areas}}
    NAV --> T
    NAV --> BP[S-20 Blueprint]
    NAV --> OR[S-30 Oracle]
    NAV --> CA[S-40 Calendar]
    NAV --> BR[S-50 Battle Room]
    NAV --> JN[S-60 Journal]

    T -.->|"? What do I need?"| DR[S-90 Decision Router modal]
    DR --> BP & OR & CA & BR & JN

    JN --> WR[S-62 Weekly review]
    JN --> MR[S-63 Monthly review]
    T --> ST[S-95 Settings & notifications]
```

Global elements on every top-level screen:

| Element | Behaviour |
|---|---|
| Bottom navigation | Today · Blueprint · Oracle · Calendar · Battle Room · Journal (PRD §10) |
| Decision Router entry ("What do I need right now?") | Floating compass button; opens S-90 (PRD §15) |
| Technical-detail toggle | Simple ↔ technical view, respects guidance preference from onboarding (PRD §5.2, §16.5) |
| Settings | Notification controls, profile edit, guidance preference (PRD §17, §21) |

## 2. Onboarding stack (S-00 … S-08)

Linear wizard, one decision per screen, progress indicator on top. PRD §16.

| ID | Screen | Content & inputs | Exit condition |
|---|---|---|---|
| S-00 | Welcome | Product promise: "Turn metaphysical insight into clear, timely action." CTA: Begin | Tap Begin |
| S-01 | Account setup | Name, date of birth, time of birth, place of birth, current location, language, time zone | All required fields valid |
| S-02 | Birth-time confidence | Exact / Approximate / Unknown + explanation of interpretation impact | One selection |
| S-03 | Primary goals | Multi-select, max 3: Career, Wealth, Business, Health, Relationship, Family, Purpose, Personal growth, Travel, Legacy | 1–3 selected |
| S-04 | Experience level | Beginner / Familiar / Practitioner | One selection |
| S-05 | Guidance preference | Simple / Balanced / Technical (sets default technical-detail toggle) | One selection |
| S-06 | Calculating | Progress state while natal BaZi + QiMen Destiny are computed | Auto-advance |
| S-07 | Blueprint reveal | Day Master, one strength, one growth edge, current life season, "How to use Karensi" | Tap Continue |
| S-08 | Product boundaries | Four acknowledgements (guidance not guarantees; professionals for medical/financial/legal; repeated divination discouraged; user remains responsible) | All four checked → Enter app |

States: S-01 validates date/time plausibility; S-02 = Unknown adds a persistent "birth-time uncertainty" badge to Blueprint interpretations.

## 3. Today — Daily Command Centre (S-10)

PRD §11.1. Target usage 2–3 minutes. Card stack in fixed hierarchy (PRD §26):

| Order | Card | Content | States |
|---|---|---|---|
| 1 | Daily energy summary | 2–4 sentence interpretation; day pillar shown small | — |
| 2 | Personal BaZi interaction | Day vs. Day Master (e.g. Ji Earth) in plain language | Collapsible technical detail |
| 3 | Best use of the day | One category chip: Create / Manage / Perform / Influence / Support / Reset / Heal / Learn / Negotiate / Remove / Rest / Launch | — |
| 4 | Main caution | One practical warning | — |
| 5 | Earthly action | One concrete action + [Mark done] [Add to calendar] [Save note] | To-do → Done |
| 6 | QiMen window (conditional) | Time window, direction, action, short explanation | Hidden when no meaningful window and no planned important action |
| 7 | Reflection footer | "Was this relevant?" Yes / Partly / No → feeds Journal system-performance view | Unanswered → answered |

Sub-screens:
- **S-11 Full technical view** — day chart detail (stems, branches, stars) for technical-preference users; reached by expand control only.
- **S-12 Daily note** — free-text note attached to today; saved into Journal as a lightweight entry.

## 4. Blueprint — BaZi Personal Foundation (S-20)

PRD §11.2. Sectioned scroll page with sticky section tabs:

| ID | Section | Content |
|---|---|---|
| S-21 | Chart summary | Birth data, Day Master hero card (e.g. 己土 Ji Earth), Four Pillars grid, current Luck Pillar, Life Palace, Conception Palace, personal stars, QiMen Destiny Palace, Life Gua |
| S-22 | Elemental profile | Dominant/weak elements bar; resource, output, wealth, authority, companion patterns |
| S-23 | Ten Gods profile | 10 expandable rows (Friend … Indirect Resource) with practical interpretation each |
| S-24 | Life strategy | Decision, leadership, wealth, communication styles; relationship tendencies; stress response; growth path |
| S-25 | Timing view | Current 10-year Luck Pillar → annual → monthly influence; upcoming transition points on a timeline |
| S-26 | Personal compass | Compass rose highlighting favourable directions (e.g. SW, NW, W, NE) with contextual wording, never absolute claims |

States: read-only after generation; "Correct birth data" action triggers full recalculation with confirmation; monthly section refreshes each solar month; annual section each solar year.

## 5. Oracle — Yi Jing Situation Reading (S-30)

PRD §11.3.

| ID | Screen | Content |
|---|---|---|
| S-30 | Oracle home | Open readings list (with review dates), [New reading] CTA, closed readings archive |
| S-31 | Framing flow | 5 sequential prompts: What is happening? / What outcome do you seek? / What decision are you considering? / What has already changed? / What is within your control? |
| S-31a | **Guardrail interstitial** | Shown when similar-question detection fires: "You have already consulted this situation…" Options: Review previous reading / Record a material change (unlocks recast) / Cancel. Cooldown: 7 days ordinary, 14 days major |
| S-32 | Casting | Brief, calm casting state (no theatrics) |
| S-33 | Reading result | Present hexagram, core theme, changing lines, resulting hexagram, diagnosis, recommended posture, action to take, action to avoid, maturation signs, suggested review date |
| S-34 | Reading detail (saved) | Original question + context, added facts, recorded actions, linked project/person, [Close reading] [Schedule review] |

## 6. Calendar — Tong Shu Date Selection (S-40)

PRD §11.4.

| ID | Screen | Content |
|---|---|---|
| S-40 | Calendar home | Month view with personal day-quality tinting; upcoming selected dates; [Find a date] CTA |
| S-41 | Date search form | Activity (15 MVP categories), date range, location, optional other key person, time constraints, priority, flexibility |
| S-42 | Results list | Candidate dates grouped Recommended / Usable / Neutral / Avoid |
| S-43 | Date result card | Date, Day Officer classification, suitability score, best activities, avoid list, personal compatibility note, optional QiMen hours, plain-language explanation. Actions: [Select this date] [Send to Battle Room] [Add to calendar] |
| S-44 | Day detail | Any tapped calendar day: general quality + personal interaction + linked events |

States: search enforces planning horizon hints per activity (meetings 1–4 wk; launches/agreements 2–8 wk; relocation/renovation 1–6 mo; ceremonies 3–12 mo). Selecting a date creates a Tong Shu event and schedules the "upcoming selected date" notification.

## 7. Battle Room — QiMen Tactical Execution (S-50)

PRD §11.5.

| ID | Screen | Content |
|---|---|---|
| S-50 | Battle Room home | Active battle plans, past plans with outcomes, [New battle plan] CTA, usage guidance ("for important actions, not routine tasks") |
| S-51 | Goal definition form | Specific goal, target person/situation, desired outcome, location, date/time range, movement possible?, physical/digital/remote, importance. **Cannot proceed without a clear goal** — vague input is bounced with a prompt to sharpen |
| S-52 | Battle Plan | Primary + backup time window; direction card (face / travel toward / sit in / activate from); tactical posture; simplified components (Deity, Star, Door, Stems, Formation, Palace); action checklist |
| S-53 | Advanced chart view | Full QiMen chart for experienced users (behind toggle) |
| S-54 | Post-action reflection | Prompted after the window passes: outcome, usefulness rating → writes Journal entry |

States: plan lifecycle Draft → Armed (reminder scheduled) → Executed → Reflected. Reference cadence surfaced in-app: initial plan evening before, final check shortly before, reflection after.

## 8. Journal — Action and Outcome Tracking (S-60)

PRD §11.6.

| ID | Screen | Content |
|---|---|---|
| S-60 | Journal home | Timeline of entries filtered by life area (Purpose, Wellness, Financial life, Family, Relationship, Contribution) and by system; unresolved questions; completed actions |
| S-61 | Entry editor | Date, life area, question/goal, system used, guidance received, action taken, emotional state, outcome, rating, lesson, follow-up date |
| S-62 | Weekly review | Guided 10–15 min flow → outputs three priorities, one date-selection task, one important conversation, one self-care action |
| S-63 | Monthly review | Guided 30–45 min flow at solar-month start: monthly BaZi influence, Ten God theme, useful activities, risks, three priorities, key dates, major QiMen actions, one habit |
| S-64 | Patterns & system performance | Repeating themes, per-system usefulness, guidance-vs-action gaps. Labelled "reflective insight, not deterministic proof" |

## 9. Cross-cutting screens

| ID | Screen | Content |
|---|---|---|
| S-90 | Decision Router modal | "What do you need right now?" → Understand myself → Blueprint · Understand the situation → Oracle · Choose a date → Calendar · Plan an important action → Battle Room · Review my progress → Journal |
| S-95 | Settings | Profile & birth data, guidance preference, notification controls (each of the 7 allowed types individually switchable), product boundaries reread |
| S-96 | Grounding prompt | Overlay triggered by compulsive-checking signals: "The guidance has not changed. Consider taking one practical action before consulting again." (PRD §19.6) |

## 10. Notification → screen mapping (PRD §17)

| Notification | Deep-links to |
|---|---|
| Morning daily briefing | S-10 Today |
| Monthly energy transition | S-63 Monthly review |
| Upcoming selected date | S-43 Date result card |
| QiMen action reminder | S-52 Battle Plan |
| Weekly review reminder | S-62 Weekly review |
| Yi Jing review date | S-34 Reading detail |
| Annual planning invitation | Annual review flow (post-MVP guided version of S-63) |
