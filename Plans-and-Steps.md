# Plans and Steps

This page covers the detailed configuration of RAP workflows through plans and steps.

## Plan Structure

A **plan** defines a complete workflow in `config/config.json`:

```json
{
  "plans": {
    "scholarly_assessment": {
      "description": "Analyze academic papers with methodology classification",
      "model": "ollama:gpt-oss:20b",
      "inputs": [...],
      "type_defs": {...},
      "steps": [...],
      "outputs": [...]
    }
  }
}
```

### Plan Fields

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | Human-readable plan description (shown in `--help`) |
| `model` | No | Default model for agent steps (can be overridden per-step) |
| `inputs` | Yes | Plan input definitions |
| `type_defs` | No | Reusable type definitions (enums, choices) |
| `steps` | Yes | Ordered list of execution steps |
| `outputs` | Yes | Plan output definitions |

## Plan Inputs

Inputs define what arguments the plan accepts:

```json
{
  "inputs": [
    {
      "name": "input_scholarly_paper",
      "type": "file",
      "description": "Path to the academic paper (PDF, DOCX, or MD)",
      "required": true
    },
    {
      "name": "output_report",
      "type": "file",
      "description": "Output path for assessment report",
      "required": true
    },
    {
      "name": "verbosity",
      "type": "string",
      "description": "Output detail level",
      "required": false,
      "default": "normal"
    }
  ]
}
```

### Input Types

| Type | CLI Behavior | Validation |
|------|--------------|------------|
| `file` | Path argument | File must exist (for required inputs) |
| `string` | Text argument | None |
| `number` | Numeric argument | Must be valid number |
| `boolean` | Flag | `--flag` or `--no-flag` |

### Input Properties

| Property | Description |
|----------|-------------|
| `name` | Unique identifier (used in step references) |
| `type` | Data type (see above) |
| `description` | Help text shown in CLI |
| `required` | Whether input must be provided |
| `default` | Default value if not provided |

## Type Definitions

**Type definitions** allow reusable enums and choice mappings:

```json
{
  "type_defs": {
    "methodology_type": {
      "type": "enum",
      "values": ["quantitative", "qualitative", "mixed"]
    },
    "assessment_prompts": {
      "type": "choice",
      "values": {
        "quantitative": "ollama/assess_quantitative.md",
        "qualitative": "ollama/assess_qualitative.md",
        "mixed": "ollama/assess_mixed.md"
      }
    }
  }
}
```

### Enum Type

Defines allowed values for validation:

```json
{
  "methodology_type": {
    "type": "enum",
    "values": ["quantitative", "qualitative", "mixed"]
  }
}
```

**Usage in validation:**
```json
{
  "validation": {
    "mode": "enum",
    "type_def": "methodology_type"
  }
}
```

### Choice Type

Maps values to other values (e.g., routing to prompts):

```json
{
  "assessment_prompts": {
    "type": "choice",
    "values": {
      "quantitative": "ollama/assess_quantitative.md",
      "qualitative": "ollama/assess_qualitative.md",
      "mixed": "ollama/assess_mixed.md"
    }
  }
}
```

**Usage in dynamic routing:**
```json
{
  "prompt_ref_from_type_def": {
    "type_def": "assessment_prompts",
    "key_from": "classify_methodology.methodology_type"
  }
}
```

## Step Types

Every step requires an explicit `type` field. RAP supports three step types:

### Function Steps

Call Python code for deterministic operations:

