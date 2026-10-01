# User Productivity Tool Wiki

Welcome to the **User Productivity Tool** documentation wiki. This tool analyzes user action logs from CSV files and generates productivity reports with weighted scoring.

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | System requirements & launch instructions |
| [Interface Guide](Interface-Guide) | UI layout & card explanations |
| [Step-by-Step Guide](Step-by-Step-Guide) | 4-phase operation walkthrough |
| [CSV Format](CSV-Format) | Required columns, delimiters, examples |
| [Configuration](Configuration) | Action weights, thresholds, user selection |
| [Understanding Reports](Understanding-Reports) | Score calculation & skip threshold logic |
| [Command Line](Command-Line) | CLI options & automation examples |
| [Troubleshooting](Troubleshooting) | Common issues & solutions |
| [Tips & Best Practices](Tips-and-Best-Practices) | 5 tips for best results |

## What This Tool Does

- **Loads** user action logs from CSV files (comma, semicolon, tab, pipe delimited)
- **Calculates** time spent on each action per user
- **Weights** actions by importance (configurable)
- **Ranks** users by combined productivity score
- **Exports** complete reports to Markdown (.md) files

## Quick Start

```bash
# GUI Mode (recommended)
python3 user_productivity_tool.py --gui

# Command Line
python3 user_productivity_tool.py --input data.csv --output report.md
```

## Requirements

- **Python**: 3.10+
- **tkinter**: Included on Windows/macOS; Linux: `sudo apt install python3-tk`

## Repository

- **Source**: https://github.com/shotlekov/user-productivity-tool
- **Issues**: https://github.com/shotlekov/user-productivity-tool/issues
- **Releases**: https://github.com/shotlekov/user-productivity-tool/releases

---

*Last updated: 2026*