# Pipeline Configuration

Advanced configuration for RAP Importer's script pipeline, including chaining, filtering, and custom scripts.

## Pipeline Overview

The pipeline is a sequence of scripts that process each detected file:

```
┌─────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  File   │────►│ Script 1 │────►│ Script 2 │────►│ Script 3 │
│ Detected│     │          │     │          │     │          │
└─────────┘     └──────────┘     └──────────┘     └──────────┘
                     │                │                │
                     ▼                ▼                ▼
                  Success          Success          Success
                     │                │                │
                     └────────────────┴────────────────┘
                                     │
                                     ▼
                              Pipeline Complete
```

Scripts run sequentially. If any script fails, the pipeline stops.

## Script Configuration

### Basic Script

```json
{
  "name": "DEVONthink Import",
  "type": "applescript",
  "path": "scripts/devonthink_importer.scpt",
  "enabled": true,
  "args": ["{file_path}", "{relative_path}"]
}
```

### Script Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Display name for logging |
| `type` | Yes | Script type (see below) |
| `path` | Yes | Script path or command |
| `enabled` | No | Whether to run (default: true) |
| `args` | No | Arguments with variable substitution |
| `reqs` | No | Requirements description |
| `cwd` | No | Working directory (command type only) |
| `include_paths` | No | Run only on matching paths |
| `exclude_paths` | No | Skip matching paths |

### Script Types

| Type | Execution | Path Value |
|------|-----------|------------|
| `applescript` | `osascript <path> <args>` | `.scpt` file path |
| `python` | `python <path> <args>` | `.py` file path |
| `command` | Direct shell execution | Command string |

### AppleScript Example

```json
{
  "name": "DEVONthink Import",
  "type": "applescript",
  "path": "scripts/devonthink_importer.scpt",
  "reqs": "DEVONthink 3 must be running",
  "args": ["{file_path}", "{relative_path}"]
}
```

### DEVONthink Importer: MCP or AppleScript

The DEVONthink step has two interchangeable implementations with identical arguments. Keep both entries next to each other in the pipeline and **enable exactly one** — both enabled would import every file twice:

```json
{
  "name": "DEVONthink Import",
  "type": "applescript",
  "path": "scripts/devonthink_importer.scpt",
  "enabled": false,
  "args": ["{file_path}", "{relative_path}", "300"],
  "include_paths": ["Liberty.University/*"],
  "timeout": 600
},
{
  "name": "DEVONthink Import (MCP)",
  "type": "python",
  "path": "scripts/devonthink_importer.py",
  "enabled": true,
  "args": ["{file_path}", "{relative_path}", "300"],
  "include_paths": ["Liberty.University/*"],
  "timeout": 600
}
```

