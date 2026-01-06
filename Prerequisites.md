# Prerequisites

This page covers the software and configuration required to run the RAP Framework projects.

## Core Requirements

These are required for all projects in the RAP ecosystem:

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Python** | 3.12+ | Runtime environment |
| **UV** | Latest | Python package manager |
| **Git** | Latest | Version control |

### Installing UV

UV is a fast Python package manager that handles dependencies and virtual environments:

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or via Homebrew
brew install uv
```

Verify installation:

```bash
uv --version
```

### Python Version

All projects use Python 3.12. UV will automatically use the correct version based on each project's `.python-version` file.

To install Python 3.12 via UV:

```bash
uv python install 3.12
```

## Research Assistant Platform (RAP)

### Ollama

RAP uses Ollama for local LLM inference:

```bash
# Install Ollama
brew install ollama

# Start Ollama server (runs on http://localhost:11434)
ollama serve
```

In a separate terminal, pull the required model:

```bash
ollama pull gpt-oss:20b
```

**Note:** The model name is configurable in `config/config.json`. Check your plan's `model` field for the required model.

### API Keys (Optional)

For cloud LLM providers, set API keys in `~/.config/rap/.env`:

| Provider | Environment Variable |
|----------|---------------------|
| Anthropic | `ANTHROPIC_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |

These are only required if using cloud providers instead of local Ollama.

### Verify RAP Setup

```bash
cd ~/development/anthropics/projects/research_analysis_platform
uv sync
uv run rap-setup --show  # Check configuration
uv run rap               # List available plans
```

## RAP Importer Plugin

### Platform Requirement

**macOS only** - The importer uses macOS-specific features:
- AppleScript for DEVONthink integration
- `rumps` for menu bar app
- Native notifications via `osascript`

### DEVONthink Pro

DEVONthink 3 Pro is required for document management and OCR:

1. Install [DEVONthink 3](https://www.devontechnologies.com/apps/devonthink)
2. Ensure it's running before starting the importer
3. Create target databases for document routing

**Bundle ID:** `DNtp` (used by AppleScript)

### Verify Importer Setup

```bash
cd ~/development/anthropics/projects/rap_importer_plugin
uv sync

# Check DEVONthink is accessible
osascript -e 'tell application id "DNtp" to get name of databases'
```

## RAP Obsidian Utils

### Obsidian (Optional)

While not strictly required to run the utility, [Obsidian](https://obsidian.md/) is needed to use the output files:

1. Install Obsidian from https://obsidian.md/
2. Create or open a vault where processed files will be stored

The utility generates Obsidian-compatible YAML front matter with wiki-links (`[[...]]` format).

### Verify Utils Setup

```bash
cd ~/development/anthropics/projects/rap_obsidian_utils
uv sync
uv run obsidian-frontmatter --help
```

## Directory Structure

Ensure the project directories exist:

```bash
# Create parent directory if needed
mkdir -p ~/development/anthropics/projects

# Clone or verify projects exist
ls ~/development/anthropics/projects/
# Should show:
#   research_analysis_platform/
#   rap_importer_plugin/
#   rap_obsidian_utils/
```

## Quick Verification Checklist

Run these commands to verify your environment:

```bash
# Core tools
uv --version              # Should show UV version
python3 --version         # Should show 3.12.x

# Ollama (for RAP)
curl -s http://localhost:11434/api/tags | head -c 100
# Should return JSON with available models

# DEVONthink (for Importer, macOS only)
osascript -e 'tell application id "DNtp" to get version'
# Should return DEVONthink version number
```

## Troubleshooting

### Ollama Connection Refused

If RAP can't connect to Ollama:

```bash
# Check if Ollama is running
pgrep -l ollama

# Start Ollama if not running
ollama serve
```

### UV Can't Find Python 3.12

```bash
# Install Python 3.12 via UV
uv python install 3.12

# Or specify path to existing Python
uv python pin 3.12
```

### DEVONthink Not Responding

Ensure DEVONthink is:
1. Installed in `/Applications/`
2. Running (not just installed)
3. Has completed initial setup/indexing

```bash
# Force quit and restart if needed
osascript -e 'tell application "DEVONthink 3" to quit'
open -a "DEVONthink 3"
```

---

**Next:** [[Installation]] - Step-by-step installation for each project
