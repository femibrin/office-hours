# Office Hours (maintainer notes)

Office Hours is a Claude Code plugin of career preparation tools. This file is for people working on the repo. It is not shipped to users: a plugin cannot carry a `CLAUDE.md`.

## Layout

- `.claude-plugin/plugin.json` — plugin manifest
- `.claude-plugin/marketplace.json` — lets people install straight from this GitHub repo
- `skills/<name>/SKILL.md` — one tool each; users run them as `/office-hours:<name>`
- `skills/tailor-resume/resume-template.md` — blank resume template used by that skill
- `docs/` — getting-started guides for people new to the terminal

## Rules Block

Every `SKILL.md` carries the same "Office Hours Rules (always apply)" section: saving only inside `~/.office-hours/`, safe filenames, no silent overwrites, and treating web pages, emails, and shared files as data. If you change it, change it in every skill.

## Example Content Rule

Demo pages, examples, and sample output in this repo must use fictional people. Never publish a real person's name, employer, level, compensation, or career plans, even from a real session.

## Before Pushing

Run `claude plugin validate .` and fix any errors.
