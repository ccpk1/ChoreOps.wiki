**Purpose:** User-friendly reference for all ChoreOps service actions used in automations and scripts.

---

## Service Overview

ChoreOps currently provides **27 service actions** in the `choreops` domain.

> [!IMPORTANT]
> **Services are the recommended path for automation/admin actions.** As of the release that adds the **"Enforce Authorization for Admin Buttons"** option (default **enabled**), admin **buttons** (approve/disapprove chore & reward, bonus, penalty, points adjust) require a logged-in account and will **deny anonymous presses from scripts or automations**. The equivalent **services** below (e.g. `choreops.approve_chore`, `choreops.apply_bonus`, `choreops.apply_penalty`, `choreops.manual_adjust_points`) are **not** gated by that option and remain the correct way to trigger admin actions from automations/scripts. If you have automations that press admin buttons via `button.press`, migrate them to the equivalent service.

> [!NOTE]
> **Role field names are part of the API contract**:
>
> - Use `user_name` for the profile doing/receiving the action.
> - Use `approver_name` for the profile approving/administering the action.
> - Use `scope: "user"` when targeting one specific user in reset services.

### Targeting a specific ChoreOps instance

All service actions support optional target fields:

- `config_entry_id` (canonical, recommended for automations)
- `config_entry_title` (convenience when titles are unique)

Routing behavior:

- If `config_entry_id` is provided, the service routes to that exact loaded instance.
- If omitted and exactly one ChoreOps instance is loaded, it auto-routes.
- If omitted and multiple instances are loaded, the call fails with an actionable ambiguity error.

Example with explicit instance targeting:

```yaml
action: choreops.claim_chore
data:
  config_entry_id: "0123456789abcdef0123456789abcdef"
  user_name: "Sarah"
  chore_name: "Make Bed"
```

---

## 1) Workflow and economy

### `choreops.claim_chore`

- **Required**: `user_name`, `chore_name`
- **Purpose**: Mark a chore as claimed.

```yaml
action: choreops.claim_chore
data:
  user_name: "Sarah"
  chore_name: "Make Bed"
```

### `choreops.approve_chore`

- **Required**: `approver_name`, `user_name`, `chore_name`
- **Optional**: `points_awarded`
- **Purpose**: Approve chore completion and award points.

### `choreops.disapprove_chore`

- **Required**: `approver_name`, `user_name`, `chore_name`
- **Purpose**: Reject completion and return to pending.

### `choreops.redeem_reward`

- **Required**: `approver_name`, `user_name`, `reward_name`
- **Purpose**: Submit reward redemption for review.

### `choreops.approve_reward`

- **Required**: `approver_name`, `user_name`, `reward_name`
- **Optional**: `cost_override`
- **Purpose**: Approve reward and deduct points.

### `choreops.disapprove_reward`

- **Required**: `approver_name`, `user_name`, `reward_name`
- **Purpose**: Reject reward redemption.

### `choreops.apply_penalty`

- **Required**: `approver_name`, `user_name`, `penalty_name`
- **Purpose**: Apply a configured penalty.

### `choreops.apply_bonus`

- **Required**: `approver_name`, `user_name`, `bonus_name`
- **Purpose**: Apply a configured bonus.

### `choreops.manual_adjust_points`

- **Required**: `amount`, `reason`, and one of `user_id` or `user_name`
- **Optional**: `approver_name`
- **Purpose**: Apply a signed manual points adjustment and record the reason in ledger history.

Rules:

- `amount` must be a signed number with at most 2 decimal places and cannot be `0`
- positive amount adds points
- negative amount deducts points
- `reason` is stored as ledger `item_name`

```yaml
action: choreops.manual_adjust_points
data:
  config_entry_id: "0123456789abcdef0123456789abcdef"
  user_name: "Sarah"
  amount: -10.5
  reason: "Missed check-in"
```

### `choreops.generate_activity_report`

- **Optional**: `user_name`, `report_language`, `report_title`, `notify_service`, `output_format`
- **Purpose**: Return a 7-day markdown/HTML activity report (response-first service).

