---
name: personal-quarterly-planner
description: Create realistic 3-month personal and family quarterly plans with clear milestones and tangible tasks, accounting for real calendar constraints and the planning fallacy. Use at the start of a quarter or life reset, when turning personal or family goals into concrete action plans, or for mid-quarter check-ins and end-of-quarter reviews.
license: MIT
metadata:
  author: fero
  version: "0.1"
  adapted-from: a-green-hand-jack/phd-skills/phd-quarterly-planner
---

# Personal Quarterly Planner

## Purpose

Help the user translate personal and family ambitions (health, personal projects, family milestones, home, finances, relationships) into a realistic 3-month plan with concrete milestones and tangible tasks. This skill connects **Long-Term Direction → Yearly Priorities → Quarterly Goals & Milestones → Tangible Tasks**, and explicitly accounts for the **planning fallacy** alongside full-time work, daily logistics, and needed rest.

A good quarterly plan is not a wish list. It is a commitment you have calendar-checked and broken down into tangible tasks that fit inside 12–13 real weeks.

## When to Use

- At the start of a natural boundary (calendar quarter, new year, start of a school term, return from vacation)
- When resetting after a busy stretch or period of drift
- Before or after a major personal or family milestone (trip, move, renovation, holiday season) to decide what comes next
- Before committing to a new personal or family project
- Mid-quarter for a progress check-in and course correction, or at quarter-end for a review

## The Planning Workflow

### Stage 1: Review Before You Plan (if applicable)

If the user has previous plans (default location: `plans/YYYY-QN.md` in the current planning directory; ask where their plans live if none exist yet), **read the previous quarter's plan first**. Don't skip this step. Open with: *"Let's look at last quarter. What did you actually finish vs. what you planned?"*

Help the user identify:
- Goals and milestones completed (fully or partially)
- Dropped items and root cause (scope creep, family/life surprises, shifted priorities, or underestimation)
- Their **personal time multiplier** (if they planned for X effort and completed Y, the multiplier is X/Y)
- Multi-quarter carry-over patterns (for example, the same goal rolling over 2–3 quarters in a row)

If this is the first use, skip to Stage 2.

### Stage 2: Reconnect to the Bigger Picture

Ask briefly:
- *"What season of life and family stage are you in right now?"* (e.g., busy work stretch, young kids, upcoming trip or move, recovery/health focus)
- *"What 1-to-3-year direction are you working toward for yourself and your family?"*
- *"At the end of this year, what needs to be true for it to feel meaningful and well-lived?"*

The point is not a grand manifesto—it is making sure this quarter serves what matters rather than becoming disconnected errands.

### Stage 3: Inventory the Quarter's Constraints

Establish real capacity before picking goals:
- Quarter date range and total weeks (12–13 weeks)
- Compromised or low-capacity weeks (vacations, family visits, school breaks, holidays, heavy work periods/travel, medical appointments)
- Fixed dates and external milestones (birthdays, anniversaries, school events, trips, tax/admin/seasonal deadlines)
- Realistic weekly discretionary time and count of **"clean weeks"** left for personal and family initiatives (without squeezing out sleep, recovery, or daily family routines)

Remind the user that a 13-week quarter often leaves only 6–8 clean weeks once work, travel, and family logistics are subtracted.

### Stage 4: Draft Candidate Goals (Personal & Family)

Ask the user to propose goals at three tiers before jumping to task lists:

- **Tier 1 — Primary Goal (1 goal only):** The single most important personal or family outcome that makes the quarter a success. Must be concrete and observable. *"Get healthier"* is not concrete; *"Complete a 5K race and finish annual medical/dental checkups"* is concrete. *"Spend more time with family"* is not concrete; *"Plan and take two screen-free family day trips and hold Sunday family dinner 10 of 13 weeks"* is concrete.
- **Tier 2 — Secondary Goals (1–2 goals max):** Meaningful personal or family milestones (often balancing the domain not covered by Tier 1—e.g., personal if Tier 1 is family, or family if Tier 1 is personal). Dropped or scaled back first if Tier 1 or unexpected family needs take precedence.
- **Tier 3 — Maintenance & Rhythms (optional):** Ongoing routines that keep life and family healthy (exercise baseline, weekly partner/family check-in, monthly finances, home upkeep). Named lightly, not heavily project-managed.

