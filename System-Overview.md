# System Overview

This page describes how the three RAP ecosystem projects integrate to support academic research workflows.

## The RAP Ecosystem

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RAP ECOSYSTEM                                      │
│                                                                              │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐       │
│  │                   │  │                   │  │                   │       │
│  │  RAP Platform     │  │  RAP Importer     │  │  Obsidian Utils   │       │
│  │                   │  │                   │  │                   │       │
│  │  • LLM Analysis   │  │  • File Watching  │  │  • Metadata       │       │
│  │  • Paper Review   │  │  • OCR Import     │  │  • Front Matter   │       │
│  │  • Classification │  │  • DEVONthink     │  │  • Wiki-links     │       │
│  │                   │  │                   │  │                   │       │
│  └─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘       │
│            │                      │                      │                  │
│            └──────────────────────┼──────────────────────┘                  │
│                                   │                                         │
│                                   ▼                                         │
│                    ┌──────────────────────────┐                             │
│                    │     Research Workflow     │                             │
│                    │                          │                             │
│                    │  PDF → Analysis → Notes  │                             │
│                    └──────────────────────────┘                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Project Roles

### Research Assistant Platform (RAP)

**Role:** Core analysis engine

**Responsibilities:**
- Convert documents to markdown (PDF, DOCX, PPTX, etc.)
- Classify paper methodology
- Generate detailed assessments
- Produce structured output

**Inputs:** Academic papers (various formats)
**Outputs:** Markdown analysis reports

### RAP Importer Plugin

**Role:** Document ingestion

**Responsibilities:**
- Watch folders for new files
- Route files to correct database
- Trigger OCR processing
- Integrate with DEVONthink

**Inputs:** PDF files in watch folders
**Outputs:** Organized, searchable documents in DEVONthink

### RAP Obsidian Utils

**Role:** Knowledge base preparation

**Responsibilities:**
- Extract metadata from markdown
- Generate Obsidian front matter
- Create wiki-links for connections
- Validate output format

**Inputs:** Markdown files (from RAP or other sources)
**Outputs:** Obsidian-ready markdown with front matter

## Integration Patterns

### Pattern 1: Full Pipeline

Complete workflow from PDF to Obsidian:

```
┌─────────┐     ┌──────────┐     ┌─────────┐     ┌──────────┐     ┌─────────┐
│   PDF   │────►│ Importer │────►│DEVONthink────►│   RAP    │────►│ Obsidian│
│         │     │          │     │         │     │ Platform │     │  Utils  │
└─────────┘     └──────────┘     └─────────┘     └──────────┘     └─────────┘
     │               │                │               │               │
     │               ▼                ▼               ▼               ▼
     │          File routed      OCR applied    Analysis        Front matter
     │          to database      & searchable   generated       added
     │                                                              │
     │                                                              ▼
     │                                                        ┌─────────┐
     └───────────────────────────────────────────────────────►│ Obsidian│
                                                              │  Vault  │
                                                              └─────────┘
```

### Pattern 2: Direct Analysis

RAP Platform without import step:

```
┌─────────┐     ┌──────────┐     ┌──────────┐     ┌─────────┐
│   PDF   │────►│   RAP    │────►│ Obsidian │────►│ Obsidian│
│  File   │     │ Platform │     │  Utils   │     │  Vault  │
└─────────┘     └──────────┘     └──────────┘     └─────────┘
```

### Pattern 3: Import Only

Document organization without analysis:

```
┌─────────┐     ┌──────────┐     ┌───────────┐
│   PDF   │────►│ Importer │────►│ DEVONthink│
│  File   │     │          │     │           │
└─────────┘     └──────────┘     └───────────┘
```

### Pattern 4: Metadata Only

Add front matter to existing markdown:

```
┌──────────┐     ┌──────────┐     ┌─────────┐
│ Markdown │────►│ Obsidian │────►│ Obsidian│
│   File   │     │  Utils   │     │  Vault  │
└──────────┘     └──────────┘     └─────────┘
```

### Pattern 5: Manual Trigger

On-demand processing via menu bar click:

```
┌──────────────┐     ┌──────────┐     ┌───────────┐
│  Menu Click  │────►│ Importer │────►│  External │
│ "Run Manual" │     │ Pipeline │     │   Tool    │
└──────────────┘     └──────────┘     └───────────┘
       │                   │                │
       │                   ▼                ▼
       │            Scripts run       Tool manages
       │            with {base_folder} own file ops
       │                   │
       │                   ▼
       │            No file watching
       │            No archiving (optional)
       └──────────────────────────────────────────
```

**Use cases:**
- Sync operations between folders
- Batch processing entire directories
- External tool integration (e.g., `obsidian-sync`)

## Data Flow

### Document Lifecycle