```yaml
action: choreops.generate_activity_report
data:
  user_name: "Alex"
  output_format: "both"
response_variable: report_response
```

### `choreops.get_ledger`

- **Optional**: `user_name`, `limit`
- **Purpose**: Return a structured dump of point ledger entries (response-first service). Use for auditing point transactions, such as manual adjustments.

Fields:

- `user_name`: Optional filter. If omitted, includes all users.
- `limit`: Maximum number of **most-recent** entries to return per the response. Defaults to `1000`.

Response shape (single user):

```yaml
response:
  assignee_id: "..."
  assignee_name: "Sarah"
  count: 5
  limit: 1000
  truncated: false
  summary: { total_earned: 10.0, total_spent: 4.0, net: 6.0 }
  entries:
    - timestamp: "..."
      amount: 10.0
      balance_after: 40.0
      source: "manual"
      source_label: "Adjustment"
      item_name: "For being a very good kid"
      reference_id: null
```

When `user_name` is omitted (all users), each entry also includes `internal_id` and `name` so you can filter by assignee.

> [!NOTE]
> **Ledger retention**: The ledger holds a **maximum of 1000 entries per user**, but is primarily governed by the **"Daily Data Retention"** setting in **Options Flow → General Options** (default 14 days). Entries older than that window are pruned on the next transaction, so the dump is limited to roughly the retention window of history.

```yaml
action: choreops.get_ledger
data:
  user_name: "Alex"
response_variable: ledger
```

---

## 2) Scheduling and resets

### `choreops.set_chore_due_date`

- **Required**: `chore_name`
- **Optional**: `due_date`, `user_name`, `user_id`
- **Purpose**: Set/clear due date, optionally scoped to one assignee when supported.

### `choreops.skip_chore_due_date`

- **Required**: one of `chore_id` or `chore_name`
- **Optional**: `user_name`, `user_id`, `mark_as_missed`
- **Purpose**: Advance a recurring chore to the next due slot.

### `choreops.reschedule_chores_after`

- **Required**: `after`
- **Optional**: `chore_ids`, `chore_names`, `user_ids`, `user_names`, `reschedule_independent`, `reschedule_primary_standby`, `reschedule_shared`, `skip_non_recurring`, `allow_long_recurrences`
- **Purpose**: Move one or more chores so their next due date lands after a boundary date and time.

Rules:

- `chore_ids` takes precedence over `chore_names`
- `user_ids` takes precedence over `user_names`
- recurring chores with an interval of 2 weeks or less advance to the next scheduled occurrence after the boundary
- monthly, quarterly, yearly, and other long-interval recurrences are skipped unless `allow_long_recurrences: true`
- non-recurring chores move to the boundary unless `skip_non_recurring: true`
- chore-type filter toggles (all default false for backward compatibility):
  - `reschedule_independent` — shift independent (per-assignee) chores
  - `reschedule_primary_standby` — shift primary-standby chores
  - `reschedule_shared` — shift shared and rotation chores
- chores already after the boundary, or chores in claimed/approved in-flight states, are skipped and reported in the response payload
- this is a response-capable service and returns `updated` and `skipped` details

```yaml
action: choreops.reschedule_chores_after
data:
  after: "2026-07-14T18:00:00Z"
  chore_names:
    - "Take Out Trash"
    - "Feed Cat"
  user_names:
    - "Alex"
  reschedule_independent: true
  reschedule_primary_standby: false
  reschedule_shared: false
  skip_non_recurring: true
response_variable: reschedule_result
```

### `choreops.reset_overdue_chores`

- **Optional**: `chore_id`, `chore_name`, `user_name`
- **Purpose**: Reset overdue chores back to pending and reschedule.

### `choreops.reset_chores_to_pending_state`

- **Fields**: none
- **Purpose**: Soft-reset all chores to pending.

### `choreops.reset_transactional_data`

- **Required**: `confirm_destructive: true`
- **Optional**: `scope`, `user_name`, `item_type`, `item_name`
- **Purpose**: Reset transactional/runtime data with optional targeting.

**Valid scope values**:

- `"global"` (all profiles)
- `"user"` (single profile)

