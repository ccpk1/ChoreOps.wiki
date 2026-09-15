**Prerequisites**: Completed [Quick Start Guide](Getting-Started%3A-Quick-Start)

> [!NOTE]
> This guide explains the standard Chore setup flow for most families. For advanced scheduling, turn-based rotation, and due-window claim controls, see [Chore Advanced Features](Advanced%3A-Chores).

---

## Overview

Use this page to configure Chores that are clear, fair, and easy to manage.

You will make four key decisions:

1. Who completes the Chore (`completion_criteria`)
2. When the Chore is due and repeats (`recurring_frequency`, `due_date`, days)
3. How approval boundaries behave (`approval_reset_type`, pending claim action)
4. What happens when a Chore is late (`overdue_handling_type`)

---

## Form Layout

The Add/Edit Chore form is organized into three sections.

### Definition

- Name
- Description
- Icon
- Points
- Assigned Users
- Completion Criteria

#### Points default source

- If you do not enter a custom points value, ChoreOps uses **Default Points per Chore** from [Configuration: Points](Configuration%3A-Points).
- The value must be a whole number greater than `0`.

### Schedule

- Frequency
- Due Date
- Applicable Days
- Due Window Offset
- Claim Lock Until Window
- Custom Interval fields (only when custom frequency is selected)

#### Frequency Options

- **Custom (define period below)** — Reschedules from the current due date. Best for chores completed on time.
- **Custom (Reschedule from completion date)** — Reschedules from when the chore was actually completed. Due date and time both shift to completion time.
- **Custom (Reschedule from completion - date only)** — Reschedules from the completion date but keeps the original scheduled time. Prevents time drift when chores are completed late (e.g., due at noon, completed at 4pm → next due stays at noon, not 4pm).

### Advanced Configurations

- Approval Reset Type
- Pending Claim Action
- Auto Approve
- Overdue Handling
- Due Reminder Offset
- Notifications — choose which chore events alert you (claim, approval, disapproval, due window, reminder, overdue)
- Show on Calendar
- Labels

---

## Completion Criteria

Choose how completion is tracked.

### Independent

Each assigned assignee gets an independent instance of the chore.

- Separate claim/approval state per assignee
- Separate due/schedule behavior per assignee when per-assignee helper fields are used
- Best for personal routines

### Primary & Standby

One designated primary with standby assignees.

- The first user in the assigned list is always the primary (permanent turn-holder)
- Other assigned users see **Standby** state and cannot claim by default
- `standby_claim_mode` controls when standbys can claim:
  - **Anytime** — claim immediately
  - **On Overdue** — claim after due date passes
  - **Manual Only** — admin must use `set_rotation_turn`
- After completion, the turn resets to the primary
- `allow_steal` is incompatible and will be rejected
- Single assignee is allowed (chore operates without standbys)
- `open_rotation_cycle` temporarily lets any assigned user (primary or standby) claim for one turn without changing turn ownership
- `set_rotation_turn` assigns a specific standby as the active turn-holder, making them responsible for that cycle (overdue stats, penalties apply)

### Shared (All)

All assigned assignees are expected to complete within the cycle.

- Group progress can show partial completion states
- Best for teamwork Chores

### Shared (First)

One assignee completes for the group.

- First successful claimer/completer wins the cycle
- Other assigned assignees are blocked for that cycle
- Best for “one person handles it” Chores

### Rotation Simple

Strict turn order for assigned assignees.

- Only the current turn-holder can claim before overdue (unless cycle override is used)
- Turn advances in list order from whoever completed the chore

### Rotation Simple (Advance From Current Turn Holder)

Strict turn order, anchored on the turn holder rather than the completer.

- Same behaviour as **Rotation Simple** in every other respect
- The turn advances from the current turn holder, so a steal-and-complete does not
  move the turn on from the stealer
- Pairs with **Never overdue, reset at approval boundary** for a chore that keeps
  rotating even when nobody completes it

### Rotation Smart

Turn-based, fairness-weighted assignment.

- Only the current turn-holder can claim before overdue (unless cycle override is used)
- Next turn is selected by fairness logic: fewest approvals first, then oldest last-approved time, then assigned list order as tie-breaker

> [!TIP]
> Rotation modes are best when you want consistent accountability across siblings.

---

## Scheduling

### Frequency

Common options:

- None (one-time)
- Daily / Weekly / Biweekly / Monthly
- Custom interval
- Custom from completion
- Daily Multi (configured in helper step)

> [!TIP]
> **Important distinction**:
>
> - Frequency determines **how the next due date is calculated**.
> - Approval reset type determines **when approved state returns to pending**.

### Due Date

Sets the due boundary used by reminder, due-window, overdue, and approval-boundary behavior.

> [!IMPORTANT]
> Only `None` and `Daily` can omit a due date in the supported scheduling contract.
> `Weekly`, `Biweekly`, `Monthly`, `Custom interval`, `Custom from completion`, and `Daily Multi` should always have a due date.
>
> If you want a recurring chore that repeats but should never become late, keep a due date and set **Overdue Handling** to **Never overdue**.

> [!NOTE]
> Older installs may already contain recurring chores without due dates from earlier releases.
> Those legacy chores can still load, but the recommended fix is to edit the chore and add a due date so recurrence and calendar behavior stay predictable.

### Applicable Days

Optional day filter for when a Chore is active.

- Leave blank to allow all days
- Use day restrictions only when needed

For no-due-date `Daily` chores, applicable days act as weekday gating.
For recurrence types that require a due date, applicable days refine the dated schedule rather than replace the due date.

