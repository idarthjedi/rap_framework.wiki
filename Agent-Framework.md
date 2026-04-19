# Agent Framework

RAP includes a multi-provider agent framework for LLM integration. This page covers provider configuration, validation, and advanced features.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Agent Framework                             │
│                                                                   │
│  ┌─────────────┐    ┌──────────────┐    ┌───────────────────┐   │
│  │   Agent     │    │    Prompt    │    │    Response       │   │
│  │   Factory   │    │    Loader    │    │    Validator      │   │
│  └─────────────┘    └──────────────┘    └───────────────────┘   │
│         │                  │                     │               │
│         ▼                  ▼                     ▼               │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                     Providers                            │    │
│  │  ┌─────────┐  ┌──────────┐  ┌───────────┐  ┌────────┐  │    │
│  │  │ Ollama  │  │ llama.cpp│  │ Anthropic │  │ OpenAI │  │    │
│  │  │ (local) │  │ (local)  │  │  (cloud)  │  │ (cloud)│  │    │
│  │  └─────────┘  └──────────┘  └───────────┘  └────────┘  │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

## Providers

### Ollama (Local)

Run LLMs locally with no API costs:

```json
{
  "model": "ollama:gpt-oss:20b"
}
```

**Configuration:**
- Server URL: `RAP_OLLAMA_BASE_URL` (default: `http://localhost:11434`)
- Timeout: Configurable per-agent (default: 300 seconds)

**Setup:**
```bash
# Start Ollama server
ollama serve

# Pull model
ollama pull gpt-oss:20b
```

**Available models:** Run `ollama list` to see installed models.

### llama.cpp (Local, OpenAI-compatible)

