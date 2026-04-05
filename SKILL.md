---
name: fitness-review
description: Use when reviewing a workout session after training or for monthly training reviews - guides RPE input, physiological state, CNS recovery assessment, updates training records, calculates next session progressive overload recommendation, and generates monthly training summaries with Apple Health integration.
---

# Adaptive Fitness Review｜训练复盘

> **Setup required before first use** — see [Configuration](#configuration) section below.

---

## Configuration

Before using this skill, customize the following variables to match your setup:

```
VAULT_PATH        = /path/to/your/obsidian/vault
TRAINING_LOG_DIR  = VAULT_PATH/path/to/your/training/logs/
APPLE_HEALTH_PATH = /path/to/apple_health_export/parsed/   (optional)
METHODOLOGY_DIR   = VAULT_PATH/path/to/your/methodology/notes/  (optional)
```

**Obsidian users**: Set `TRAINING_LOG_DIR` to the folder where you store monthly training records in Markdown format.

**Non-Obsidian users**: Point `TRAINING_LOG_DIR` to any folder with Markdown workout logs organized by month (e.g., `2026年01月训练记录.md` / `2026-01-training-log.md`).

**Apple Health** (optional): Export your health data and set `APPLE_HEALTH_PATH` to the folder containing `workouts_YYYY.csv`. If not configured, the skill works with manual records only.

---

## Equipment Presets

> **Customize this section** to match your available equipment. The skill uses this list to validate exercise selection in `/fitness-plan` mode.

### Home Gym (Example)
✅ **Available**:
1. Smith machine / squat rack (with cable attachment)
2. Adjustable bench
3. Dumbbells: single-side range and step increments (e.g., 8–40kg, step 4.5kg)
4. Barbell: standard Olympic bar + weight plates
5. Cable machine: weight range and step (e.g., 5–70kg/side, step 5kg)
6. Warm-up: stationary bike, or floor warm-up

❌ **Not available**: Fixed-path machines (leg extension, seated leg curl, lat pulldown machine, etc.), elliptical, rowing machine, other cardio equipment

### Commercial Gym
All equipment available.

---

## Core Workflow（严格按顺序执行）

### Step 1: Load Today's Training Data

Scan `TRAINING_LOG_DIR`, find today's (or most recent) training record MD file, display:
- Exercise names
- Weight × reps per set
- Training date and muscle group(s)

### Step 2: Collect RPE per Exercise

For each **working set exercise** (exclude warm-up sets), ask one by one:

> "How did your [exercise name] feel on the last set? RPE? (1 = very easy, 10 = absolute failure)"

### Step 3: Collect Physiological State

Ask the following five items in sequence:
1. **Session duration** (minutes)
2. **Calories burned** (kcal, from fitness tracker / Apple Watch)
3. **Sleep duration** (hours, previous night)
4. **Body weight** (kg, morning weigh-in)
5. **Protein intake on target?** (yes/no — default target: bodyweight × 1.8g; adjust target as needed)

### Step 4: CNS Recovery Assessment (Optional)

> **This step is optional.** You can skip it, replace it with a different recovery metric (e.g., HRV score, sleep quality rating, fatigue level 1–5), or use it as-is.

Default: ask **sexual activity / ejaculation frequency this week** (count), cross-reference with `METHODOLOGY_DIR/CNS-recovery.md` to assess nervous system recovery status.

Alternative options:
- HRV morning score (from wearable)
- Subjective fatigue: "Rate today's overall fatigue 1–5"
- Sleep quality score (from tracker)

### Step 5: Output & Update Records

Based on collected data:

1. **Recalculate training volume**: iterate all exercises using formula `weight × reps × sets`. Auto-overwrite if different from existing value.
   - Unilateral exercises: use actual load × reps × sets (no ×2)
   - Bodyweight exercises: mark volume as `-`, exclude from total volume
2. **Update training log**: in the corresponding monthly training record MD file, fill in the session summary / notes column with:
   - RPE per exercise
   - Physiological state score
   - CNS status assessment
   - Recalculated total training volume

   ✅ **Table format rule**: always preserve the header row and separator row when editing Markdown tables. Never delete the table header.

3. **Progressive Overload recommendation**:
   - RPE ≤ 7: suggest **+2.5kg** next same-muscle session
   - RPE 8: maintain weight, **add 1–2 reps**
   - RPE 9–10: **reduce weight by 5%** or reduce sets; prioritize recovery

4. Output a concise session summary (3–5 sentences) highlighting today's wins and notes for next session.

---

## /fitness-plan — Training Planning Mode

To plan next week's training, use `/fitness-plan`:

1. Read `METHODOLOGY_DIR/linear-progression.md` (if configured) and recent 3-session RPE trend
2. Ask training context: **home gym / commercial gym**
3. Ask next week's time constraints (e.g., "Is Tuesday limited to 40 min?")
4. ✅ **Equipment validation**: match all planned exercises against the selected context's equipment list. Do not schedule exercises requiring unavailable equipment.
5. Generate next week's training table in Markdown format, with a callout block below:
   ```
   > [!abstract] Training Goals & Key Notes
   ```
   annotating specific Progressive Overload targets (weight increase / rep increase)

   ✅ **Table format rule**: always include a complete header row and separator row. Multi-day plans must have a separate header for each table.

---

## /fitness-monthly — Monthly Review Mode

Generate a detailed monthly training review, optionally synced with Apple Health data.

**Trigger**:
- Manual: `/fitness-monthly [YYYY-MM]` (e.g., `/fitness-monthly 2026-03`)
- Automatic: first day of month, auto-scan previous month's data

**Data priority**: manual training records (exercise / weight / sets) take precedence; Apple Health `workouts_YYYY.csv` supplements session duration and calorie data.

**Paths** (from Configuration):
- Training log: `TRAINING_LOG_DIR/YYYY/YYYY-MM-training-log.md`
- Apple Health: `APPLE_HEALTH_PATH/workouts_YYYY.csv`

**Output**: professional monthly review with 6 modules + year-navigation wikilinks (Obsidian) or plain links.

---

## Monthly Review Workflow

### Step 1: Parse & Validate Paths
1. Parse target month from command argument (YYYY-MM); default to last month if omitted
2. Verify training log file exists for target month
3. Verify Apple Health CSV exists for target year (skip gracefully if missing)

### Step 2: Extract Training Data
1. Parse all training dates, exercises, weights, reps, sets from the log file
2. Compute:
   - Total sessions, broken down by muscle group (lower / upper / core / full-body)
   - Key lifts (deadlift / bench press / squat / overhead press / row): max weight, total volume, average reps
   - Total volume by muscle group
   - Month-over-month progress rate (if previous month exists)

### Step 3: Merge Apple Health Data
1. Read `workouts_YYYY.csv`
2. Match by date, fill in `duration_min` and `totalEnergy_kcal` per session
3. Compute: monthly total duration, total calories, per-session averages
4. Flag mismatches: dates in Apple Health but missing from log, or vice versa

### Step 4: Generate Review

#### Navigation links (Obsidian)
Scan training directory for all monthly log files in same year, sorted by month. Bold the current month:
> 📅 **2026 History**: [[2026-01]] | [[2026-02]] | **[[2026-03]]** | [[2026-04]]

#### Review template:
```markdown
> [!abstract] **YYYY-MM Monthly Training Review (Apple Health Sync · Pro)**
>
> 📅 **YYYY History**: [auto-generated month links]
>
> ### 📊 Overview
> - Sessions: X total (X lower + X upper + X core + X full-body)
> - Total duration: XX hr XX min, avg XX min/session
> - Total calories: XXXX kcal, avg XXX kcal/session
> - Frequency: avg X sessions/week; weekday X, weekend X
>
> ### 💪 Volume by Muscle Group
> - **Lower**: X sessions, total volume XXX,XXX kg — key lifts progress: [deadlift/squat/hip thrust]
> - **Upper Push**: X sessions, total volume XXX,XXX kg — key lifts progress: [bench/OHP]
> - **Upper Pull**: X sessions, total volume XXX,XXX kg — key lifts progress: [row/pull-up/lat pulldown]
> - **Core**: X sessions, volume summary
>
> ### 🎯 Strength Progress
> - vs last month:
>   - Deadlift: XXkg×X → XXkg×X, volume +X%
>   - Bench: XXkg×X → XXkg×X, volume +X%
>   - Squat: XXkg×X → XXkg×X, volume +X%
> - PRs this month: list all personal records broken
>
> ### ✅ Highlights
> 1. [Quantified win 1, e.g. "Bench 70kg×8 breakthrough, volume +15%"]
> 2. [Quantified win 2]
> 3. [Quantified win 3]
>
> ### ⚠️ Issues
> 1. **Frequency/Volume**: [e.g. "Training frequency down 20% vs last month"]
> 2. **Muscle Balance**: [e.g. "Push:pull volume ratio 1.5:1, needs more back work"]
> 3. **CNS Recovery**: [e.g. "Heavy sessions concentrated on weekends, midweek recovery adequate"]
> 4. **Efficiency**: [e.g. "Avg session 3hr, rest intervals have room for improvement"]
> 5. **⚠️ Data Mismatches**: [list all date/data inconsistencies]
>
> ### 📅 Next Month Plan
> 1. [Frequency]: maintain X sessions/week, add X midweek short sessions
> 2. [Strength targets]: deadlift +2.5kg to XXkg, bench +2.5kg to XXkg, squat +2.5kg to XXkg
> 3. [Balance fix]: add/reduce X [muscle group] exercises
> 4. [Efficiency]: heavy sets rest ≤X min, isolation sets ≤Xs, target session ≤X hr
```

### Step 5: Write to File
1. Read target month's training log file
2. Remove existing monthly review block at top (if any)
3. Insert new review content at top of file (after frontmatter, before training tables)
4. Save file

---

## Error Handling
1. **Training log not found**: notify user, auto-list available months in same year
2. **Apple Health data missing**: generate review from manual records only, note missing Apple Health data
3. **Previous month data missing**: show current month data only, note no comparison available
4. **Parse errors**: skip malformed records, flag unparseable dates/exercises in output
