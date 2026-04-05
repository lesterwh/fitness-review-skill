---
name: fitness-review
description: Use when reviewing a workout session after training, planning future sessions, tracking PRs, detecting deload needs, or generating monthly training summaries. Guides RPE input, physiological state, CNS recovery assessment, updates training records, calculates progressive overload, and optionally syncs with Apple Health.
---

# Adaptive Fitness Review｜训练复盘

> **Setup required before first use** — see [Configuration](#configuration) section below.

---

## Available Commands

| Command | Description |
|---|---|
| `/fitness-review` | Post-session review: RPE → volume recalculation → overload recommendation |
| `/fitness-log` | Quick log mode: log a session fast, no review questions |
| `/fitness-plan` | Plan next week's training with equipment validation |
| `/fitness-deload` | Detect deload need and generate a deload week plan |
| `/fitness-pr` | View and update personal records for key lifts |
| `/fitness-stats [exercise]` | Show progress chart for a specific lift over time |
| `/fitness-monthly [YYYY-MM]` | Generate monthly training review report |

Default behavior (no command): run `/fitness-review`.

---

## Configuration

Before using this skill, customize the following variables in this file:

```
VAULT_PATH        = /path/to/your/obsidian/vault
TRAINING_LOG_DIR  = VAULT_PATH/path/to/your/training/logs/
APPLE_HEALTH_PATH = /path/to/apple_health_export/parsed/   (optional)
METHODOLOGY_DIR   = VAULT_PATH/path/to/your/methodology/notes/  (optional)
PR_FILE           = TRAINING_LOG_DIR/personal-records.md   (optional)
```

**Obsidian users**: Set `TRAINING_LOG_DIR` to the folder where you store monthly training records in Markdown format.

**Non-Obsidian users**: Point `TRAINING_LOG_DIR` to any folder with Markdown workout logs organized by month (e.g., `2026-01-training-log.md`).

**Apple Health** (optional): Export health data from iPhone and set `APPLE_HEALTH_PATH` to the folder containing `workouts_YYYY.csv`. Without this, the skill works with manual records only.

**PR file** (optional): A Markdown file tracking personal records. If not set, `/fitness-pr` will create one automatically.

---

## Training Split Configuration

> **Customize** to match your training split. Used by `/fitness-plan` to generate balanced weekly schedules.

**Example splits** (uncomment or replace):
```
# Push / Pull / Legs (PPL)
# Upper / Lower
# Full Body 3x/week
# Custom: [Lower A] [Upper Push] [Rest] [Lower B] [Upper Pull] [Rest] [Rest]
```

Set your typical **sessions per week**: e.g., 4–5

Set your **priority muscle groups** (will get more volume / frequency): e.g., lower body, back

---

## Equipment Presets

> **Customize this section** to match your available equipment. The skill uses this list to validate exercise selection in `/fitness-plan` mode.

### Home Gym (Example)
✅ **Available**:
1. Smith machine / squat rack (with cable attachment)
2. Adjustable bench
3. Dumbbells: specify your range and step increment (e.g., 8–40kg, step 4.5kg)
4. Barbell: standard Olympic bar + weight plates
5. Cable machine: specify range (e.g., 5–70kg/side, step 5kg)
6. Warm-up: stationary bike, or floor warm-up

❌ **Not available**: Fixed-path machines (leg extension, seated leg curl, lat pulldown machine, etc.), elliptical, rowing machine

### Commercial Gym
All equipment available.

---

## /fitness-review — Post-Session Review

### Step 1: Load Training Data

Scan `TRAINING_LOG_DIR`, find today's (or most recent) training record MD file, display:
- Exercise names
- Weight × reps per set
- Training date and muscle group(s)

### Step 2: Collect RPE per Exercise

For each **working set exercise** (exclude warm-up sets), ask one by one:

> "How did your [exercise name] feel on the last set? RPE? (1 = very easy, 10 = absolute failure)"

### Step 3: Collect Physiological State

Ask the following items in sequence:
1. **Session duration** (minutes)
2. **Calories burned** (kcal, from fitness tracker / Apple Watch — skip if unavailable)
3. **Sleep duration** (hours, previous night)
4. **Body weight** (kg, morning weigh-in — skip if not tracked)
5. **Protein intake on target?** (yes/no — default target: bodyweight × 1.8g; adjust as needed)
6. **Muscle soreness / DOMS** (optional): rate soreness in trained muscles 1–5 since last session

### Step 4: CNS Recovery Assessment (Optional)

> **This step is optional.** Skip it, remove it, or replace with a different recovery metric.

Default: ask **CNS recovery indicator frequency this week** (user-defined metric), cross-reference with `METHODOLOGY_DIR/CNS-recovery.md` to assess nervous system recovery status.

**Alternative recovery metrics** (choose one or combine):
- HRV morning score (from wearable device)
- Subjective fatigue: "Rate today's overall fatigue 1–5"
- Sleep quality score (from tracker)
- DOMS resolution: "Has soreness from last [muscle group] session resolved? yes/no"

### Step 5: Output & Update Records

1. **Recalculate training volume**: iterate all exercises using `weight × reps × sets`. Auto-overwrite if different.
   - Unilateral exercises: actual load × reps × sets (no ×2)
   - Bodyweight exercises: mark as `-`, exclude from total volume

2. **Update training log**: fill session summary / notes with:
   - RPE per exercise
   - Physiological state summary
   - CNS / recovery status
   - Recalculated total training volume

   ✅ **Table format rule**: always preserve header row and separator row. Never delete table headers.

3. **Progressive Overload recommendation**:
   - RPE ≤ 7: suggest **+2.5kg** next same-muscle session
   - RPE 8: maintain weight, **add 1–2 reps**
   - RPE 9–10: **reduce weight 5%** or reduce sets; prioritize recovery

4. **Deload detection**: if RPE ≥ 9 for the same exercise across 3+ consecutive sessions, flag:
   > ⚠️ Deload suggested for [exercise / muscle group] — run `/fitness-deload` for a plan.

5. Output a concise session summary (3–5 sentences): today's wins + next session notes.

---

## /fitness-log — Quick Log Mode

For fast session logging without the full review flow. Useful when low on time or logging retroactively.

1. Ask: "Paste or describe today's session (exercise / sets × reps × weight)"
2. Parse input and write a structured Markdown table entry to the current month's log file
3. Skip RPE, physiological state, and overload calculation
4. Confirm: "Logged. Run `/fitness-review` later for full analysis."

Supports natural language input, e.g.:
> "Bench 3×8@70kg, squat 4×6@100kg, cable row 3×12@40kg"

---

## /fitness-plan — Training Planning Mode

1. Read `METHODOLOGY_DIR/linear-progression.md` (if configured) and recent 3-session RPE trend
2. Ask training context: **home gym / commercial gym**
3. Ask next week's time constraints (e.g., "Tuesday max 40 min")
4. Ask any injuries or muscle groups to avoid
5. ✅ **Equipment validation**: all planned exercises must be doable with available equipment for selected context
6. ✅ **Balance check**: ensure push/pull volume ratio stays within 1:0.8–1:1.2; flag if imbalanced
7. Generate next week's training table in Markdown format, with a callout block:
   ```
   > [!abstract] Training Goals & Key Notes
   ```
   annotating specific Progressive Overload targets per exercise (weight / reps)

   ✅ **Table format rule**: complete header + separator row required. Each day gets its own table.

---

## /fitness-deload — Deload Detection & Planning

Analyze recent training data and determine if a deload week is needed.

### Deload Triggers (any one is sufficient)
- Same exercise RPE ≥ 9 for 3+ consecutive sessions
- 4+ consecutive weeks without a rest week
- User reports: persistent joint pain, motivation loss, sleep disruption, or stalled progress for 3+ weeks
- Manual trigger: user just wants a deload regardless of data

### Deload Plan Output
1. Scan last 4 weeks of training data
2. Identify which muscle groups / exercises are most fatigued (highest recent RPE)
3. Generate a deload week plan:
   - Reduce weight to **50–60%** of recent working weight
   - Reduce sets to **2–3 per exercise**
   - Keep same exercises and rep ranges (maintains motor patterns)
   - Prioritize mobility and form work over load
4. Output as a Markdown training table with a callout:
   ```
   > [!warning] Deload Week — Active Recovery
   ```
5. Write to next week's training plan file

---

## /fitness-pr — Personal Records Tracker

View and update personal records (1RM or working weight PRs) for key lifts.

### PR File Format
Stored in `PR_FILE` (default: `TRAINING_LOG_DIR/personal-records.md`):

```markdown
| Exercise | PR Weight | Reps | Date | Notes |
|---|---|---|---|---|
| Deadlift | 140kg | 3 | 2026-03-15 | conventional, belt |
| Bench Press | 80kg | 5 | 2026-02-20 | flat, no spotter |
| Squat | 100kg | 4 | 2026-01-10 | high bar |
```

### Behavior
- `/fitness-pr`: display current PRs for all tracked lifts
- `/fitness-pr update`: after a session, check if any working weights exceeded existing PRs → auto-update PR file with new record + date
- `/fitness-pr [exercise]`: show PR history for a specific lift (all-time, last 6 months)
- Auto-trigger: after each `/fitness-review`, silently check if any set broke a PR. If yes, notify:
  > 🏆 New PR: [exercise] [weight]kg × [reps] reps!

---

## /fitness-stats — Progress Visualization

Show progress for a specific exercise over time.

**Usage**: `/fitness-stats [exercise name]` (e.g., `/fitness-stats bench press`)

1. Scan all training log files in `TRAINING_LOG_DIR`
2. Extract all sessions containing the specified exercise
3. Output a text-based progress table:

```
Bench Press — Last 12 sessions
─────────────────────────────────────────
Date        Max Weight   Top Set        RPE
2026-01-05  65kg         3×8@65kg       7
2026-01-12  67.5kg       3×7@67.5kg     8
2026-01-19  67.5kg       3×8@67.5kg     7
2026-02-02  70kg         3×6@70kg       9
...
─────────────────────────────────────────
Trend: +7.7% max weight over 8 weeks
Best set: 70kg × 6 reps (2026-02-02)
```

4. Highlight: longest streak of progress, any stalls (same weight 3+ sessions), PR dates

**Options**:
- `/fitness-stats [exercise] 3m` — last 3 months only
- `/fitness-stats [exercise] all` — full history

---

## /fitness-monthly — Monthly Review Mode

Generate a detailed monthly training review, optionally synced with Apple Health data.

**Trigger**:
- Manual: `/fitness-monthly [YYYY-MM]` (e.g., `/fitness-monthly 2026-03`)
- Default (no argument): last month

**Data priority**: manual training records take precedence; Apple Health `workouts_YYYY.csv` supplements duration and calorie data.

---

## Monthly Review Workflow

### Step 1: Parse & Validate Paths
1. Parse target month (YYYY-MM); default to last month
2. Verify training log file exists
3. Verify Apple Health CSV exists (skip gracefully if missing)

### Step 2: Extract Training Data
1. Parse all sessions: dates, exercises, weights, reps, sets
2. Compute:
   - Total sessions by muscle group (lower / upper push / upper pull / core / full-body)
   - Key lifts (deadlift / bench / squat / OHP / row): max weight, total volume, avg reps
   - Total volume by muscle group
   - Month-over-month progress rate (if last month exists)
   - Push/pull volume ratio

### Step 3: Merge Apple Health Data
1. Read `workouts_YYYY.csv`, match by date
2. Fill `duration_min` and `totalEnergy_kcal` per session
3. Compute: total duration, total calories, per-session averages
4. Flag date mismatches between Apple Health and manual log

### Step 4: Generate Review

#### Navigation links (Obsidian)
Scan training directory for all monthly logs in same year, sorted by month. Bold current:
> 📅 **2026 History**: [[2026-01]] | [[2026-02]] | **[[2026-03]]** | [[2026-04]]

#### Review template:
```markdown
> [!abstract] **YYYY-MM Monthly Training Review (Apple Health Sync · Pro)**
>
> 📅 **YYYY History**: [auto-generated month links]
>
> ### 📊 Overview
> - Sessions: X total (X lower + X upper push + X upper pull + X core + X full-body)
> - Total duration: XX hr XX min, avg XX min/session
> - Total calories: XXXX kcal, avg XXX kcal/session
> - Frequency: avg X sessions/week; weekday X, weekend X
> - Push/pull volume ratio: X:X (target 1:0.8–1:1.2)
>
> ### 💪 Volume by Muscle Group
> - **Lower**: X sessions, total volume XXX,XXX kg — key progress: [deadlift/squat/hip thrust]
> - **Upper Push**: X sessions, total volume XXX,XXX kg — key progress: [bench/OHP]
> - **Upper Pull**: X sessions, total volume XXX,XXX kg — key progress: [row/pull-up]
> - **Core**: X sessions, volume summary
>
> ### 🎯 Strength Progress
> - vs last month:
>   - Deadlift: XXkg×X → XXkg×X, volume +X%
>   - Bench: XXkg×X → XXkg×X, volume +X%
>   - Squat: XXkg×X → XXkg×X, volume +X%
> - PRs this month: [list all personal records broken]
> - Stalled lifts: [exercises with no progress for 3+ sessions]
>
> ### ✅ Highlights
> 1. [Quantified win, e.g. "Bench 70kg×8 breakthrough, volume +15%"]
> 2. [Quantified win]
> 3. [Quantified win]
>
> ### ⚠️ Issues
> 1. **Frequency/Volume**: [e.g. "Frequency down 20% vs last month"]
> 2. **Muscle Balance**: [push/pull ratio issue if outside 1:0.8–1:1.2]
> 3. **Recovery**: [CNS/fatigue patterns observed]
> 4. **Efficiency**: [session duration, rest interval observations]
> 5. **⚠️ Data Mismatches**: [date/data inconsistencies]
>
> ### 📅 Next Month Plan
> 1. [Frequency]: X sessions/week target
> 2. [Strength targets]: specific weight goals per key lift
> 3. [Balance fix]: adjustments to push/pull ratio if needed
> 4. [Efficiency]: rest interval and session duration targets
> 5. [Deload]: scheduled deload week if 4+ weeks of loading planned
```

### Step 5: Write to File
1. Read target month's training log
2. Remove existing monthly review at top (if any)
3. Insert new review at top (after frontmatter, before training tables)
4. Save file

---

## Progressive Overload Logic Reference

| Last Set RPE | Recommendation |
|---|---|
| ≤ 7 | +2.5kg next same-muscle session |
| 8 | Keep weight, add 1–2 reps |
| 9 | Maintain or reduce 5%; check recovery |
| 10 | Reduce weight 5–10% or reduce sets; deload if repeated |

**Volume landmarks** (general guidelines, adjust to your experience level):
- Minimum Effective Volume (MEV): ~10 sets/muscle/week
- Maximum Adaptive Volume (MAV): ~15–20 sets/muscle/week
- Maximum Recoverable Volume (MRV): >20 sets/muscle/week (reduce if exceeded)

---

## Error Handling

1. **Training log not found**: notify user, list available months in same year
2. **Apple Health data missing**: use manual records only, note missing data
3. **Previous month missing**: show current month only, note no comparison
4. **Parse errors**: skip malformed records, flag in output
5. **Equipment conflict in plan**: reject the exercise, suggest a valid alternative automatically
6. **PR file missing**: create a new one from current session data, notify user
