# Understanding Reports

## Productivity Score Formula

The core metric combines **Volume** and **Speed**:

```
Productivity Score = Volume Factor × Speed Factor × 100
```

---

## Volume Factor

**Measures:** How much weighted work a user does per day vs. team average.

```
Volume Factor = User's Weighted Daily Volume / Team Average Weighted Daily Volume
```

Where:
- **User's Weighted Daily Volume** = Σ (action count × action weight) / active days
- **Team Average** = Mean of all users' weighted daily volumes

| Volume Factor | Meaning |
|---------------|---------|
| > 1.0 | Does more weighted work/day than average |
| = 1.0 | Exactly average |
| < 1.0 | Does less weighted work/day than average |

---

## Speed Factor

**Measures:** How fast a user completes actions vs. team average (weighted by importance).

```
Speed Factor = Weighted Average of (Team Avg Duration / User Avg Duration)
```

For each action:
- `Ratio = Team Average Duration / User Average Duration`
- Weighted by: `action weight × user's sample count for that action`

| Speed Factor | Meaning |
|--------------|---------|
| > 1.0 | Faster than average |
| = 1.0 | Average speed |
| < 1.0 | Slower than average |

---

## Score Interpretation

| Score | Percentile | Label |
|-------|------------|-------|
| ≥ 150 | Top 10% | **High Performer** |
| 120–149 | Top 25% | **Above Average** |
| 100–119 | Middle 50% | **Average** |
| 80–99 | Bottom 25% | **Below Average** |
| < 80 | Bottom 10% | **Needs Attention** |

> **100 = exactly average** (Volume Factor 1.0 × Speed Factor 1.0 × 100)

---

## Ranking Tab Columns

| Column | Formula / Meaning |
|--------|-------------------|
| **Rank** | Sorted by Score descending |
| **Total Actions** | Σ action counts (all enabled actions) |
| **Weighted Total** | Σ (count × weight) |
| **Active Days** | Unique dates with ≥1 enabled action |
| **Weighted Daily Volume** | Weighted Total / Active Days |
| **Volume Delta** | (Volume Factor − 1) × 100% |
| **Speed Delta** | (Speed Factor − 1) × 100% |
| **Avg Duration** | Mean duration across all enabled actions |
| **Score** | Volume Factor × Speed Factor × 100 |

---

## Skip Threshold Deep Dive

### The Algorithm

1. **Sort** all rows by username, then date, then time
2. **Group** by username
3. **For each user**, iterate consecutive rows on same day:
   - Calculate `gap = current_time − previous_time` (seconds)
   - If `gap ≤ 0`: skip (duplicate or out of order)
   - If `gap > threshold_minutes × 60`: skip (break/idle)
   - Else: record `gap` as duration for **previous action**

### Why Previous Action?

The time *between* Action A and Action B is attributed to **Action A** — it represents how long the user spent on Action A before moving to B.

### Example Walkthrough

**Threshold: 5 minutes (300 seconds)**

| Time | Action | Gap from Prev | Counted For | Duration |
|------|--------|---------------|-------------|----------|
| 09:00 | Ingest clip | — | — | — |
| 09:08 | Edit clip | 8 min (480s) | Ingest clip | **IGNORED** (>300) |
| 09:12 | Update detect | 4 min (240s) | Edit clip | **240s** |
| 09:15 | Mark POI | 3 min (180s) | Update detect | **180s** |
| 10:00 | Ingest clip | 45 min | Mark POI | **IGNORED** |
| 10:05 | Edit clip | 5 min (300s) | Ingest clip | **300s** |

**Result:** Only 3 durations counted (240s, 180s, 300s)

### Threshold Impact

| Threshold | More Gaps Counted | Effect on Avg Duration |
|-----------|-------------------|------------------------|
| 2 min | Fewer | Lower (only tight sequences) |
| 5 min | Moderate | Balanced |
| 15 min | More | Higher (includes transitions) |
| 60 min | Most | Highest (near-continuous) |

---

## Action Details Tab

Shows per-user, per-action breakdown:

| Column | Meaning |
|--------|---------|
| **User** | Username |
| **Action** | Action name |
| **Avg Duration** | Mean of counted gaps (HH:MM:SS.mmm) |
| **Sample Count** | Number of gaps measured for this combo |

Use to:
- Identify which actions drive scores
- Spot data quality issues (too few samples)
- Compare users on specific actions

---

## Markdown Tab

Complete report including:
- Report metadata (threshold, row counts, actions)
- Action weights table
- Full ranking table
- Combined results (team averages per action)
- Per-user duration tables
- Generation timestamp

**Identical to exported .md file.**

---

## Info Tab

Built-in reference:
- All formulas
- Weight rationale
- CSV format spec
- Version & license