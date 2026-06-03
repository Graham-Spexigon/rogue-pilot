# Spexi Pilot Game — Session Notes

## What exists (index.html)

Single-file web game. Open in any browser — no server, no dependencies. All question data inlined.

**Screen flow:** Landing → Mode select → Country select → (Quiz: Level select → Quiz → Results) | (Mission Sim → Scenario → Results) | (Easter egg: Rogue Drones)

---

## Mode 1: Knowledge Quiz

- 30 questions per run, shuffled each time
- 15-second countdown timer per question
- 3 lives — 3 wrong answers ends the run early
- Explanation + regulatory reference shown after every answer
- Scoring: 100 pts base + speed bonus up to 50 + streak multiplier (×1.5 at 3, ×2 at 5)
- Results screen: final score, correct/total, best streak, accuracy %, category breakdown bar chart

### Level progression

| Level | Type | Questions | Unlock condition |
|-------|------|-----------|-----------------|
| L1 — Rec Flyer | Multiple choice | 30 | Always unlocked |
| L2 — Basic Ops | True/False | 25 | L1 ≥50% accuracy |
| L3 — Advanced Ops | Scenario (4-option MC) | 25 | L2 ≥50% accuracy |
| L4, L5 | — | — | "Coming soon" (dimmed) |

Progress stored in `localStorage` key `spexi_progress` per country/level: `{ completed, bestAccuracy, bestScore }`.

Results screen shows unlock banner when a new level opens + "Next Level →" button.

---

## Mode 2: Mission Simulator

Entry point: "Mission Sim" card on landing screen. Shares the country select screen with the quiz, then routes to its own flow.

**Concept:** Real pre-flight scenario shown (drone weight, airspace, distance from airport, time, location). Player makes a GO / NO-GO call. If GO and conditions apply, a second panel appears to select required conditions (multi-select checkboxes with wrong distractors mixed in).

**No timer** — deliberate design decision. Pre-flight planning shouldn't be rushed.

**Scoring:**
- 200 pts base for correct GO/NO-GO
- 200 pts base for conditions (partial credit for partial conditions)
- Streak multiplier applies (×1.5 at 3, ×2 at 5)
- 3 lives — 3 bad calls ends the sim

**Scenario pool:** 12 scenarios per country, 10 drawn randomly per run.

