# Metadata Extraction

This page details how RAP Obsidian Utils extracts metadata from markdown content, including parsing rules, edge cases, and normalization.

## Extraction Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                    Metadata Extraction                           │
│                                                                   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │  Parse   │───►│  Parse   │───►│  Parse   │───►│ Normalize│  │
│  │  Title   │    │ Authors  │    │  Date    │    │  Values  │  │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘  │
│       │               │               │               │         │
│       ▼               ▼               ▼               ▼         │
│  H1 heading      **Author(s):**   **Date:**      Clean text    │
│  extraction      line parsing     line parsing   ASCII safe    │
└─────────────────────────────────────────────────────────────────┘
```

## Title Extraction

### Rule

The title is extracted from the first H1 heading (`# ...`):

```markdown
# This is the Title
```

### Algorithm

```python
def extract_title(content: str) -> str | None:
    for line in content.split('\n'):
        if line.startswith('# '):
            return line[2:].strip()
    return None
```

### Edge Cases

| Input | Output | Notes |
|-------|--------|-------|
| `# Simple Title` | `Simple Title` | Basic case |
| `# Title with: Colon` | `Title with: Colon` | Colons preserved |
| `# Title "with quotes"` | `Title "with quotes"` | Quotes preserved |
| `#No space` | Not matched | Space required after `#` |
| `## Heading 2` | Not matched | Only H1 matched |
| (no H1) | `None` (error) | Title required |

### Multi-line Titles

Only the first line is captured:

```markdown
# Long Title That
Continues Here
```
→ Title: `Long Title That`

## Author Extraction

### Pattern

Authors are extracted from lines matching:

```
**Author(s):** <author_list>
```

### Variations Matched

| Pattern | Matched |
|---------|---------|
| `**Author(s):**` | Yes |
| `**Authors:**` | Yes |
| `**Author:**` | Yes |
| `*Author(s):*` | No (single asterisk) |
| `Author(s):` | No (no bold) |

### Author Splitting

Authors are split by multiple delimiters:

```python
AUTHOR_DELIMITERS = [',', ';', '&', ' and ']

def split_authors(author_string: str) -> list[str]:
    # Split by each delimiter, flatten, clean
    authors = [author_string]
    for delim in AUTHOR_DELIMITERS:
        authors = [part for a in authors for part in a.split(delim)]
    return [a.strip() for a in authors if a.strip()]
```

### Examples

| Input | Output |
|-------|--------|
| `John Smith` | `["John Smith"]` |
| `John Smith, Jane Doe` | `["John Smith", "Jane Doe"]` |
| `John Smith; Jane Doe` | `["John Smith", "Jane Doe"]` |
| `John Smith & Jane Doe` | `["John Smith", "Jane Doe"]` |
| `John Smith and Jane Doe` | `["John Smith", "Jane Doe"]` |
| `John Smith, Jane Doe & Bob` | `["John Smith", "Jane Doe", "Bob"]` |
| `Smith, J., Doe, J.` | `["Smith", "J.", "Doe", "J."]` |

### Author Name Cleaning

Names are cleaned after extraction:

1. Strip whitespace
2. Remove empty strings
3. Normalize spaces (multiple → single)

## Publication Extraction

### Pattern

Publication is extracted from:

```
**Publication:** <publication_name>
```

### Variations Matched

| Pattern | Matched |
|---------|---------|
| `**Publication:**` | Yes |
| `**Journal:**` | Yes |
| `**Source:**` | Yes |
| `**Book:**` | Yes |

### Examples

| Input | Output |
|-------|--------|
| `**Publication:** Nature` | `Nature` |
| `**Journal:** Science` | `Science` |
| `**Publication:** J. of Ed.` | `J. of Ed.` |

## Date Extraction

### Pattern

Date is extracted from:

```
**Date:** <date_string>
```

### Date Normalization

Dates are normalized to a consistent format:

```python
def normalize_date(date_string: str) -> str:
    # Handle various formats
    # Returns cleaned string
```

### Supported Formats

| Input | Output | Notes |
|-------|--------|-------|
| `January 2024` | `January 2024` | Month Year |
| `Jan 2024` | `Jan 2024` | Abbreviated month |
| `2024` | `2024` | Year only |
| `2024-01` | `January 2024` | ISO format |
| `01/2024` | `January 2024` | Numeric |
| `Spring 2024` | `Spring 2024` | Season |
| `Q1 2024` | `Q1 2024` | Quarter |
| `January-February 2024` | `January-February 2024` | Range |
| `Winter 2023-2024` | `Winter 2023-2024` | Season range |

