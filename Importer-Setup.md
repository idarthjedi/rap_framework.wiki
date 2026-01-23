# Importer Setup

Complete setup guide for the RAP Importer Plugin—a macOS file watcher for automatic PDF import to DEVONthink.

## Overview

The RAP Importer watches a folder for new files and processes them through a configurable pipeline, typically importing PDFs into DEVONthink with OCR.

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│ Watch Folder│────►│   Pipeline   │────►│   DEVONthink    │
│  (new PDFs) │     │   (scripts)  │     │  (OCR import)   │
└─────────────┘     └──────────────┘     └─────────────────┘
```

## Requirements

| Requirement | Notes |
|-------------|-------|
| **macOS** | Required (uses AppleScript, menu bar) |
| **Python 3.12+** | Via UV |
| **DEVONthink 3** | Pro version recommended for OCR |
| **UV** | Python package manager |

## Installation

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/idarthjedi/rap_framework_plugins.git
cd rap_importer_plugin
uv sync
```

### 2. Configure Environment Variables

Create a `.env` file with machine-specific paths:

```bash
cp config/.env.example config/.env
```

Edit `config/.env` with your paths:

```bash
# Root folder for RAP platform data (watch folders, archives)
RAP_BASE=~/RAP

# Root folder for development projects
DEV_BASE=~/development/anthropics/projects

# Root folder for Obsidian vault
OBSIDIAN_BASE=~/Obsidian/Leadership
```

These variables are used in `config.json` as `${RAP_BASE}`, `${DEV_BASE}`, etc.

### 3. Compile AppleScript

The DEVONthink integration script must be compiled:

```bash
osacompile -o scripts/devonthink_importer.scpt scripts/devonthink_importer.applescript
```

**Important:** Recompile after any changes to `.applescript` source files.

### 4. Grant Permissions

macOS requires explicit permissions for automation:

1. Open **System Preferences** → **Security & Privacy** → **Privacy**
2. Select **Automation** in sidebar
3. Enable your terminal app to control **DEVONthink 3**
4. Select **Files and Folders** in sidebar
5. Enable access to your watch folder

### 5. Verify DEVONthink Connection

```bash
# Test AppleScript can communicate with DEVONthink
osascript -e 'tell application id "DNtp" to get name of databases'
```

Expected output: list of your DEVONthink databases.

## Configuration

### Config File Location

`config/config.json` in the project directory.

### Basic Configuration

```json
{
  "name": "RAP Research",
  "watch": {
    "folder": "/Users/you/Research/Inbox",
    "patterns": ["*.pdf"],
    "recursive": true,
    "stability_seconds": 2,
    "delete_on_success": false
  },
  "pipeline": {
    "scripts": [
      {
        "name": "DEVONthink Import",
        "type": "applescript",
        "path": "scripts/devonthink_importer.scpt",
        "enabled": true,
        "args": ["{file_path}", "{relative_path}"]
      }
    ]
  }
}
```

### Watch Folder Structure

The watch folder structure determines DEVONthink routing:

```
/Users/you/Research/Inbox/          ← Watch folder
├── Database1/                       ← DEVONthink database name
│   ├── Group1/                      ← Target group
│   │   └── paper.pdf                ← File to import
│   └── Group2/Subgroup/
│       └── article.pdf
└── Database2/
    └── paper.pdf
```

**Path components:**
- `{database}` = First folder (e.g., `Database1`)
- `{group_path}` = Middle folders (e.g., `Group1` or `Group2/Subgroup`)
- `{filename}` = File name (e.g., `paper.pdf`)

### Watch Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `folder` | string | required | Absolute path to watch |
| `patterns` | array | `["*"]` | File patterns to match |
| `recursive` | bool | `true` | Watch subdirectories |
| `stability_seconds` | int | `2` | Wait time before processing |
| `delete_on_success` | bool | `false` | Remove source after success |

### Stability Seconds

Files are only processed after remaining unchanged for `stability_seconds`. This ensures:
- Large files finish copying
- Cloud sync completes
- Batch operations settle

```json
{
  "stability_seconds": 5  // Wait 5 seconds after last modification
}
```

