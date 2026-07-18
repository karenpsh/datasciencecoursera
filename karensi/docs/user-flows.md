# Karensi MVP — Clickable User-Flow Specification

Companion to [`screen-map.md`](screen-map.md) (screen IDs) and [`../PRD.md`](../PRD.md). Each flow lists every tap/decision so it can be wired directly into the prototype ([`../prototype/index.html`](../prototype/index.html)) or a design tool. Flows F1–F8 are all MVP scope.

---

## F1 — First-run onboarding → Blueprint reveal

**Trigger:** first app launch, no profile. **Success:** profile created, boundaries acknowledged, user lands on Today.

```mermaid
flowchart LR
    S00[S-00 Welcome] --> S01[S-01 Account setup]
    S01 -->|invalid field| S01
    S01 --> S02[S-02 Birth-time confidence]
    S02 --> S03[S-03 Goals max 3] --> S04[S-04 Experience] --> S05[S-05 Guidance pref]
    S05 --> S06[S-06 Calculating] --> S07[S-07 Blueprint reveal]
    S07 --> S08[S-08 Boundaries]
    S08 -->|all 4 acknowledged| S10[S-10 Today]
    S08 -->|not all checked| S08
```

Click-by-click:
1. S-00: tap **Begin**.
2. S-01: fill name, birth date, birth time, birth place, current location, language, time zone → **Next** (disabled until valid).
3. S-02: choose Exact / Approximate / **Unknown** (Unknown branch: info sheet "some interpretations will carry an uncertainty badge") → **Next**.
4. S-03: select up to 3 goal chips; 4th tap is rejected with a gentle hint → **Next**.
5. S-04: choose experience level → **Next**.
6. S-05: choose Simple / Balanced / Technical → **Generate my Blueprint**.
7. S-06: auto-advances when calculation completes.
8. S-07: read Day Master, strength, growth edge, life season → **Continue**.
9. S-08: check all four acknowledgements → **Enter Karensi** (disabled until all checked).

Edge cases: kill app mid-wizard → resume at last completed step; birth-data edit later (S-95) re-runs S-06 → S-07 only.

---

## F2 — Daily loop (core habit, 2–3 min)

**Trigger:** morning notification or app open. **Success:** the behavioural success metric — a recorded real-world action.

```mermaid
flowchart LR
    N[Morning notification] --> S10[S-10 Today]
    S10 --> A{Earthly action}
    A -->|Mark done| J[Journal auto-entry]
    A -->|Add to calendar| CAL[Device calendar]
    A -->|Save note| S12[S-12 Daily note]
    S10 -->|QiMen window shown?| W[Window card w/ reminder opt-in]
    S10 --> R{Was this relevant?}
    R -->|Yes / Partly / No| PERF[S-64 system performance]
    S10 -.->|expand| S11[S-11 Technical view]
```

Click-by-click:
1. Open from notification → S-10 with today's cards in fixed order (summary → interaction → best-use → caution → action → optional window → reflection).
2. Tap **Mark done** on the Earthly action → button flips to Done ✓, lightweight Journal entry created (system = BaZi-daily, action recorded).
3. Optional: tap **Add to calendar** → confirm slot; tap **Save note** → S-12.
4. If QiMen window card present: tap **Remind me** → schedules the single allowed "window begins soon" reminder.
5. Answer the one-tap relevance prompt.

Guardrails in flow: no second metaphysical notification is ever scheduled from this screen; technical chart only behind explicit expand (S-11).

---

## F3 — Oracle reading with repetition guardrail

**Trigger:** uncertain/changing situation, or Decision Router → "Understand the situation". **Success:** a reading with a recommended posture, an action, and a scheduled review — or redirection to the previous reading.

