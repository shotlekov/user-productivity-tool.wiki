# Interface Guide

## Overview

The GUI consists of **5 main cards** arranged in a responsive layout:

```
┌─────────────────────────────────────────────────────────────────────┐
│ 1. INPUT CARD                    │ 2. ACTION WEIGHTS CARD           │
│    • CSV file picker             │    • Action list with checkboxes │
│    • Skip threshold (minutes)    │    • Weight inputs               │
│    • Theme toggle (Light/Dark)   │    • Select All / Clear All      │
├──────────────────────────────────┼──────────────────────────────────┤
│ 3. USERS CARD                    │ 4. RESULTS TABS                  │
│    • User list with checkboxes   │    • Ranking — sorted scores     │
│    • Select All / Clear All      │    • Action Details — breakdown  │
│                                  │    • Markdown — full report      │
│                                  │    • Info — documentation        │
├──────────────────────────────────┴──────────────────────────────────┤
│ 5. BOTTOM BAR                                                       │
│    • Generate Report  • Export Markdown  • Status messages          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 1. Input Card

| Element | Purpose |
|---------|---------|
| **CSV File** | Path to your input CSV file |
| **Browse...** | Opens file picker (filters `.csv` files) |
| **Skip Threshold (minutes)** | Maximum gap between actions to count as continuous work (default: 5) |
| **Theme** | Switch between Light/Dark mode instantly |

**Skip Threshold Explained:** Gaps longer than this are treated as breaks and excluded from duration calculations. See [Understanding Reports](Understanding-Reports#skip-threshold).

---

## 2. Action Weights Card

Displays all unique actions found in the loaded CSV.

| Column | Description |
|--------|-------------|
| **Action Name** | Read-only, from CSV data |
| **Enabled ✓** | Check to include in calculations; uncheck to exclude |
| **Weight** | Numerical importance (higher = more important, must be ≥ 0) |

**Buttons:**
- **Select All Actions** — Enable all checkboxes
- **Clear All Actions** — Disable all checkboxes

### Default Weights (Built-in)

| Action | Weight | Rationale |
|--------|--------|-----------|
| Ingest clip | 5.0 | High-value, complex task |
| Edit clip | 4.0 | Core production work |
| Update detect | 2.5 | Maintenance task |
| Deactivate clip & delete detects | 2.5 | Cleanup task |
| Mark POI as Done | 1.0 | Quick administrative task |

> **Custom actions** in your CSV appear with weight 1.0 and can be adjusted like any other.

---

## 3. Users Card

Lists all unique usernames from the CSV.

| Column | Description |
|--------|-------------|
| **Username** | Read-only, from CSV data |
| **Enabled ✓** | Check to include in report; uncheck to exclude |

**Buttons:**
- **Select All Users** — Enable all checkboxes
- **Clear All Users** — Disable all checkboxes

> Rows with username "system" (case-insensitive) are automatically excluded.

---

## 4. Results Tabs

### Ranking Tab
Users sorted by **Productivity Score** (highest first).

| Column | Meaning |
|--------|---------|
| **Rank** | Position (1 = best) |
| **User** | Username |
| **Total Actions** | Count of all actions |
| **Weighted Total** | Sum of (count × weight) |
| **Active Days** | Days with activity |
| **Weighted Daily Volume** | Weighted actions per active day |
| **Volume Delta** | % vs team average volume |
| **Speed Delta** | % vs team average speed |
| **Avg Duration** | Mean time per action (MM:SS.mmm) |
| **Score** | Volume × Speed × 100 |

### Action Details Tab
Per-user, per-action breakdown:
- Average duration
- Sample count (measurements)
- Individual statistics

### Markdown Tab
Complete report as formatted Markdown — identical to exported file.

### Info Tab
Built-in documentation:
- Calculation formulas
- Weight explanations
- CSV format reference
- Version info

---

## 5. Bottom Bar

| Button | Action |
|--------|--------|
| **Generate Report** | Starts background calculation; UI stays responsive |
| **Export Markdown** | Opens save dialog for `.md` file |
| **Status Area** | Shows progress, errors, success messages |

---

## Themes

| Theme | Background | Text | Accent |
|-------|------------|------|--------|
| **Light** | Slate-50/White | Slate-950 | Blue-600 |
| **Dark** | Slate-950 | Slate-50 | Cyan-400 |

Switch instantly via dropdown in Input Card — no restart needed.