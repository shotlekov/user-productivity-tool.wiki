# Tips & Best Practices

## 1. Clean Your Data First

**Before loading CSV:**
- Remove test users (`test_user`, `admin`, `demo`)
- Exclude system accounts (`system`, `scheduler`, `bot`)
- Filter irrelevant actions (`Login`, `Logout`, `Meeting`, `Break`)
- Deduplicate: `sort -u input.csv > clean.csv`

> **Why:** Garbage in = garbage out. Clean data = meaningful scores.

---

## 2. Set Realistic Thresholds

| Workflow | Threshold | Rationale |
|----------|-----------|-----------|
| Continuous coding/editing | 5 min | Natural micro-breaks |
| Task-switching heavy | 10–15 min | Context switching time |
| Meeting-heavy days | 20–30 min | Meetings create long gaps |
| Field/mobile work | 30 min | Travel, connectivity gaps |

**Test:** Generate report with 5, 10, 15 min thresholds — compare rankings. Stable rankings = good threshold.

---

## 3. Weight by Business Value, Not Time

| Action | Duration | Business Value | Suggested Weight |
|--------|----------|----------------|------------------|
| Ingest clip | 10 min | High (revenue) | 5.0–6.0 |
| Edit clip | 30 min | High (quality) | 4.0–5.0 |
| Update detect | 5 min | Medium | 2.5–3.0 |
| Code review | 20 min | High (risk reduction) | 4.0 |
| Standup meeting | 15 min | Low (sync only) | 0.5 or exclude |
| Email/Slack | Variable | Low | Exclude |

> **Rule:** If removing an action changes rankings significantly, its weight matters.

---

## 4. Run Regularly, Not Once

| Frequency | Use Case |
|-----------|----------|
| **Daily** | Team leads monitoring daily flow |
| **Weekly** | Sprint retrospectives, 1:1s |
| **Monthly** | Performance reviews, capacity planning |
| **Per-project** | Project post-mortems |

**Automate:** Use [Command Line](Command-Line) in cron/Task Scheduler.

---

## 5. Share Markdown Reports Everywhere

The exported `.md` works in:

| Platform | How |
|----------|-----|
| **GitHub/GitLab** | Render natively in repo |
| **Notion** | Import → Markdown |
| **Obsidian** | Drop in vault |
| **VS Code** | Open with preview (Ctrl+Shift+V) |
| **Confluence** | Paste into Markdown macro |
| **Slack/Teams** | Snippet or file upload |
| **Email** | Attach or paste rendered HTML |

---

## Bonus Tips

### Compare Apples to Apples
- Same threshold across periods
- Same action weights
- Same user set (or note changes)

### Track Trends, Not Snapshots
```
Week 1: Alice 110, Bob 95
Week 2: Alice 115, Bob 90  → Alice improving, Bob declining
Week 3: Alice 108, Bob 98  → Both stabilizing
```

### Use Action Details for Coaching
- Low sample count? Need more data
- High duration variance? Inconsistent process
- Specific action slow? Training opportunity

### Document Your Configuration
Save a `config.md` with:
```markdown
# Productivity Report Config (Q1 2024)
Threshold: 10 minutes
Weights:
  Ingest clip: 5.0
  Edit clip: 4.0
  Update detect: 3.0
Excluded: Meeting, Break, Lunch
Users: alice, bob, charlie (dave excluded - contractor)
```
Reproducible = credible.

---

## Anti-Patterns to Avoid

| Anti-Pattern | Problem | Better |
|--------------|---------|--------|
| Weight = 1/avg_duration | Confounds speed & value | Weight by business impact |
| Threshold = 0 | Counts every gap as work | Use realistic threshold |
| Include all actions | Noise drowns signal | Curate action list |
| Compare different teams | Different workflows = unfair | Compare within team |
| Single snapshot | No trend visibility | Regular cadence |

---

## Quick Reference Card

```
✓ DO                          ✗ DON'T
─────────────────────────────────────────────
Clean CSV first               Load raw exports
Set threshold per workflow    Use default for everything
Weight by business value      Weight by duration
Run weekly/monthly            Run once and forget
Share .md reports             Keep results local
Document config               Rely on memory
```