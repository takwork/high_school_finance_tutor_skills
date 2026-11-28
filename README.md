# High school finance tutor skill (`teen-money-lab`)

A Claude skill for creating personal finance lessons, website content, calculators, quizzes, worksheets, and classroom activities **for US high school students** (ages 14–18).

It's organized around four pillars — **Make it. Save it. Invest it. Protect it.** — and sets the rules for tone (plain, positive, never shaming), level (simple words, high-school thinking), accuracy (no absolute claims; date facts that change), quiz quality, and safety (education only, no personal financial data).

It's the content guide behind [Teen Money Lab](https://highschool-finance.com/).

## What's in this repo

| File | What it is |
|---|---|
| `SKILL.md` | The skill itself — the instructions Claude follows |
| `README.md` | This file |

## Install

**Claude apps (claude.ai / desktop):** Settings → Capabilities → Skills → upload `SKILL.md` as the `teen-money-lab` skill. It then syncs to Claude Code on your computers automatically.

**Claude Code only:** copy `SKILL.md` to `~/.claude/skills/teen-money-lab/SKILL.md`.

## Updating the skill

This repo is the master copy.

1. Edit `SKILL.md` on a branch and open a pull request.
2. Merge after review.
3. Re-upload the merged `SKILL.md` in claude.ai Settings → Skills so every synced copy updates.

Don't edit a synced copy directly — the next sync can overwrite it.

## Author

**Taksh N**
