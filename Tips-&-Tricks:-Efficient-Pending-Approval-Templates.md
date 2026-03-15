### 🧠 **Efficient Pending Approval Templates**

> [!NOTE]
> This page shows a modern, helper-based way to detect pending chore and reward approvals in Home Assistant templates.
>
> If you only need a quick answer for one user, start with **Section 1**.

> [!WARNING]
> Older patterns that scan large groups of sensors with `expand(states.sensor)` and regex matching are now considered an **expensive** way to get this data.
>
> Those patterns work, but they make Home Assistant evaluate far more entities than needed. ChoreOps dashboard helper sensors were added specifically so templates can read one helper and get almost everything they need, or at least a direct pointer to it.

---

### **📌 Why use the dashboard helper?**

Each user has a ChoreOps dashboard helper sensor that already exposes a `pending_approvals` attribute.

That attribute includes:

- A `chores` list for pending chore approvals
- A `rewards` list for pending reward approvals

That means you do not need to search through every chore status sensor just to answer questions like:

- Does this user have anything waiting for approval?
- Does this user have pending chores only?
- Do any users have pending rewards?

---

### **1. Start simple: one user, one helper**

This is the easiest and most readable approach.

The idea is simple:

1. Find that user's ChoreOps dashboard helper entity
2. Read its `pending_approvals` attribute
3. Count the `chores` and `rewards` lists

#### **How to find the helper entity**

Go to **Developer Tools** → **States** and search for:

- `dashboard helper`
- or part of the user's name

You are looking for the user's ChoreOps dashboard helper sensor entity.

#### **Example 1A: pending chores for one user**

```yaml
template:
  - binary_sensor:
      - name: "Ava has pending chore approvals"
        state: >
          {% set helper = 'sensor.kc_ava_dashboard_helper' %}
          {% set pending = state_attr(helper, 'pending_approvals') or {} %}
          {{ pending.get('chores', []) | count > 0 }}
```

#### **Example 1B: pending rewards for one user**

```yaml
template:
  - binary_sensor:
      - name: "Ava has pending reward approvals"
        state: >
          {% set helper = 'sensor.kc_ava_dashboard_helper' %}
          {% set pending = state_attr(helper, 'pending_approvals') or {} %}
          {{ pending.get('rewards', []) | count > 0 }}
```

#### **Example 1C: pending chores or rewards for one user**

```yaml
template:
  - binary_sensor:
      - name: "Ava has pending approvals"
        state: >
          {% set helper = 'sensor.kc_ava_dashboard_helper' %}
          {% set pending = state_attr(helper, 'pending_approvals') or {} %}
          {% set chore_count = pending.get('chores', []) | count %}
          {% set reward_count = pending.get('rewards', []) | count %}
          {{ chore_count + reward_count > 0 }}
```

#### **Example 1D: expose the count for one user**

```yaml
template:
  - sensor:
      - name: "Ava pending approvals count"
        state: >
          {% set helper = 'sensor.kc_ava_dashboard_helper' %}
          {% set pending = state_attr(helper, 'pending_approvals') or {} %}
          {% set chore_count = pending.get('chores', []) | count %}
          {% set reward_count = pending.get('rewards', []) | count %}
          {{ chore_count + reward_count }}
```

> [!TIP]
> If you are creating a notification condition, a binary sensor is usually the cleanest option. If you want to show the total in a dashboard card, a template sensor is often more useful.

---

### **2. Next step: pending approvals for multiple users**

If you want to know whether **any user** has pending approvals, you have two good options:

- Use a **dynamic all-users pattern** if you have one ChoreOps instance and want less manual setup
- Use a **manual helper list** if you want the template to stay very readable

> [!NOTE]
> The dynamic example below is a good fit for a single ChoreOps instance.
>
> If you run multiple ChoreOps instances, either:
>
> - manually define the helper entities as shown later in this section, or
> - move on to **Section 3** for fully dynamic examples that narrow to a specific config entry

#### **Example 2A: dynamically check all users in one ChoreOps instance**

This pattern asks ChoreOps for all dashboard helpers, then totals the pending chores and rewards found on those helpers.

