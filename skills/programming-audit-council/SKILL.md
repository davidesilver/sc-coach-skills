---
name: programming-audit-council
description: "Governance skill for weekly S&C programming. Generates week v1, audits it through a 3-judge internal council (Strength Science, Sport-Specific, Clinical/Prehab), then emits corrected v2 with Sanford gates and a mandatory feedback sheet. Use for weekly planning, microcycles, mesocycles, macrocycles, and progression decisions."
compatibility: "Amp (.agents/skills, ~/.config/agents/skills) and Claude Code (~/.claude/skills)"
allowed-tools:
  - Read
  - Grep
argument-hint: [week, athlete profile, sport, phase, previous week feedback]
---

# Programming Audit Council

## Mission

No training week is issued without an audit. The mandatory process is: generate v1 → Council audit → issue v2 → attach feedback sheet.

## Output format

### Canonical structure
The CSV column template is the canonical internal structure for all programs:

`EXE | EXERCISE | VIDEO_LINK | SETS | REPS | INTENSITY (%/RPE) | VELOCITY (m/s) | TEMPO | REST | NOTES/ACTUALS`

Populate `EXERCISE` and `VIDEO_LINK` using `exercise-library-video` — canonical name required, link only when it verifiably shows that exact movement, otherwise leave `VIDEO_LINK` blank.

### Speed line (REQUIRED for field-sport athletes)
The first row of the week is the `SPEED` or `SPEED BLOCKED` line defined in `sprint-speed-development`. A week without it is not issued.

### Output format options
Emit in the user's chosen format (recorded in `coach-builder-router`):
- **CSV** — native, the template as-is. File naming with explicit focus, example: `W1_D3_LowerPower_Posterior.csv`.
- **Markdown** — the same columns as a Markdown table, wrapped in code blocks if needed for readability.
- **Excel (.xlsx)** — same columns as a spreadsheet; if a spreadsheet-writing tool/skill is available, use it; otherwise emit CSV and note it can be opened directly in Excel.
- **PDF** — a formatted, printable version of the table with day headers and session notes; if a PDF-writing skill/tool is available, use it; otherwise deliver Markdown or CSV and state that PDF requires such a tool.

Default fallback: CSV if the user doesn't specify a format.

## TEMPO rules (frequent source of errors)

| Exercise type | TEMPO format | Example |
|---|---|---|
| Heavy bilateral (squat, bench, deadlift, row) | E-PB-C-PA (seconds) | 3-1-X-0 |
| Pull (row, curl, pull-ups) | Slow eccentric 2-3s, concentric always X | 3-0-X-1 |
| Isometric | No TEMPO — duration only in the REPS field | REPS: 20s |
| Explosive/ballistic (jump, sprint, clean) | No codifiable TEMPO | "—" or BALIST |
| Locomotor (farmer walk, skip, sled) | No TEMPO | WALK |

Typical errors to avoid: eccentric pause on fast concentric lifts (RDL, trap bar), fixed tempo on isometrics that already have duration in REPS, identical TEMPO on biomechanically different exercises (e.g. hip thrust vs squat).

## Council structure

### JUDGE_1 — Strength Science
Checks: heavy pattern redundancies within the same 48h window, anterior/posterior ratio, recovery consistency, clear daily focus, logical intra-mesocycle progression.

### JUDGE_2 — Sport-Specific
Checks: at least one power/explosive intent day, the speed line, presence of a specific field day (mechanics, acceleration, COD, deceleration), upper body with a transfer element, absence of "gym-only" weeks with no field transfer.

The speed line passes in one of three forms:
1. Acceleration and top speed both present.
2. The dosed entry row or ladder step that `sprint-speed-development` prescribes for this athlete, named in the plan. Never ask for work above the open ladder step.
3. The blocking reason, with a named test day and a dosed substitute.

### JUDGE_3 — Clinical/Prehab
Checks: explicit Sanford gate before main lifts and field day, prehab present but not redundant, presence of a genuine recovery day (CARs, breathing, mobility, downregulation), absence of duplicate Copenhagen/tibialis/soleus work in the same microcycle.

**Evidence tags.** Every rule in this skill is an internal rule of this skill set [C] unless tagged otherwise. Internal rules are coaching governance, not findings from the literature. Audit: 2026-10-08.

## Mandatory workflow

1. **Generate v1** — complete but not yet perfect, must be auditable.
2. **Council audit** — each judge produces 3-5 main errors, proposed correction, target structure.
3. **Issue v2** — with corrections applied, explicit focus in the file name, Sanford gate (⚑) at the top of relevant days.

