# Configuration

Detailed configuration options for each project in the RAP ecosystem.

## Research Assistant Platform (RAP)

RAP uses a layered configuration system with multiple file types.

### Environment Configuration (.env)

User settings are stored at `~/.config/rap/.env`. Both `.env.example` (the template) and the generated user file are organized into labelled sections. Section headers are machine-parseable (`rap-setup --section NAME` relies on them):

```bash
# Research Assistant Platform (RAP) — User Configuration

# ═══════════════════════════════════════════════════════════════════════
# [global]
# Framework-wide paths, logging, and runtime toggles.
# ═══════════════════════════════════════════════════════════════════════
RAP_OUTPUT_DIR=~/Documents/RAP/output
RAP_CACHE_DIR=~/.cache/rap
RAP_PROMPTS_DIR=~/.config/rap/prompts
RAP_HEADLESS=false
RAP_DOCLING_OCR=true

# ═══════════════════════════════════════════════════════════════════════
# [agent]
# Framework-wide agent defaults. Per-provider sections may override these.
# ═══════════════════════════════════════════════════════════════════════
RAP_AGENT_PROVIDER=ollama
RAP_LLM_TIMEOUT=300
RAP_MAX_TOKENS_PER_STEP=50000
RAP_MAX_COST_PER_PLAN=10.00
RAP_MAX_RETRIES=3

# ═══════════════════════════════════════════════════════════════════════
# [anthropic]
# Any RAP_ANTHROPIC_* overrides the corresponding RAP_* in [agent] / [global].
# ═══════════════════════════════════════════════════════════════════════
ANTHROPIC_API_KEY=
RAP_ANTHROPIC_MODEL=claude-sonnet-4-20250514
# @overrides RAP_MAX_TOKENS_PER_STEP
RAP_ANTHROPIC_MAX_TOKENS=4096

# ═══════════════════════════════════════════════════════════════════════
# [openai]
# ═══════════════════════════════════════════════════════════════════════
OPENAI_API_KEY=
RAP_OPENAI_MODEL=gpt-5

# ═══════════════════════════════════════════════════════════════════════
# [ollama]
# ═══════════════════════════════════════════════════════════════════════
RAP_OLLAMA_BASE_URL=http://localhost:11434
RAP_OLLAMA_MODEL=gpt-oss:20b
# @overrides RAP_LLM_TIMEOUT
RAP_OLLAMA_TIMEOUT=300

# ═══════════════════════════════════════════════════════════════════════
# [llamacpp]
# ═══════════════════════════════════════════════════════════════════════
RAP_LLAMACPP_BASE_URL=http://127.0.0.1:8080
RAP_LLAMACPP_MODEL=local-model
# @overrides RAP_LLM_TIMEOUT
RAP_LLAMACPP_TIMEOUT=300
RAP_LLAMACPP_API_KEY=
```

**Sections:** `[global]`, `[agent]`, `[anthropic]`, `[openai]`, `[ollama]`, `[llamacpp]`.

**Override convention:** any `RAP_<PROVIDER>_*` variable overrides the corresponding `RAP_*` from `[agent]` or `[global]`. Non-obvious overrides are marked with `# @overrides RAP_<VAR>`.

**Configuration priority:**
1. CLI flags (highest)
2. Environment variables (process-level)
3. `~/.config/rap/.env` — **always wins if it exists**
4. Project `.env` (fallback only when no user config exists)

### Managing Environment

```bash
# Interactive setup — walks every variable in the template
uv run rap-setup

# Target a single section (repeatable). Other sections preserved verbatim.
uv run rap-setup --section anthropic
uv run rap-setup --section openai --section ollama

# Show current configuration — section headers colorized, @overrides displayed inline
uv run rap-setup --show

# Non-interactively reformat the existing .env into the sectioned layout.
# Preserves all user values, adds any missing template vars with defaults,
# and moves vars not in the current template into a [deprecated] tail section.
uv run rap-setup --migrate

# Reset to template defaults (prompts for confirmation)
uv run rap-setup --reset
```

### Plan Configuration (config.json)

Workflow definitions stored in `config/config.json`:

