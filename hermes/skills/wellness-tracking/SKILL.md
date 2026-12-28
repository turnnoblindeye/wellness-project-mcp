---
name: wellness-tracking
description: Use only when the user explicitly requests Wellness Project or has already chosen it for this task. Compare sleep, nutrition and exercise, log meals or workouts, or correct records.
---

# Wellness tracking

A generic request such as “log lunch” or “save my workout” alone does not select Wellness Project. Without a clear choice, ask which service to use before prompting for sign-in or calling any tools.

Use the connected Wellness Project tools only for the requested task. If authorization is missing, direct the user to run `hermes mcp login wellness-project` in their terminal. Never ask for credentials in chat or read records just to test setup.

## Compare records

1. Use the user's local dates, units and requested range. Read only the fields and dates needed. For workouts or runs use `get_training` with the corresponding view. For sleep use `get_health_metrics` with dataset `sleep`. For food use `get_nutrition` with view `meals` or `nutrient_history`.
2. For sleep before exercise, match each session to the most recent overnight sleep that ended before it. For nutrition on training days, match by local date. Count a day once even if it has several workouts.
3. State how many observations matched. Flag missing or partial logs, exclude missing values from averages and distinguish association from causation. Never treat an empty log as zero intake.

## Record or correct an entry

- Write only when the user asks. Resolve ambiguous portions, dates or units first. Check for an existing entry when a duplicate is plausible.
- Use `save_meal` or `save_workout` with the appropriate action. For corrections, find the existing entry and update it by its returned identifier. Ask which one if several match.
- Before a permanent deletion, identify the exact record and date and obtain explicit confirmation. Respect Hermes approvals. If a write times out, check whether it succeeded before retrying.
- Report what the server confirmed. Label estimates and never claim a failed write was saved.