**Valid item_type values**:

- `points`, `chores`, `rewards`, `badges`, `achievements`, `challenges`, `penalties`, `bonuses`

```yaml
action: choreops.reset_transactional_data
data:
  confirm_destructive: true
  scope: "user"
  user_name: "Sarah"
  item_type: "chores"
```

### `choreops.remove_awarded_badges`

- **Optional**: `user_name`, `badge_name`
- **Purpose**: Remove badge awards globally or for one assignee.

### `choreops.manage_ui_control`

- **Required**: `ui_control_action`, and one of `user_id` or `user_name`
- **Optional**: `key`, `value`
- **Purpose**: Create, update, or remove a persisted per-user dashboard UI control value.

Rules:

- Valid actions are `create`, `update`, and `remove`
- `key` uses slash-delimited paths such as `gamification/rewards/header_collapse`
- `value` is used for `create` and `update`
- A blank `key` is allowed only with `remove`, which clears all stored UI preferences for the targeted user

```yaml
action: choreops.manage_ui_control
data:
  user_name: "Sarah"
  ui_control_action: "create"
  key: "gamification/rewards/header_collapse"
  value: true
```

---

## 3) Reward CRUD

### `choreops.create_reward`

- **Required**: `name`, `cost`
- **Optional**: `description`, `icon`, `labels`, `assigned_user_names`
- **Returns**: `reward_id`

> [!TIP]
> Use `assigned_user_names` to specify which users can see and claim this
> reward. Pass user display names (e.g. `["Zoë", "Max!"]`). Use `["*"]`
> for all users. Defaults to all users if omitted.

### `choreops.update_reward`

- **Required**: one of `id` or `name` to identify target
- **Optional**: `cost`, `description`, `icon`, `labels`, `assigned_user_names`
- **Returns**: `reward_id`

> [!TIP]
> Use `assigned_user_names` to change which users can see and claim a
> reward. Pass user display names (e.g. `["Zoë", "Max!"]`). Use `["*"]`
> for all users. **To remove all assigned users**, pass an empty list
> by including the field with no value:
> ```yaml
> action: choreops.update_reward
> data:
>   name: "Arcade Hour"
>   assigned_user_names:
> ```
> Omit the field entirely to leave current assignments unchanged.

### `choreops.delete_reward`

- **Required**: one of `id` or `name`
- **Returns**: deleted reward confirmation

> [!NOTE]
> **Services bypass assignment gating.** The `redeem_reward`,
> `approve_reward`, and `disapprove_reward` services work regardless of
> whether a user is assigned to the reward. This is intentional — it
> allows administrators to create "hidden" rewards that are not surfaced
> in dashboards or as entities, but can still be applied at their
> discretion via automations or scripts.
>
> Assignment only controls which **entities** (status sensors and
> claim/approve/disapprove buttons) are created. The backend still
> tracks unassigned reward transactions in statistics and point history.

---

## 4) Chore CRUD

### `choreops.create_chore`

- **Required**: `name`, `assigned_user_names`
- **Optional**: `points`, `description`, `icon`, `labels`, `frequency`, `applicable_days`, `completion_criteria`, `approval_reset_type`, `pending_claims`, `overdue_handling`, `chore_claim_lock_until_window`, `auto_approve`, `due_date`, `due_window_offset`, `due_reminder_offset`, `notify_on_claim`, `notify_on_approval`, `notify_on_disapproval`, `notify_on_overdue`, `notify_on_due_window`, `notify_due_reminder`, `show_on_calendar`
- **Returns**: `chore_id`

### `choreops.update_chore`

- **Required**: one of `id` or `name` to identify target
- **Optional**: same mutable fields as create (except immutable model constraints),
  plus `assignment_action`
- **Returns**: `chore_id`

**`assigned_user_names`** accepts:

| Value | Behavior |
|---|---|
| `["Alice"]` | Replaces the assignee list with these names |
| `["*"]` | Assigns every gamification-enabled user |
| `[]` | Removes all assignees |

**`assignment_action`** controls merge behavior:

