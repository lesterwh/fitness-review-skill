# fitness-review-skill

A [Claude Code](https://claude.ai/code) skill for AI-assisted workout logging, progressive overload tracking, and monthly training reviews — with optional Apple Health integration.

## What It Does

This skill turns Claude into a personal training assistant that:

- **Reviews each session** — reads your workout log, collects RPE per exercise, asks for physiological state (sleep, weight, protein, calories)
- **Calculates progressive overload** — automatically recommends weight/rep adjustments based on RPE
- **Plans next week** — generates a structured training schedule respecting your equipment and time constraints
- **Monthly reviews** — produces a detailed performance report with month-over-month comparisons, PR tracking, and improvement plans (optionally synced with Apple Health data)

## Modes

| Command | Description |
|---|---|
| `/fitness-review` (default) | Post-session review: RPE collection → volume recalculation → overload recommendation |
| `/fitness-plan` | Plan next week's training with equipment validation |
| `/fitness-monthly [YYYY-MM]` | Generate monthly training review report |

## Setup

### 1. Install the Skill

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/fitness-review

# Copy the skill file
cp SKILL.md ~/.claude/skills/fitness-review/SKILL.md
```

### 2. Configure Your Paths

Open `~/.claude/skills/fitness-review/SKILL.md` and update the Configuration section:

```
VAULT_PATH        = /path/to/your/obsidian/vault
TRAINING_LOG_DIR  = VAULT_PATH/path/to/training/logs/
APPLE_HEALTH_PATH = /path/to/apple_health_export/parsed/   (optional)
METHODOLOGY_DIR   = VAULT_PATH/path/to/methodology/notes/  (optional)
```

### 3. Customize Equipment

Edit the **Equipment Presets** section to match what you actually have at home and/or at the gym.

### 4. Set Up Training Log Format

Your monthly training logs should be Markdown files named:
- `YYYY年MM月训练记录.md` (Chinese format)
- or `YYYY-MM-training-log.md` (English format)

Each file should contain a Markdown table with columns for: date, exercise, sets × reps × weight, and a notes/summary column.

### 5. Apple Health (Optional)

To enable Apple Health sync:
1. Export your health data from the iPhone Health app
2. Parse the export (or use a tool like [apple_health_parser](https://github.com/nickcoutsos/apple-health-exporter))
3. Place `workouts_YYYY.csv` in your configured `APPLE_HEALTH_PATH`

Expected CSV columns: `startDate`, `duration_min`, `totalEnergy_kcal`

---

## CNS Recovery Metric (Optional)

Step 4 of the default review workflow asks about a CNS recovery indicator. The default metric is sexual activity frequency — a proxy used in some strength training methodologies (e.g., Bulgarian method variants).

**This step is fully optional.** You can:
- Skip it entirely
- Replace it with HRV score, subjective fatigue rating (1–5), or sleep quality score
- Edit the skill file to remove Step 4 if you don't want it

---

## Progressive Overload Logic

| Last Set RPE | Next Session Recommendation |
|---|---|
| ≤ 7 | Increase weight +2.5kg |
| 8 | Keep weight, add 1–2 reps |
| 9–10 | Reduce weight 5% or reduce sets; prioritize recovery |

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI or desktop app)
- Workout logs in Markdown format
- Obsidian (recommended, but not required)
- Apple Watch / fitness tracker (optional, for calorie/duration data)

---

## License

MIT — use freely, modify as needed.

---

*Built with Claude Code. Designed for strength training athletes who want data-driven, frictionless session logging.*
