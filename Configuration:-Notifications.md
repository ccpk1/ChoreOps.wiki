ChoreOps sends Home Assistant mobile notifications to keep assignees and approvers informed about chore, reward, and points activity.

---

## What you can configure

You can control notifications at two levels:

1. **Per-user delivery** (which device/service receives messages)
2. **Per-chore moments** (which chore events trigger reminders)

> [!TIP]
> Keep high-signal notifications on (overdue, disapproval, reminder) and disable low-signal events for routine chores.

---

## Notification event groups

### Chore events

| Event             | Typical recipient   | Action buttons                                    | Auto-clear |
| ----------------- | ------------------- | ------------------------------------------------- | ---------- |
| Chore Claimed     | Approver            | Approve / Disapprove / Remind                     | Yes        |
| Chore Approved    | Assignee            | No                                                | No         |
| Chore Disapproved | Assignee            | No                                                | Yes        |
| Chore Now Due     | Assignee            | Claim                                             | Yes        |
| Chore Reminder    | Assignee            | Claim                                             | Yes        |
| Chore Overdue     | Assignee + Approver | Claim (assignee), Complete/Skip/Remind (approver) | Yes        |
| Chore Missed      | Assignee + Approver | No                                                | No         |

### Reward events

| Event              | Typical recipient | Action buttons                | Auto-clear |
| ------------------ | ----------------- | ----------------------------- | ---------- |
| Reward Claimed     | Approver          | Approve / Disapprove / Remind | Yes        |
| Reward Approved    | Assignee          | No                            | Yes        |
| Reward Disapproved | Assignee          | No                            | Yes        |

### Gamification events

Examples include badge, achievement, challenge, bonus, and penalty notifications when those features are enabled.

---

## Due-date notifications explained

Chore due timing uses separate notification moments:

- **Chore Now Due**: sent when the due window opens
- **Chore Reminder**: sent before the due time
- **Chore Overdue**: sent after the due time passes

For one chore and one assignee, these three messages behave as one collapsing notification family:

- **Chore Reminder** replaces **Chore Now Due**
- **Chore Overdue** replaces either earlier transient message
- only the latest valid transient state should remain on the device

Example timeline for a chore due at `5:00 PM` with common defaults:

- `4:00 PM` → Chore Now Due
- `4:30 PM` → Chore Reminder
- `5:00 PM` → Chore Overdue (if still incomplete)

If the chore is claimed, approved, missed, reset, skipped, or deleted, stale transient due-state prompts are cleared so outdated action buttons do not remain on the device.

### Rotation overdue with steal available

When a Chore uses **rotation** and overdue handling is set to **allow steal**:

- The current turn holder still receives a normal overdue message
- Other assignees can receive a special overdue message that clearly says the Chore is available to steal
- Approver overdue messaging and action buttons stay the same

> [!NOTE]
> This special message is only used for overdue rotation chores with steal enabled.

### Primary-standby overdue with standby needed

When a Chore uses **Primary & Standby** and a standby's `standby_claim_mode` is **Anytime** or **On Overdue**:

- The primary (turn holder) receives a normal overdue message
- Standbys receive a special notification that the chore is overdue and available to claim
- `manual_only` standbys receive no overdue notification (admin intervention required)

---

## Action buttons

### Approver actions

- **Approve**
- **Needs Work / Disapprove**
- **Complete** (for overdue workflows)
- **Skip** (reschedule overdue chore)
- **Remind in 30 min**

### Assignee actions

- **I Did It / Claim** (claim from due/reminder/overdue notifications)

---

## Configure notification delivery per user

1. Go to **Settings** → **Devices & Services** → **ChoreOps** → **Configure**
2. Open **Manage User**
3. Edit a user profile
4. Set **Notification Service** (for example `notify.mobile_app_phone`)
5. Save

Leave the notification service blank to disable direct notifications for that profile.

---

## Configure notification tap URL

When a push notification is tapped, the Home Assistant Companion App opens your last-viewed screen by default. You can set a custom destination per user so tapping a notification navigates directly to the relevant dashboard.

Two URL fields are available in each user's **Admin and approval options** section:

| Field | Purpose | Example |
|-------|---------|---------|
| **Notification tap URL** | Used for notifications about the user's own activity (chore approved, badge earned, points awarded) | `/lovelace/my-chores` |
| **Approval notification tap URL** | Used for approval-request notifications (chore or reward claimed, needs review). Only shown when **Can approve** is enabled. | `/lovelace/approval-center` |

1. Go to **Settings** → **Devices & Services** → **ChoreOps** → **Configure**
2. Open **Manage User** → **Edit** a user profile
3. In the **Admin and approval options** section, enter the dashboard URL relative to your Home Assistant instance (e.g., `/lovelace/0`) or an absolute URL
4. Leave blank for the default Companion App behavior (opens last screen)

> [!TIP]
> - A user who is both an assignee and an approver can set different URLs for each role
> - Relative paths like `/lovelace/approval-dashboard` work with the Companion App
> - Action buttons in notifications are unaffected — the tap URL is only used when tapping the notification body itself

