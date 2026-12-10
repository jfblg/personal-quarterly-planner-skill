# Personal Quarterly Planner Skill

An [agentskills.io](https://agentskills.io/specification)-compliant coding agent skill for turning personal and family ambitions into realistic 3-month quarterly plans with concrete milestones and tangible tasks.

It guides the planning conversation through prior-quarter review, bigger-picture alignment, real calendar constraints ("clean weeks"), tiered goals, planning-fallacy stress testing, family alignment, mid-quarter check-ins, and end-of-quarter reviews.

## Installation

Install via [`skills`](https://skills.sh):

```bash
npx skills add jfblg/personal-quarterly-planner-skill --skill personal-quarterly-planner
```

To list available skills in this repository:

```bash
npx skills add jfblg/personal-quarterly-planner-skill --list
```

Directory page (indexed on `skills.sh` after initial CLI install telemetry):
- <https://www.skills.sh/jfblg/personal-quarterly-planner-skill/personal-quarterly-planner>

## Repository Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── personal-quarterly-planner/
        ├── SKILL.md
        └── assets/
            └── quarterly-plan-template.md
```

## Usage & Privacy

By default, the skill saves plans to `plans/YYYY-QN.md` in your active planning workspace. Because this skill repository is public, keep your personal and family quarterly plans in a separate private folder or private repository (`plans/` is also listed in `.gitignore` as a safeguard).

## Credits & License

Adapted from [`a-green-hand-jack/phd-skills/phd-quarterly-planner`](https://www.skills.sh/a-green-hand-jack/phd-skills/phd-quarterly-planner) for personal goals, milestones, family planning, and tangible tasks.

Licensed under the [MIT License](LICENSE).
