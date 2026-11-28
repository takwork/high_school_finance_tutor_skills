# Personal finance educator skill (`personal-finance-educator`)

A Claude skill for creating **educational** personal finance content — lessons, courses, explainers, web pages, calculators, quizzes, worksheets, and classroom activities — for any audience, with dedicated rules for **US high school students** (ages 14–18).

It's organized around four pillars — **Make it. Save it. Invest it. Protect it.** — and is the content guide behind [Teen Money Lab](https://highschool-finance.com/). It is not for giving anyone personal financial advice.

## How it's organized

| File | When Claude uses it |
|---|---|
| `SKILL.md` | Always. The general knowledge base, accuracy rules, content formats, and safety rules for any audience. |
| `audiences/high-school.md` | When the learners are high school students. Level (simple words, high-school thinking), tone, under-18 realities (custodial accounts, authorized-user credit, work rules), teen topics, and privacy for minors. |
| `formats/quiz.md` | When writing quizzes or check questions. Four believable options, shuffled order, no give-away answers, working shown. |

Safety rules live in `SKILL.md` so they always apply, even if a side file isn't read. New audiences (college students, parents) can be added as more files in `audiences/`.

## Install

**Claude apps (claude.ai / desktop):** Settings → Capabilities → Skills → upload this folder (or a zip of it) as the `personal-finance-educator` skill. It syncs to Claude Code on your computers automatically.

**Claude Code only:** copy the folder to `~/.claude/skills/personal-finance-educator/`.

If you used the older `teen-money-lab` skill, remove it so the two don't compete.

## Updating the skill

This repo is the master copy.

1. Edit on a branch and open a pull request.
2. Merge after review.
3. Re-upload in claude.ai Settings → Skills so every synced copy updates.

Don't edit a synced copy directly — the next sync can overwrite it.

## Author

**Taksh N**