```
1. ACQUISITION
   └─► PDF downloaded or received

2. INGESTION (RAP Importer)
   └─► File detected in watch folder
   └─► Routed to DEVONthink database
   └─► OCR applied, made searchable

3. ANALYSIS (RAP Platform)
   └─► Document converted to markdown
   └─► Methodology classified
   └─► Critical assessment generated

4. ORGANIZATION (Obsidian Utils)
   └─► Metadata extracted
   └─► Front matter generated
   └─► Wiki-links created

5. KNOWLEDGE BASE (Obsidian)
   └─► Note linked to authors/publications
   └─► Connected to related research
   └─► Searchable and queryable
```

### File Format Transformations

```
PDF/DOCX/PPTX
     │
     ▼ (RAP Platform - conversion)
Markdown (analysis)
     │
     ▼ (Obsidian Utils - front matter)
Markdown (with YAML)
     │
     ▼ (Obsidian - import)
Note in vault
```

## Shared Conventions

### File Naming

All projects use consistent naming:

| Context | Convention | Example |
|---------|------------|---------|
| Config files | `config.json` | `config/config.json` |
| Schema files | `*.schema.json` | `config.schema.json` |
| Log files | `{name}.log` or `{name}.md` | `rap.md` |
| Plan docs | `NNN_name.md` | `001_feature_plan.md` |

### Configuration Locations

```
~/.config/rap/
├── .env                    # RAP Platform environment
├── config/
│   ├── config.json         # RAP Platform plans
│   └── config.schema.json  # Schema validation
└── prompts/                # LLM prompts
    ├── ollama/
    └── llamacpp/

~/.cache/rap/
└── markdown/               # Conversion cache
    ├── markitdown/
    └── docling/

# Project repositories (after cloning)
rap_framework/
│   └── config/config.json  # Development config
rap_importer_plugin/
│   └── config/config.json  # Importer config
rap_obsidian_utils/
    └── (CLI-only, no config)
```

### Logging Conventions

All projects support similar log levels:

| Level | RAP Platform | Importer | Utils |
|-------|--------------|----------|-------|
| ERROR | ✓ | ✓ | ✓ |
| WARNING | ✓ | ✓ | ✓ |
| INFO | ✓ | ✓ | ✓ |
| DEBUG | ✓ | ✓ | ✓ (verbose) |
| TRACE | ✓ | ✓ | - |

## Technology Stack

### Shared Dependencies

| Technology | Used By | Purpose |
|------------|---------|---------|
| Python 3.12 | All | Runtime |
| UV | All | Package management |
| Click | RAP, Utils | CLI framework |
| Rich | RAP, Utils | Terminal formatting |

### Project-Specific Dependencies

| Project | Key Dependencies |
|---------|------------------|
| RAP Platform | Ollama, llama.cpp (llama-server), Anthropic SDK, OpenAI SDK, Docling, Markitdown |
| Importer | Watchdog, Rumps (menu bar), AppleScript |
| Obsidian Utils | PyYAML |

## Deployment Scenarios

### Local Development

All projects in development mode:

```bash
# Terminal 1: Ollama
ollama serve

# Terminal 2: RAP Importer (foreground for debugging)
cd rap_importer_plugin
uv run rap-importer --foreground

# Terminal 3: RAP Platform (on demand)
cd rap_framework
uv run rap scholarly_assessment paper.pdf output.md

# Terminal 4: Obsidian Utils (on demand)
cd rap_obsidian_utils
uv run obsidian-frontmatter -o ~/Obsidian/Papers output.md
```

### Production Use

Background services with on-demand analysis:

```bash
# Start importer as background daemon
uv run rap-importer

# Analyze papers as needed
uv run rap scholarly_assessment paper.pdf output.md

# Batch process for Obsidian
for f in ~/Documents/RAP/*.md; do
    uv run obsidian-frontmatter -o ~/Obsidian/Research "$f"
done
```

### Automated Workflow

Scripted pipeline:

```bash
#!/bin/bash
# process_paper.sh - Full pipeline for a single paper

INPUT="$1"
OUTPUT_DIR=~/Documents/Research
OBSIDIAN_DIR=~/Obsidian/Papers

# 1. Analyze with RAP
uv run rap scholarly_assessment "$INPUT" "$OUTPUT_DIR/$(basename "$INPUT" .pdf).md"

# 2. Add front matter
uv run obsidian-frontmatter -o "$OBSIDIAN_DIR" "$OUTPUT_DIR/$(basename "$INPUT" .pdf).md"

echo "Processed: $INPUT → $OBSIDIAN_DIR"
```

## Extension Points

### Adding New Analysis Plans

RAP Platform is configuration-driven:

1. Add plan to `config/config.json`
2. Create prompts in `prompts/`
3. (Optional) Add function steps in `functions/`

### Adding Pipeline Scripts

RAP Importer supports custom scripts:

1. Create script (Python, AppleScript, or shell)
2. Add to `config/config.json` pipeline
3. Configure path filtering if needed

### Extending Metadata Extraction

Obsidian Utils can be extended:

1. Add patterns to `extract_metadata_from_markdown()`
2. Add fields to `MarkdownMetadata` class
3. Update front matter generation

---

**Previous:** [[Front-Matter-Format]] - YAML output structure
**Next:** [[Data-Flow]] - File processing pipelines
