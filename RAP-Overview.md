# RAP Overview

The **Research Assistant Platform (RAP)** is a tool for automated academic paper analysis using LLM models. It supports multiple file formats, automatically converts them to markdown, classifies papers by methodology, and performs doctoral-level critical assessments.

## Core Concepts

### Configuration-Driven Architecture

RAP uses a declarative approach where workflows are defined in configuration rather than code:

```
┌─────────────────────────────────────────────────────────────┐
│                      config.json                             │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐     │
│  │  Plan   │──►│  Step   │──►│  Step   │──►│  Step   │     │
│  │         │   │    1    │   │    2    │   │    3    │     │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘     │
└─────────────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    Generic Executor                          │
│  • Loads plan from config                                    │
│  • Validates inputs                                          │
│  • Executes steps sequentially                               │
│  • Manages execution context                                 │
└─────────────────────────────────────────────────────────────┘
```

**Benefits:**
- Add new workflows by editing `config.json` (no code changes)
- Reuse modules across different plans
- Clear separation between workflow logic and implementation
- Validation ensures references are valid before execution

### Plans

A **plan** is a complete workflow that takes inputs and produces outputs through a series of steps.

```json
{
  "plans": {
    "scholarly_assessment": {
      "description": "Analyze academic papers with methodology classification",
      "inputs": [
        { "name": "input_scholarly_paper", "type": "file", "required": true }
      ],
      "steps": [...],
      "outputs": [
        { "name": "assessment_report", "ref": "write_report.output_file" }
      ]
    }
  }
}
```

**Example plans:**
- `scholarly_assessment` - Academic paper analysis with methodology classification
- `expert_grader` - Student paper grading against a rubric

See [[Plans-and-Steps]] for detailed configuration.

### Steps

A **step** is a single operation within a plan. RAP supports three step types:

| Type | Purpose | Key Field |
|------|---------|-----------|
| `function` | Call Python code | `feature` |
| `agent` | Call LLM providers | `prompt` |
| `debugger` | Runtime inspection | `actions` |

**Function step example:**
```json
{
  "name": "convert_input",
  "type": "function",
  "feature": "generic.converter.convert_file_to_markdown_docling",
  "inputs": [{ "role": "input_file", "ref": "input_scholarly_paper" }],
  "outputs": [{ "name": "converted_markdown" }]
}
```

**Agent step example:**
```json
{
  "name": "classify_methodology",
  "type": "agent",
  "prompt_ref": "ollama/classify_methodology.md",
  "inputs": [{ "role": "paper_content", "ref": "convert_input.converted_markdown" }],
  "outputs": [{ "name": "methodology_type" }],
  "validation": { "mode": "enum", "values": ["quantitative", "qualitative", "mixed"] }
}
```

### Execution Context

As steps execute, their outputs are stored in an **execution context** that subsequent steps can reference:

```
Step 1: convert_input
  └─► outputs: { converted_markdown: "..." }

Step 2: classify_methodology
  └─► inputs: paper_content ← convert_input.converted_markdown
  └─► outputs: { methodology_type: "quantitative" }

Step 3: assess_paper
  └─► inputs:
        paper_content ← convert_input.converted_markdown
        methodology ← classify_methodology.methodology_type
```

**Reference syntax:** `step_name.output_name`

## Architecture

### Directory Structure

```
src/research_assistant_platform/
├── cli.py                    # Dynamic CLI with plan executor
├── step_executor.py          # Step execution logic
├── agents/                   # Multi-provider agent framework
│   ├── base.py               # AgentConfig, AgentRequest, AgentResponse
│   ├── factory.py            # AgentFactory for creating agents
│   ├── validation.py         # Response validation
│   ├── prompts/              # PromptLoader, PromptRenderer
│   └── providers/            # ollama/, llamacpp/, anthropic/, openai/
├── functions/                # Step function modules
│   ├── generic/              # Reusable utilities
│   │   ├── converter.py      # File conversion
│   │   └── file_utils.py     # Hash, frontmatter
│   ├── scholarly_assessment/ # Plan-specific functions
│   └── expert_grader/
├── tools/                    # Tool framework for agents
│   ├── registry.py           # ToolRegistry singleton
│   └── builtin/              # search_content, calculate, etc.
└── util/
    ├── config_loader.py      # Configuration loading
    └── schema_validator.py   # Config validation
```

### Component Relationships