```mermaid
flowchart TD
    S30[S-30 Oracle home] -->|New reading| S31[S-31 Framing: 5 prompts]
    S31 --> SIM{Similar open question?}
    SIM -->|no| S32[S-32 Casting] --> S33[S-33 Result]
    SIM -->|yes, within cooldown| G[S-31a Guardrail]
    G -->|Review previous| S34[S-34 Reading detail]
    G -->|Record material change| MC[Material change form] --> S32
    G -->|Cancel| S30
    S33 -->|Save| S34
    S34 -->|Schedule review| REV[Yi Jing review notification]
    S34 -->|Record action| J[Journal entry]
    S34 -->|Close reading| S30
```

Click-by-click:
1. S-30: tap **New reading**.
2. S-31: answer the five framing prompts in sequence (each its own card: happening / outcome sought / decision considered / already changed / within control). **Cast** enabled only after prompt 1 is non-empty; others encouraged but skippable.
3. Similarity check runs on submit. If a similar reading exists inside the cooldown (7 days ordinary / 14 days major):
   - S-31a shows: "You have already consulted this situation. Review the previous guidance before casting again."
   - **Review previous guidance** → S-34 (default-highlighted choice).
   - **Something material changed** → short form (new offer / decision-maker changed / terms changed / relationship status changed / new evidence / other) → recorded on the old reading → casting unlocked.
   - **Cancel** → S-30.
4. S-32 → S-33: result shows present hexagram, theme, changing lines, resulting hexagram, diagnosis, posture, do / avoid, maturation signs, suggested review date.
5. S-33: tap **Save reading** → S-34; optionally **Schedule review** (accept or adjust suggested date) and **Link** to project/person.

Vulnerability guardrail: 3+ guardrail hits across situations within 48h → S-96 grounding prompt overlays before any new casting.

---

## F4 — Tong Shu date selection

**Trigger:** scheduling question, or Decision Router → "Choose a date". **Success:** a selected date with reminder, optionally handed to the Battle Room.

```mermaid
flowchart LR
    S40[S-40 Calendar home] -->|Find a date| S41[S-41 Search form]
    S41 --> S42[S-42 Results: Rec / Usable / Neutral / Avoid]
    S42 --> S43[S-43 Date card]
    S43 -->|Select this date| EV[Tong Shu event + date notification]
    S43 -->|Send to Battle Room| S51[S-51 Goal definition]
    S43 -->|back| S42
    S40 -->|tap any day| S44[S-44 Day detail]
```

Click-by-click:
1. S-40: tap **Find a date**.
2. S-41: choose activity (one of 15 categories) → the form surfaces the matching planning-horizon hint (e.g. "launches: look 2–8 weeks out") and pre-fills the range → adjust range, add optional other person, constraints, priority, flexibility → **Search**.
3. S-42: results grouped Recommended → Usable → Neutral, with Avoid collapsed at bottom (never alarmist — plain reasons only).
4. S-43: review score, Day Officer, best/avoid activities, personal compatibility, optional QiMen hours.
5. Tap **Select this date** → confirmation, event created, "upcoming selected date" notification armed. Or **Send to Battle Room** → F5 pre-filled with date + activity context.

Edge cases: zero Recommended dates → show best Usable dates with honest framing plus "widen range" action; medical activity category always shows "medical urgency overrides date selection" notice (PRD §19.3).

---

## F5 — Battle Room: goal → Battle Plan → reflection

**Trigger:** important tactical action, Decision Router → "Plan an important action", or handoff from F4. **Success:** an executed plan with a recorded outcome.

```mermaid
flowchart TD
    S50[S-50 Battle Room home] -->|New battle plan| S51[S-51 Goal definition]
    S51 -->|goal too vague| S51
    S51 --> S52[S-52 Battle Plan]
    S52 -->|Arm plan| ARMED[Reminder: evening before + pre-action]
    S52 -.->|toggle| S53[S-53 Advanced chart]
    ARMED --> ACT([User acts in real world])
    ACT --> S54[S-54 Reflection] --> J[Journal entry] --> S50
```

