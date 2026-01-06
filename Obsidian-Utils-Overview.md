# Obsidian Utils Overview

RAP Obsidian Utils is a collection of utilities for working with Obsidian markdown files. The primary tool extracts metadata from markdown content and adds Obsidian-compatible YAML front matter.

## Purpose

When importing documents (especially academic papers) into Obsidian, you often want:

1. **Structured metadata** - Title, authors, publication in front matter
2. **Wiki-links** - Authors and publications as `[[linked]]` notes
3. **Consistent format** - Same structure across all imported files

This utility automates that process:

```
┌─────────────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│   Input Markdown    │────►│  Obsidian Utils  │────►│  Output Markdown    │
│                     │     │                  │     │                     │
│  # Title            │     │  • Extract title │     │  ---                │
│  **Author:** Name   │     │  • Parse authors │     │  Title: "Title"     │
│  **Publication:**   │     │  • Format date   │     │  Authors:           │
│                     │     │  • Add wikilinks │     │    - "[[Name]]"     │
└─────────────────────┘     └──────────────────┘     └─────────────────────┘
```

## Installation

```bash
git clone https://github.com/idarthjedi/rap_obsidian_utils.git
cd rap_obsidian_utils
uv sync
```

## Basic Usage

### Process a Single File

```bash
uv run obsidian-frontmatter -o ./output paper.md
```

### Dry Run (Preview)

```bash
uv run obsidian-frontmatter -o ./output -n paper.md
```

### Verbose Output

```bash
uv run obsidian-frontmatter -o ./output -v paper.md
```

### Process Multiple Files

```bash
for f in *.md; do
    uv run obsidian-frontmatter -o ./output "$f"
done
```

## Input Format

The utility expects markdown files with specific patterns:

```markdown
---
sourcehash: abc123def456
---
# Document Title Here

**Author(s):** John Smith, Jane Doe
**Publication:** Journal of Academic Research
**Date:** January 2024

Document content continues here...
```

### Required Elements

| Element | Format | Example |
|---------|--------|---------|
| Title | H1 heading (`# ...`) | `# Research Methods` |

### Optional Elements

| Element | Format | Example |
|---------|--------|---------|
| Authors | `**Author(s):**` line | `**Author(s):** John Smith` |
| Publication | `**Publication:**` line | `**Publication:** Nature` |
| Date | `**Date:**` line | `**Date:** 2024` |
| Existing front matter | YAML block | `sourcehash: ...` |

### Author Formats

Authors can be separated by various delimiters:

| Format | Example |
|--------|---------|
| Comma | `John Smith, Jane Doe` |
| Semicolon | `John Smith; Jane Doe` |
| Ampersand | `John Smith & Jane Doe` |
| "and" | `John Smith and Jane Doe` |
| Combined | `John Smith, Jane Doe & Bob Wilson` |

## Output Format

### Generated Front Matter

```yaml
---
Title: "Document Title Here"
Authors:
  - "[[John Smith]]"
  - "[[Jane Doe]]"
Book: "[[Journal of Academic Research]]"
Date: "January 2024"
sourcehash: abc123def456
---
```

### Wiki-Link Format

Authors and publications are wrapped in Obsidian wiki-links:

- `John Smith` → `[[John Smith]]`
- `Journal of Academic Research` → `[[Journal of Academic Research]]`

This enables:
- Clicking to create/open author notes
- Backlinks from author pages to papers
- Graph view connections

### Preserved Fields

Existing front matter fields are preserved:

```yaml
# Input
---
sourcehash: abc123
custom_field: value
---

# Output
---
Title: "..."
Authors: [...]
sourcehash: abc123
custom_field: value
---
```

## CLI Options

| Option | Short | Required | Description |
|--------|-------|----------|-------------|
| `--output-dir` | `-o` | Yes | Output directory |
| `--dry-run` | `-n` | No | Preview without writing |
| `--verbose` | `-v` | No | Show detailed output |
| `FILE` | | Yes | Input markdown file |

### Output Directory

Files are written to the output directory with the same filename:

```bash
uv run obsidian-frontmatter -o ~/Obsidian/Papers paper.md
# Creates: ~/Obsidian/Papers/paper.md
```

### Dry Run Output

```
[DRY RUN] Would process: paper.md
---
Title: "Research Methods in Education"
Authors:
  - "[[John Smith]]"
  - "[[Jane Doe]]"
Book: "[[Journal of Education]]"
Date: "January 2024"
sourcehash: abc123
---

[DRY RUN] Would write to: ./output/paper.md
```

### Verbose Output

```
Processing: paper.md
  Extracted title: "Research Methods in Education"
  Found 2 authors: John Smith, Jane Doe
  Publication: Journal of Education
  Date: January 2024
  Preserving field: sourcehash
  Output: ./output/paper.md
  Status: SUCCESS
```

## Validation

The utility validates its output:

### Validation Checks

| Check | Description |
|-------|-------------|
| Title present | Front matter has `Title` field |
| Title matches | Title matches extracted H1 |
| Authors format | Authors are list of wiki-links |
| YAML valid | Front matter is valid YAML |

### Validation Errors

Hard errors that prevent output:

- No H1 heading found
- YAML parsing failure
- Output directory not writable

### Validation Warnings

Soft warnings that don't prevent output:

- No authors found
- No publication found
- No date found
- Unusual date format

## Integration with RAP

### Workflow with RAP Platform

```
┌─────────┐     ┌─────────┐     ┌──────────────┐     ┌─────────┐
│   PDF   │────►│   RAP   │────►│ Obsidian     │────►│ Obsidian│
│         │     │Platform │     │ Utils        │     │  Vault  │
│         │     │         │     │              │     │         │
│ paper.  │     │ Convert │     │ Add front    │     │ paper.  │
│ pdf     │     │ to MD   │     │ matter       │     │ md      │
└─────────┘     └─────────┘     └──────────────┘     └─────────┘
```

### RAP Output as Input

RAP's markdown output includes metadata in a parseable format:

```markdown
---
sourcehash: <file_hash>
---
# Paper Title

**Author(s):** Extracted from PDF
**Publication:** Extracted from PDF
**Date:** Extracted from PDF

Content...
```

### Batch Processing

```bash
# Process all RAP outputs
for f in ~/Documents/RAP/output/*.md; do
    uv run obsidian-frontmatter -o ~/Obsidian/Research "$f"
done
```

## Error Handling

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | File not found |
| 3 | Validation error |

### Common Errors

**File not found:**
```
Error: File not found: paper.md
```

**No title found:**
```
Error: No H1 heading found in paper.md
```

**Output directory not writable:**
```
Error: Cannot write to output directory: /readonly/path
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `click` | CLI framework |
| `rich` | Terminal formatting |

---

**Previous:** [[DEVONthink-Integration]] - AppleScript and OCR settings
**Next:** [[Metadata-Extraction]] - Parsing rules and formats
