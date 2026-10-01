# Step-by-Step Guide

Follow these 4 phases to go from CSV to Markdown report.

---

## Phase 1: Load Your CSV File

### Step 1.1 — Open the Tool
```bash
python3 user_productivity_tool.py --gui
```
Or double-click `UserProductivityTool.exe` on Windows.

### Step 1.2 — Select CSV File
1. Look at **Input Card** (top-left)
2. Click **"Browse..."** button
3. Navigate to your CSV file
4. Click **Open**

### Step 1.3 — Verify Load
- Status bar shows: `Loaded X actions, Y users from filename.csv`
- **Action Weights Card** populates with actions from CSV
- **Users Card** populates with usernames from CSV

> **Tip:** Tool auto-detects delimiters (comma, semicolon, tab, pipe) and handles UTF-8 BOM.

---

## Phase 2: Configure Calculation Parameters

### Step 2.1 — Set Skip Threshold (Important!)
- **Location:** Input Card → "Skip Threshold (minutes)"
- **Default:** 5 minutes
- **Purpose:** Ignores gaps longer than this (lunch, meetings, breaks)
- **Adjust:** Higher for longer natural breaks; lower for tighter tracking

### Step 2.2 — Choose Actions to Include
- **Location:** Action Weights Card
- **Default:** All actions checked
- **Action:** Uncheck actions to exclude (e.g., "Meeting", "Break")

### Step 2.3 — Adjust Action Weights
- **Location:** Action Weights Card → Weight column
- **How:** Click weight number, type new value
- **Guideline:** Weight by business value, not just time

| Action | Default | Example Adjustment |
|--------|---------|-------------------|
| Ingest clip | 5.0 | 6.0 if most critical |
| Edit clip | 4.0 | 5.0 if core work |
| Update detect | 2.5 | 3.0 if high priority |
| Mark POI as Done | 1.0 | 0.5 if low value |

### Step 2.4 — Select Users
- **Location:** Users Card
- **Default:** All users checked
- **Action:** Uncheck users to exclude
- **Bulk:** Use "Select All" / "Clear All"

### Step 2.5 — Choose Theme (Optional)
- **Location:** Input Card → Theme dropdown
- **Options:** Light / Dark
- **Effect:** Instant color scheme change

---

## Phase 3: Generate Report

### Step 3.1 — Click "Generate Report"
- **Location:** Bottom bar, left button
- **What happens:** Button disables, shows "Generating...", processing in background

### Step 3.2 — Wait for Completion
- **Time:** 1–5 seconds (up to 30s for 100k+ rows)
- **Status:** "Report generated successfully"
- **Tabs populate:** Ranking, Action Details, Markdown, Info

### Step 3.3 — Review Results
Click each tab:

| Tab | Use For |
|-----|---------|
| **Ranking** | Quick comparison, identify top/bottom performers |
| **Action Details** | Deep dive into specific user-action combinations |
| **Markdown** | Preview exact export content |
| **Info** | Reference formulas & logic |

---

## Phase 4: Export to Markdown

### Step 4.1 — Click "Export Markdown"
- **Location:** Bottom bar, right button

### Step 4.2 — Save File
1. Choose folder
2. Name file (e.g., `productivity_report_2024_Q1.md`)
3. Click **Save**

### Step 4.3 — Verify
- Status: `Markdown exported to /path/to/file.md`
- Open in any editor: VS Code, Obsidian, Notepad, GitHub, Notion

---

## Complete Workflow Summary

```
Load CSV → Set Threshold → Pick Actions → Set Weights → Pick Users → Generate → Export
    │           │              │             │            │           │         │
  1 min       30 sec         1 min         1 min        30 sec      5 sec     10 sec
```

**Total time:** ~5 minutes for first run, ~2 minutes for repeat runs with same settings.