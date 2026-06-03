# Spexi Pilot Quiz — Project Brief & Build Handoff

A handoff doc for building the first playable slice. Everything here is decided and ready to act on. Two content files ship alongside this brief: `canada-level1.json` and `usa-level1.json`.

---

## The idea

A drone regulation quiz game for the Spexi pilot community. Pilots test and brush up on their reg knowledge, earn points, and chase high scores. It's a fun way to stay sharp.

**Tagline:** Stay sharp. Stay relevant.

Start as a simple digital game. Open source from day one so the pilot community can add and improve questions over time. If the community likes it, adapt the mechanic for the real LayerDrone map later.

The audience is a mix of hobbyists and professionals. The feel should be a quest, not a Transport Canada exam. Leveling up, not cramming.

---

## What's decided

- **Format:** A web game first. Discord is where the community hangs out, not where the game lives. Scores can drive Discord roles later.
- **Two country paths:** Canada and USA. Separate question banks. They never share questions because the regs differ.
- **Difficulty as a quest:** Five levels that climb like a real licensing path.
  - Level 1 — Rec flyer (all multiple choice)
  - Level 2 — Basic ops (add true/false)
  - Level 3 — Advanced ops (scenario questions)
  - Level 4 — Complex ops (charts, NOTAMs, image questions)
  - Level 5 — Waiver/Expert (multi-part, chart + NOTAM + weather combined)
- **Scoring:** Points per correct answer, speed bonus, streak multiplier.
- **Open source:** Questions live as plain data files. Community contributes via pull request. Pilots love arguing about regs, so let them.
- **Factions and territory:** Parked for now. Start with high scores only.

---

## Current status

Level 1 is fully written for both countries. 30 questions each. This proves the format, the difficulty calibration, and the explanation style.

| File | Country | Level | Questions | Categories |
|------|---------|-------|-----------|------------|
| `canada-level1.json` | Canada | 1 | 30 | registration, altitude, airspace, certification, operations, safety, microdrone |
| `usa-level1.json` | USA | 1 | 30 | registration, altitude, airspace, certification, operations, safety, remote_id, microdrone |

Both are grounded in current rules. Canada reflects the November 4, 2025 regulatory changes. USA reflects current FAA recreational and Part 107 rules.

**Needs expert review before launch:** the `reference` field on each question points to the governing rule. Some Canadian CARs section numbers come from public summaries, not the regulation text. Someone with CARs Part IX and the FAA rules open should verify each reference. That's a perfect first community task.

---

## Question schema

Each question is one record. This is the contract the app reads against.

| Field | Purpose |
|-------|---------|
| `id` | Stable unique key. Scores and edits reference this. |
| `country` | "CA" or "US". |
| `level` | 1 to 5. |
| `category` | registration, airspace, altitude, certification, operations, safety, microdrone, remote_id. Lets a player see where they're weak. |
| `type` | "multiple_choice" at Level 1. Expands to true_false, scenario, image later. |
| `prompt` | The question text. |
| `image` | `null` at Level 1. Holds a chart or NOTAM path at higher levels. |
| `options` | Array of `{ id, text }`. Four options at Level 1. |
| `answer` | The correct option `id`. |
| `explanation` | Shown after answering. This is the learning moment. |
| `reference` | The governing rule. Builds trust and helps community review. |

Each file also has a `_meta` block with country, level, regulator, framework, `rulesCurrentAsOf`, version, and question count.

### Example record

```json
{
  "id": "ca-l1-001",
  "country": "CA",
  "level": 1,
  "category": "registration",
  "type": "multiple_choice",
  "prompt": "In Canada, which drones must be registered with Transport Canada?",
  "image": null,
  "options": [
    { "id": "a", "text": "All drones, including toys" },
    { "id": "b", "text": "Drones weighing 250 g up to 25 kg" },
    { "id": "c", "text": "Only drones over 25 kg" },
    { "id": "d", "text": "Only drones used for business" }
  ],
  "answer": "b",
  "explanation": "Any drone weighing between 250 g and 25 kg must be registered before its first flight, whether you fly for fun or for work.",
  "reference": "CARs Part IX, s. 901.02"
}
```

---

## Screen flow

The player journey, in order:

1. **Landing** — the pitch. Stay sharp. Stay relevant.
2. **Discord login** — OAuth, so no new account. (Mock this for the first build.)
3. **Country select** — Canada or USA.
4. **Level select** — unlocked tiers, 1 to 5.
5. **Quiz** — one question at a time. Score and streak update live. Loops per question.
6. **Results** — final score, level unlock.
7. **Leaderboard** — global, per country, weekly. (Later.)

---

## The immediate build: a thin playable slice

Goal: get the loop in front of pilots fast. Prove it's fun before adding anything else.

### In scope

- Loads `canada-level1.json` and `usa-level1.json` as the question source.
- Country select screen: Canada or USA.
- Quiz loop: show one question, four tappable options, lock in an answer.
- After answering: highlight right and wrong, show the explanation, then advance.
- Live score and streak display.
- Results screen at the end: score, number correct, best streak, replay button.

### Out of scope for now

- Discord OAuth (mock a login button or skip).
- Leaderboard backend and database.
- Levels 2 through 5.
- Factions and territory.

### Scoring rules

- 100 points per correct answer.
- Speed bonus: up to +50, scaled by how fast the answer comes in.
- Streak multiplier: builds with consecutive correct answers. Suggest x1.5 after 3 in a row, x2 after 5. Cap at x2. Reset on a wrong answer.
- Optional nice-to-have: 3 wrong answers ends the run. Adds tension. Skip if it slows the build.

### Behavior notes

- Shuffle question order each run so replays feel fresh.
- Show the explanation every time, right or wrong. The learning is the point.
- Keep one question per screen. Clean and focused.

---

## Suggested tech stack

- **Frontend:** Next.js or SvelteKit.
- **Auth (phase 2):** Discord OAuth. Store Discord ID, username, avatar. The Discord ID ties scores to a player and later drives roles.
- **Data (phase 2):** Supabase for scores and progress.
- **Source control:** Public GitHub repo from day one. Questions edited via pull request.

For the thin slice, no backend is needed. Read the JSON files directly and hold state in memory.

---

## Suggested repo structure

```
/app          screens and routing
/components   quiz question types, results, cards
/lib          scoring, level-unlock logic, auth (later)
/data         question banks (canada-level1.json, usa-level1.json, ...)
/api          save score, fetch leaderboard (later)
/discord-bot  role sync (phase 2)
```

---

## Roadmap after the slice

1. **Level 2 content** for both countries. Add true/false. Write against the running app so you can see questions render.
2. **Discord OAuth** and a real player identity.
3. **Leaderboard** with Supabase. Global, per country, weekly reset (just a date filter).
4. **Discord role sync.** Top scorers get roles like Ground School Grad or Advanced Pilot.
5. **Levels 3 to 5.** Scenarios, then charts and NOTAMs, then full multi-part questions.
6. **Community question pipeline.** PR template, review process, upvotes.
7. **LayerDrone map adaptation** if the community is into it. This is where territory and factions could come back.

---

## Open questions to settle

- Who writes and reviews the first content beyond Level 1? Spexi staff, trusted community pilots, or both?
- Questions as flat files versus a database with an admin UI. Files are simpler to launch and make community PRs dead easy. A database scales better but adds friction early. Files recommended to start.
- Confirm the Level 1 difficulty feels right for a brand-new flyer once it's playable.