### Month Ranges

Month ranges are preserved:

```
January-March 2024 → January-March 2024
Jan-Mar 2024 → Jan-Mar 2024
```

### Season/Quarter Handling

| Input | Output |
|-------|--------|
| `Spring 2024` | `Spring 2024` |
| `Summer 2024` | `Summer 2024` |
| `Fall 2024` | `Fall 2024` |
| `Winter 2024` | `Winter 2024` |
| `Q1 2024` | `Q1 2024` |
| `Q4 2023` | `Q4 2023` |

## Text Cleaning

### ASCII Normalization

Non-ASCII characters are converted to ASCII equivalents:

```python
def clean_to_ascii(text: str) -> str:
    # Replace common non-ASCII with ASCII
    replacements = {
        '\u2013': '-',  # en-dash → hyphen
        '\u2014': '-',  # em-dash → hyphen
        '\u2018': "'",  # left single quote
        '\u2019': "'",  # right single quote
        '\u201c': '"',  # left double quote
        '\u201d': '"',  # right double quote
        '\u00a0': ' ',  # non-breaking space
        '\u2026': '...', # ellipsis
    }
    for old, new in replacements.items():
        text = text.replace(old, new)
    return text
```

### Examples

| Input | Output |
|-------|--------|
| `Smith–Jones` (en-dash) | `Smith-Jones` |
| `"Quoted"` (smart quotes) | `"Quoted"` |
| `First…Last` (ellipsis) | `First...Last` |

### Whitespace Normalization

```python
def normalize_whitespace(text: str) -> str:
    # Multiple spaces → single space
    # Strip leading/trailing
    return ' '.join(text.split())
```

## Complete Extraction Example

### Input

```markdown
---
sourcehash: abc123
---
# Research Methods in Modern Education: A Comprehensive Review

**Author(s):** John Smith, Jane Doe & Robert Johnson
**Publication:** Journal of Educational Research
**Date:** January–February 2024

This paper examines...
```

### Extracted Metadata

```python
MarkdownMetadata(
    title="Research Methods in Modern Education: A Comprehensive Review",
    authors=["John Smith", "Jane Doe", "Robert Johnson"],
    publication="Journal of Educational Research",
    date="January-February 2024"  # en-dash normalized
)
```

### Generated Front Matter

```yaml
---
Title: "Research Methods in Modern Education: A Comprehensive Review"
Authors:
  - "[[John Smith]]"
  - "[[Jane Doe]]"
  - "[[Robert Johnson]]"
Book: "[[Journal of Educational Research]]"
Date: "January-February 2024"
sourcehash: abc123
---
```

## Metadata Data Structure

### MarkdownMetadata Class

```python
@dataclass
class MarkdownMetadata:
    title: str | None = None
    authors: list[str] = field(default_factory=list)
    publication: str | None = None
    date: str | None = None
```

### Validation

```python
def validate_metadata(metadata: MarkdownMetadata) -> ValidationResult:
    errors = []
    warnings = []

    if not metadata.title:
        errors.append("No title found")

    if not metadata.authors:
        warnings.append("No authors found")

    if not metadata.publication:
        warnings.append("No publication found")

    if not metadata.date:
        warnings.append("No date found")

    return ValidationResult(
        valid=len(errors) == 0,
        errors=errors,
        warnings=warnings
    )
```

## Extending Extraction

### Adding New Patterns

To extract additional metadata, modify `extract_metadata_from_markdown()`:

```python
def extract_metadata_from_markdown(content: str) -> MarkdownMetadata:
    metadata = MarkdownMetadata()

    for line in content.split('\n'):
        # Title
        if line.startswith('# '):
            metadata.title = line[2:].strip()

        # Authors
        if '**Author' in line and ':**' in line:
            metadata.authors = parse_authors(line)

        # Add new patterns here
        if '**DOI:**' in line:
            metadata.doi = parse_doi(line)

    return metadata
```

### Custom Delimiters

To add author delimiters, modify `AUTHOR_DELIMITERS`:

```python
AUTHOR_DELIMITERS = [
    ',',
    ';',
    '&',
    ' and ',
    ' with ',  # Add new delimiter
]
```

---

**Previous:** [[Obsidian-Utils-Overview]] - Features and usage
**Next:** [[Front-Matter-Format]] - YAML output structure
