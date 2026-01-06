# Data Flow

This page details the data flow through each RAP ecosystem project, including inputs, transformations, and outputs.

## RAP Platform Data Flow

### Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        RAP PLATFORM DATA FLOW                                │
│                                                                              │
│  ┌─────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐            │
│  │  Input  │───►│  Convert  │───►│ Classify  │───►│  Assess   │            │
│  │  File   │    │  to MD    │    │ Method    │    │  Paper    │            │
│  └─────────┘    └───────────┘    └───────────┘    └───────────┘            │
│       │              │                │                │                    │
│       ▼              ▼                ▼                ▼                    │
│    PDF/DOCX      Markdown         "quantitative"   Assessment              │
│    PPTX/HTML     (cached)         "qualitative"    Report                  │
│                                   "mixed"                                   │
│                                                         │                   │
│                                                         ▼                   │
│                                                   ┌───────────┐            │
│                                                   │  Output   │            │
│                                                   │   File    │            │
│                                                   └───────────┘            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Step-by-Step Data Flow

#### 1. Input Reception

```
CLI Input:
  uv run rap scholarly_assessment paper.pdf report.md

Parsed Arguments:
  plan_name: "scholarly_assessment"
  input_scholarly_paper: "/path/to/paper.pdf"
  output_report: "/path/to/report.md"

Execution Context:
  {
    "input_scholarly_paper": "/path/to/paper.pdf",
    "output_report": "/path/to/report.md"
  }
```

#### 2. Document Conversion

```
Input:
  file: paper.pdf (binary)

Process:
  1. Calculate file hash (SHA-256)
  2. Check cache for existing conversion
  3. If not cached:
     - Convert via docling/markitdown
     - Cache result
  4. Return markdown content

Output:
  converted_markdown: "# Paper Title\n\n## Abstract\n..."

Context Update:
  {
    "input_scholarly_paper": "/path/to/paper.pdf",
    "output_report": "/path/to/report.md",
    "convert_input.converted_markdown": "# Paper Title\n..."
  }
```

#### 3. Methodology Classification

```
Input:
  paper_content: (from context: convert_input.converted_markdown)

Prompt:
  "Analyze the following paper and classify its methodology
   as: quantitative, qualitative, or mixed.

   {{paper_content}}"

LLM Response:
  "Based on the statistical analysis and hypothesis testing
   described, this paper uses quantitative methodology."

Validation (enum):
  Extract: "quantitative" ✓

Output:
  methodology_type: "quantitative"

Context Update:
  {
    ...previous context,
    "classify_methodology.methodology_type": "quantitative"
  }
```

#### 4. Paper Assessment

```
Input:
  paper_content: (from context)
  methodology: "quantitative" (from context)

Dynamic Prompt Selection:
  type_def "assessment_prompts" maps:
    "quantitative" → "ollama/assess_quantitative.md"

Prompt (assess_quantitative.md):
  "Provide a doctoral-level critical assessment of this
   quantitative research paper...

   {{paper_content}}"

LLM Response:
  "## Critical Assessment\n\n### Methodology\n..."

Output:
  assessment: "## Critical Assessment\n..."
```

#### 5. Report Writing

```
Input:
  content: (assessment from context)
  output_path: "/path/to/report.md"

Process:
  Write content to file

Output:
  output_file: "/path/to/report.md"
```

### Cache Data Flow

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Input File │────►│ Hash (SHA256)│────►│ Cache Check │
└─────────────┘     └──────────────┘     └──────────────┘
                                               │
                         ┌─────────────────────┼─────────────────────┐
                         │                     │                     │
                         ▼                     ▼                     │
                    Cache HIT            Cache MISS                  │
                         │                     │                     │
                         ▼                     ▼                     │
                   Return cached          Convert file               │
                     content                   │                     │
                                              ▼                     │
                                        Save to cache               │
                                              │                     │
                                              └──────────►──────────┘
                                                          │
                                                          ▼
                                                    Return content
```

**Cache Structure:**
```
~/.cache/rap/markdown/
├── markitdown/
│   └── a1b2c3d4e5f6...md  (hash-named files)
└── docling/
    └── f6e5d4c3b2a1...md
