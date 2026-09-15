**Prerequisites**: [Configuration: Users](Configuration%3A-Users), [Configuration: Chores](Configuration%3A-Chores)
**Scope**: Configure recurring mission-style badges

> [!NOTE]
> In kid-facing dashboard wording, these may be presented as **Quest Badges** or simply **Quests**. In Home Assistant configuration screens, the setup flow still uses **Periodic Badge** and **Daily Badge** terminology.

---

## Overview

Periodic badges track goals over a period you define.

They can run in three modes: open-ended, one-time, or recurring.

Use them when you want:

- Weekly/monthly mission targets
- Consistency goals (days/streak patterns)
- Optional penalties for missed targets
- Scope-limited tracking via selected chores

> [!TIP]
> Daily badges and special occasion badges are a special short-cycle variant of periodic behavior. In dashboard language, this badge family works well as **Quest Badges**.

---

## Create or manage periodic badges

1. Go to **Settings** → **Devices & Services** → **ChoreOps** → **Configure**
2. Select **Manage Badge**
3. Choose **Add Periodic Badge** or **Add Daily Badge**
4. Configure fields and save

---

## Field guide

### Basic fields

| Field           | Required | Notes                      |
| --------------- | -------- | -------------------------- |
| **Badge Name**  | Yes      | Unique display name        |
| **Description** | No       | Optional context           |
| **Labels**      | No       | Optional organization tags |
| **Icon**        | No       | Material Design icon       |

### Target fields

| Field               | Required | Notes                      |
| ------------------- | -------- | -------------------------- |
| **Target Type**     | Yes      | Defines what is measured   |
| **Threshold Value** | Yes      | Required value for success |

Common target families:

- Points-based
- Count-based
- Days-based
- Streak-based

> [!NOTE]
> Available **Target Type** options depend on your badge setup:
>
> - Daily badges exclude streak target types.
> - If tracked chores are available but left blank, all chores assigned to that profile are in scope.
> - Due-only and no-overdue variants are strict modes and should be used intentionally.

### Tracked chores (optional)

Use selected chores when only specific chores should count toward badge progress.

- Leave blank to include all relevant chores
- Use filters to avoid cross-impact from unrelated chores
- No-overdue and due-only target variants are most useful when this scope is explicit

### Assignment

| Field           | Required | Notes                    |
| --------------- | -------- | ------------------------ |
| **Assigned To** | Yes      | Select eligible profiles |

> [!NOTE]
> Some UI labels and runtime keys may still use legacy terms such as `assigned_kids`. Keep literal key names intact when you reference schema/UI contracts.

### Awards and penalties

You can configure award items on success and optional penalties on failure.

- Points
- Rewards
- Bonuses
- Penalties

---

## Reset schedule

Periodic badges use a configurable schedule window:

- Frequency (daily/weekly/monthly/etc.)
- Optional custom interval fields
- Optional start/end date boundaries

Daily badges use a simplified reset model and typically do not expose full schedule fields.

### Behavior modes (important)

| Mode                 | How to configure                                      | What happens                                                       |
| -------------------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| **Open-ended**       | Frequency = **None** (and/or no end date)             | Progress continues without automatic cycle rollover                |
| **One-time window**  | Set a date window but no valid recurring interval     | Badge evaluates in that window and does not auto-start a new cycle |
| **Recurring cycles** | Use a recurring frequency with a valid cycle boundary | When the cycle ends, counters reset and a new cycle begins         |

> [!TIP]
> For periodic custom schedules, a practical recurring setup is: end date + custom interval + interval unit.

> [!WARNING]
> If you expect automatic resets, make sure your configuration actually defines a repeatable next cycle. End date alone does not guarantee rollover.

### Cycle alignment (Weekly vs Week-End)

Reset frequencies fall into two families:

- **Rolling cycles** count forward from the cycle start date, so cycles keep the
  same weekday you created the badge on.
- **Calendar-aligned cycles** end on a fixed calendar boundary, so resets always
  land on the weekend, month end, quarter end or year end.

| Frequency       | Cycle boundary                                    | Created Wed 9 Sep, ends |
| --------------- | ------------------------------------------------- | ----------------------- |
| **Daily**       | Single day                                        | 9 Sep                   |
| **Weekly**      | Rolling, +7 days from start                       | 16 Sep                  |
| **Biweekly**    | Rolling, +14 days from start                      | 23 Sep                  |
| **Monthly**     | Rolling, same day next month                      | 9 Oct                   |
| **Week-End**    | Calendar aligned, Sunday 23:59                    | 13 Sep                  |
| **Month-End**   | Calendar aligned, last day of month               | 30 Sep                  |
| **Quarter-End** | Calendar aligned, last day of Mar/Jun/Sep/Dec     | 30 Sep                  |
| **Year-End**    | Calendar aligned, last day of December            | 31 Dec                  |