```
┌──────────────────────────────────────────────────────────────────┐
│                           CLI (cli.py)                            │
│  • Parse plan name and arguments                                  │
│  • Load configuration                                             │
│  • Invoke plan executor                                           │
└──────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Step Executor (step_executor.py)               │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐     │
│  │ Function Steps │  │  Agent Steps   │  │ Debugger Steps │     │
│  │                │  │                │  │                │     │
│  │ Import module  │  │ Load prompt    │  │ Inspect state  │     │
│  │ Call function  │  │ Render vars    │  │ Set breakpoint │     │
│  │ Return output  │  │ Call agent     │  │ Log context    │     │
│  │                │  │ Validate resp  │  │                │     │
│  └────────────────┘  └────────────────┘  └────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
        ┌───────────────────┐   ┌───────────────────────────┐
        │ functions/        │   │ agents/                   │
        │                   │   │                           │
        │ generic/          │   │ providers/                │
        │ scholarly_*/      │   │   ollama/                 │
        │ expert_grader/    │   │   llamacpp/               │
        │                   │   │   anthropic/              │
        │                   │   │   openai/                 │
        └───────────────────┘   └───────────────────────────┘
```

### Multi-Provider Agent Framework

RAP supports multiple LLM providers through a unified interface:

| Provider | Models | Use Case |
|----------|--------|----------|
| **Ollama** | Local models (llama, mistral, etc.) | Privacy, no API costs |
| **llama.cpp** | Any GGUF model via `llama-server` | Local inference, OpenAI-compatible API |
| **Anthropic** | Claude 3.5, Claude 3 | High quality analysis |
| **OpenAI** | GPT-4, GPT-3.5 | Broad compatibility |

**Provider selection:** Specified in plan configuration via `provider` + `model` fields:
```json
{
  "provider": "ollama",    "model": "gpt-oss:20b",               // Local
  "provider": "llamacpp",  "model": "local-model",               // Local
  "provider": "anthropic", "model": "claude-3-5-sonnet-20241022",// Cloud
  "provider": "openai",    "model": "gpt-4-turbo"                // Cloud
}
```

See [[Agent-Framework]] for detailed agent configuration.

### File Conversion Pipeline

RAP converts various file formats to markdown before analysis:

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│ Input File  │────►│    Converter     │────►│  Markdown   │
│ PDF/DOCX/   │     │                  │     │             │
│ PPTX/HTML   │     │ • markitdown     │     │ Cached by   │
│             │     │ • docling (OCR)  │     │ content hash│
└─────────────┘     └──────────────────┘     └─────────────┘
```

**Supported formats:**

| Format | Markitdown | Docling |
|--------|:----------:|:-------:|
| PDF | ✓ | ✓ (advanced layout) |
| DOCX | ✓ | ✓ |
| PPTX | ✓ | ✓ |
| XLSX | ✓ | ✓ |
| HTML | ✓ | ✓ |
| Images | - | ✓ (OCR) |

**Caching:** Converted files are cached by SHA-256 hash at `~/.cache/rap/markdown/`.

## Execution Flow

A typical RAP execution follows this flow:

```
1. CLI Parse
   └─► uv run rap scholarly_assessment paper.pdf

2. Config Load
   └─► Load plan "scholarly_assessment" from config.json
   └─► Validate inputs match plan requirements

3. Step Execution (sequential)
   └─► Step 1: convert_input (function)
       • Convert PDF to markdown via docling
       • Cache result by file hash
   └─► Step 2: classify_methodology (agent)
       • Load prompt template
       • Render with converted markdown
       • Call Ollama API
       • Validate response (enum: quantitative/qualitative/mixed)
   └─► Step 3: assess_paper (agent)
       • Route to methodology-specific prompt
       • Generate detailed assessment
   └─► Step 4: write_report (function)
       • Write assessment to output file

4. Output
   └─► Return output file path
   └─► Log execution details (if DEBUG/TRACE)
```

## Key Design Decisions

### Why Configuration-Driven?

1. **Flexibility** - Add new workflows without code changes
2. **Validation** - Catch errors before execution via schema validation
3. **Reusability** - Share steps across plans
4. **Transparency** - Workflows are inspectable in JSON

### Why Local-First (Ollama)?

1. **Privacy** - Academic papers stay on your machine
2. **Cost** - No API charges for local inference
3. **Speed** - No network latency for each request
4. **Offline** - Works without internet connection

### Why Caching?

1. **Performance** - Skip conversion for unchanged files
2. **Reproducibility** - Same input always produces same cache key
3. **Cost Savings** - Expensive conversions (OCR) done once

---

**Previous:** [[Configuration]] - Environment and config files
**Next:** [[Plans-and-Steps]] - Workflow configuration