```

---

## RAP Importer Data Flow

### Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       RAP IMPORTER DATA FLOW                                 │
│                                                                              │
│  ┌─────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐            │
│  │  File   │───►│ Stability │───►│  Filter   │───►│ Pipeline  │            │
│  │ Detected│    │   Check   │    │   Check   │    │  Execute  │            │
│  └─────────┘    └───────────┘    └───────────┘    └───────────┘            │
│       │              │                │                │                    │
│       ▼              ▼                ▼                ▼                    │
│   File event     Wait for         Check global     Run scripts             │
│   from watchdog  stability        excludes         sequentially            │
│                                                         │                   │
│                                                         ▼                   │
│                                                   ┌───────────┐            │
│                                                   │ DEVONthink│            │
│                                                   │  Import   │            │
│                                                   └───────────┘            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Step-by-Step Data Flow

#### 1. File Detection

```
Watchdog Event:
  type: FileCreatedEvent
  src_path: /Users/you/Inbox/Research/Papers/article.pdf

Extracted Info:
  file_path: "/Users/you/Inbox/Research/Papers/article.pdf"
  relative_path: "Research/Papers/article.pdf"
  filename: "article.pdf"
  database: "Research"
  group_path: "Papers"
```

#### 2. Stability Check

```
Check 1 (t=0s):
  file_size: 1024000
  last_modified: 2024-01-15 10:30:00

Check 2 (t=2s):
  file_size: 1024000
  last_modified: 2024-01-15 10:30:00

Result: STABLE (no changes for stability_seconds)
```

#### 3. Global Filter Check

```
Config:
  global_exclude_paths: ["*/EndNote/*", "*/Staging/*"]

Check:
  relative_path: "Research/Papers/article.pdf"
  matches "*/EndNote/*"? NO
  matches "*/Staging/*"? NO

