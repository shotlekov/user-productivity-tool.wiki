# Configuration

## Action Weights

### What Are Weights?
Weights assign **relative importance** to each action type. Higher weight = more valuable action.

### Default Weights

| Action | Weight | Category |
|--------|--------|----------|
| Ingest clip | 5.0 | High-value production |
| Edit clip | 4.0 | Core production |
| Update detect | 2.5 | Maintenance |
| Deactivate clip & delete detects | 2.5 | Cleanup |
| Mark POI as Done | 1.0 | Administrative |

### Customizing Weights

1. Load CSV → actions appear in **Action Weights Card**
2. Find the action row
3. Click the weight number
4. Type new value (≥ 0, decimals allowed)
5. Press Enter or click away

### Guidelines

| Situation | Recommendation |
|-----------|----------------|
| Action is business-critical | Increase weight (5.0–10.0) |
| Action is routine/low-value | Decrease weight (0.5–1.5) |
| Action shouldn't count | Uncheck "Enabled" instead of setting 0 |
| New action in CSV | Starts at 1.0 — adjust as needed |

> **Tip:** Weight by *business impact*, not duration. A 5-minute high-impact action may deserve higher weight than a 30-minute low-impact one.

---

## Skip Threshold

### What It Does
Defines the **maximum gap** between consecutive actions by the same user on the same day that counts as "work time."

### Default: 5 minutes

### How It Works

```
User actions on 2024-01-15:
09:00  Ingest clip
09:10  Edit clip        → 10 min gap → COUNTED (≤ 5? No, but wait...)
09:15  Update detect    → 5 min gap  → COUNTED
10:00  Ingest clip      → 45 min gap → IGNORED (lunch?)
10:05  Edit clip        → 5 min gap  → COUNTED
```

**Correction:** With 5-min threshold:
- 09:00 → 09:10 = 10 min → **IGNORED** (> 5)
- 09:10 → 09:15 = 5 min → **COUNTED** (≤ 5)
- 09:15 → 10:00 = 45 min → **IGNORED** (> 5)
- 10:00 → 10:05 = 5 min → **COUNTED** (≤ 5)

### Choosing the Right Value

| Workflow Type | Recommended Threshold |
|---------------|----------------------|
| Continuous desk work | 5–10 minutes |
| Frequent short breaks | 10–15 minutes |
| Meeting-heavy | 15–30 minutes |
| Field work / context switching | 20–30 minutes |
| Unsure | Start with 5, adjust based on results |

### Effect on Reports

| Threshold | Volume | Speed | Score |
|-----------|--------|-------|-------|
| Lower (e.g., 2 min) | Lower (more gaps ignored) | Higher (only tight sequences) | Variable |
| Higher (e.g., 15 min) | Higher (more time counted) | Lower (includes slower transitions) | Variable |

---

## User Selection

### Include/Exclude Users
- **Users Card** shows all usernames from CSV
- Check = include in calculations
- Uncheck = exclude completely

### Bulk Actions
- **Select All Users** — Enable all
- **Clear All Users** — Disable all

### Automatic Exclusions
- Username "system" (case-insensitive) — always excluded
- Users with no valid actions after filtering — won't appear in ranking

---

## Action Selection

### Enable/Disable Actions
- **Action Weights Card** — checkbox per action
- Unchecked actions:
  - Excluded from all calculations
  - Don't appear in reports
  - Don't affect weights or scores

### Bulk Actions
- **Select All Actions** — Enable all
- **Clear All Actions** — Disable all

### Use Cases
| Scenario | Action |
|----------|--------|
| Exclude meetings | Uncheck "Meeting" |
| Focus on production only | Uncheck admin actions |
| Compare specific workflows | Enable only relevant actions |

---

## Persistence

**Settings are NOT saved between sessions.** Each launch starts with defaults. For repeatable configuration, use [Command Line](Command-Line) or script the GUI interactions.