**Weekly is not the same as Week-End.** Weekly gives every assignee a full seven
days from when the badge cycle starts. Week-End aligns the reset to the end of
the calendar week so it always lands on a Sunday. Choose **Week-End** when you
want "reset at the end of this week".

> [!NOTE]
> Calendar-aligned cycles end at the next calendar boundary. A Week-End badge
> created on a Sunday therefore has a cycle ending that same day.

### Streak and days semantics

Streak and Days targets count **consecutive eligible occurrences**, not calendar
days. A chore counts only on days it is actually owed by that profile, so a chore
that is not due today cannot count against the day.

| Term                  | Meaning                                                                        |
| --------------------- | ------------------------------------------------------------------------------ |
| **Eligible day**      | At least one tracked chore is owed. It can advance the streak.                  |
| **Neutral day**       | Nothing tracked is owed. The streak holds — it neither advances nor breaks.     |
| **Missed occurrence** | A scheduled occurrence passed without completion. The streak breaks.            |

Worked example — a Mon/Wed/Fri chore, never missed:

| Day | State   | Streak |
| --- | ------- | ------ |
| Mon | Done    | 1      |
| Tue | Not due | 1      |
| Wed | Done    | 2      |
| Thu | Not due | 2      |
| Fri | Done    | 3      |

A missed occurrence breaks the streak on the **following** day, because on the
missed day itself the occurrence has not yet passed.

> [!IMPORTANT]
> A neutral stretch has **no maximum length**. A monthly chore's streak can span
> many weeks without breaking, because only the occurrences themselves are
> counted. "7 in a row" on a monthly chore therefore takes seven months.

> [!NOTE]
> **Due-only and non-due options now behave the same way.** Once "selected chores"
> means "selected chores that are due today", the `Selected Chores` and
> `Selected Due Chores` spellings produce identical results. Both are kept so
> existing badges continue to work and you can pick either.

Two exceptions worth knowing, because either can look like a bug:

- **`Days Minimum 3/5/7 Chores`** options count completed chores **regardless of
  due date**. They are an absolute count, not a ratio, so they are unchanged by
  the due-date scoping described above. A non-due chore is an impossible obstacle
  to a percentage but extra credit to a count.
- **A selected chore with no schedule at all** (one-time, no due date) counts on
  **every** day and is treated as if it were **daily**. Complete it every day and
  the streak builds; skip a day and it breaks. The system has to infer an intent,
  and daily is the only sensible reading — "streak" already means consecutive days.

> [!TIP]
> Streak and Days badges now respect each chore's schedule, so a chore that is not
> due today no longer counts against the badge. They will behave correctly with
> weekly, biweekly or monthly chores. In practice, though, these badges are
> easiest to reason about — and most predictable for the user — when the selected
> chores are **daily recurring**. A streak over a monthly chore, for example,
> advances only once a month, so "7 in a row" takes seven months. If you want a
> badge that recognises steady effort on a less frequent chore, prefer a
> count-based or points-based target, or scope the badge to the daily chores.
> **This matters most for occasional chores** like "clean the garage": because an
> unscheduled chore counts as daily, a streak badge over it will reset often. Use
> a count-based target for those instead.

> [!NOTE]
> **Upgrading:** in-progress streak and days counts are **not** converted. Counts
> already accumulated under the old calendar-day rules are left as they are and
> self-correct from the next day that advances. Badges already earned stay earned.
> Because a chore that is not due no longer counts against the day, some badges
> may advance more readily than before — this is the intended fix.

### Repairing a broken streak

Sometimes a streak breaks for a reason that has nothing to do with effort — illness,
travel, a family event. `choreops.repair_badge_streak` puts it back without editing
storage by hand.

```yaml
service: choreops.repair_badge_streak
data:
  user_name: Jack
  badge_name: Wildfire Bronze
  reason: "Home sick Monday"
  approver_name: John
```

The badge carries on from where it left off: the next day the chores are done, the
streak advances rather than restarting.

**How the restore value is chosen**

- **Omit `badge_streak_count`** and the highest value from the **last 5 days** is
  used — normally the streak you had before the break. This is the usual choice.
- **Include `badge_streak_count`** to set a specific value instead. No maximum is
  enforced: an admin may set any value, including a value higher than the streak
  ever reached, or repair a streak that is still running.

**Things worth knowing**

- **It needs an admin.** The service is management-authorised, like manual points
  adjustments.
- **Only the last 5 days are retained.** A break older than that has nothing to
  restore from, and the service says so rather than guessing. Streak history also
  only starts building from the release that added it, so breaks from before then
  cannot be restored.