**Canada scenarios cover:** Class G basic ops, night/twilight lighting requirements, flying over crowds (illegal without advanced cert + SFOC), sub-250g micro exemptions, controlled airspace (RPASFLA required), 8-hour bottle-to-throttle rule, TFR compliance, VLOS requirements, consent from bystanders, 122m AGL limit, Class E airspace, pending authorization (can't fly while waiting).

**USA scenarios cover:** Class G Part 107, night ops (anti-collision light required, no waiver needed), Class D LAANC, flying over crowds (waiver required), sub-250g TRUST requirement, moving vehicle waiver, Class B authorization, VLOS requirement, 400 ft AGL limit, structure exception (400 ft above structure top), national park prohibition, TFR boundary operations.

**Results screen:** Debrief panel showing scenarios completed, correct GO/NO-GO count, conditions accuracy %, best streak, perfect scenarios.

---

## Easter Egg: Rogue Drones

Hidden game. Three unlock triggers — none documented anywhere in the UI:

1. **Perfect Level 3** — 100% accuracy, no game over. Flash fires 1.8s into results screen.
2. **Konami code** — ↑↑↓↓←→←→BA. Works from any screen.
3. **5 logo clicks** — Click the drone logo on the landing screen 5 times within 2 seconds. Subtle pulse feedback on each click, no other hint.

All three triggers show the same unlock flash overlay ("Secret Unlocked — Rogue Drones activated. Good luck."), then launch the game.

### Rogue Drones game mechanics

Side-scrolling canvas shooter. Click to zap drones crossing the screen from either direction. 3 lives — a drone that escapes costs one life.

**Drone types (all custom SVG, inline, no external dependencies):**

| Drone | Model | Color | Speed | HP | Pts (wave 1) |
|-------|-------|-------|-------|-----|--------------|
| DJI Mini 3 | Quadcopter, side-view, gimbal visible | Cyan | 1.2 | 1 | 100 |
| Wingtra WingtraOne | Flying-wing VTOL, swept wing, top props, landing legs | Orange | 1.8 | 1 (scales) | 200 |
| MQ-9 Reaper | Military MALE drone, inverted V-tail, weapon pylons, pusher prop | Olive green | 2.0 | 3 (always) | 350 |

- Points scale by wave number
- Speed scales by wave (+18% per wave)
- Wingtra HP scales: 1 + floor(wave/3)
- Reaper always takes 3 hits regardless of wave
- Waves escalate drone count (8 + 3 per wave) and tighten spawn interval (min 40 frames)
- Health bars above each drone
- Score grade on game over: Ace (≥5000), Sharp (≥2000), Trainee (<2000)

---

## Question banks

| File | Country | Level | Questions |
|------|---------|-------|-----------|
| canada-level1.json | CA | L1 | 30 |
| usa-level1.json | US | L1 | 30 |
| canada-level2.json | CA | L2 | 25 |
| usa-level2.json | US | L2 | 25 |
| canada-level3.json | CA | L3 | 25 |
| usa-level3.json | US | L3 | 25 |

L1 CA reflects Nov 4 2025 regulatory changes. L1 US reflects current FAA rules (June 2026). L2/L3 are AI-drafted — need expert review before community launch. The `reference` field on each question points to the governing rule.

### Known question fixes

- 16 formatting tells fixed across CA/US L1 (distractors were tonally different from correct answers)
- ca-l1-028 factual fix: sub-250g microdrones are NOT subject to the 122m hard ceiling under CARs s.901.25. They're governed by s.900.06 (reckless flight prohibition). TC recommends 400ft but it's not legally binding for micros. US equivalent (us-l1-029) is correct as written — FAA ceiling applies regardless of weight.

---

## Technical notes

- Everything is one file: `index.html`
- No build step, no npm, no server
- All question data inlined in the script block (L2/L3 questions) or loaded from JSON (L1)
- SVG drones built as inline strings, preloaded via `URL.createObjectURL(Blob)` before canvas loop starts
- `localStorage` keys: `spexi_progress` (quiz progression per country/level)
- Screen management: `showScreen(name)` toggles `.active` class; screen IDs are `screen-landing`, `screen-country`, `screen-level`, `screen-quiz`, `screen-results`, `screen-mission`, `screen-mission-results`, `screen-duckhunt`
- Mode routing: `appMode` global (`'quiz'` | `'mission'`), set by `startMode()`, used by `selectCountry()` to route after country pick

---

## What's next

### Discord integration (next session)
- Discord OAuth — player identity, Discord avatar, username as callsign
- Supabase backend — persistent scores, global leaderboard replacing localStorage
- Discord role sync — top scorers earn roles: "Ground School Grad", "Advanced Pilot", etc.
- Leaderboard tabs: All | Canada | USA | Mission Sim | Rogue Drones

### Later
- Levels 4–5 — charts, NOTAMs, image questions, multi-part scenarios
- Community question pipeline — PR template, review process, upvote system
- LayerDrone map adaptation — territory and factions

---

## Open questions

- **Content review:** All `reference` fields should be verified against actual regulation text (not summaries) before community launch. Good first task for trusted community pilots.
- **L2/L3 expert review:** AI-drafted. Need a pilot with CARs Part IX and Part 107 open to verify.
- **Who writes beyond L3?** Spexi staff, trusted pilots, or both?
- **Difficulty calibration:** Does L1 feel right for a brand-new flyer? Test with real pilots before locking progression.
- **Leaderboard:** Currently no leaderboard exists — mock leaderboard was scoped but not built. Discord + Supabase integration is the planned path.