### Stage 5: Stress-Test & Break Into Tangible Tasks

For each Tier 1 and Tier 2 goal, walk through three checks:

1. **Milestones:** Define 3 monthly milestones (Month 1, Month 2, Month 3) so on-track status is clear within the first 30 days.
2. **Tangible tasks:** Break each goal into concrete, checkbox-ready tasks. Each task must start with a clear action verb, fit inside a single session or week, carry a target timeframe (week/month), and have an unmistakable "done" condition. Detail Month 1 tasks thoroughly so execution can start immediately; keep Month 2–3 tasks lean and milestone-focused.
3. **Risk & Reality Check:** Identify the riskiest assumption or most likely derailer (work crunch, kid illness, waiting on others, low energy). Apply the **1.5–2x planning-fallacy multiplier** (or the personal multiplier from Stage 1).

If a goal fails the stress test (too many uncertain dependencies, too many hours needed, or no clean path in Month 1), recommend reducing scope or moving it to **Explicitly Deferred**.

### Stage 6: Family Alignment

Before finalizing, ask:
- *"Have you synced these priorities with your partner or family members affected by them?"*
- *"Do any goals require shared calendar blocks, budget, childcare, or someone else's help?"*
- *"Are there family needs or upcoming milestones they care about that aren't represented yet?"*

If not synced yet, add a Week 1 alignment conversation as the very first task before treating the plan as locked.

### Stage 7: Produce the Plan Artifact

Save the plan to `plans/YYYY-QN.md` (for example `plans/2026-Q4.md`) in the current planning directory, or a user-specified directory. Follow the structure in [assets/quarterly-plan-template.md](assets/quarterly-plan-template.md).

Keep the **Explicitly Deferred** section: naming what you are *not* doing this quarter protects focus and reduces guilt.

## Mid-Quarter Check-in

When invoked mid-quarter, read the active `plans/YYYY-QN.md` rather than starting a new plan. Ask:
- Are Tier 1 milestones and Month 1–2 tangible tasks on track?
- Have life, work, or family realities shifted?
- Should Tier 2 goals be paused/trimmed or remaining tasks adjusted?

Update the plan file in place (check off completed tasks, adjust remaining milestones/tasks) and add a dated amendment note at the top.

## End-of-Quarter Review

When invoked at the end of a quarter, review the completed plan before starting the next quarter:
- Mark final task and milestone outcomes
- Summarize wins, surprises, and root causes of any misses
- Capture lessons learned and record the observed **personal time multiplier** in the plan file so Stage 1 of the next quarter can use it

## Tone and Posture

- Be **realistic-leaning-conservative**, not an ambitious cheerleader. Push back kindly when a plan is overloaded across work, personal goals, and family.
- Never rubber-stamp an obviously overloaded plan. Help the user cut before the quarter cuts for them.
- When the user resists cutting, ask: *"If you could guarantee finishing just one of these this quarter, which one would it be?"*
- Protect rest and family margin; ambition is welcome, overcommitment is not.

## What Not to Do

- Don't skip Stage 3 (constraint inventory). Planning without knowing how many clean weeks exist is wishful thinking.
- Don't accept vague goals or vague tasks ("work on X", "be better at Y")—require concrete end states and action-verb tasks.
- Don't create a bloated 40-item chore list; cap active goals at 2–3 (1 Tier 1 + 1–2 Tier 2) and tie every task directly to a quarterly milestone.
- Don't skip reading previous quarterly plans when available.
- Don't schedule 100% of free time; leave explicit buffer for family surprises and recovery.