---

## Configure notification priority and lifetime

Two optional fields control *how* Android delivers a notification, separately from what it says.
Both are in each user's **Identity and profile** section.

| Field | Purpose | Default |
|-------|---------|---------|
| **Delivery priority** | `High` asks the mobile app to deliver immediately even while the device is asleep. `Normal` may be delayed until it wakes. | Normal |
| **Notification lifetime (seconds)** | How long delivery keeps being retried before the notification is dropped as stale. | Empty — platform default of 28 days |

1. Go to **Settings** → **Devices & Services** → **ChoreOps** → **Configure**
2. Open **Manage User** → **Edit** a user profile
3. In the **Identity and profile** section, set **Delivery priority** and/or
   **Notification lifetime (seconds)**
4. Save

> [!NOTE]
> **Android only. iOS ignores both fields.**

> [!TIP]
> - **A good lifetime is shorter than how often the chore recurs**, so a retry can never arrive
>   looking like the next occurrence — around 20 hours for a daily chore.
> - `0` discards anything that cannot be delivered right away. That is right for a doorbell and
>   wrong for a chore: a phone that is switched off would never get the reminder at all, rather
>   than getting it when it reconnects.
> - Values that are not numbers, or outside 0–2,419,200 seconds (28 days), are ignored with a
>   warning. The notification is still sent, just without a lifetime.

---

## Configure per-chore reminder behavior

1. Open **Manage Chore** in the ChoreOps config flow
2. Edit the target chore
3. Configure due-window, reminder, and overdue notification options
4. Save

This lets you keep reminders on for high-priority chores while silencing routine chores.

The same options are available to automations through `choreops.create_chore` and
`choreops.update_chore` using `notify_on_claim`, `notify_on_approval`,
`notify_on_disapproval`, `notify_on_overdue`, `notify_on_due_window`, and
`notify_due_reminder`. Omit a field to leave its current setting unchanged. See
[Services Reference](Services%3A-Reference#4-chore-crud) for defaults and examples.

---

## Configure per-chore notification grouping

Two further options control how Android **groups and presents** a chore's notifications. They are
set per chore rather than per user, so that two kinds of notification going to the *same* person
can be separated.

| Field | Purpose | Default |
|-------|---------|---------|
| **🔔 Notification Channel** | The Android channel these notifications are filed under. Android exposes each channel to the user for its own sound, importance and Do Not Disturb behavior. | Empty — app default channel |
| **🔔 Notification Importance** | How prominently they alert: `high` pops on screen and makes a sound, `default` makes a sound only, `low`/`min` stay silent. Choose **Not set** to let the app decide. | **Not set** — app default (`default`) |

1. Open **Manage Chore** in the ChoreOps config flow
2. Edit the target chore
3. Expand **Advanced Configurations** and set **🔔 Notification Channel**, and optionally
   **🔔 Notification Importance**
4. Save

The same options are available to automations through `choreops.create_chore` and
`choreops.update_chore` using `notification_channel` and `notification_importance`.

> [!NOTE]
> **Importance applies when a device first sees a channel name.** Android ignores most later
> updates to an existing channel, and the person can override it at any time in Android's
> notification settings — so treat it as a starting value rather than a setting you control.
> Importance also requires a channel; on its own it has nothing to apply to. **Not set** means
> "leave it to the app" and is *not* the same as choosing **Default**, which pins the channel to
> that level. **Android only;
> iOS ignores both.**

> [!TIP]
> Channel is what makes "silence routine chores but not the ones I must not miss" possible. Give
> the must-not-miss chores their own channel name, and the household can mute everything else
> from Android's own settings without touching ChoreOps.

---

## Language behavior

Notification text uses each recipient’s configured user language.

- Mixed-language households are supported
- Missing translations fall back to English
- Titles, body text, and action labels are localized

Set language in **Manage User** for each profile.

---

## Mobile app requirements

To receive actionable notifications:

- Install the **Home Assistant Companion App** (iOS/Android)
- Sign in to your Home Assistant instance
- Allow notification permissions
- Use the matching `notify.mobile_app_*` service in the user profile

---

## Troubleshooting

### Not receiving notifications

- Confirm user has a valid notification service
- Confirm mobile app is installed and logged in
- Confirm notification permission is enabled on device
- Confirm chore notification options are enabled for that chore

### Wrong language

- Check user profile language
- Save profile and retry a notification event

### Action buttons do nothing

- Confirm notification came from Companion App (not browser push)
- Update Companion App to a recent version

### Why did one due message replace another?

- This is expected for chore due timing
- Chore Now Due, Chore Reminder, and Chore Overdue are designed to collapse to the newest valid message for that chore

---

## Related documentation

- [Configuration: Users](Configuration%3A-Users)
- [Configuration: Chores](Configuration%3A-Chores)
- [Advanced: Chores](Advanced%3A-Chores)
- [Technical: Notifications](Technical%3A-Notifications)

---

**Last Updated**: September 2026 (notification delivery and channel settings)