```json
{
  "name": "convert_input",
  "type": "function",
  "feature": "generic.converter.convert_file_to_markdown_docling",
  "inputs": [
    { "role": "input_file", "ref": "input_scholarly_paper" }
  ],
  "outputs": [
    { "name": "converted_markdown" }
  ]
}
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `feature` | Module path: `module.submodule.function` |
| `inputs` | Parameters passed to function |
| `outputs` | Values returned by function |

**Feature resolution:**
- `generic.converter.convert_file_to_markdown_docling`
- Maps to: `src/research_assistant_platform/functions/generic/converter.py::convert_file_to_markdown_docling`

**Available generic functions:**

| Function | Purpose |
|----------|---------|
| `generic.converter.convert_file_to_markdown_markitdown` | Lighter, faster conversion |
| `generic.converter.convert_file_to_markdown_docling` | Advanced PDF parsing, OCR |
| `generic.converter.extract_filename_from_path` | Extract filename with extension replacement |
| `generic.file_utils.calculate_file_hash` | SHA-256 hash for traceability |
| `generic.file_utils.prepend_frontmatter` | Add YAML frontmatter |
| `generic.validator.validate_json` | Validate JSON against schema |
| `generic.weighted_sampler.weighted_sample` | Reduce large documents |

### Agent Steps

Call LLM providers for text generation and analysis:

```json
{
  "name": "classify_methodology",
  "type": "agent",
  "prompt_ref": "ollama/classify_methodology.md",
  "model": "ollama:gpt-oss:20b",
  "inputs": [
    { "role": "paper_content", "ref": "convert_input.converted_markdown" }
  ],
  "outputs": [
    { "name": "methodology_type" }
  ],
  "validation": {
    "mode": "enum",
    "type_def": "methodology_type"
  }
}
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `prompt` | Inline prompt text |
| `prompt_ref` | External prompt file path |
| `prompt_ref_from_type_def` | Dynamic prompt routing |
| `model` | LLM provider and model |
| `validation` | Response validation rules |
| `tools` | Available tools for agent |
| `max_tool_iterations` | Tool call limit (default: 10) |

**Prompt sources (mutually exclusive):**

1. **Inline prompt:**
   ```json
   { "prompt": "Classify this paper:\n\n{{paper_content}}" }
   ```

2. **External file:**
   ```json
   { "prompt_ref": "ollama/classify_methodology.md" }
   ```

3. **Dynamic routing:**
   ```json
   {
     "prompt_ref_from_type_def": {
       "type_def": "assessment_prompts",
       "key_from": "classify_methodology.methodology_type"
     }
   }
   ```

See [[Agent-Framework]] for validation modes and provider details.

### Debugger Steps

Inspect runtime state during development:

```json
{
  "name": "debug_checkpoint",
  "type": "debugger",
  "actions": ["log_context", "pause"],
  "message": "After classification, before assessment"
}
```

**Available actions:**

| Action | Description |
|--------|-------------|
| `log_context` | Print current execution context |
| `pause` | Wait for user input to continue |
| `breakpoint` | Python debugger breakpoint |

## Step Inputs

Step inputs define data flowing into the step:

```json
{
  "inputs": [
    { "role": "input_file", "ref": "input_scholarly_paper" },
    { "role": "methodology", "ref": "classify_methodology.methodology_type" },
    { "role": "max_length", "value": 5000 }
  ]
}
```

### Input Properties

| Property | Description |
|----------|-------------|
| `role` | Parameter name passed to function/prompt |
| `ref` | Reference to plan input or step output |
| `value` | Literal value |
| `optional` | If true, missing ref doesn't error |

### Reference Syntax

References use dot notation:

| Pattern | Meaning |
|---------|---------|
| `input_name` | Plan input |
| `step_name.output_name` | Previous step's output |

**Examples:**
- `input_scholarly_paper` → plan input
- `convert_input.converted_markdown` → step output
- `classify_methodology.methodology_type` → classification result

## Step Outputs

Step outputs define data flowing out of the step:

```json
{
  "outputs": [
    { "name": "converted_markdown" },
    { "name": "source_hash" }
  ]
}
```

**For function steps:** Output names must match keys returned by the function.

**For agent steps:** Single output receives the agent's response (after validation/extraction).

## Plan Outputs

Plan outputs define what the plan produces:

```json
{
  "outputs": [
    {
      "name": "assessment_report",
      "ref": "write_report.output_file",
      "description": "Path to generated assessment"
    }
  ]
}
```

## Prompt Variable Substitution

Prompts use `{{variable}}` syntax for dynamic content:

```markdown
Analyze the following scholarly paper:

{{paper_content}}

Classify the methodology as: quantitative, qualitative, or mixed.
```

