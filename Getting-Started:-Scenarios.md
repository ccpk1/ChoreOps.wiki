# Quick Start Scenarios

**Target Audience**: Families starting gamification with kids
**Time to Read**: 6 minutes
**Prerequisites**: [Installation and Setup](Getting-Started%3A-Installation)

> [!NOTE]
> This page uses family wording for readability. In setup forms and technical docs, these map to assignees, approvers, and users.

---

## Start with this exact baseline

If you are new to ChoreOps, use this setup first and avoid custom complexity for the first month.

### Recommended first-month structure

- **Assignees**: 1-3 kids
- **Chores per kid**: **5-8 active chores**
  - Plan for about **3-4 completed chores per day** per kid (about **21-28/week**)
- **Chore point values (default recommendation)**
  - Small chore: **50 points**
  - Medium chore: **100 points**
  - Big chore: **200 points**
- **Target weekly total (before multipliers)**: typically **1,800-3,200 points per kid**
- **Default conversion for this page**: **250 points = $1**
  - With 1,800-3,200 points/week, this is about **$7-$13/week** before multipliers
- **Rewards**: one cash-out reward + 2 non-cash rewards

This gives clear progression without overwhelming kids or parents.

---

## Points best practice: tie points to real money

The easiest way to keep points fair is to anchor them to a weekly max payout.

### Simple setup method

1. Pick your weekly max payout per kid (example: **$10/week**)
2. Estimate max weekly points from your chore set
3. Choose a conversion rate so max weekly points maps near your budget
4. Add reward buttons that let kids redeem points for spending money

### Option 1 (recommended for this setup): budget-aligned conversion

- Conversion: **250 points = $1**
- Use chore points: **50 / 100 / 200**
- Good fit with multipliers and cleaner math (fewer decimal edge cases)
- Best fit when you want roughly a **$10/week** target with ~4 chores/day

### Option 2: lower scale conversion

- Conversion: **20 points = $1**
- Use chore points of lower values: **5 / 10 / 20**
- Uses lower point value per chore, but still scales to budget
- Many existing installations used 5 points as the default chore value

> [!TIP]
> Add cash redemption rewards such as `Cash Out $1` and `Cash Out $5` so the scale is clear and kids can directly exchange points for spending money.

> [!EXAMPLE]
> If your budget is **$10/week** and your kids complete about **4 chores/day** with the 50/100/200 model, use about **250 points = $1**.

> [!WARNING]
> With ~4 chores/day, weekly points can grow quickly. Always check expected weekly points against your intended payout cap before enabling cash rewards.

### Quick weekly points reference (about 4 chores/day)

| Daily mix                  | Base points/day | Base points/week |
| -------------------------- | --------------: | ---------------: |
| 3 small + 1 medium         |             250 |            1,750 |
| 2 small + 2 medium         |             300 |            2,100 |
| 1 small + 2 medium + 1 big |             450 |            3,150 |

At **250 points = $1**, these map to approximately:

- 1,750/week → **$7.00/week**
- 2,100/week → **$8.40/week**
- 3,150/week → **$12.60/week**

---

## Badge strategy: start with cumulative first

Use badges as your primary gamification layer, but keep it minimal.

### Badge 1 (required): one cumulative progression badge

Purpose: longer-term motivation and visible growth over months.

For a starter setup, target about **1 month between levels** for a consistently active kid.

Recommended starter levels (50/100/200 point model):

- **Bronze**: 8,000 points
- **Silver**: 18,000 points
- **Gold**: 30,000 points

These gaps are intentionally larger at higher levels because multipliers speed up earning after each promotion.

### Recommended cumulative multipliers

- Bronze: **1.10x**
- Silver: **1.20x**
- Gold: **1.25x**

Example impact (using 2,100 base points/week):

| Tier   | Multiplier | Example points/week |
| ------ | ---------: | ------------------: |
| Base   |      1.00x |               2,100 |
| Bronze |      1.10x |               2,310 |
| Silver |      1.20x |               2,520 |
| Gold   |      1.25x |               2,625 |

### Badge 2 (optional): one periodic mission badge

Purpose: reinforce short- and medium-term behavior.

Starter example:

- Weekly mission: complete 25 approved chores
- Reset weekly
- Award them a nominal bonus or reward (Consider impact to your max payout)
- Keep penalties off in month one

### Short- and medium-term reinforcement options

- Use **cumulative maintenance payouts** for ongoing consistency incentives
- Or use **one periodic badge** for weekly/monthly behavior targets
- Add only one reinforcement method at first, then expand later if needed

> [!WARNING]
> Multipliers increase point earnings per week. When enabling or increasing multipliers, re-check your planned weekly max payout so real cash value does not exceed your intent.

---

## Why this setup works for families

- Kids get quick wins from daily chores
- Parents get predictable review/approval workload
- Points have clear real-money meaning
- Cumulative badges build long-term momentum without too many moving parts

Common early mistake: adding too many badges, challenges, and special rules at once.

---

## Example family setup (copy this exactly)

### Chore mix per kid

- Make bed (**daily**, **50**) = 350/week
- Tidy room (**daily**, **50**) = 350/week
- Dishes/help kitchen (**daily**, **100**) = 700/week
- Homework/study area reset (**daily**, **50**) = 350/week
- Laundry helper (**weekly**, **100**) = 100/week
- One rotating deep-clean chore (**weekly**, **200**) = 200/week

Estimated weekly total: **~2,050 points/week** before multipliers

### Rewards

- Set cash-out buttons using your conversion rate (examples below)
- If using **250 points = $1** (default here) → `Cash Out $1` = 250, `Cash Out $5` = 1250
- **300-500 points**: non-cash family reward (movie pick, activity choice)

### Badges

- Cumulative badge: Bronze (8,000) / Silver (18,000) / Gold (30,000)
- Optional periodic badge: weekly completion target

---

## What about Achievements and Challenges?

They are available and can still be useful, but badges currently cover most family gamification needs. Achievements and Challenges likely to be re-imagined in future versions.

- Use **Achievements** for milestone-style goals
- Use **Challenges** for time-boxed campaigns
- Start with badges first, then add these only if you need more structure

See:

- [Configuration: Achievements](Configuration%3A-Achievements)
- [Configuration: Challenges](Configuration%3A-Challenges)

---

## Adult or housemate competition variant

This same model works for adults/roommates too:

- Keep chores at 4-6 per person
- Keep the same conversion-first approach (for example 250 points = $1, or 50 points = $1 for higher budgets)
- Use fewer rewards, more status-based competition
- Keep one cumulative badge and, optionally, one periodic badge

---

## Next steps

1. [Configuration: Users](Configuration%3A-Users)
2. [Configuration: Chores](Configuration%3A-Chores)
3. [Configuration: Rewards](Configuration%3A-Rewards)
4. [Configuration: Badges overview](Configuration%3A-Badges-Overview)
5. [Configuration: Badges - Cumulative](Configuration%3A-Badges-Cumulative)
6. [Configuration: Badges - Periodic](Configuration%3A-Badges-Periodic)

---

**Last Updated**: February 2026