To switch back to the AppleScript, swap the two `enabled` values and restart the importer. The third argument is the OCR timeout in seconds; keep it below `timeout` so the importer reports a clear error before the pipeline kills it. See [DEVONthink Integration](DEVONthink-Integration#the-mcp-importer) for the MCP importer's options.

### Python Script Example

```json
{
  "name": "Extract Metadata",
  "type": "python",
  "path": "scripts/extract_metadata.py",
  "args": ["--file", "{file_path}", "--output", "{base_folder}/metadata.json"]
}
```

### Command Example

```json
{
  "name": "Copy to Backup",
  "type": "command",
  "path": "cp",
  "args": ["{file_path}", "/Volumes/Backup/{relative_path}"],
  "cwd": "/"
}
```

## Variable Substitution

Variables in `args` are replaced at runtime:

| Variable | Description | Example |
|----------|-------------|---------|
| `{file_path}` | Full POSIX path | `/Users/you/Inbox/DB/file.pdf` |
| `{relative_path}` | Path from watch folder | `DB/Group/file.pdf` |
| `{filename}` | Just the filename | `file.pdf` |
| `{database}` | First path component | `DB` |
| `{group_path}` | Middle path components | `Group` or `Group/Sub` |
| `{base_folder}` | Watch folder path | `/Users/you/Inbox` |
| `{log_level}` | Current log level | `DEBUG` |

### Environment Variable Expansion

In addition to runtime variables, paths support environment variable expansion:

| Syntax | Description | Example |
|--------|-------------|---------|
| `${VAR}` | Environment variable | `${RAP_BASE}` → `/Users/you/RAP` |
| `~` | Home directory | `~/Documents` → `/Users/you/Documents` |

**Example with env vars:**

```json
{
  "name": "Analyze Paper",
  "type": "command",
  "path": "uv run rap scholarly_assessment",
  "cwd": "${DEV_BASE}/research_analysis_platform",
  "args": [
    "{file_path}",
    "--output-dir=${OBSIDIAN_BASE}/Slip-Box/{group_path}/"
  ]
}
```

Environment variables are defined in `config/.env`. See [[Configuration#RAP-Importer-Plugin]] for details.

### Path Breakdown Example

For file `/Users/you/Inbox/Research/Papers/2024/article.pdf`:

| Variable | Value |
|----------|-------|
| `{file_path}` | `/Users/you/Inbox/Research/Papers/2024/article.pdf` |
| `{relative_path}` | `Research/Papers/2024/article.pdf` |
| `{filename}` | `article.pdf` |
| `{database}` | `Research` |
| `{group_path}` | `Papers/2024` |
| `{base_folder}` | `/Users/you/Inbox` |

## Path Filtering

Scripts can be limited to specific paths using `include_paths` and `exclude_paths`.

### Filtering Logic

```
┌─────────────────────────────────────────────────────────────┐
│                    Path Filtering                            │
│                                                              │
│  1. No filters (both empty)                                  │
│     └─► Script runs on ALL files                            │
│                                                              │
│  2. Check exclude_paths FIRST                                │
│     └─► If ANY pattern matches → SKIP (blocklist wins)      │
│                                                              │
│  3. Check include_paths SECOND                               │
│     └─► If empty → run on all non-excluded files            │
│     └─► If set → at least ONE must match (allowlist)        │
└─────────────────────────────────────────────────────────────┘
```

**Key principle:** Exclude always wins over include.

### Pattern Syntax

Uses `fnmatch` glob patterns:

| Pattern | Matches |
|---------|---------|
| `*` | Any characters (single level) |
| `**` | Any characters (multiple levels) |
| `?` | Single character |
| `[abc]` | Character set |
| `[!abc]` | Negated character set |

### Example: Include Database, Exclude Subfolder

```json
{
  "name": "Process Liberty Files",
  "include_paths": ["Liberty University/*"],
  "exclude_paths": ["Liberty University/Archive/*"]
}
```
→ Runs on Liberty University files except Archive folder.

### Example: Only Specific Subfolder

```json
{
  "name": "Process HBR Articles",
  "include_paths": ["*/Harvard Business Review/*"]
}
```
→ Runs only on Harvard Business Review folder in any database.

### Example: Exclude Multiple Patterns

```json
{
  "name": "Standard Import",
  "exclude_paths": [
    "*/Archive/*",
    "*/Old/*",
    "*/.hidden/*"
  ]
}
```
→ Runs on all files except Archive, Old, and hidden folders.

### Example: Course-Specific Processing

```json
{
  "name": "Process BUSI Courses",
  "include_paths": ["*/BUSI*/*"]
}
```
→ Runs on any folder starting with "BUSI" in any database.

## Multi-Script Pipelines

Chain multiple scripts for complex workflows:

```json
{
  "pipeline": {
    "scripts": [
      {
        "name": "Validate PDF",
        "type": "python",
        "path": "scripts/validate_pdf.py",
        "args": ["{file_path}"],
        "enabled": true
      },
      {
        "name": "Extract Text",
        "type": "python",
        "path": "scripts/extract_text.py",
        "args": ["--input", "{file_path}", "--output", "/tmp/{filename}.txt"],
        "enabled": true
      },
      {
        "name": "Import to DEVONthink",
        "type": "applescript",
        "path": "scripts/devonthink_importer.scpt",
        "args": ["{file_path}", "{relative_path}"],
        "enabled": true
      },
      {
        "name": "Notify Completion",
        "type": "command",
        "path": "osascript",
        "args": ["-e", "display notification \"Imported {filename}\" with title \"RAP Importer\""],
        "enabled": true
      }
    ]
  }
}
```

### Pipeline Execution Rules

1. Scripts run in order
2. Each script must succeed (exit code 0) to continue
3. Failed script stops the pipeline
4. Disabled scripts are skipped
5. Path filters are checked per-script

## Conditional Scripts

Use path filtering for conditional execution:

```json
{
  "pipeline": {
    "scripts": [
      {
        "name": "Standard Import",
        "type": "applescript",
        "path": "scripts/devonthink_importer.scpt",
        "args": ["{file_path}", "{relative_path}"]
      },
      {
        "name": "Academic Analysis",
        "type": "python",
        "path": "scripts/analyze_paper.py",
        "args": ["{file_path}"],
        "include_paths": ["Research/*", "Academic/*"]
      },
      {
        "name": "Invoice Processing",
        "type": "python",
        "path": "scripts/process_invoice.py",
        "args": ["{file_path}"],
        "include_paths": ["Finance/Invoices/*"]
      }
    ]
  }
}
```

- All files go through Standard Import
- Only Research/Academic files get analyzed
- Only Finance/Invoices files get invoice processing

## Writing Custom Scripts

### Python Script Template

```python
#!/usr/bin/env python3
"""Custom pipeline script for RAP Importer."""

import argparse
import sys

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--file', required=True, help='Input file path')
    parser.add_argument('--database', help='Target database')
    args = parser.parse_args()

    try:
        # Your processing logic here
        print(f"Processing: {args.file}")

        # Return 0 for success
        return 0

    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        return 1

if __name__ == '__main__':
    sys.exit(main())
```

### AppleScript Template

```applescript
on run argv
    set filePath to item 1 of argv
    set relativePath to item 2 of argv

    try
        -- Your processing logic here
        log "Processing: " & filePath

        return "success"
    on error errMsg
        error errMsg
    end try
end run
```

### Script Exit Codes

| Code | Meaning | Pipeline Behavior |
|------|---------|-------------------|
| 0 | Success | Continue to next script |
| Non-zero | Failure | Stop pipeline, log error |

## Debugging Pipelines

### Enable Trace Logging

```bash
uv run rap-importer --foreground --log-level TRACE
```

Shows:
- Script arguments after substitution
- Script stdout/stderr
- Exit codes
- Timing information

### Test Individual Scripts

```bash
# Test AppleScript
osascript scripts/devonthink_importer.scpt \
  "/path/to/test.pdf" \
  "Database/Group/test.pdf"

# Test Python script
python scripts/my_script.py --file "/path/to/test.pdf"
```

### Dry Run Pattern

Add a `--dry-run` flag to your scripts:

```json
{
  "name": "My Script (Dry Run)",
  "type": "python",
  "path": "scripts/my_script.py",
  "args": ["--file", "{file_path}", "--dry-run"],
  "enabled": true
}
```

## Manual Trigger Watchers

Watchers can be configured to run only when triggered from the menu bar, rather than automatically on file changes.

### Trigger Modes

| Mode | Behavior |
|------|----------|
| `auto` (default) | Watches for file changes, processes on startup |
| `manual` | Only runs when clicked in "Run Manual" menu |

### Manual Watcher Configuration

```json
{
  "name": "Obsidian Sync",
  "trigger": "manual",
  "archive": false,
  "watch": {
    "base_folder": "${RAP_BASE}/SyncFolder"
  },
  "pipeline": {
    "scripts": [
      {
        "name": "Sync Files",
        "type": "command",
        "path": "uv run obsidian-sync",
        "cwd": "${DEV_BASE}/rap_obsidian_utils",
        "args": ["{base_folder}", "${OBSIDIAN_BASE}/Destination/"]
      }
    ]
  }
}
```

### Archive Behavior

The `archive` field controls whether files are moved to `_Archived/` after processing:

| Setting | Behavior |
|---------|----------|
| `true` | Archive files after successful processing |
| `false` | Leave files in place |
| (not set) | Default: `true` for auto, `false` for manual |

### Variables for Manual Watchers

Manual watchers have access to a limited set of variables (no file-specific context):

| Variable | Description | Example |
|----------|-------------|---------|
| `{base_folder}` | Watch folder path | `/Users/you/RAP/SyncFolder` |
| `{log_level}` | Current log level | `DEBUG` |

File-specific variables (`{file_path}`, `{filename}`, etc.) are **not available** for manual watchers.

### Menu Bar Integration

Manual watchers appear in a "Run Manual" submenu:

```
RAP Importer - 3 watchers
Files processed: 150
  RAP Research: 143
  Obsidian Transformer: 7
  Obsidian Sync: 0
---
Run Manual ▶
  Obsidian Sync     <-- Click to run pipeline
---
Retry - 0
Open Log File
Quit
```

### Use Cases

- **Sync operations:** Sync files between folders on-demand
- **Batch processing:** Run commands that operate on entire folders
- **Manual backups:** Trigger backup scripts when ready
- **External tool integration:** Run tools that manage their own file processing

---

## Complete Configuration Example

```json
{
  "name": "Research Document Pipeline",
  "global_exclude_paths": [
    "*/EndNote/*",
    "*/Staging/*",
    "*/.Trash/*"
  ],
  "watch": {
    "folder": "/Users/you/Research/Inbox",
    "patterns": ["*.pdf", "*.docx"],
    "recursive": true,
    "stability_seconds": 3,
    "delete_on_success": true
  },
  "pipeline": {
    "scripts": [
      {
        "name": "Validate Document",
        "type": "python",
        "path": "scripts/validate_document.py",
        "args": ["--file", "{file_path}"],
        "enabled": true
      },
      {
        "name": "DEVONthink Import",
        "type": "applescript",
        "path": "scripts/devonthink_importer.scpt",
        "reqs": "DEVONthink 3 must be running",
        "args": ["{file_path}", "{relative_path}"],
        "enabled": true
      },
      {
        "name": "Academic Paper Analysis",
        "type": "python",
        "path": "scripts/analyze_academic.py",
        "args": ["--file", "{file_path}", "--db", "{database}"],
        "include_paths": ["Academic/*", "Research/*"],
        "exclude_paths": ["*/Drafts/*"],
        "enabled": true
      },
      {
        "name": "Log Completion",
        "type": "command",
        "path": "echo",
        "args": ["Processed: {relative_path} at $(date)"],
        "enabled": false
      }
    ]
  }
}
```

---

**Previous:** [[Importer-Setup]] - Installation and configuration
**Next:** [[DEVONthink-Integration]] - AppleScript and OCR settings
