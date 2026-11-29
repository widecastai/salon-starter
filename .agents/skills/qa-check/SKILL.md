---
name: qa-check
description: Check that a change really works before it is saved - run the automatic tests, then the learner's own 3 "it works" checks and 3 "try to break it" checks. Use when the learner asks "does it work?", "test it", "check my change", or before $ship.
---

# qa-check

## Step 1: the learner's 6 checks
Look in `SPEC*.md` for the learner's checks. If they are not there, ask for them in ONE message:
```
Write your 6 checks (short is fine):
Works 1: …   Works 2: …   Works 3: …        (what a customer or the owner does, and what they should see)
Break 1: …   Break 2: …   Break 3: …        (something wrong someone could do, and what should happen)
Ideas for "break": an empty name, a time already taken, a date in the past, a very long text.
```
Never make up the checks yourself. If the learner gives fewer than 6, run the ones you have and say how
many are missing.

## Step 2: automatic tests
Run `npx -y pnpm@9 test` (if packages are missing, run `npx -y pnpm@9 install` first). Report
`<pass> passed, <fail> failed`. If one fails: show its name and the one line that failed, explain in plain
words, and propose a fix of the CODE. Never change, skip or delete a test to make it pass.

## Step 3: turn the learner's checks into tests where you can
For each check that the server can answer (for example "a time already taken is refused"), add a test in
the right `*.test.ts` file (`src/server/appointments.test.ts` shows how to call the app), run it, and report
it. Say which checks became tests. Do not change app code in this skill unless the learner says yes to a fix.

## Step 4: checks only the learner can do
For checks that need eyes on a phone (looks, scrolling, the booking showing in the calendar), give the
learner a short numbered list to try on their phone, then ask them to answer `PASS` or what they saw.
Never mark these PASS yourself.

## Report
`# · check · how (test / phone) · PASS / NOT YET · what happened`, then one line:
`Ready to save` (all pass) or `Not yet: <numbers>` and the smallest next step.
