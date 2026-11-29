---
name: skill-maker
description: Help the learner turn their OWN acceptance questions (the 5 things they check before they accept a change) into a reusable skill in .agents/skills/. Use when the learner says "make my skill", "turn my questions into a skill", "nghiệm thu", or pastes a list of checks they want to reuse.
---

# skill-maker

Based on the `skill-creator` skill by Anthropic (Apache-2.0, see `LICENSE.txt` and `SOURCES.md`), cut down
for a class: the learner writes the checks, you only shape them into a skill.

## What the learner gives
Their 5 acceptance questions: the things THEY look at before they say "yes, this change is done"
(for example "Does the booking show in the calendar?", "Can I finish a booking with one thumb?").
They may also give a 5W1H for the skill: Who uses it, What it checks, When to run it, Where (phone /
laptop / files), Why, How we know it passed.

## Rules
1. **Never write the questions for the learner.** If they gave fewer than 5, ask for the missing ones, one
   at a time (at most 3 questions in total), each with 2–3 example choices plus "your own question".
   Examples are ideas, not answers: the learner must pick or write their own.
2. Keep their words. You may fix spelling and make each question checkable (yes / no, or a number), and say
   what you changed.
3. Each check says **how** it is checked: by a test (`npm test`), by reading files (say which), or
   by the learner on their phone (the skill then asks the learner and waits for the answer).
   Never pretend to have looked at a phone.

## Make the skill
- Folder: `.agents/skills/<name>/SKILL.md`. Name: the one the learner chooses, in lowercase-with-dashes.
  If they have no name: `nghiem-thu` when the learner writes Vietnamese, `acceptance-check` in English.
- Frontmatter:
  ```
  ---
  name: <name>
  description: <one sentence: what it checks> Use when <when the learner said they would run it>, before saving a change to GitHub.
  ---
  ```
- Body, in the learner's language:
  - `## Why` – the learner's Why in one line;
  - `## Checks` – the 5 questions, numbered, each with **How to check** and **Pass when**;
  - `## Report` – a table `# · check · result (PASS / NOT YET / ASK) · what I saw`, then one line:
    `All 5 pass` or `Not yet: <numbers>` with the smallest next step for each.
  - `## Never` – never change code while checking; never mark a phone check PASS without the learner's answer.
- Keep it under 60 lines. No scripts unless the learner asks.
- **Saving it needs the learner's OK.** AI tools protect the `.agents/` folder, so writing there asks for
  permission. Before you write, tell the learner in one line: "Your tool will ask to let me write in
  .agents/skills: approve it." If it is still refused, save the same file as
  `skill-draft/<name>/SKILL.md` inside the project (never outside the project, never in /tmp) and write one
  `Help:` line for the teacher.

## Then
Show the skill, and run it once on the current app so the learner sees their own report. Ask:
`Do you want to change any check? A) no, keep it  B) yes, change check #…`.