Click-by-click:
1. S-50: tap **New battle plan**.
2. S-51: complete goal (specific), target, desired outcome, location, date/time range, movement possible?, physical/digital/remote, importance. A vague goal ("do well tomorrow") is bounced: "The Battle Room needs a specific goal. What exactly do you want to happen, with whom, by when?" → **Generate plan**.
3. S-52: review primary + backup window, direction card (with face / travel toward / sit in / activate from instruction), tactical posture, simplified components, action checklist (each item checkable). Tap **Arm this plan** → reminders scheduled per cadence (evening before; shortly before window).
4. After the window passes, next app open (or reminder) surfaces S-54: outcome, what the other party did, usefulness rating, lesson → **Save** → Journal entry written, plan moves to Reflected.

Guardrail: creating a 3rd plan in one day for low-importance goals surfaces the usage guidance ("The Battle Room is for important actions") — advisory, not blocking.

---

## F6 — Journal entry and weekly review

**Trigger:** any guidance surface's "record action/outcome", or the weekly review reminder. **Success (weekly):** three priorities, one date-selection task, one important conversation, one self-care action.

```mermaid
flowchart LR
    ANY[Any system: record action] --> S61[S-61 Entry editor] --> S60[S-60 Journal home]
    WN[Weekly reminder] --> S62[S-62 Weekly review]
    S62 --> OUT[3 priorities + date task + conversation + self-care]
    OUT -->|date task| S41[S-41 Date search]
    OUT -->|unresolved situation| S31[S-31 Oracle framing]
    S60 --> S64[S-64 Patterns]
```

Click-by-click (weekly): S-62 walks six question cards (moved forward? blocked? life area needing attention? important actions coming? dates to select? one unresolved situation?) → summary screen with the four outputs → each output is tappable into the relevant system (date task → F4, unresolved situation → F3, conversation → optionally F5).

---

## F7 — Decision Router

**Trigger:** compass button on any screen, or ambiguity ("I don't know which tool"). **Success:** user lands in the single right system (PRD §5.5, §15).

```mermaid
flowchart LR
    ANY[Any screen] --> S90{S-90 What do you need right now?}
    S90 -->|Understand myself| S20[Blueprint]
    S90 -->|Understand the situation| S30[Oracle]
    S90 -->|Choose a date| S40[Calendar]
    S90 -->|Plan an important action| S50[Battle Room]
    S90 -->|Review my progress| S60[Journal]
```

One modal, five options, one tap. No scoring, no blended answer — one system, one purpose.

---

## F8 — End-to-end journey: the business proposal (PRD §22)

The full Karensi loop across systems — **Blueprint → Diagnosis → Selection → Deployment → Reflection** — used as the primary demo script in the prototype.

```mermaid
flowchart LR
    BP[S-20/S-25 Blueprint\nmonth supports negotiation?] --> OR[F3 Oracle\n'true condition of this opportunity']
    OR --> CA[F4 Calendar\n3 recommended dates]
    CA -->|Send to Battle Room| BR[F5 Battle Room\ntime + direction + posture]
    BR --> ACT([Meeting happens])
    ACT --> JN[F6 Journal\noutcome + usefulness + next step]
    JN -.->|review date| OR
```

Demo script (as wired in the prototype):
1. **Blueprint** → Timing view: current month theme "negotiation and structured beginnings supported".
2. **Oracle** → frame "What is the true condition of this proposal?" → reading: "This is not a rejection. The structure is incomplete. Strengthen the foundation before asking for commitment." Posture: build, don't push. Review date set.
3. **Calendar** → activity "Sign agreement", 2–8 week range → three Recommended dates.
4. Pick one → **Send to Battle Room** → goal "Present revised proposal to decision-maker X and secure agreement in principle" → plan: 2:00–4:00 PM window, Northwest, posture "negotiate from value", checklist.
5. Meeting happens → **Reflection** → Journal entry with outcome and rating.
6. Weekly review surfaces the follow-up.

### Recommendation-hierarchy moment (PRD §14)
Wired into the demo: when the chosen hour is obstructed while the day is Recommended, the Battle Plan shows a level-explanation card — "The larger season supports growth; the day is suitable; this particular hour is obstructed — use the backup window." Systems are never flattened into one score.