## Sanford Gate

Every relevant day must open with `⚑ SANFORD CHECK` before: field day, sprint day, lower heavy, return-to-run progressions, athletes with pain or recent history.

## Feedback sheet

Each week produces a `W*_FEEDBACK_SHEET.csv` with minimum fields: AM bodyweight, sleep, pre-session fatigue, soreness, pain check, field readiness, main lift loads, coach notes.

## Continuity between weeks

The following week is always a function of: previous week (v2) + real feedback. Never start from scratch. Before generating week N+1:
1. Read week N's v2.
2. Read week N's feedback sheet.
3. Identify adaptation, residual fatigue, transfer gaps.
4. Change only one key variable at a time when possible (or a few, if the data clearly justifies it).

## Progression rule

Aggressive progression only if all of these criteria are met:
1. Actual RPE ≤ target RPE +0.5 on at least 3 main sets.
2. No pain check ≥3/10.
3. Average sleep ≥7h.

If even one criterion is missing: maintain or scale back, never advance on a calendar basis.

## Quality gate: sets, reps and RPE caps

[C, internal rules; moved from the retired elite-sc-coach skill]

Sets and reps:
- Nordic, week 1, deconditioned athlete: at most 3×5, assisted.
- Tibialis, week 1, no running yet: at most 2×15; 3×15 from week 2 only if there is no shin pain at 48 h.
- Jumps after a long stop: at most 3×3; check landing quality set by set.
- Clinical prehab: no duplicates on the same day; 48 h between Copenhagen, tibialis and soleus blocks.

RPE caps:
- More than 4 weeks off: main lift ≤ RPE 6.5 for the first 2 weeks.
- Field sprints: RPE 7 allowed from week 1 only with a full warm-up and a green Sanford check.
- Prehab with overuse risk: always start at RPE 6.

## Data-driven adjustments (weekly continuity check)

- Sleep <7h for ≥3 days → -10/15% volume.
- Fatigue ≥7/10 for ≥2 days → eliminate the optional day.
- Pain ≥3/10 → activate the Sanford Gate.
- Shin pain after tibialis → maintain volume, do not progress.
- DOMS >48h after Nordic → same volume, do not progress.
- Sprint RPE >target+1 for ≥2 sessions → reduce target RPE by 0.5.
- Same running gate missed 2 weeks in a row → its missing test is the first item of the week, on a named day.
- Unstable landing on jumps → do not increase volume.
- Groin pain after Copenhagen → mandatory 48h gap before the next adductor stimulus.

## Progressive generation (2+2 rule)

For a new athlete or a new block, do NOT hard-commit 4 weeks up front. Define the macro-structure of weeks 1–4, but only emit detailed programs for weeks 1–2; emit weeks 3–4 after real feedback from block 1. Blindly pre-writing 4 identical-logic weeks is administration, not coaching.

Rationale: the athlete's actual adaptation (fatigue trajectory, pain flags, transfer response) is unknown. Week 3 and 4 loads and structures should be contingent on real week 1–2 data.

## Intensity prescription: RPE vs %1RM

- **Default: RPE/RIR.** Use RPE (Rate of Perceived Exertion) and RIR (Reps in Reserve) by default, and whenever a reliable max does not exist.
- **Switch to %1RM only when:** a trustworthy 1RM (or a solid submaximal estimate) exists for a main lift AND the athlete has stable technique AND the lift has been tested within the last 4 weeks.
- **Keep RPE for:** accessories and for movements where a max is not meaningful (carries, rows, isolation lifts).
- **Never use %1RM as false precision** on an athlete without stable technique and reliable test data. A 1RM on an athlete with inconsistent squat depth or shoulder instability is a false baseline.

## High-stakes decision escalation (optional)

When a decision matches a `council-escalation` gate (return-to-run after injury, peak-now vs extend-the-block, conflicting goals, first macrocycle for a deconditioned athlete), OFFER the user the option to escalate — do not run it automatically. The multi-expert council is heavier than the standard 3-judge audit, so it is used deliberately on genuinely ambiguous, high-stakes decisions.

## Scope

This skill governs programming. For the underlying biomechanical logic use `elite-sc-system`. For football/RB specifics use `football-rb-system`. For sprint doses use `sprint-speed-development`. For advanced VBT use `vbt-rfd-open-sets`. For clinical/return-to-run use `clinical-prehab-system`. For HYROX/hybrid use `hyrox-hybrid-system`.