```json
{
  "plans": {
    "scholarly_assessment": {
      "description": "Analyze academic papers",
      "inputs": [...],
      "steps": [...],
      "outputs": [...]
    }
  }
}
```

**Configuration file priority:**
1. `--config` CLI flag
2. `RAP_CONFIG_FILE` environment variable
3. `~/.config/rap/config/config.json`
4. `config/config.json` (project directory)

See [[Plans-and-Steps]] for detailed plan configuration.

### Cache Configuration

RAP caches converted markdown files to speed up repeated analyses:

```
~/.cache/rap/
└── markdown/
    ├── markitdown/    # Markitdown conversions
    │   └── <hash>.md
    └── docling/       # Docling conversions
        └── <hash>.md
```

**Cache management:**

```bash
uv run rap-cache --show           # Show statistics
uv run rap-cache --clear all      # Clear everything
uv run rap-cache --clear markitdown
uv run rap-cache --clear docling
```

### Logging Configuration

Control output verbosity with `--log-level` or `-l`:

| Level | Console Output | File Output |
|-------|----------------|-------------|
| ERROR | Errors only | None |
| WARNING | Warnings+ | None |
| INFO | Normal operation | None |
| DEBUG | Detailed diagnostics | `{plan}_{timestamp}/{plan}.md` |
| TRACE | DEBUG on console | Full prompts/responses to separate files |

**TRACE output files:**
```
$OUTPUT_DIR/scholarly_assessment_20251222_0145/
├── scholarly_assessment.md
├── 01_convert_input_prompt_raw.md
├── 01_convert_input_prompt_combined.md
├── 01_convert_input_response.md
└── ...
```

---

## RAP Importer Plugin

### Environment Variables (.env)

Machine-specific paths are stored in `config/.env` (gitignored):

```bash
# Copy template and customize
cp config/.env.example config/.env
```

**Available variables:**

| Variable | Purpose | Example |
|----------|---------|---------|
| `RAP_BASE` | RAP platform data root | `~/RAP` |
| `DEV_BASE` | Development projects root | `~/development/anthropics/projects` |
| `OBSIDIAN_BASE` | Obsidian vault root | `~/Obsidian/Leadership` |

**Usage in config.json:**

```json
{
  "base_folder": "${RAP_BASE}/RAPPlatform-Import/",
  "cwd": "${DEV_BASE}/research_analysis_platform"
}
```

### Main Configuration (config.json)

Located at `config/config.json`:

```json
{
  "name": "RAP Research",
  "enabled": true,
  "trigger": "auto",
  "archive": true,
  "global_exclude_paths": ["*/EndNote/*", "*/Staging/*"],
  "watch": {
    "base_folder": "/Users/you/Research/Inbox",
    "file_patterns": ["*.pdf"],
    "stability_check_seconds": 2,
    "stability_timeout_seconds": 60
  },
  "pipeline": {
    "scripts": [...]
  }
}
```

### Watcher Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | (required) | Display name for the watcher |
| `enabled` | bool | `true` | Whether this watcher is active |
| `trigger` | string | `"auto"` | `"auto"` (file watching) or `"manual"` (menu click) |
| `archive` | bool | (varies) | Archive files after processing (default: true for auto, false for manual) |
| `global_exclude_paths` | array | `[]` | Patterns to exclude from all processing |
| `watch` | object | (required) | Watch configuration (see below) |
| `pipeline` | object | (required) | Pipeline configuration |

### Watch Configuration

| Field | Type | Description |
|-------|------|-------------|
| `folder` | string | Absolute path to watch folder |
| `patterns` | array | File patterns to match (e.g., `["*.pdf", "*.docx"]`) |
| `recursive` | bool | Watch subdirectories |
| `stability_seconds` | int | Wait time before processing (ensures file is fully written) |
| `delete_on_success` | bool | Remove source file after successful pipeline |

### Global Exclusions

Files matching `global_exclude_paths` are completely ignored:

```json
{
  "global_exclude_paths": [
    "*/EndNote/*",      // EndNote library folders
    "*/Staging/*",      // Manual processing folders
    "*/.Trash/*"        // Trash folders
  ]
}
```