### How the schedule affects streaks

The schedule decides which days count toward a streak. A streak counts
consecutive **occurrences** of the chore, so a day the chore is not due is neutral
and does not break it:

- A Mon/Wed/Fri chore completed on Mon, Wed and Fri builds a streak of **3**.
- A weekly chore completed on two consecutive due dates builds a streak of **2**,
  even though seven calendar days passed.

A scheduled occurrence that is skipped breaks the streak on the **following** day,
not on the day it was missed. See
[Configuration: Badges (Periodic)](Configuration%3A-Badges-Periodic#streak-and-days-semantics)
for the full rules, including how badge streaks treat neutral days.

### Due Window and Claim Lock

Use together to control early claiming behavior.

- `chore_due_window_offset`: defines when the due window starts
- `chore_claim_lock_until_window`: blocks claiming before the due window opens

When lock-until-window is enabled, assignees may see a waiting state until the window opens.

---

## Approval and Late-Handling Controls

These settings answer a simple question: after a chore is approved, when does it become available again, and what happens if it is late or still waiting for approval?

Think of approval behavior as three independent lanes:

1. **Trigger lane** (`approval_reset_type`): when the boundary fires
2. **Claim lane** (`approval_reset_pending_claim_action`): what happens to unapproved claims at that boundary
3. **Overdue lane** (`overdue_handling_type`): overdue behavior at due time and boundary

Use this model when combining settings so behavior stays predictable.

### Approval Reset Type

Defines when approval boundaries occur:

- Once per day
- Multiple times per day
- At due date (single or multi)
- Upon completion (resets approval state immediately after completion; then reschedules using the chore's normal recurrence rules based on due-date/schedule logic)
- Manual

> [!NOTE]
> Midnight reset types (`at_midnight_once`, `at_midnight_multi`) are **due-boundary gated**.
> The midnight boundary only resets approved chores when the due boundary has started:
>
> - chore has **no due date**, or
> - current time is **at/after** due date.
>
> Example: if due time is 8:00 PM, a 12:05 AM midnight pass will not reset that chore yet.
> It remains approved until a later midnight cycle after that due boundary has been reached.

> [!TIP]
> If a chore has no due date, midnight reset types are still eligible and will reset at midnight.

> [!TIP]
> `Upon completion` controls **when approval reset happens**. It does **not** switch recurrence to completion-time math. For recurrence that uses completion timestamp instead of due-date scheduling, use **Custom from completion** in [Chore Advanced Features](Advanced%3A-Chores).

### Pending Claim Action

Defines what happens if a claim is still pending at the boundary:

- Hold pending
- Clear pending
- Auto-approve pending

### Overdue Handling

Defines late behavior for the Chore.

Common options include:

- Never overdue
- Never overdue, reset at approval boundary
- Overdue at due date
- Clear overdue at approval boundary
- Clear overdue immediately on late completion
- Clear and mark missed
- Mark missed and lock
- Allow steal until approval boundary (rotation only)

> [!TIP]
> **Never overdue** keeps a chore past due from ever being treated as late, but it
> does not reset. An uncompleted chore therefore stays where it is until someone
> completes it.
>
> **Never overdue, reset at approval boundary** is the same never-overdue
> presentation, but the chore starts a fresh cycle at each approval boundary even
> if nobody completed it. Use this when you want the chore to reappear each cycle
> without chasing anyone, or without the chore sitting stale in the dashboard.
>
> It requires all three of: a due date, a recurring frequency, and a midnight
> approval reset type (once or multiple times per day). Those combinations are
> enforced when you save the chore.

> [!NOTE]
> **Which day does the reset land on?** The boundary only acts once the due date
> has passed, so the due **time** decides the changeover day. A weekly chore due
> Saturday at 11:59 PM changes over on Sunday. The same chore due Saturday at
> 12:00 AM is treated as due at the very *start* of Saturday, which can look like
> it skips a day. If you want a chore due *on* a given day, use 11:59 PM.

> [!WARNING]
> **Allow steal** is rotation-only and requires compatible rotation + approval boundary settings. See [Chore Advanced Features](Advanced%3A-Chores) for exact compatibility.

---

## Daily Multi and per-assignee helpers

Some settings are completed in helper steps after the main form:

- `daily_multi_times`
- Per-assignee fields for independent chores with multiple assigned users (such as per-assignee applicable days, times, and due dates)

If you select a mode that needs these values, the flow routes you to the correct helper step automatically.

---

## Practical Defaults

Start simple, then refine:

- Completion criteria: `independent`
- Frequency: `daily` or `weekly`
- Approval reset: once-per-day style
- Pending claim action: auto-approve or clear, based on household preference
- Overdue handling: clear immediate on late (balanced default behavior)

---

## Troubleshooting Quick Checks

- Chore not visible today: check `applicable_days`, due window, and claim lock
- Assignee cannot claim: check current state and lock reason (waiting / not my turn / missed)
- Daily Multi not prompting: ensure required base schedule fields are set before helper step
- Rotation confusion: verify completion criteria is rotation mode and assigned-user order is correct
- Chore never turns over though nobody completes it: add **Never overdue, reset at approval boundary** (the reset is what triggers the new cycle)
- Turn lands on the wrong user after a steal: use **Advance From Current Turn Holder** so the turn follows the calendar rather than the completer
- Chore resets every night instead of once per cycle: check the due date is set and the frequency is recurring — the reset only fires once the due date has passed
