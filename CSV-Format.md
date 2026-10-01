# CSV Format

## Required Columns

Your CSV **must** contain these four data fields (column names are flexible, case-insensitive):

| Required Data | Accepted Column Names |
|---------------|----------------------|
| **Date** | `day`, `date` |
| **Time** | `hour`, `time` |
| **Username** | `username`, `user`, `user_name` |
| **Action** | `action` |

---

## Supported Date/Time Formats

| Format | Example |
|--------|---------|
| `DD.MM.YYYY HH:MM:SS` | `15.01.2024 09:30:00` |
| `YYYY-MM-DD HH:MM:SS` | `2024-01-15 09:30:00` |
| `YYYY-MM-DD HH:MM` | `2024-01-15 09:30` |

---

## Supported Delimiters

| Delimiter | Example | Use Case |
|-----------|---------|----------|
| Comma (`,`) | `a,b,c` | Standard CSV (US/UK) |
| Semicolon (`;`) | `a;b;c` | European CSV |
| Tab (`\t`) | `a\tb\tc` | TSV files |
| Pipe (`|`) | `a\|b\|c` | Pipe-delimited |

> Tool auto-detects delimiter from first 4KB of file.

---

## Example Valid CSV

### Minimal (comma-delimited)
```csv
day,time,username,action
2024-01-15,09:00:00,alice,Ingest clip
2024-01-15,09:15:00,alice,Edit clip
2024-01-15,09:45:00,bob,Update detect
2024-01-15,10:00:00,alice,Mark POI as Done
```

### European (semicolon, DD.MM.YYYY)
```csv
day;time;username;action
15.01.2024;09:00:00;alice;Ingest clip
15.01.2024;09:15:00;alice;Edit clip
15.01.2024;09:45:00;bob;Update detect
```

### With Extra Columns (ignored)
```csv
day,time,username,action,department,project
2024-01-15,09:00:00,alice,Ingest clip,Video,ProjectA
2024-01-15,09:15:00,alice,Edit clip,Video,ProjectA
```

> Extra columns are ignored — only the 4 required fields are used.

---

## Automatic Filtering

The tool **automatically excludes** these rows:

| Filter | Description |
|--------|-------------|
| **System user** | Username = "system" (case-insensitive) |
| **Missing action** | Empty or null action field |
| **Invalid datetime** | Unparseable date/time |
| **Duplicates** | Same user, same day, same time, same action |
| **Zero/negative gaps** | Out-of-order or simultaneous actions |

---

## Encoding

- **Default:** UTF-8 with BOM support (`utf-8-sig`)
- **If garbled:** Re-save as UTF-8 in your editor (VS Code: `File → Save with Encoding → UTF-8`)

---

## Sample File

A `sample.csv` is included in the repository:

```csv
day,time,username,action
2024-01-01,09:00:00,user1,Review
2024-01-01,09:30:00,user1,Write
2024-01-01,10:00:00,user1,Review
2024-01-01,09:15:00,user2,Write
2024-01-01,10:00:00,user2,Debug
2024-01-02,09:00:00,user1,Write
2024-01-02,09:30:00,user1,Debug
2024-01-02,10:00:00,user2,Review
2024-01-02,10:30:00,user2,Write
```

Test with: `python3 user_productivity_tool.py --input sample.csv --gui`