| Value | Behavior |
|---|---|
| `replace` | Replace the list entirely (default) |
| `add` | Append the listed users (deduplicated) |
| `remove` | Remove the listed users |

Examples:

```yaml
# Add Sarah without removing existing assignees
action: choreops.update_chore
data:
  name: "Take Out Trash"
  assigned_user_names: ["Sarah"]
  assignment_action: "add"

# Remove Alex while keeping others
action: choreops.update_chore
data:
  name: "Take Out Trash"
  assigned_user_names: ["Alex"]
  assignment_action: "remove"

# Assign everyone at once
action: choreops.update_chore
data:
  name: "Family Dinner Prep"
  assigned_user_names: ["*"]
```

**Notification fields** (all optional):

| Field | Default | Controls |
|---|---|---|
| `notify_on_claim` | enabled | Approver is notified when the chore is claimed |
| `notify_on_approval` | enabled | Assignee is notified when the chore is approved |
| `notify_on_disapproval` | enabled | Assignee is notified when the chore is disapproved |
| `notify_on_overdue` | enabled | Assignee and approver are notified when the chore is overdue |
| `notify_on_due_window` | disabled | Assignee is notified when the due window opens |
| `notify_due_reminder` | enabled | Assignee is notified at the configured due reminder offset |

> [!IMPORTANT]
> **Omit a notification field to leave the current setting unchanged.** Setting a
> field to `false` disables that notification. For example, calling `update_chore`
> with only `points` never disturbs your notification settings.

```yaml
# Silence the due-window prompt on a routine chore
action: choreops.update_chore
data:
  name: "Tidy Room"
  notify_on_due_window: false

# Only alert when this chore is overdue
action: choreops.create_chore
data:
  name: "Clean Garage"
  assigned_user_names: ["Sam"]
  notify_on_claim: false
  notify_on_approval: false
  notify_on_disapproval: false
  notify_due_reminder: false
  notify_on_overdue: true
```

> [!NOTE]
> `completion_criteria` can be set when creating a chore but cannot be changed by
> `update_chore`. Change completion criteria from the ChoreOps config flow instead.

**Calendar visibility** (optional):

| Field | Default | Controls |
|---|---|---|
| `show_on_calendar` | enabled | Whether the chore appears on the ChoreOps calendar |

Omit `show_on_calendar` to leave the current setting unchanged. Setting it to
`false` hides the chore from the calendar without affecting its schedule,
notifications, or points.

```yaml
# Hide a background chore from the family calendar
action: choreops.update_chore
data:
  name: "Deep Clean Fridge"
  show_on_calendar: false
```

> [!NOTE]
> **Due date auto-generation**: When `add` or `replace` assigns a user to an
> independent chore with a recurring frequency (weekly, monthly, etc.), a due date
> is automatically generated using the chore's schedule starting from now.
> Frequencies `none` and `daily` are exempt — they do not require due dates.

> [!TIP]
> If you want to apply the same update across many chores with Home Assistant scripts, see [Bulk Updating Chores via Scripts](Tips-&-Tricks%3A-Bulk-Updating-Chores-via-Scripts).

> [!NOTE]
> For rotation chores, the order of names you provide in `assigned_user_names`
> is preserved and becomes the rotation order. If you also want the new first
> person to become the active turn immediately, follow `update_chore` with
> `choreops.set_rotation_turn` or `choreops.reset_rotation`.

> [!WARNING]
> `completion_criteria` is immutable after creation. To change it, create a new chore item.

### `choreops.delete_chore`

- **Required**: one of `id` or `name`
- **Purpose**: Delete chore and associated references.

---

## 5) Rotation controls

### `choreops.set_rotation_turn`

- **Required**: one of `chore_id` or `chore_name`, and one of `user_id` or `user_name`
- **Purpose**: Set who has the current turn in a rotation chore.

### `choreops.reset_rotation`

- **Required**: one of `chore_id` or `chore_name`
- **Purpose**: Reset rotation to the first assigned profile.

### `choreops.open_rotation_cycle`

- **Required**: one of `chore_id` or `chore_name`
- **Purpose**: Temporarily allow any assigned profile to claim regardless of turn.

### `choreops.pause_user_chores`

