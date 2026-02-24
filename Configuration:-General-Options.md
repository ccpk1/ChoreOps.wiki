# Configuration: General options

Use this page to configure system-wide behavior in ChoreOps.

Path:
**Settings** → **Devices & Services** → **ChoreOps** → **Configure** → **General Options**

---

## What this page controls

General Options affects integration-wide runtime behavior, not just one user or chore.

- Polling/refresh cadence
- Calendar lookahead
- Historical data retention cleanup windows
- Optional legacy entity exposure
- Shared-device kiosk claim behavior
- Backup retention and backup operations

---

## Field reference

| Field                                                       | Default                                | Purpose                                                                         | Notes                                                                           |
| ----------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Manual Points Adjustment Button Values**                  | `+1.0\|-1.0\|+2.0\|-2.0\|+10.0\|-10.0` | Defines quick add/subtract button values for manual point adjustments           | Use `\|` separators; each value must be numeric                                 |
| **Update Interval (minutes)**                               | `5`                                    | Frequency for internal state refresh                                            | Minimum `1`                                                                     |
| **Number of Days to Show in Calendar**                      | `90`                                   | Future window for scheduled chores/challenges in calendar                       | Minimum `1`                                                                     |
| **Data Retention Periods (Daily\|Weekly\|Monthly\|Yearly)** | `14\|5\|3\|3`                          | Cleanup windows for aggregate history                                           | Format must be 4 positive integers                                              |
| **Show Extra Entities**                                     | `Off`                                  | Enables optional legacy/extra entities for compatibility                        | Keep off unless you need old entities/automations                               |
| **Enable Kiosk Mode for Assignee Claims**                   | `Off`                                  | Allows assignee claim buttons to work on shared tablets without user-link match | Security tradeoff: anyone with access to that device can submit assignee claims |
| **Maximum Backups to Retain**                               | `5`                                    | Per-tag backup retention count                                                  | Set `0` to disable automatic pruning                                            |
| **Backup Actions**                                          | _(none selected)_                      | Manual backup management action picker                                          | Create, delete, or restore backup                                               |

---

## Recommended baseline

For most families:

- Keep **Update Interval** at `5`
- Keep **Calendar Days** at `90`
- Start with retention at `14|5|3|3`
- Keep **Show Extra Entities** off
- Keep **Kiosk Mode** off unless you run a shared wall tablet workflow
- Keep **Maximum Backups to Retain** at `5`

---

## Backup actions quick guide

Use **Backup Actions** in General Options to:

- Create a manual backup now
- Delete a specific backup file
- Restore from a selected backup

For full workflow and recovery patterns, see:

- [Getting started: Backup and restore](Getting-Started%3A-Backup-Restore)

---

## Common mistakes

- Using invalid retention format (must be `Daily|Weekly|Monthly|Yearly`)
- Setting update interval too low without a real need
- Enabling kiosk mode on devices that are not access-controlled

---

## Related docs

- [Configuration: Points](Configuration%3A-Points)
- [Configuration: Users](Configuration%3A-Users)
- [Getting started: Backup and restore](Getting-Started%3A-Backup-Restore)
- [Technical: Configuration detail](Technical%3A-Configuration)
- [Advanced: Access control](Advanced%3A-Access-Control)

---

**Last Updated**: February 2026
