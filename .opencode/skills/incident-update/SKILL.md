---
name: incident-update
description: Write a critical-issue (P0 incident) update - what is broken, who is affected, current status, owner, next update time, and the resolution. Use when something is broken in production and stakeholders need to know.
---

# Incident update

In an incident, people need the same few facts, again and again, on a schedule.

## Template (first message)

- **Subject:** [P0/P1] [what is broken] · [Investigating / Fix in progress / Resolved]
- **Impact:** who is affected and how many, in plain words.
- **Since:** when it started.
- **Status:** what we know, what we're doing now.
- **Owner:** one name.
- **Next update:** an exact time (e.g. "by 3:30 pm IST"), even if there's no news.
- **What to tell customers:** one line support can paste.

## Follow-ups

Same subject line with the new status. Only what changed. Always a next update time.

## Resolution message

What happened (one line), when it was fixed, who was affected, what we'll do so it doesn't happen again, and when the full review will be shared.

## Rules

- Facts only. Say "we don't know yet" rather than guess.
- No blame in the thread.
- Never invent numbers or times; mark unknowns **[need: ...]**.
- Short: a reader on a phone should get it in 15 seconds.
