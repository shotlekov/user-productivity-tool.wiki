# Command Line

## Basic Usage

```bash
# Generate report to stdout
python3 user_productivity_tool.py --input data.csv

# Save to file
python3 user_productivity_tool.py --input data.csv --output report.md

# With options
python3 user_productivity_tool.py \
  --input data.csv \
  --output report.md \
  --threshold-minutes 10 \
  --actions "Ingest clip,Edit clip" \
  --weight "Ingest clip=5.0" \
  --weight "Edit clip=4.0" \
  --users "alice,bob"
```

---

## All Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--gui` | `-g` | Launch graphical interface | Off |
| `--input` | `-i` | Input CSV file path | **Required** |
| `--output` | `-o` | Output Markdown file path | Stdout |
| `--threshold-minutes` | `-t` | Skip threshold in minutes | `5.0` |
| `--actions` | `-a` | Comma-separated actions to include | All default |
| `--weight` | `-w` | Action weight as `ACTION=NUMBER` | Defaults |
| `--users` | `-u` | Comma-separated users to include | All |
| `--format` | `-f` | Output format: `md`, `txt` | `md` |
| `--help` | `-h` | Show help message | — |

---

## Option Details

### `--gui`
Launches the Tkinter GUI. Ignores other options (except `--input` for auto-load).

```bash
python3 user_productivity_tool.py --gui
python3 user_productivity_tool.py --gui --input data.csv  # Auto-loads CSV
```

### `--input` (Required for CLI)
Path to CSV file. Relative or absolute.

```bash
--input data.csv
--input /path/to/data.csv
--input ../data/file.csv
```

### `--output`
Output file path. If omitted, prints to stdout.

```bash
--output report.md
--output /reports/weekly_2024_01.md
```

### `--threshold-minutes`
Maximum gap (minutes) between actions to count as work time.

```bash
--threshold-minutes 5      # Default
--threshold-minutes 10     # Longer breaks allowed
--threshold-minutes 2      # Tighter tracking
```

### `--actions`
Comma-separated list of actions to include. Others excluded.

```bash
--actions "Ingest clip,Edit clip"
--actions "Ingest clip,Edit clip,Update detect"
```

> Names must match CSV exactly (case-sensitive).

### `--weight`
Custom weight for an action. Repeatable.

```bash
--weight "Ingest clip=5.0"
--weight "Edit clip=4.0" --weight "Update detect=3.0"
```

> Format: `ACTION=NUMBER` (no spaces around `=` unless quoted)

### `--users`
Comma-separated usernames to include. Others excluded.

```bash
--users "alice,bob"
--users "alice"
```

> Matches CSV usernames exactly (case-sensitive).

### `--format`
Output format.

```bash
--format md    # Markdown (default)
--format txt   # Plain text
```

---

## Automation Examples

### Daily Cron Job (Linux/macOS)
```bash
# /etc/cron.daily/productivity-report
#!/bin/bash
cd /opt/user-productivity-tool
python3 user_productivity_tool.py \
  --input /data/actions_$(date +%Y-%m-%d).csv \
  --output /reports/productivity_$(date +%Y-%m-%d).md \
  --threshold-minutes 10
```

### Weekly Batch (Windows Task Scheduler)
```bat
@echo off
cd C:\Tools\user-productivity-tool
python user_productivity_tool.py ^
  --input "C:\Data\actions_week_%DATE%.csv" ^
  --output "C:\Reports\productivity_week_%DATE%.md" ^
  --threshold-minutes 15 ^
  --actions "Ingest clip,Edit clip,Update detect" ^
  --weight "Ingest clip=6.0" ^
  --weight "Edit clip=5.0"
```

### CI/CD Pipeline (GitHub Actions)
```yaml
# .github/workflows/productivity.yml
name: Weekly Productivity Report
on:
  schedule:
    - cron: '0 9 * * 1'  # Every Monday 9 AM
jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements-build.txt
      - run: |
          python user_productivity_tool.py \
            --input data/weekly_actions.csv \
            --output report.md \
            --threshold-minutes 10
      - uses: actions/upload-artifact@v4
        with:
          name: productivity-report
          path: report.md
```

### PowerShell Script (Windows)
```powershell
# Generate-Report.ps1
param(
    [string]$InputFile = "data.csv",
    [string]$OutputFile = "report.md",
    [int]$Threshold = 5
)

python user_productivity_tool.py `
  --input $InputFile `
  --output $OutputFile `
  --threshold-minutes $Threshold `
  --actions "Ingest clip,Edit clip,Update detect,Deactivate clip & delete detects,Mark POI as Done" `
  --weight "Ingest clip=5.0" `
  --weight "Edit clip=4.0" `
  --weight "Update detect=2.5" `
  --weight "Deactivate clip & delete detects=2.5" `
  --weight "Mark POI as Done=1.0"
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (invalid args, missing file, parse error) |
| `2` | CSV validation error (missing columns, bad format) |

---

## Help Output

```bash
$ python3 user_productivity_tool.py --help
usage: user_productivity_tool.py [-h] [--gui] [--input INPUT] [--output OUTPUT]
                                 [--threshold-minutes THRESHOLD_MINUTES]
                                 [--actions ACTIONS [ACTIONS ...]]
                                 [--weight WEIGHT [WEIGHT ...]]
                                 [--users USERS [USERS ...]]
                                 [--format {md,txt}]

Read a CCR Users actions CSV and write or display a Markdown user productivity report.

options:
  -h, --help            show this help message and exit
  --gui                 Open the graphical interface.
  --input INPUT         Path to the Users actions CSV file.
  --output OUTPUT       Path for the Markdown report. Prints to stdout when omitted.
  --threshold-minutes THRESHOLD_MINUTES
                        Maximum action-to-action gap to count as processing time.
  --actions ACTIONS     Action to include. May be repeated.
  --weight WEIGHT       Action weight as ACTION=NUMBER. May be repeated.
  --users USERS         User to include. May be repeated.
  --format {md,txt}     Output format (default: md)
```