# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this wiki repository.

## Wiki Overview

This is the **RAP Framework Wiki** - centralized documentation for the Research Assistant Platform ecosystem. The wiki covers three related projects that work together to support academic research workflows.

## Related Projects

| Project | Path | Purpose |
|---------|------|---------|
| **Research Assistant Platform (RAP)** | `~/development/anthropics/projects/research_analysis_platform` | Main platform: LLM-powered academic paper analysis with configurable plans and multi-provider agent framework |
| **RAP Importer Plugin** | `~/development/anthropics/projects/rap_importer_plugin` | macOS file watcher for automatic PDF import to DEVONthink with OCR |
| **RAP Obsidian Utils** | `~/development/anthropics/projects/rap_obsidian_utils` | Utilities for Obsidian markdown: metadata extraction, YAML front matter management |

When answering questions about these projects, reference their `CLAUDE.md` files for authoritative guidance.

## Wiki Structure

This wiki uses GitHub Wiki conventions:

- **Home.md** - Wiki landing page (entry point)
- **Page-Name.md** - Individual wiki pages (use kebab-case for filenames)
- **_Sidebar.md** - Navigation sidebar (if created)
- **_Footer.md** - Common footer content (if created)

### Page Naming Conventions

- Use **kebab-case** for filenames: `getting-started.md`, `configuration-guide.md`
- Page titles inside files use **Title Case**: `# Getting Started`
- GitHub Wiki converts filenames to page titles automatically (dashes become spaces)

### Internal Linking

Use GitHub Wiki link syntax:

```markdown
[[Page-Name]]                    # Links to Page-Name.md
[[Page-Name|Custom Text]]        # Links with custom display text
[[Page-Name#section]]            # Links to a section within a page
```

### Cross-Project References

When documenting features, reference the source project:

```markdown
See [RAP Configuration](../research_analysis_platform/config/config.json) for plan definitions.
```

Or use absolute paths when explaining setup:

```markdown
The main platform lives at `~/development/anthropics/projects/research_analysis_platform`
```

## Documentation Guidelines

### Content Organization

Organize wiki pages by topic area:

| Area | Pages |
|------|-------|
| **Getting Started** | Installation, Quick Start, Prerequisites |
| **RAP Platform** | Plans, Steps, Agents, Configuration, CLI Usage |
| **Importer Plugin** | Setup, Pipeline Configuration, DEVONthink Integration |
| **Obsidian Utils** | CLI Usage, Metadata Extraction, Front Matter Format |
| **Architecture** | System Overview, Data Flow, Integration Points |

### Documentation Style

- **Be concise**: Wiki pages should be focused and scannable
- **Use examples**: Show actual commands and configurations
- **Cross-link liberally**: Connect related concepts across pages
- **Keep current**: Update wiki when project changes occur

### Code Examples

Use fenced code blocks with language hints:

```bash
# Command examples
uv run rap scholarly_assessment paper.pdf
```

```json
// Configuration examples
{
  "plans": { ... }
}
```

### Diagrams

Use ASCII diagrams for architecture (compatible with all viewers):

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    RAP      │────►│  Importer   │────►│  Obsidian   │
│  Platform   │     │   Plugin    │     │   Utils     │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Project Summaries

### Research Assistant Platform (RAP)

**What it does:** Automated academic paper review using local LLM models via Ollama.

**Key features:**
- Multi-format support (PDF, DOCX, PPTX, XLSX, HTML, images)
- Methodology classification (quantitative, qualitative, mixed-methods)
- Configuration-driven workflows (`config/config.json`)
- Multi-provider agent framework (Ollama, Anthropic, OpenAI)
- Tool execution framework for agentic workflows

**Main commands:**
```bash
uv run rap <plan_name> [arguments...]
uv run rap scholarly_assessment paper.pdf
uv run rap-setup  # Interactive configuration
```

### RAP Importer Plugin

**What it does:** macOS file watcher that automatically imports PDFs into DEVONthink with OCR.

**Key features:**
- Configurable pipeline with script chaining
- Path-based routing to DEVONthink databases/groups
- Menu bar app with notifications
- Background/foreground/run-once modes

**Main commands:**
```bash
uv run rap-importer              # Background mode (default)
uv run rap-importer --foreground # Terminal mode for debugging
uv run rap-importer --runonce    # Process existing files and exit
```

### RAP Obsidian Utils

**What it does:** Extracts metadata from markdown and manages Obsidian-compatible YAML front matter.

**Key features:**
- Metadata extraction (title, authors, publication, date)
- Wiki-link formatting (`[[Author Name]]`)
- Front matter validation
- Dry-run preview mode

**Main commands:**
```bash
uv run obsidian-frontmatter -o <output_dir> <file.md>
uv run obsidian-frontmatter -o <output_dir> -n <file.md>  # Dry run
```

## Sync Guidelines

### When to Update the Wiki

Update wiki pages when any of these changes occur in a RAP project:

| Change Type | Wiki Page(s) to Update |
|-------------|------------------------|
| New/changed CLI options | `CLI-Reference.md` |
| New plan added | `CLI-Reference.md`, `Plans-and-Steps.md` |
| Configuration format changes | `Configuration.md` |
| Agent/provider changes | `Agent-Framework.md` |
| Installation steps change | `Installation.md`, `Prerequisites.md` |
| Architecture changes | `RAP-Overview.md`, `System-Overview.md` |
| Importer plugin changes | `Importer-Setup.md`, `Pipeline-Configuration.md` |
| Obsidian utils changes | `Obsidian-Utils-Overview.md`, `Front-Matter-Format.md` |
| Data flow/pipeline changes | `Data-Flow.md` |

### Sync Workflow

When updating project code:

1. **Update project `CLAUDE.md` first** — Technical details live in each project's CLAUDE.md
2. **Check if wiki update needed** — Use the table above to identify affected pages
3. **Update wiki pages** — Keep examples and commands current
4. **Commit wiki changes** — Wiki is a separate git repo, commit and push independently

```bash
# After making wiki changes
cd ~/development/anthropics/projects/rap_framework.wiki
git add -A
git commit -m "docs: update <page> for <change>"
git push
```

### Single Source of Truth

| Content Type | Authoritative Location |
|--------------|------------------------|
| User guides, CLI reference | Wiki pages |
| Implementation details | Project `CLAUDE.md` files |
| Configuration validation rules | `config/config.validation.md` |
| Step implementation patterns | `config/step_creation_guide.md` |
| JSON schema | `config/config.schema.json` |

**Key principle:** Avoid duplicating detailed technical information—link to authoritative sources instead.

### Cross-Repository References

Each project's `CLAUDE.md` now references the wiki:

```markdown
## Documentation and Planning Conventions

### Wiki (User-Facing Documentation)

The RAP Framework Wiki contains all user-facing documentation:
- **Location:** `~/development/anthropics/projects/rap_framework.wiki/`
- **URL:** https://github.com/idarthjedi/rap_framework/wiki
```

When working on any RAP project, check both the project's `CLAUDE.md` and the wiki to understand the full documentation picture.