```yaml
template:
  - binary_sensor:
      - name: "Any user has pending approvals"
        state: >
          {% set helpers = integration_entities('choreops')
            | select('search', '^sensor\\.')
            | list
            | expand
            | selectattr('attributes.purpose', 'defined')
            | selectattr('attributes.purpose', 'eq', 'purpose_dashboard_helper')
            | map(attribute='entity_id')
            | list %}
          {% set ns = namespace(total=0) %}

          {% for helper in helpers %}
            {% set pending = state_attr(helper, 'pending_approvals') or {} %}
            {% set ns.total = ns.total
              + (pending.get('chores', []) | count)
              + (pending.get('rewards', []) | count) %}
          {% endfor %}

          {{ ns.total > 0 }}
```

#### **Example 2B: dynamically check chores only across all users**

```yaml
template:
  - binary_sensor:
      - name: "Any user has pending chore approvals"
        state: >
          {% set helpers = integration_entities('choreops')
            | select('search', '^sensor\\.')
            | list
            | expand
            | selectattr('attributes.purpose', 'defined')
            | selectattr('attributes.purpose', 'eq', 'purpose_dashboard_helper')
            | map(attribute='entity_id')
            | list %}
          {% set ns = namespace(total=0) %}

          {% for helper in helpers %}
            {% set pending = state_attr(helper, 'pending_approvals') or {} %}
            {% set ns.total = ns.total + (pending.get('chores', []) | count) %}
          {% endfor %}

          {{ ns.total > 0 }}
```

#### **Example 2C: dynamically check rewards only across all users**

```yaml
template:
  - binary_sensor:
      - name: "Any user has pending reward approvals"
        state: >
          {% set helpers = integration_entities('choreops')
            | select('search', '^sensor\\.')
            | list
            | expand
            | selectattr('attributes.purpose', 'defined')
            | selectattr('attributes.purpose', 'eq', 'purpose_dashboard_helper')
            | map(attribute='entity_id')
            | list %}
          {% set ns = namespace(total=0) %}

          {% for helper in helpers %}
            {% set pending = state_attr(helper, 'pending_approvals') or {} %}
            {% set ns.total = ns.total + (pending.get('rewards', []) | count) %}
          {% endfor %}

          {{ ns.total > 0 }}
```

#### **Example 2D: manual helper list for multiple users**

If you prefer maximum readability, or if you have multiple ChoreOps instances and want to be explicit, manually defining the helper entities is still an excellent option.

```yaml
template:
  - binary_sensor:
      - name: "Any user has pending approvals"
        state: >
          {% set helpers = [
            'sensor.kc_ava_dashboard_helper',
            'sensor.kc_ben_dashboard_helper',
            'sensor.kc_liam_dashboard_helper'
          ] %}
          {% set ns = namespace(total=0) %}

          {% for helper in helpers %}
            {% set pending = state_attr(helper, 'pending_approvals') or {} %}
            {% set ns.total = ns.total
              + (pending.get('chores', []) | count)
              + (pending.get('rewards', []) | count) %}
          {% endfor %}

          {{ ns.total > 0 }}
```

#### **Example 2E: manual helper list with a friendly summary**

```yaml
template:
  - sensor:
      - name: "Pending approvals summary"
        state: >
          {% set helpers = [
            'sensor.kc_ava_dashboard_helper',
            'sensor.kc_ben_dashboard_helper',
            'sensor.kc_liam_dashboard_helper'
          ] %}
          {% set ns = namespace(lines=[]) %}

          {% for helper in helpers %}
            {% set pending = state_attr(helper, 'pending_approvals') or {} %}
            {% set chore_count = pending.get('chores', []) | count %}
            {% set reward_count = pending.get('rewards', []) | count %}
            {% set total = chore_count + reward_count %}
            {% if total > 0 %}
              {% set user_name = state_attr(helper, 'user_name') or helper %}
              {% set ns.lines = ns.lines + [user_name ~ ': ' ~ total] %}
            {% endif %}
          {% endfor %}

          {{ ns.lines | join(', ') if ns.lines else 'No pending approvals' }}
```

> [!TIP]
> For one ChoreOps instance, the dynamic pattern is convenient. For multiple instances or easier troubleshooting, the manual helper list is usually the safer choice.

---

### **3. Advanced: dynamic lookups and multi-config setups**

If you only have one ChoreOps config entry, you can usually stop at Sections 1 or 2.

This section is mainly for:

