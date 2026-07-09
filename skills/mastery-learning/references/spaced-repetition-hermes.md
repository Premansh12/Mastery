# Spaced Review via Hermes Cron (optional add-on)

Only follow this file if the user has explicitly confirmed they want spaced review set up. Never build any part of this speculatively.

## Why Hermes, and what it doesn't give you for free

Hermes Agent (Nous Research) is a self-hosted agent framework with a real, unattended cron scheduler and native delivery to platforms like Telegram/Discord — meaning it can push a review question to the person's phone on schedule, not just wait for them to reopen this chat. What it does *not* ship is a spaced-repetition algorithm — cron is the trigger, not the scheduling math. That has to be built as part of this setup: a small, self-owned interval calculation, not a borrowed app.

## What gets created, on confirmation only

```
review-state/<sub-topic-slug>.json   — one file per sub-topic, one entry per concept
scripts/review_check.py              — reads due concepts, called by the cron job
```

### State file shape (one entry per concept, keyed by the `concept` label used in that lesson's quiz)

```json
{
  "control loop basics": {
    "last_reviewed": "2026-07-09",
    "interval_days": 1,
    "ease": 2.3,
    "streak": 0
  }
}
```

### Interval logic (simple, self-owned — not FSRS, not SM-2 verbatim, close enough to both)

- New concept starts at `interval_days: 1`.
- On a correct review: `interval_days = round(interval_days * ease)`, `streak += 1`, and if `streak` is a multiple of 3, nudge `ease` up by 0.1 (cap around 2.8).
- On an incorrect review: reset `interval_days: 1`, `streak: 0`, and drop `ease` by 0.2 (floor around 1.3).
- `last_reviewed` updates to the date of the review regardless of correctness.
- A concept is "due" when `today >= last_reviewed + interval_days`.

This is intentionally simple. It will drift from an optimal schedule over long horizons — that's the honest tradeoff of not using a mature algorithm like FSRS. Acceptable for a self-owned, dependency-free setup; revisit if review quality noticeably degrades over months of use.

## The cron job

1. Hermes cron fires once daily (time of day: ask the user, don't assume).
2. It loads this file's context plus the relevant `review-state/*.json` files.
3. `scripts/review_check.py` returns the list of due concepts across all sub-topics.
4. For each due concept, the agent turn generates one fresh retrieval question (not reused verbatim from the original quiz — a new phrasing or angle tests recall, not recognition).
5. Delivers it via whatever channel the user's Hermes gateway is configured for.
6. On the person's reply, grades it, updates the relevant state file entry per the interval logic above.
7. If nothing is due, the job should do nothing visible — don't send an empty "nothing due today" ping unless the user asks for that confirmation.

## Setup checklist to run through with the user before writing any files

- Confirm Hermes is already running somewhere (VPS, etc.) and reachable — this skill doesn't stand up Hermes itself.
- Confirm which delivery channel to use.
- Confirm what time of day reviews should fire.
- Confirm which sub-topics/concepts should be included (default: everything taught so far, unless told otherwise).