### Delete on Success

When enabled, source files are deleted after successful pipeline completion:

```json
{
  "delete_on_success": true
}
```

**Safety:** Files matching `global_exclude_paths` are never deleted.

## Global Exclusions

Exclude folders from all processing:

```json
{
  "global_exclude_paths": [
    "*/EndNote/*",
    "*/Staging/*",
    "*/.Trash/*"
  ]
}
```

Files matching these patterns:
- Are silently skipped
- Never trigger any scripts
- Are never deleted

**Use case:** Folders where other applications place files.

## Running the Importer

### Background Mode (Default)

```bash
uv run rap-importer
```

- Spawns daemon process
- Returns control to terminal
- Shows menu bar icon

### Foreground Mode

```bash
uv run rap-importer --foreground
```

- Runs in terminal
- Shows console output
- Useful for debugging

### Run Once Mode

```bash
uv run rap-importer --runonce
```

- Processes existing files
- Exits when complete
- Useful for batch import

### With Debug Logging

```bash
uv run rap-importer --foreground --log-level DEBUG
```

## Menu Bar App

When running in background mode, a menu bar icon provides:

| Menu Item | Action |
|-----------|--------|
| **Status** | Shows watching/paused state |
| **Recent Activity** | Last 10 processed files |
| **Pause/Resume** | Toggle file watching |
| **Open Config** | Edit config.json |
| **View Logs** | Open log file |
| **Quit** | Stop the importer |

## Logging

### Log Levels

| Level | Description |
|-------|-------------|
| `ERROR` | Errors only |
| `WARNING` | Warnings and errors |
| `INFO` | Normal operation |
| `DEBUG` | Detailed diagnostics |
| `TRACE` | Full script output |

### Log Location

Logs are written to:
- Console (foreground mode)
- `~/Library/Logs/rap-importer/` (background mode)

### Log Rotation

Logs rotate automatically:
- Max size: 10 MB
- Keep: 5 backup files

## Notifications

The importer sends macOS notifications for:

| Event | Notification |
|-------|--------------|
| File processed | "Imported: filename.pdf to Database" |
| Pipeline error | "Error processing: filename.pdf" |
| Watch started | "Watching: /path/to/folder" |

## Testing Your Setup

### 1. Start in Foreground

```bash
uv run rap-importer --foreground --log-level DEBUG
```

### 2. Copy a Test File

```bash
# Create test structure
mkdir -p ~/Research/Inbox/TestDB/TestGroup
cp test.pdf ~/Research/Inbox/TestDB/TestGroup/
```

### 3. Watch the Output

```
[INFO] File detected: TestDB/TestGroup/test.pdf
[INFO] Waiting for stability (2s)...
[INFO] Processing: TestDB/TestGroup/test.pdf
[DEBUG] Running script: DEVONthink Import
[DEBUG] Args: ["/Users/you/Research/Inbox/TestDB/TestGroup/test.pdf", "TestDB/TestGroup/test.pdf"]
[INFO] Script completed: DEVONthink Import
[INFO] Pipeline complete: test.pdf
```

### 4. Verify in DEVONthink

- Open DEVONthink
- Check database "TestDB"
- Find group "TestGroup"
- Verify file was imported with OCR

## Troubleshooting

### "Application isn't running"

DEVONthink must be open:

```bash
open -a "DEVONthink 3"
```

### "Permission denied"

Grant automation permissions (see Installation step 3).

### Files Not Detected

Check watch folder path is correct:

```bash
# Verify folder exists
ls -la "/Users/you/Research/Inbox"

# Check config matches
cat config/config.json | grep folder
```

### Pipeline Errors

Enable debug logging to see script output:

```bash
uv run rap-importer --foreground --log-level TRACE
```

### AppleScript Errors

Test the script directly:

```bash
osascript scripts/devonthink_importer.scpt \
  "/path/to/test.pdf" \
  "DatabaseName/GroupName/test.pdf"
```

---

**Previous:** [[CLI-Reference]] - Command-line usage
**Next:** [[Pipeline-Configuration]] - Script chaining and routing
