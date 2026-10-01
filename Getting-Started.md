# Getting Started

## System Requirements

| Platform | Requirements |
|----------|--------------|
| **Windows** | Download `.exe` from [Releases](https://github.com/shotlekov/user-productivity-tool/releases) — no installation needed |
| **Linux** | Python 3.10+ + tkinter (`sudo apt install python3-tk` on Ubuntu/Debian) |
| **macOS** | Python 3.10+ (tkinter included with Python from python.org) |

## Installation

### Option 1: GUI Application (Recommended)

**Windows:**
1. Download `UserProductivityTool.exe` from [Releases](https://github.com/shotlekov/user-productivity-tool/releases)
2. Double-click to run

**Linux/macOS:**
```bash
git clone https://github.com/shotlekov/user-productivity-tool.git
cd user-productivity-tool
python3 user_productivity_tool.py --gui
```

### Option 2: Command Line Only

```bash
git clone https://github.com/shotlekov/user-productivity-tool.git
cd user-productivity-tool
python3 user_productivity_tool.py --input your_data.csv --output report.md
```

## Launch Methods

| Method | Command | Best For |
|--------|---------|----------|
| **GUI** | `python3 user_productivity_tool.py --gui` | Interactive use, exploration |
| **CLI** | `python3 user_productivity_tool.py --input data.csv` | Automation, scripts, CI/CD |
| **Launcher** | `python3 launch_gui.py` | Linux desktop integration |

## First Run

1. Launch the GUI
2. Click **"Browse..."** in the Input Card
3. Select your CSV file (see [CSV Format](CSV-Format))
4. Click **"Generate Report"**
5. Review results in the tabs
6. Click **"Export Markdown"** to save

## Sample Data

A `sample.csv` is included in the repository for testing:

```csv
day,time,username,action
2024-01-01,09:00:00,user1,Review
2024-01-01,09:30:00,user1,Write
2024-01-01,10:00:00,user1,Review
2024-01-01,09:15:00,user2,Write
2024-01-01,10:00:00,user2,Debug
```

Try it: `python3 user_productivity_tool.py --gui` → Browse to `sample.csv` → Generate Report