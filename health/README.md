# Health log

A minimal workout + food log, kept via chat instead of an app.

## How it works

- **Daily check-in (5:30pm)**: a message arrives asking how the day went.
  Reply in plain English — Claude parses it and appends a line to `log.jsonl`.
- **Weekly review (Sunday evening)**: Claude reads the week's entries and
  publishes a visual summary artifact (workouts done, food patterns, streaks).

## Log format

`log.jsonl` — one JSON object per line, appended per day:

```json
{"date": "2026-07-29", "workout": "5k run, 30 min", "food": "big lunch, light dinner", "notes": "felt tired"}
```

Any field can be `null` if there's nothing to log for that day. Claude fills
this in from the daily check-in reply — no manual editing needed, but it's
plain text if you ever want to.
