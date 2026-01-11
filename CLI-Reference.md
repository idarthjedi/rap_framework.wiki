# CLI Reference

Command-line interface reference for all RAP ecosystem tools.

## Research Assistant Platform

### Main Command

```bash
uv run rap <plan_name> [arguments...] [options]
```

### Listing Plans

```bash
# Show available plans
uv run rap

# Output:
# Available plans:
#   scholarly_assessment  - Analyze academic papers with methodology classification
#   expert_grader        - Grade student papers against a rubric
```

### Plan Help

```bash
# Show plan-specific help
uv run rap scholarly_assessment --help

# Output:
# Usage: rap scholarly_assessment [OPTIONS] INPUT_SCHOLARLY_PAPER OUTPUT_REPORT
#
# Analyze academic papers with methodology classification
#
# Arguments:
#   INPUT_SCHOLARLY_PAPER  Academic paper to analyze (PDF, DOCX, or MD)
#   OUTPUT_REPORT          Output path for assessment report
#
# Options:
#   --log-level, -l TEXT   Logging level (ERROR, WARNING, INFO, DEBUG, TRACE)
#   --headless             Suppress interactive prompts
#   --config PATH          Custom config file path
#   --model-override TEXT  Override plan model (e.g., anthropic:claude-3-5-sonnet)
#   --max-tokens INT       Override max tokens
#   --help                 Show this message and exit.
```

### Global Options

| Option | Short | Description |
|--------|-------|-------------|
| `--log-level` | `-l` | Set logging level |
| `--headless` | | Suppress interactive prompts |
| `--config` | | Use custom config file |
| `--model-override` | | Override LLM model |
| `--max-tokens` | | Override token limit |
| `--help` | | Show help |

### Log Levels

| Level | Description |
|-------|-------------|
| `ERROR` | Errors only |
| `WARNING` | Warnings and errors |
| `INFO` | Normal operation (default) |
| `DEBUG` | Detailed diagnostics + file logging |
| `TRACE` | Full prompts/responses to files |

### Examples

```bash
# Basic analysis
uv run rap scholarly_assessment paper.pdf report.md

# With debug logging
uv run rap scholarly_assessment paper.pdf report.md -l DEBUG

# Headless mode (batch processing)
uv run rap scholarly_assessment paper.pdf report.md --headless

# Override model
uv run rap scholarly_assessment paper.pdf report.md \
  --model-override anthropic:claude-3-5-sonnet-20241022

# Custom config
uv run rap scholarly_assessment paper.pdf report.md \
  --config ~/custom-config.json

# Full trace for debugging
uv run rap scholarly_assessment paper.pdf report.md -l TRACE
```

---

## RAP Setup Utility

### Interactive Setup

```bash
uv run rap-setup
```

Prompts for configuration values and saves to `~/.config/rap/.env`.

### Show Configuration

```bash
uv run rap-setup --show

# Output:
# RAP Configuration:
#   RAP_OUTPUT_DIR: ~/Documents/RAP/output
#   RAP_CACHE_DIR: ~/.cache/rap
#   RAP_OLLAMA_BASE_URL: http://localhost:11434
#   RAP_PROMPTS_DIR: ~/.config/rap/prompts
```

### Reset to Defaults

```bash
uv run rap-setup --reset
```

---

## RAP Cache Utility

### Show Cache Statistics

```bash
uv run rap-cache --show

# Output:
# Cache Statistics:
#   Location: ~/.cache/rap/markdown
#   Markitdown: 15 files, 2.3 MB
#   Docling: 8 files, 4.1 MB
#   Total: 23 files, 6.4 MB
```

### Clear Cache

```bash
# Clear all cache
uv run rap-cache --clear all

# Clear specific converter cache
uv run rap-cache --clear markitdown
uv run rap-cache --clear docling
```

---

## RAP Importer Plugin

### Main Command

```bash
uv run rap-importer [options]
```

### Execution Modes

| Mode | Command | Description |
|------|---------|-------------|
| Background | `uv run rap-importer` | Spawn daemon, return to terminal |
| Foreground | `uv run rap-importer --foreground` | Run in terminal (for debugging) |
| Run Once | `uv run rap-importer --runonce` | Process existing files and exit |

### Options