- **Straight after a cycle reset, check the dates.** A cycle ending resets the streak
  on purpose, but the retained history still holds the previous cycle's values. An
  automatic repair in that window restores the *previous* cycle's best, which is
  probably not what you want. The response includes the retained dates; review them,
  or pass an explicit count.
- **Only Streak targets can be repaired.** Days targets add up the days that qualify,
  so a missed day reduces nothing and there is nothing to restore.
- **"No Overdue" badges cannot be repaired.** Those reset the whole cycle on any slip,
  by design — that is what the option is for. A repaired value would be reset again on
  the next evaluation, so the service refuses rather than appearing to succeed. If you
  want a streak that can be repaired, use a Streak target **without** the No Overdue
  option.
- **Badges only.** Chore streaks and achievement streaks are separate values and are
  not changed by this service.
- **Restoring above the badge's threshold re-awards it** on the next evaluation —
  expected, not a bug.
- **Every repair is logged** with the reason and who authorised it, and fires a
  `choreops_badge_streak_repaired` event so you can build your own rules.

**Checking what was retained**

The badge progress sensor exposes a `streak_history` attribute: a map of date to
streak count for the retained days. After a break the pre-break value is still
visible there, which is the number a repair would restore. Note this is more useful
than the sensor's own state, which is a percentage capped at 100% and so cannot show
a long streak.

**Building "earn back your streak"**

The event carries `user_id`, `user_name`, `badge_id`, `badge_name`, `restored_count`,
`source` (`history` or `manual`), `reason` and `approver_name`. A common pattern is to
fire the repair only once a bonus chore has been done the next day, mirroring how
language-learning apps let you re-earn a streak.

> [!TIP]
> If you know a child will be away, **pausing their chores in advance** is usually
> simpler than repairing afterwards — a day with nothing owed is neutral, so the
> streak holds on its own.

### Changing the frequency

Editing a badge keeps the previously stored start and end dates, because those
dates anchor the cycle window. Selecting a different frequency alone does not
recalculate them. To move the cycle to the new frequency, clear the end date
(and start date) while editing, then save.

---

## Practical patterns

### Habit mission

- Target: days/streak type
- Schedule: weekly
- Penalty: none or light

### Accountability contract

- Target: strict no-overdue variant
- Schedule: weekly or monthly
- Penalty: proportional and recoverable

### Focused skill mission

- Tracked chores: selected subset only
- Target: count or points from those chores
- Schedule: short, repeatable windows

---

## Troubleshooting

### Mission not progressing

- Verify assigned profile is included
- Verify selected target type matches expected behavior
- Check tracked chores filter is not over-restrictive
- Confirm the badge is in the expected behavior mode (open-ended, one-time, recurring)

### Mission fails unexpectedly

- Check if target type is a strict no-overdue variant
- Verify overdue behavior on tracked chores
- Confirm schedule window boundaries
- For one-time windows, verify the current date is still inside the configured window
- Remember that a **missed occurrence breaks the streak on the following day**, not on the day it was missed
- If a chore with no due date is in scope, remember it is treated as **daily**, so leaving it undone for a day breaks the streak
- If a streak was lost with no obvious missed day, the chore's scheduling data may be unreadable. A streak is never silently preserved over bad data, so please report it — the lost streak is a symptom rather than the problem

### Daily target feels impossible

- For daily + day-count style targets, keep threshold realistic for a one-day cycle

### Badge did not reset after end date

- Confirm frequency is not **None**
- For custom schedules, confirm interval and interval unit are both set
- Verify the badge has a valid cycle boundary to advance into
- If you recently changed the frequency, check the stored end date: changing the
  frequency keeps the old start and end dates, so clear them to recalculate
- Check the cycle alignment above to confirm the reset lands when you expect

### Streak repair refused

- If it says the badge "does not track a consecutive streak", the target type is not a
  Streak variant. Days-type badges add up qualifying days, so a missed day reduces
  nothing and there is no streak to restore.
- If it says the badge "is a no-overdue badge", the target type has the No Overdue
  option. Those reset their whole cycle on any slip by design, so a repair would be
  undone on the next evaluation. Switch to a Streak target without that option if you
  want repairability.
- If it says there is "nothing to restore from", either the break is older than the
  5 retained days, or the streak broke before the history feature existed. Pass
  `badge_streak_count` explicitly to set a value regardless.

---

## Related docs

- [Configuration: Cumulative Badges (Rank badges)](Configuration%3A-Badges-Cumulative)
- [Configuration: Badges overview](Configuration%3A-Badges-Overview)
- [Advanced: Periodic Badges (Quest badges)](Advanced%3A-Badges-Periodic)
- [Technical: Badges](Technical%3A-Badges)

---

**Last Updated**: September 2026 (streak repair service; badge streak history)