Run local GGUF models via [llama.cpp](https://github.com/ggerganov/llama.cpp)'s
`llama-server`, which exposes an OpenAI-compatible API. No API key required
for local use.

```json
{
  "provider": "llamacpp",
  "model": "local-model"
}
```

**Configuration:**
- Server URL: `RAP_LLAMACPP_BASE_URL` (default: `http://127.0.0.1:8080`)
- Default model sent in requests: `RAP_LLAMACPP_MODEL` (default: `local-model`)
- Timeout: `RAP_LLAMACPP_TIMEOUT` (default: 300 seconds)
- Optional API key for reverse-proxied setups: `RAP_LLAMACPP_API_KEY`
- Capabilities: `TEXT_GENERATION`, `STRUCTURED_OUTPUT` (JSON mode)

**Setup:**
```bash
# Build llama.cpp and start the server (see upstream docs)
llama-server -m /path/to/model.gguf
```

`llama-server` typically serves a single model at a time and ignores the
`model` field in requests, so `"local-model"` is a safe placeholder. For
multi-model or remote setups, set `RAP_LLAMACPP_MODEL` to the desired name.

**Aliases:** `llamacpp`, `llama-cpp`, `llama_cpp` all resolve to the same
provider.

### Anthropic (Cloud)

Use Claude models via API:

```json
{
  "model": "anthropic:claude-3-5-sonnet-20241022"
}
```

**Configuration:**
- API key: `ANTHROPIC_API_KEY` in `~/.config/rap/.env`

**Available models:**
| Model | Use Case |
|-------|----------|
| `claude-3-5-sonnet-20241022` | Best balance of speed/quality |
| `claude-3-opus-20240229` | Highest quality |
| `claude-3-haiku-20240307` | Fastest, cheapest |

### OpenAI (Cloud)

Use GPT models via API:

```json
{
  "model": "openai:gpt-4-turbo"
}
```

**Configuration:**
- API key: `OPENAI_API_KEY` in `~/.config/rap/.env`

**Available models:**
| Model | Use Case |
|-------|----------|
| `gpt-4-turbo` | Latest GPT-4 |
| `gpt-4` | Original GPT-4 |
| `gpt-3.5-turbo` | Fast, economical |

## Model Specification

Models are specified as `provider:model_name`:

```
ollama:gpt-oss:20b
│      └─────────── Model name (provider-specific)
└──────────────────── Provider (ollama, llamacpp, anthropic, openai)
```

### Model Override

Override the plan's default model via CLI:

```bash
uv run rap scholarly_assessment paper.pdf --model-override anthropic:claude-3-5-sonnet-20241022
```

### Configuration Cascading

Model selection follows this priority:

1. `--model-override` CLI flag (highest)
2. Step-level `model` field
3. Plan-level `model` field
4. Provider default (lowest)

## Prompts

### Prompt Loading

Prompts are loaded from `RAP_PROMPTS_DIR` (default: `~/.config/rap/prompts`):

```
prompts/
├── ollama/
│   ├── classify_methodology.md
│   ├── assess_quantitative.md
│   ├── assess_qualitative.md
│   └── assess_mixed.md
├── llamacpp/
│   └── ...
├── anthropic/
│   └── ...
└── openai/
    └── ...
```

**Resolution order:**
1. Provider-specific: `prompts/{provider}/{prompt_ref}`
2. Generic: `prompts/{prompt_ref}`

### Prompt Sources

Agent steps support three mutually exclusive prompt sources:

**1. Inline prompt:**
```json
{
  "prompt": "Classify this paper as quantitative, qualitative, or mixed:\n\n{{paper_content}}"
}
```

**2. External file:**
```json
{
  "prompt_ref": "ollama/classify_methodology.md"
}
```

**3. Dynamic routing:**
```json
{
  "prompt_ref_from_type_def": {
    "type_def": "assessment_prompts",
    "key_from": "classify_methodology.methodology_type"
  }
}
```

### Variable Substitution

Prompts use `{{variable}}` syntax:

```markdown
# Methodology Classification

Analyze the following academic paper and classify its methodology.

## Paper Content

{{paper_content}}

## Classification

Respond with exactly one of: quantitative, qualitative, mixed
```

**Available variables:**

| Variable | Source |
|----------|--------|
| `{{role_name}}` | Step input with that role |
| `{{_plan_name}}` | Current plan name |
| `{{_step_name}}` | Current step name |
| `{{_timestamp}}` | Execution timestamp |
| `{{_response_schema}}` | JSON schema (for validation) |

## Response Validation

Agent responses can be validated before use in subsequent steps.

### Enum Validation

Ensure response matches allowed values:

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

**Behavior:** Extracts matching value from response text. Fails if no match found.

### Regex Validation

Match response against a pattern:

```json
{
  "validation": {
    "mode": "regex",
    "pattern": "^(yes|no)$",
    "flags": "i"
  }
}
```

### JSON Schema Validation

Validate structured JSON responses:

```json
{
  "validation": {
    "mode": "json_schema",
    "schema_ref": "schemas/assessment_output.json"
  }
}
```

**Schema injection:** Use `{{_response_schema}}` in prompts to include the schema:

```markdown
Respond with valid JSON matching this schema:

{{_response_schema}}
```

### Required Fields Validation

Check for required JSON fields:

```json
{
  "validation": {
    "mode": "required_fields",
    "fields": ["title", "summary", "score"]
  }
}
```

### Length Validation

Validate response length:

```json
{
  "validation": {
    "mode": "length",
    "min": 100,
    "max": 5000
  }
}
```

## JSON Extraction

Extract specific values from JSON responses:

```json
{
  "outputs": [
    {
      "name": "score",
      "kind": "json",
      "path": ".assessment.score"
    },
    {
      "name": "summary",
      "kind": "json",
      "path": ".assessment.summary"
    }
  ]
}
```

**Path syntax:** Uses jq-style paths (`.field`, `.array[0]`, `.nested.field`).

## Tool Framework

Agents can use tools for deterministic operations during generation.

### Enabling Tools

```json
{
  "name": "research_step",
  "type": "agent",
  "prompt_ref": "ollama/research.md",
  "tools": ["search_content", "extract_sections", "calculate"],
  "max_tool_iterations": 10
}
```

### Built-in Tools

| Tool | Purpose |
|------|---------|
| `search_content` | Search within document content |
| `extract_sections` | Extract document sections by heading |
| `count_words` | Count words in text |
| `calculate` | Evaluate mathematical expressions |

### Tool Execution Flow

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│  Agent  │────►│  Tool   │────►│  Agent  │
│ Request │     │  Call   │     │ Continue│
└─────────┘     └─────────┘     └─────────┘
     │               │               │
     │               ▼               │
     │        ┌─────────┐           │
     │        │  Tool   │           │
     │        │ Result  │           │
     │        └─────────┘           │
     │               │               │
     └───────────────┴───────────────┘
              (up to max_tool_iterations)
```

## Retry and Rate Limiting

### Retry Handling

Failed requests are automatically retried with exponential backoff:

- Initial delay: 1 second
- Max retries: 3
- Backoff multiplier: 2x

### Rate Limiting

Global rate limiting per provider prevents API throttling:

- Configurable requests per minute
- Automatic queuing when limit reached

## Cost Tracking

RAP tracks token usage and estimates costs:

```bash
# Enable cost tracking in logs
uv run rap scholarly_assessment paper.pdf -l DEBUG
```

**Log output includes:**
- Input tokens
- Output tokens
- Estimated cost (for cloud providers)

## Testing Agents

RAP includes testing infrastructure for agent steps:

### Mock Agent

Use `MockAgent` for unit tests:

```python
from research_assistant_platform.agents.testing import MockAgent

agent = MockAgent(responses=["quantitative"])
response = agent.generate(request)
```

### Response Recorder

Record real responses for replay:

```python
from research_assistant_platform.agents.testing import ResponseRecorder

recorder = ResponseRecorder("fixtures/responses.json")
# Run with real agent, responses saved to file
```

### Replay Agent

Replay recorded responses deterministically:

```python
from research_assistant_platform.agents.testing import ReplayAgent

agent = ReplayAgent("fixtures/responses.json")
# Returns recorded responses in order
```

## Troubleshooting

### Connection Refused (Ollama)

```bash
# Check Ollama is running
curl http://localhost:11434/api/tags

# Start if needed
ollama serve
```

### API Key Errors

Ensure keys are set in `~/.config/rap/.env`:

```bash
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
```

### Validation Failures

Enable TRACE logging to see full responses:

```bash
uv run rap scholarly_assessment paper.pdf -l TRACE
# Check: $OUTPUT_DIR/{plan}_{timestamp}/*_response.md
```

### Timeout Errors

Increase timeout for slow models:

```json
{
  "name": "long_analysis",
  "type": "agent",
  "timeout": 600
}
```

---

**Previous:** [[Plans-and-Steps]] - Workflow configuration
**Next:** [[CLI-Reference]] - Command-line usage
