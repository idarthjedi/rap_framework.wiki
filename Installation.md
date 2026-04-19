# Installation

Step-by-step installation guide for each project in the RAP ecosystem.

**Prerequisites:** Ensure you've completed all steps in [[Prerequisites]] before proceeding.

## Research Assistant Platform (RAP)

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/idarthjedi/rap_framework.git
cd rap_framework
uv sync
```

This creates a virtual environment and installs all dependencies from `pyproject.toml`.

### 2. Configure Environment

Run the interactive setup:

```bash
uv run rap-setup
```

This creates `~/.config/rap/.env` with your settings. You'll be prompted for:
- Output directory for analysis results
- Ollama server URL (default: `http://localhost:11434`)
- Cache directory location

**Alternative:** Manual configuration

```bash
# Copy example config
cp .env.example ~/.config/rap/.env

# Edit with your settings
nano ~/.config/rap/.env
```

### 3. Verify Configuration

```bash
# Show current configuration
uv run rap-setup --show

# List available analysis plans
uv run rap
```

### 4. Test the Installation

```bash
# Ensure a local inference backend is running:
#   - Ollama:   ollama serve &
#   - llama.cpp: llama-server -m /path/to/model.gguf &
ollama serve &

# Run a test analysis (use any PDF or markdown file)
uv run rap scholarly_assessment /path/to/paper.pdf --log-level DEBUG
```

### Configuration Files

| File | Location | Purpose |
|------|----------|---------|
| Environment | `~/.config/rap/.env` | API keys, directories, URLs |
| Plans | `~/.config/rap/config/config.json` | Workflow definitions |
| Prompts | `~/.config/rap/prompts/` | LLM prompt templates |

**Development mode:** Set `RAP_PROMPTS_DIR=./prompts` in `.env` to use project prompts directly.

---

## RAP Importer Plugin

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/idarthjedi/rap_framework_plugins.git
cd rap_importer_plugin
uv sync
```

### 2. Compile AppleScript

The DEVONthink integration script must be compiled:

```bash
osacompile -o scripts/devonthink_importer.scpt scripts/devonthink_importer.applescript
```

**Note:** Recompile after any changes to the `.applescript` source file.

### 3. Configure Watch Folders

Edit `config/config.json` to set your watch folder and pipeline:

```json
{
  "name": "RAP Research",
  "watch": {
    "folder": "/path/to/your/watch/folder",
    "patterns": ["*.pdf"],
    "recursive": true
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

### 4. Verify DEVONthink Connection

```bash
# Test DEVONthink is accessible
osascript -e 'tell application id "DNtp" to get name of databases'
```

### 5. Test the Installation

```bash
# Run in foreground mode for debugging
uv run rap-importer --foreground --log-level DEBUG

# In another terminal, copy a PDF to your watch folder
cp test.pdf /path/to/your/watch/folder/DatabaseName/
```

### 6. Start Background Service

Once verified, run normally:

```bash
uv run rap-importer  # Spawns daemon, returns to terminal
```

### Execution Modes

| Mode | Command | Use Case |
|------|---------|----------|
| Background | `uv run rap-importer` | Normal operation |
| Foreground | `uv run rap-importer --foreground` | Debugging |
| Run Once | `uv run rap-importer --runonce` | Process existing files |

---

## RAP Obsidian Utils

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/idarthjedi/rap_obsidian_utils.git
cd rap_obsidian_utils
uv sync
```

### 2. Verify Installation

```bash
uv run obsidian-frontmatter --help
```

Expected output:
```
Usage: obsidian-frontmatter [OPTIONS] FILE

Options:
  -o, --output-dir DIRECTORY  Output directory for processed files
  -n, --dry-run              Preview changes without writing
  -v, --verbose              Show detailed output
  --help                     Show this message and exit.
```

### 3. Test with Sample File

Create a test markdown file:

```bash
cat > /tmp/test-article.md << 'EOF'
---
sourcehash: abc123
---
# Sample Research Article

**Author(s):** John Smith, Jane Doe
**Publication:** Journal of Examples
**Date:** January 2024

Article content goes here...
EOF
```

Run the utility:

```bash
# Dry run first
uv run obsidian-frontmatter -o /tmp/output -n /tmp/test-article.md

# Process for real
uv run obsidian-frontmatter -o /tmp/output /tmp/test-article.md

# Check output
cat /tmp/output/test-article.md
```

Expected front matter:
```yaml
---
Title: "Sample Research Article"
Authors:
  - "[[John Smith]]"
  - "[[Jane Doe]]"
Book: "[[Journal of Examples]]"
Date: "January 2024"
sourcehash: abc123
---
```

---

## Post-Installation Setup

### Create Configuration Directory Structure

For a complete setup, create the user config directories:

```bash
# RAP configuration
mkdir -p ~/.config/rap/{config,prompts}
mkdir -p ~/.cache/rap/markdown/{markitdown,docling}

# Copy default configs (from RAP project directory)
cp rap_framework/config/config.json ~/.config/rap/config/
cp rap_framework/config/config.schema.json ~/.config/rap/config/
cp -r rap_framework/prompts/* ~/.config/rap/prompts/
```

### Verify All Projects

Run these commands to verify each project (from your projects directory):

```bash
# Research Assistant Platform
cd rap_framework && uv run rap && cd ..

# RAP Importer Plugin
cd rap_importer_plugin && uv run rap-importer --help && cd ..

# RAP Obsidian Utils
cd rap_obsidian_utils && uv run obsidian-frontmatter --help && cd ..
```

---

## Troubleshooting

### "Module not found" Errors

Ensure you're in the correct directory and dependencies are installed:

```bash
cd <project_directory>
uv sync --reinstall
```

### Permission Denied (AppleScript)

macOS may block AppleScript execution. Grant permissions:

1. Open **System Preferences** → **Security & Privacy** → **Privacy**
2. Select **Automation** in the sidebar
3. Enable Terminal (or your IDE) to control DEVONthink

### Configuration Not Loading

Check configuration priority:

```bash
# RAP loads config from (highest to lowest priority):
# 1. --config CLI flag
# 2. RAP_CONFIG_FILE environment variable
# 3. ~/.config/rap/config/config.json
# 4. ./config/config.json (project directory)

# Debug with:
uv run rap scholarly_assessment --help  # Shows resolved config path
```

---

**Previous:** [[Prerequisites]] - Required software and setup
**Next:** [[Configuration]] - Detailed configuration options
