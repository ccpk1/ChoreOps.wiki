# FAQ: Pause vs Shift

## Why are pause and shift two separate things?

**Pause** is a *state overlay* on one user: chores show **Paused**, no overdue/missed penalties accumulate, and rotation advances past that user. It changes nothing about schedules.

**Shift** is a *schedule mutation*: it rewrites due dates. For shared and rotation chores those dates belong to everyone, so shifting affects people who were never paused.

Fusing them would force the system to guess at pause time (which dates? until when? what about siblings?). Keeping them separate lets you combine them deliberately instead — including remembering your choice for the resume.

## Which should I use?

| Situation | Do this |
|---|---|
| Away, schedule untouched, just suppress penalties | **Pause** (+ **Pause Until**) → plain **Resume** |
| Away, missed dates should be skipped on return | **Pause** with an **Unpause Action** — remembered and applied at the next manual or automatic resume |
| Away, and siblings/shared dates must not go overdue while you're gone | **Push** buttons first (`reschedule_chores_after`), then **Pause** |
| Schedule drifted, nobody absent | **Push** buttons alone — no pause needed |
| Resume now but skip the remembered action | Resume with `unpause_action: unpause` (service call) |

## Worked example: pause until Sunday 18:00 with "Shift missed dates – all chores"

1. **Friday** — the pause call stores the return time (UTC) and the remembered action. Nothing shifts yet.
2. **Sat–Sun** — dates stay exactly as they were; no penalties accrue.
3. **Sunday ~18:00** (within one update cycle) — chores resume, missed dates shift forward atomically with the unpause, *then* the scan runs: no overdue states, no notifications for the paused window.
4. **Early resume Sunday 14:00?** The remembered action still applies — the shift boundary is the actual resume moment.

## Cancelling a remembered action

- **Re-run the pause with the fields omitted** → clears both the return time and the action
- **Resume with `unpause_action: unpause`** → skips the shift for that resume (and clears it)

## Seeing what is remembered

The dashboard helper sensor exposes it alongside the paused state:

```jinja
{{ state_attr('sensor.<your_helper>', 'chores_paused_unpause_action') }}
{{ state_attr('sensor.<your_helper>', 'chores_paused_until') }}
```

## From the dashboard

The admin **All Chores** card's PAUSE CONTROLS section includes three one-tap combo buttons — **Pause Until + Shift Independent / Shift Indep & Primary / Shift All (incl. shared)**. They take the card's picked date and remember the matching shift, which is applied automatically at the resume. Plain **Pause Until…** remembers nothing (no shift on resume).

## Fine print

- **Monthly and longer recurrences are never shifted** (long-recurrence guard) — their dates stay put regardless of the action.
- A **plain resume keeps dates as they are** — missed dates may show as overdue. That is intentional: shifting is always an explicit choice.
- Auto-resume happens at the configured date/time (checked every few minutes; the nightly pass is a safety net).