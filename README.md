# fitness-review-skill

A [Claude Code](https://claude.ai/code) skill for AI-assisted workout logging, progressive overload tracking, PR management, and monthly training reviews — with optional Apple Health integration.

## What It Does

This skill turns Claude into a personal training assistant that:

- **Reviews each session** — reads your workout log, collects RPE per exercise, asks for physiological state, detects deload needs
- **Quick-logs sessions** — fast entry mode for busy days or retroactive logging
- **Calculates progressive overload** — recommends weight/rep adjustments based on RPE
- **Tracks personal records** — auto-detects and updates PRs after each session
- **Visualizes progress** — shows lift progression over time for any exercise
- **Detects deload needs** — flags fatigue patterns and generates deload week plans
- **Plans next week** — generates structured training schedules with equipment validation and push/pull balance checks
- **Monthly reviews** — detailed performance reports with month-over-month comparisons, stall detection, and improvement plans (optionally synced with Apple Health)

## Commands

| Command | Description |
|---|---|
| `/fitness-review` | Post-session review: RPE → volume recalc → overload recommendation |
| `/fitness-log` | Quick log mode: fast session entry, no questions |
| `/fitness-plan` | Plan next week with equipment validation + balance check |
| `/fitness-deload` | Detect deload need and generate a deload week plan |
| `/fitness-pr` | View and update personal records |
| `/fitness-stats [exercise]` | Show progress chart for a specific lift |
| `/fitness-monthly [YYYY-MM]` | Generate monthly training review report |

Default (no command): runs `/fitness-review`.

## Setup

### 1. Install

```bash
mkdir -p ~/.claude/skills/fitness-review
cp SKILL.md ~/.claude/skills/fitness-review/SKILL.md
```

### 2. Configure Paths

Open `~/.claude/skills/fitness-review/SKILL.md` and update the Configuration section:

```
VAULT_PATH        = /path/to/your/obsidian/vault
TRAINING_LOG_DIR  = VAULT_PATH/path/to/training/logs/
APPLE_HEALTH_PATH = /path/to/apple_health_export/parsed/   (optional)
METHODOLOGY_DIR   = VAULT_PATH/path/to/methodology/notes/  (optional)
PR_FILE           = TRAINING_LOG_DIR/personal-records.md   (optional)
```

### 3. Set Up Your Training Log Format

Monthly log files should be named:
- `YYYY-MM-training-log.md` (English)
- `YYYY年MM月训练记录.md` (Chinese)

Each file contains Markdown tables with: date, exercise, sets × reps × weight, and a notes/summary column.

### 4. Customize Equipment

Edit the **Equipment Presets** section to match what you actually have. The skill uses this to prevent invalid exercise scheduling.

### 5. Configure Training Split (Optional)

Edit the **Training Split Configuration** section to define your weekly structure (PPL, Upper/Lower, Full Body, etc.) and priority muscle groups.

### 6. Apple Health Integration (Optional)

1. Export health data from iPhone Health app
2. Place `workouts_YYYY.csv` in your `APPLE_HEALTH_PATH`

Expected CSV columns: `startDate`, `duration_min`, `totalEnergy_kcal`

---

## Progressive Overload Logic

| Last Set RPE | Next Session |
|---|---|
| ≤ 7 | +2.5kg |
| 8 | Keep weight, +1–2 reps |
| 9 | Maintain or −5%; check recovery |
| 10 | −5–10% or reduce sets; deload if repeated |

## Deload Detection

The skill automatically flags deload needs when:
- Same exercise RPE ≥ 9 for 3+ consecutive sessions
- 4+ consecutive weeks without a rest week
- Persistent joint pain, motivation loss, or stalled progress

Run `/fitness-deload` at any time for an analysis and a ready-to-use deload week plan.

## Personal Records

After each `/fitness-review`, the skill silently checks if any working weight broke a PR. If yes:
> 🏆 New PR: Bench Press 75kg × 5 reps!

PRs are stored in a simple Markdown table file. Run `/fitness-pr` to view your records, or `/fitness-pr update` to sync after a session.

## CNS Recovery Step (Optional)

Step 4 of the review workflow asks for a CNS recovery indicator. The default is a custom user-defined metric. You can replace it with:
- HRV morning score
- Subjective fatigue rating (1–5)
- Sleep quality score
- DOMS resolution check

Or remove Step 4 entirely from the skill file.

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI or desktop app)
- Workout logs in Markdown format
- Obsidian (recommended, not required)
- Apple Watch / fitness tracker (optional)

## License

MIT

---

*Built with Claude Code. Designed for strength athletes who want data-driven, low-friction session logging.*
