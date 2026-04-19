# RAP Framework Wiki

Welcome to the **Research Assistant Platform (RAP) Framework** documentation. This wiki covers the RAP ecosystem—a suite of tools designed to support academic research workflows.

## The RAP Ecosystem

| Project | Repository | Description |
|---------|------------|-------------|
| **Research Assistant Platform** | [rap_framework](https://github.com/idarthjedi/rap_framework) | LLM-powered academic paper analysis with configurable plans, multi-provider agents (Ollama, llama.cpp, Anthropic, OpenAI), and automated methodology classification |
| **RAP Importer Plugin** | [rap_framework_plugins](https://github.com/idarthjedi/rap_framework_plugins) | macOS file watcher for automatic PDF import to DEVONthink with OCR and smart routing |
| **RAP Obsidian Utils** | [rap_obsidian_utils](https://github.com/idarthjedi/rap_obsidian_utils) | Markdown utilities for Obsidian: metadata extraction and YAML front matter management |

## Quick Start

### Research Assistant Platform

```bash
git clone https://github.com/idarthjedi/rap_framework.git
cd rap_framework
uv sync
uv run rap-setup              # Configure environment
uv run rap scholarly_assessment paper.pdf
```

### RAP Importer Plugin

```bash
git clone https://github.com/idarthjedi/rap_framework_plugins.git
cd rap_importer_plugin
uv sync
uv run rap-importer           # Runs in background
```

### RAP Obsidian Utils

```bash
git clone https://github.com/idarthjedi/rap_obsidian_utils.git
cd rap_obsidian_utils
uv sync
uv run obsidian-frontmatter -o ./output paper.md
```

## Documentation

### Getting Started

- [[Prerequisites]] - Required software and setup
- [[Installation]] - Installing each component
- [[Configuration]] - Environment and config files

### Research Assistant Platform

- [[RAP-Overview]] - Architecture and concepts
- [[Plans-and-Steps]] - Workflow configuration
- [[Agent-Framework]] - LLM provider integration
- [[CLI-Reference]] - Command-line usage

### RAP Importer Plugin

- [[Importer-Setup]] - Installation and configuration
- [[Pipeline-Configuration]] - Script chaining and routing
- [[DEVONthink-Integration]] - AppleScript and OCR settings

### RAP Obsidian Utils

- [[Obsidian-Utils-Overview]] - Features and usage
- [[Metadata-Extraction]] - Parsing rules and formats
- [[Front-Matter-Format]] - YAML output structure

### Architecture

- [[System-Overview]] - How the projects integrate
- [[Data-Flow]] - File processing pipelines

## GitHub Repositories

| Repository | Description |
|------------|-------------|
| [rap_framework](https://github.com/idarthjedi/rap_framework) | Main RAP platform |
| [rap_framework_plugins](https://github.com/idarthjedi/rap_framework_plugins) | DEVONthink importer plugin |
| [rap_obsidian_utils](https://github.com/idarthjedi/rap_obsidian_utils) | Obsidian utilities |
| [rap_framework.wiki](https://github.com/idarthjedi/rap_framework/wiki) | This wiki |

## Key Technologies

| Technology | Used By | Purpose |
|------------|---------|---------|
| **Ollama** | RAP | Local LLM inference |
| **llama.cpp** | RAP | Local LLM inference via OpenAI-compatible `llama-server` |
| **UV** | All | Python package management |
| **Watchdog** | Importer | File system monitoring |
| **DEVONthink** | Importer | Document management (macOS) |
| **Obsidian** | Utils | Markdown knowledge base |

## Contributing

Each project contains its own `CLAUDE.md` with development guidance. When updating documentation:

1. Update the project's `CLAUDE.md` for technical details
2. Update wiki pages for user-facing documentation
3. Keep examples synchronized with current CLI syntax

---

*This wiki documents the RAP Framework ecosystem. For detailed technical reference, see each project's `CLAUDE.md` and `README.md` files.*