- **Required**: `user_name`
- **Optional**: `paused` (boolean), `paused_until` (datetime), `unpause_action` (string)
- **Purpose**: Pause or unpause chore processing for a user.

When `paused: true`:
- All chores show **Paused** status
- No overdue/missed penalties accumulate
- Rotation advances past the paused user
- Existing claims survive and can still be approved
- An `unpause_action` passed here is **remembered** as the resume action for this pause (applied at the next manual or automatic resume) — nothing shifts at pause time

When `paused: false` (unpause) with optional `unpause_action`:
- `unpause` — unpause only, keep dates as they are (missed dates may show as overdue)
- `unpause_shift_independent` — unpause + shift missed dates (independent chores)
- `unpause_shift_all_primary` — unpause + shift missed dates (independent and primary/standby chores)
- `unpause_shift_all` — unpause + shift missed dates (all chores, including shared)

A resume call **without** `unpause_action` applies the remembered action, if one was set when pausing. Passing `unpause` explicitly skips it for that resume. Re-running the pause with the fields omitted clears both the return time and the remembered action.

> [!TIP]
> Using `unpause_action` combines the unpause and reschedule-into-a-single-step rather than requiring separate calls to `pause_user_chores` followed by `reschedule_chores_after`. The shift behavior uses the same internal logic as the `reschedule_independent`, `reschedule_primary_standby`, and `reschedule_shared` toggles. Monthly and longer recurrences are never shifted (long-recurrence guard).

If `paused_until` is set, the system auto-clears the pause at that date and time (checked on the regular update cycle, every few minutes; the nightly midnight pass is a safety net). The remembered action, if any, is applied at that resume. The dashboard helper sensor exposes both via `chores_paused_until` and `chores_paused_unpause_action` attributes.

See [FAQ: Pause vs Shift](FAQ:-Pause-vs-Shift) for when to combine them.

---

## Quick examples

### Approve chore with optional points override

```yaml
action: choreops.approve_chore
data:
  approver_name: "Mom"
  user_name: "Alex"
  chore_name: "Wash Dishes"
  points_awarded: 6
```

### Approve reward with free grant

```yaml
action: choreops.approve_reward
data:
  approver_name: "Dad"
  user_name: "Sarah"
  reward_name: "Movie Night"
  cost_override: 0
```

### Manual points adjustment

```yaml
action: choreops.manual_adjust_points
data:
  user_id: "018f1c2a-1234-4f8a-9b6d-123456789abc"
  amount: 15
  reason: "Proactive help"
```

### Skip recurring chore due date

```yaml
action: choreops.skip_chore_due_date
data:
  chore_name: "Daily Reading"
  user_name: "Sarah"
  mark_as_missed: true
```

### Reschedule chores after a return date

```yaml
action: choreops.reschedule_chores_after
data:
  after: "2026-07-21T18:00:00Z"
  chore_ids:
    - "018f1c2a-1234-4f8a-9b6d-123456789abc"
  reschedule_shared: true
  skip_non_recurring: true
response_variable: reschedule_result
```

---

## Troubleshooting

### `not_authorized_action`

- **Cause**: Caller context is not authorized for the requested operation.
- **Fix**: Use an admin/authorized HA user and verify profile-role mapping in ChoreOps configuration.

### `chore_not_found` / `reward_not_found` / `assignee_not_found`

- **Cause**: Name or ID does not match current records.
- **Fix**: Verify spelling and confirm the item exists in configuration.

### `insufficient_points`

- **Cause**: Assignee balance is below reward cost.
- **Fix**: Check the profile’s points sensor before calling `redeem_reward`.

### `date_in_past`

- **Cause**: Due date is earlier than now.
- **Fix**: Send a future timestamp.

---

## Related docs

- [Configuration:-Users](Configuration%3A-Users)
- [Configuration:-Points](Configuration%3A-Points)
- [Technical:-Users](Technical%3A-Users)
- [Technical:-Chores](Technical%3A-Chores)
- [Technical:-Points](Technical%3A-Points)
- [Technical:-Troubleshooting](Technical%3A-Troubleshooting)