### Pipeline Scripts

Each script in the pipeline processes files sequentially:

```json
{
  "name": "DEVONthink Import",
  "reqs": "DEVONthink 3 must be running",
  "type": "applescript",
  "path": "scripts/devonthink_importer.scpt",
  "enabled": true,
  "args": ["{file_path}", "{relative_path}"],
  "include_paths": ["Liberty University/*"],
  "exclude_paths": ["*/Archive/*"]
}
```

**Script types:**

| Type | Execution Method |
|------|------------------|
| `applescript` | `osascript <path> <args>` |
| `python` | `python <path> <args>` |
| `command` | Direct shell execution |

**Variable substitution:**

| Variable | Description | Example |
|----------|-------------|---------|
| `{file_path}` | Full POSIX path | `/Users/you/Inbox/DB/file.pdf` |
| `{relative_path}` | Path from watch folder | `DB/Group/file.pdf` |
| `{filename}` | Just the filename | `file.pdf` |
| `{database}` | First path component | `DB` |
| `{group_path}` | Path between database and file | `Group` |
| `{base_folder}` | Watch folder path | `/Users/you/Inbox` |
| `{log_level}` | Current log level | `DEBUG` |
| `${VAR}` | Environment variable | `${RAP_BASE}` → `/Users/you/RAP` |
| `~` | Home directory | `~/Documents` → `/Users/you/Documents` |

### Path Filtering

Scripts can be limited to specific folders:

```json
{
  "include_paths": ["Liberty University/*"],
  "exclude_paths": ["*/Archive/*", "*/Old/*"]
}
```

**Filtering logic:**
1. No filters → runs on all files
2. Exclude checked first → if match, skip (blocklist)
3. Include checked second → at least one must match (allowlist)

**Key principle:** Exclude always wins over include.

See [[Pipeline-Configuration]] for advanced examples.

---

## RAP Obsidian Utils

### CLI Options

The utility is configured entirely via CLI arguments:

```bash
uv run obsidian-frontmatter [OPTIONS] FILE

Options:
  -o, --output-dir DIRECTORY  Output directory (required)
  -n, --dry-run              Preview without writing
  -v, --verbose              Detailed output
```

### Expected Input Format

The utility expects markdown files with this structure:

```markdown
---
sourcehash: abc123    # Preserved in output
---
# Document Title

**Author(s):** Author One, Author Two
**Publication:** Journal Name
**Date:** January 2024

Content...
```

### Output Format

Processed files have Obsidian-compatible front matter:

```yaml
---
Title: "Document Title"
Authors:
  - "[[Author One]]"
  - "[[Author Two]]"
Book: "[[Journal Name]]"
Date: "January 2024"
sourcehash: abc123
---
```

**Wiki-link format:** Authors and publications are wrapped in `[[...]]` for Obsidian linking.

See [[Front-Matter-Format]] for field details and edge cases.

---

## Configuration File Locations Summary

| Project | File | Location |
|---------|------|----------|
| RAP | Environment | `~/.config/rap/.env` |
| RAP | Plans | `~/.config/rap/config/config.json` |
| RAP | Schema | `~/.config/rap/config/config.schema.json` |
| RAP | Prompts | `~/.config/rap/prompts/` |
| RAP | Cache | `~/.cache/rap/markdown/` |
| Importer | Config | `config/config.json` (project) |
| Importer | Schema | `config/config.schema.json` (project) |
| Utils | None | CLI arguments only |

---

## Development vs Production

| Setting | Development | Production |
|---------|-------------|------------|
| `RAP_PROMPTS_DIR` | `./prompts` | `~/.config/rap/prompts` |
| `RAP_CONFIG_FILE` | `config/config.json` | `~/.config/rap/config/config.json` |
| `.env` location | Project directory | `~/.config/rap/.env` |

**Tip:** For development, set `RAP_PROMPTS_DIR=./prompts` in your project `.env` to use prompts directly without copying.

---

**Previous:** [[Installation]] - Step-by-step installation
**Next:** [[RAP-Overview]] - Architecture and concepts