| Option | Description |
|--------|-------------|
| `--foreground` | Run in foreground (don't daemonize) |
| `--runonce` | Process existing files and exit |
| `--log-level` | Set logging level |
| `--config` | Custom config file path |
| `--help` | Show help |

### Examples

```bash
# Normal background operation
uv run rap-importer

# Debug in terminal
uv run rap-importer --foreground --log-level DEBUG

# Process existing files once
uv run rap-importer --runonce

# Use custom config
uv run rap-importer --config ~/my-config.json
```

### Menu Bar App

When running in background mode, a menu bar icon provides:

- Status indicator (watching/paused)
- Recent activity log
- Pause/Resume watching
- Open config file
- Quit application

---

## RAP Obsidian Utils

### obsidian-frontmatter

Adds Obsidian-compatible YAML front matter to markdown files.

```bash
uv run obsidian-frontmatter [OPTIONS] FILE
```

#### Required Arguments

| Argument | Description |
|----------|-------------|
| `FILE` | Markdown file to process |

#### Options

| Option | Short | Description |
|--------|-------|-------------|
| `--output-dir` | `-o` | Output directory (required) |
| `--dry-run` | `-n` | Preview without writing |
| `--verbose` | `-v` | Show detailed output |
| `--quiet` | `-q` | Suppress output except errors |
| `--help` | | Show help |

#### Examples

```bash
# Process a file
uv run obsidian-frontmatter -o ./output paper.md

# Dry run (preview changes)
uv run obsidian-frontmatter -o ./output -n paper.md

# Verbose output
uv run obsidian-frontmatter -o ./output -v paper.md

# Process multiple files
for f in *.md; do
  uv run obsidian-frontmatter -o ./output "$f"
done
```

---

### obsidian-sync

Synchronizes markdown files between directories, copying only changed files.

```bash
uv run obsidian-sync [OPTIONS] SOURCE_DIR DEST_DIR
```

#### Required Arguments

| Argument | Description |
|----------|-------------|
| `SOURCE_DIR` | Source directory containing markdown files |
| `DEST_DIR` | Destination directory for synced files |

#### Options

| Option | Short | Description |
|--------|-------|-------------|
| `--dry-run` | `-n` | Preview without copying |
| `--verbose` | `-v` | Show detailed file list |
| `--quiet` | `-q` | Suppress output except errors |
| `--help` | | Show help |

#### Change Detection

Files are synced when:
1. File doesn't exist in destination (new)
2. Source file has newer modification time (modified)
3. If mtimes match, content hash differs (content changed)

#### Examples

```bash
# Sync markdown files
uv run obsidian-sync ~/RAP/output ~/Obsidian/Research

# Dry run (preview what would sync)
uv run obsidian-sync -n ~/RAP/output ~/Obsidian/Research

# Verbose output (show all files)
uv run obsidian-sync -v ~/RAP/output ~/Obsidian/Research
```

#### Output

```
Source: /Users/you/RAP/output
Destination: /Users/you/Obsidian/Research

╭──────────────── Sync Summary ────────────────╮
│ Synced: 5 file(s)                            │
│ Skipped: 12 file(s)                          │
╰──────────────────────────────────────────────╯
```

With `--dry-run`:
```
                Files to Sync (3)
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━┓
┃ File                           ┃ Reason      ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━┩
│ paper1.md                      │ new         │
│ paper2.md                      │ modified    │
│ folder/paper3.md               │ new         │
└────────────────────────────────┴─────────────┘
```

#### Notes

- Only `.md` files are synced
- Directory structure is preserved
- Files are never deleted from destination
- Uses `~` expansion for paths

---

## Environment Variables

### RAP Platform

| Variable | Default | Description |
|----------|---------|-------------|
| `RAP_OUTPUT_DIR` | `~/Documents/RAP` | Output directory |
| `RAP_CACHE_DIR` | `~/.cache/rap` | Cache directory |
| `RAP_OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server URL |
| `RAP_PROMPTS_DIR` | `~/.config/rap/prompts` | Prompts directory |
| `RAP_CONFIG_FILE` | `~/.config/rap/config/config.json` | Config file path |
| `RAP_HEADLESS` | `false` | Enable headless mode |
| `RAP_DOCLING_OCR` | `true` | Enable Docling OCR |
| `ANTHROPIC_API_KEY` | | Anthropic API key |
| `OPENAI_API_KEY` | | OpenAI API key |

### Setting Variables

```bash
# In ~/.config/rap/.env
RAP_OUTPUT_DIR=~/Documents/RAP/output
RAP_OLLAMA_BASE_URL=http://localhost:11434

# Or export in shell
export RAP_OUTPUT_DIR=~/Documents/RAP/output
```

---

## Exit Codes

### RAP Platform

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Configuration error |
| 3 | Validation error |
| 4 | Agent/LLM error |

### RAP Importer

| Code | Meaning |
|------|---------|
| 0 | Success (or clean shutdown) |
| 1 | General error |
| 2 | Configuration error |
| 3 | Watch folder not found |

### Obsidian Utils

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | File not found |
| 3 | Validation error |

---

## Shell Completion

### Bash

```bash
# Add to ~/.bashrc
eval "$(_RAP_COMPLETE=bash_source uv run rap)"
```

### Zsh

```bash
# Add to ~/.zshrc
eval "$(_RAP_COMPLETE=zsh_source uv run rap)"
```

### Fish

```bash
# Add to ~/.config/fish/completions/rap.fish
_RAP_COMPLETE=fish_source uv run rap | source
```

---

**Previous:** [[Agent-Framework]] - LLM provider integration
**Next:** [[Importer-Setup]] - Installation and configuration