**Available variables:**
- Any step input `role` name
- Context variables: `{{_plan_name}}`, `{{_step_name}}`, `{{_timestamp}}`
- Schema injection: `{{_response_schema}}` (for JSON validation)

## Validation

Agent steps can validate responses:

### Enum Validation

```json
{
  "validation": {
    "mode": "enum",
    "values": ["quantitative", "qualitative", "mixed"]
  }
}
```

Or using type_def:
```json
{
  "validation": {
    "mode": "enum",
    "type_def": "methodology_type"
  }
}
```

### JSON Schema Validation

```json
{
  "validation": {
    "mode": "json_schema",
    "schema_ref": "schemas/assessment_output.json"
  }
}
```

### Other Validation Modes

| Mode | Description |
|------|-------------|
| `regex` | Match response against pattern |
| `required_fields` | Check for required JSON fields |
| `length` | Validate response length |

## Complete Plan Example

```json
{
  "plans": {
    "scholarly_assessment": {
      "description": "Analyze academic papers with methodology classification",
      "model": "ollama:gpt-oss:20b",
      "inputs": [
        {
          "name": "input_scholarly_paper",
          "type": "file",
          "description": "Academic paper to analyze",
          "required": true
        },
        {
          "name": "output_report",
          "type": "file",
          "description": "Output assessment path",
          "required": true
        }
      ],
      "type_defs": {
        "methodology_type": {
          "type": "enum",
          "values": ["quantitative", "qualitative", "mixed"]
        },
        "assessment_prompts": {
          "type": "choice",
          "values": {
            "quantitative": "ollama/assess_quantitative.md",
            "qualitative": "ollama/assess_qualitative.md",
            "mixed": "ollama/assess_mixed.md"
          }
        }
      },
      "steps": [
        {
          "name": "convert_input",
          "type": "function",
          "feature": "generic.converter.convert_file_to_markdown_docling",
          "inputs": [
            { "role": "input_file", "ref": "input_scholarly_paper" }
          ],
          "outputs": [
            { "name": "converted_markdown" }
          ]
        },
        {
          "name": "classify_methodology",
          "type": "agent",
          "prompt_ref": "ollama/classify_methodology.md",
          "inputs": [
            { "role": "paper_content", "ref": "convert_input.converted_markdown" }
          ],
          "outputs": [
            { "name": "methodology_type" }
          ],
          "validation": {
            "mode": "enum",
            "type_def": "methodology_type"
          }
        },
        {
          "name": "assess_paper",
          "type": "agent",
          "prompt_ref_from_type_def": {
            "type_def": "assessment_prompts",
            "key_from": "classify_methodology.methodology_type"
          },
          "inputs": [
            { "role": "paper_content", "ref": "convert_input.converted_markdown" },
            { "role": "methodology", "ref": "classify_methodology.methodology_type" }
          ],
          "outputs": [
            { "name": "assessment" }
          ]
        },
        {
          "name": "write_report",
          "type": "function",
          "feature": "generic.converter.write_output_file",
          "inputs": [
            { "role": "content", "ref": "assess_paper.assessment" },
            { "role": "output_path", "ref": "output_report" }
          ],
          "outputs": [
            { "name": "output_file" }
          ]
        }
      ],
      "outputs": [
        {
          "name": "assessment_report",
          "ref": "write_report.output_file"
        }
      ]
    }
  }
}
```

## Validation Rules

RAP validates `config.json` at startup using:

1. **JSON Schema** - Structural correctness (`config.schema.json`)
2. **Semantic validation** - Cross-reference checks

**Common validation errors:**

| Error | Cause |
|-------|-------|
| "Unknown reference" | `ref` points to non-existent input/output |
| "Circular dependency" | Steps reference each other |
| "Missing required field" | Step missing `type`, `name`, etc. |
| "Invalid feature path" | Function module doesn't exist |

See `config/config.validation.md` in the RAP project for full validation rules.

---

**Previous:** [[RAP-Overview]] - Architecture and concepts
**Next:** [[Agent-Framework]] - LLM provider integration