Result: PROCESS (not excluded)
```

#### 4. Pipeline Execution

```
Pipeline Scripts:
  1. DEVONthink Import (applescript)
  2. Academic Analysis (python, include: Research/*)

Script 1 - DEVONthink Import:
  Filter: (none) → RUN
  Command: osascript scripts/devonthink_importer.scpt \
           "/Users/you/Inbox/Research/Papers/article.pdf" \
           "Research/Papers/article.pdf"
  Result: exit code 0 → SUCCESS

Script 2 - Academic Analysis:
  Filter: include "Research/*"
  Check: "Research/Papers/article.pdf" matches? YES → RUN
  Command: python scripts/analyze_academic.py \
           --file "/Users/you/Inbox/Research/Papers/article.pdf"
  Result: exit code 0 → SUCCESS

Pipeline Result: SUCCESS
```

#### 5. Post-Processing

```
Config:
  delete_on_success: true

Action:
  Delete "/Users/you/Inbox/Research/Papers/article.pdf"

Notification:
  "Imported: article.pdf to Research"
```

### Variable Substitution Flow

```
Template:
  args: ["{file_path}", "--db", "{database}", "--group", "{group_path}"]

Context:
  file_path: "/Users/you/Inbox/Research/Papers/article.pdf"
  relative_path: "Research/Papers/article.pdf"
  filename: "article.pdf"
  database: "Research"
  group_path: "Papers"
  base_folder: "/Users/you/Inbox"
  log_level: "DEBUG"

Substituted:
  args: ["/Users/you/Inbox/Research/Papers/article.pdf",
         "--db", "Research",
         "--group", "Papers"]
```

---

## Obsidian Utils Data Flow

### Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      OBSIDIAN UTILS DATA FLOW                                │
│                                                                              │
│  ┌─────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐            │
│  │  Input  │───►│  Extract  │───►│ Transform │───►│ Validate  │            │
│  │   MD    │    │ Metadata  │    │ to YAML   │    │  Output   │            │
│  └─────────┘    └───────────┘    └───────────┘    └───────────┘            │
│       │              │                │                │                    │
│       ▼              ▼                ▼                ▼                    │
│   Read file     Parse title      Generate         Check fields             │
│   content       authors, date    front matter     wiki-links               │
│                                                         │                   │
│                                                         ▼                   │
│                                                   ┌───────────┐            │
│                                                   │  Output   │            │
│                                                   │   File    │            │
│                                                   └───────────┘            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Step-by-Step Data Flow

#### 1. Input Reading

```
CLI Input:
  uv run obsidian-frontmatter -o ./output paper.md

File Content:
  ---
  sourcehash: abc123
  ---
  # Research Methods in Education

  **Author(s):** John Smith, Jane Doe
  **Publication:** Journal of Education
  **Date:** January 2024

  Content here...

Parsed:
  existing_frontmatter: {"sourcehash": "abc123"}
  body: "# Research Methods..."
```

#### 2. Metadata Extraction

```
Input: body text

Extraction:
  title_pattern: r"^# (.+)$"
  author_pattern: r"\*\*Author\(s\):\*\*\s*(.+)"
  publication_pattern: r"\*\*Publication:\*\*\s*(.+)"
  date_pattern: r"\*\*Date:\*\*\s*(.+)"

Extracted:
  title: "Research Methods in Education"
  authors_raw: "John Smith, Jane Doe"
  publication: "Journal of Education"
  date: "January 2024"

Author Splitting:
  input: "John Smith, Jane Doe"
  delimiters: [",", ";", "&", " and "]
  output: ["John Smith", "Jane Doe"]

Result:
  MarkdownMetadata(
    title="Research Methods in Education",
    authors=["John Smith", "Jane Doe"],
    publication="Journal of Education",
    date="January 2024"
  )
```

#### 3. Front Matter Transformation

```
Input:
  metadata: MarkdownMetadata(...)
  existing: {"sourcehash": "abc123"}

Transformation:
  1. Create Title field (quoted)
  2. Create Authors list (wiki-linked)
  3. Create Book field (wiki-linked)
  4. Create Date field
  5. Preserve existing fields

Output:
  ---
  Title: "Research Methods in Education"
  Authors:
    - "[[John Smith]]"
    - "[[Jane Doe]]"
  Book: "[[Journal of Education]]"
  Date: "January 2024"
  sourcehash: abc123
  ---
```

#### 4. Validation

```
Checks:
  ✓ Title present
  ✓ Title matches extracted
  ✓ Authors are wiki-links
  ✓ Book is wiki-link
  ✓ YAML is valid

Result:
  ValidationResult(
    valid=True,
    errors=[],
    warnings=[]
  )
```

#### 5. Output Writing

```
Combined Content:
  front_matter + "\n" + body

Output Path:
  ./output/paper.md

Action:
  Write combined content to output path
```

### Complete Transformation Example

```
INPUT FILE                          OUTPUT FILE
─────────────                       ───────────
---                                 ---
sourcehash: abc123                  Title: "Research Methods"
---                                 Authors:
# Research Methods                    - "[[John Smith]]"
                                      - "[[Jane Doe]]"
**Author(s):** John Smith,          Book: "[[Journal of Ed]]"
  Jane Doe                          Date: "January 2024"
**Publication:** Journal of Ed      sourcehash: abc123
**Date:** January 2024              ---
                                    # Research Methods
Content...
                                    **Author(s):** John Smith,
                                      Jane Doe
                                    **Publication:** Journal of Ed
                                    **Date:** January 2024

                                    Content...
```

---

## Cross-Project Data Flow

### Complete Pipeline Example

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        COMPLETE WORKFLOW                                     │
│                                                                              │
│  1. PDF arrives in watch folder                                              │
│     /Inbox/Research/Papers/methods_paper.pdf                                │
│                                                                              │
│  2. Importer detects and processes                                           │
│     → Routes to DEVONthink "Research" database                              │
│     → OCR applied, searchable PDF created                                   │
│     → Original deleted (if configured)                                       │
│                                                                              │
│  3. User triggers RAP analysis                                               │
│     $ uv run rap scholarly_assessment methods_paper.pdf analysis.md         │
│     → Converts to markdown (docling)                                        │
│     → Classifies as "quantitative"                                          │
│     → Generates critical assessment                                         │
│     → Writes analysis.md                                                    │
│                                                                              │
│  4. User runs Obsidian Utils                                                 │
│     $ uv run obsidian-frontmatter -o ~/Obsidian/Papers analysis.md         │
│     → Extracts metadata                                                     │
│     → Adds front matter with wiki-links                                     │
│     → Writes to Obsidian vault                                              │
│                                                                              │
│  5. Result in Obsidian                                                       │
│     ~/Obsidian/Papers/analysis.md                                           │
│     - Linked to author notes                                                │
│     - Linked to publication note                                            │
│     - Queryable via Dataview                                                │
│     - Visible in graph view                                                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Data Format Transitions

```
Stage 1: Binary PDF
  └─► application/pdf, proprietary format

Stage 2: Searchable PDF (DEVONthink)
  └─► application/pdf with OCR text layer

Stage 3: Raw Markdown (RAP conversion)
  └─► text/markdown, no front matter

Stage 4: Analysis Markdown (RAP output)
  └─► text/markdown with analysis content

Stage 5: Obsidian Markdown (Utils output)
  └─► text/markdown with YAML front matter + wiki-links
```

### Metadata Enrichment

```
Original PDF:
  - filename: paper.pdf
  - (metadata often incomplete)

After RAP:
  + extracted_title
  + identified_authors
  + methodology_classification
  + critical_assessment

After Obsidian Utils:
  + YAML front matter
  + wiki-links to authors
  + wiki-link to publication
  + preserved source hash

In Obsidian:
  + backlinks from authors
  + graph connections
  + Dataview queryability
```

---

**Previous:** [[System-Overview]] - How the projects integrate
**Back to:** [[Home]] - Wiki home page
