# Troubleshooting

## Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| **"CSV is missing required columns"** | Column names don't match | Check columns: `day`/`date`, `hour`/`time`, `username`/`user`, `action` |
| **"No data loaded"** | Empty CSV or wrong encoding | Verify CSV has data rows; save as UTF-8 |
| **Users/actions not appearing** | Haven't generated report yet | Click "Generate Report" first — lists populate after CSV load |
| **Report shows all zeros** | Threshold too low or actions disabled | Increase threshold; verify actions are checked in Action Weights Card |
| **Export button disabled** | No report generated | Click "Generate Report" first |
| **GUI won't start (Linux)** | Missing tkinter | `sudo apt install python3-tk` (Ubuntu/Debian) |
| **GUI won't start (Windows)** | Python not in PATH | Use the `.exe` from Releases instead |
| **Special characters garbled** | Wrong CSV encoding | Re-save CSV as UTF-8 (VS Code: File → Save with Encoding → UTF-8) |
| **Memory error on large file** | File too large for RAM | Use CLI mode; split CSV by date/user |

---

## CSV-Specific Issues

### "Invalid date/time format"
**Supported formats:**
- `YYYY-MM-DD HH:MM:SS` (e.g., `2024-01-15 09:30:00`)
- `YYYY-MM-DD HH:MM` (e.g., `2024-01-15 09:30`)
- `DD.MM.YYYY HH:MM:SS` (e.g., `15.01.2024 09:30:00`)

**Fix:** Standardize date column in your data pipeline.

### "Duplicate rows detected"
**Cause:** Same user, same day, same time, same action appears multiple times.

**Fix:** Deduplicate in source: `sort -u data.csv > data_deduped.csv`

### "System user not excluded"
**Cause:** Username is "System" or "SYSTEM" not "system".

**Fix:** Tool excludes case-insensitive "system". Check for variations.

---

## Report Issues

### "Score seems wrong"
**Check:**
1. Skip threshold appropriate for your workflow?
2. Action weights reflect business value?
3. Right users/actions enabled?
4. Enough data (sample count > 5 per action)?

### "Volume Delta / Speed Delta show N/A"
**Cause:** User has no active days or no duration samples.

**Fix:** Ensure user has actions on at least one day with consecutive actions within threshold.

### "Ranking order unexpected"
**Remember:** Score = Volume Factor × Speed Factor × 100
- High volume + low speed = medium score
- Low volume + high speed = medium score
- Both high = top score

---

## Performance Issues

| Symptom | Fix |
|---------|-----|
| GUI freezes during generation | Normal for large files — wait; uses background thread |
| Generation > 30 seconds | Use CLI mode; consider splitting CSV by month |
| High memory usage | CLI mode uses less memory than GUI |

---

## Error Messages Reference

| Error | Meaning | Action |
|-------|---------|--------|
| `ValueError: CSV is missing required columns` | Column headers don't match | Fix CSV headers |
| `FileNotFoundError` | Input file doesn't exist | Check path |
| `PermissionError` | Can't read/write file | Check permissions |
| `csv.Error` | Malformed CSV | Fix quoting/delimiters |
| `UnicodeDecodeError` | Wrong encoding | Save as UTF-8 |

---

## Getting Help

1. **Check Info Tab** in GUI — built-in documentation
2. **Run with `--help`** — shows all CLI options
3. **GitHub Issues:** https://github.com/shotlekov/user-productivity-tool/issues
4. **Include when reporting:**
   - OS & Python version
   - Error message (full traceback)
   - Sample CSV (anonymized)
   - Steps to reproduce