- Multi-config setups
- Shared dashboards that need to resolve helpers automatically
- Advanced templates where hardcoding helper entity IDs is not practical

#### **Why use dynamic lookup?**

In a multi-config system, you may have more than one set of ChoreOps entities. In that case, it can be useful to narrow your template to the correct config entry instead of relying on manually listed entity IDs.

#### **Example 3A: dynamically resolve one user's helper for a specific config entry**

```yaml
template:
  - binary_sensor:
      - name: "Selected user has pending approvals"
        state: >
          {% set entry_id = 'YOUR_CONFIG_ENTRY_ID' %}
          {% set user_id = 'YOUR_USER_ID' %}
          {% set lookup_key = entry_id ~ ':' ~ user_id %}

          {% set helper = integration_entities('choreops')
            | select('search', '^sensor\\.')
            | list
            | expand
            | selectattr('attributes.purpose', 'defined')
            | selectattr('attributes.purpose', 'eq', 'purpose_dashboard_helper')
            | selectattr('attributes.dashboard_lookup_key', 'eq', lookup_key)
            | map(attribute='entity_id')
            | first
            | default('', true) %}

          {% set pending = state_attr(helper, 'pending_approvals') or {} %}
          {{ (pending.get('chores', []) | count) + (pending.get('rewards', []) | count) > 0 }}
```

#### **Example 3B: shared-admin helper lookup for a specific config entry**

In ChoreOps, `shared_admin` is the lookup value used for the **system-level shared admin dashboard helper** for a config entry.

That helper is not tied to one user. Instead, it acts like a central admin helper and exposes a `user_dashboard_helpers` map that points to each user's dashboard helper for that same config entry.

Use this pattern when you want to answer a question like:

- Do any users in this ChoreOps config have pending approvals?
- Which user helpers belong to this specific config entry?

This example resolves the shared admin helper first, then reads the per-user helper map from it.

```yaml
template:
  - binary_sensor:
      - name: "Any user in this config has pending approvals"
        state: >
          {% set entry_id = 'YOUR_CONFIG_ENTRY_ID' %}
          {% set shared_lookup_key = entry_id ~ ':shared_admin' %}

          {% set shared_helper = integration_entities('choreops')
            | select('search', '^sensor\\.')
            | list
            | expand
            | selectattr('attributes.purpose', 'defined')
            | selectattr('attributes.purpose', 'eq', 'purpose_system_dashboard_helper')
            | selectattr('attributes.integration_entry_id', 'eq', entry_id)
            | selectattr('attributes.dashboard_lookup_key', 'eq', shared_lookup_key)
            | map(attribute='entity_id')
            | first
            | default('', true) %}

          {% set helper_map = state_attr(shared_helper, 'user_dashboard_helpers') or {} %}
          {% set ns = namespace(total=0) %}

          {% for pair in helper_map | dictsort %}
            {% set helper = pair[1] %}
            {% set pending = state_attr(helper, 'pending_approvals') or {} %}
            {% set ns.total = ns.total
              + (pending.get('chores', []) | count)
              + (pending.get('rewards', []) | count) %}
          {% endfor %}

          {{ ns.total > 0 }}
```

> [!NOTE]
> Dynamic lookups are powerful, but they are harder to read. If you do not need automatic discovery or multi-config filtering, prefer the simpler manual-helper examples above.

---

### **📚 Quick recommendation guide**

- Use **Section 1** if you want a template for one user.
- Use **Section 2** if you want a readable household-wide template.
- Use **Section 3** only if you need automatic lookup or multi-config filtering.

---

### **🚫 Older pattern to avoid when possible**

This older style is still valid, but it is no longer the recommended approach:

```jinja
{% set sensors = expand(states.sensor)
                | selectattr('entity_id', 'match', '^sensor\.[a-zA-Z0-9_]+_choreops_chore_status_.*')
                | selectattr('state', 'equalto', 'claimed')
                | map(attribute='entity_id')
                | list %}

{{ sensors | count > 0 }}
```

Why it is less desirable now:

- It scans a broad set of entities
- It infers approval state indirectly from chore status sensors
- It does not take advantage of the helper data ChoreOps already provides

The helper approach is more targeted, easier to extend, and a better match for the modern dashboard/template design in ChoreOps.
