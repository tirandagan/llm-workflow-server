# CLI Tools Guide - LLM Processing Server

**Command-line tools for workflow development, validation, and testing**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Available Commands](#available-commands)
  - [validate - Workflow Validation](#validate---workflow-validation)
  - [dry-run - Execution Preview](#dry-run---execution-preview)
  - [diagram - Visual Documentation](#diagram---visual-documentation)
- [Workflow JSON Reference](#workflow-json-reference)
- [Variable System](#variable-system)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

The LLM Processing Server includes powerful CLI tools that help you:

✅ **Validate** workflow definitions before deployment
✅ **Preview** execution plans without making API calls
✅ **Visualize** workflows with auto-generated diagrams
✅ **Estimate** costs and resource requirements
✅ **Debug** workflow configurations

### When to Use CLI Tools

| Task | Command | Use Case |
|------|---------|----------|
| Validate workflow JSON | `validate` | Before deploying new workflows |
| Preview execution | `dry-run` | Test workflow logic without API calls |
| Generate documentation | `diagram` | Create visual workflow diagrams |
| Estimate costs | `dry-run` | Calculate LLM token costs |

---

## Installation

CLI tools are included with the LLM Processing Server. No additional installation required.

### Prerequisites

- Python 3.12+
- LLM Processing Server installed (`pip install -r requirements.txt`)
- Virtual environment activated

### Verify Installation

```bash
# Activate virtual environment
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# Test CLI access
python -m cli --help
```

---

## Available Commands

### `validate` - Workflow Validation

Validates workflow JSON files for schema compliance, missing dependencies, and configuration errors.

#### Usage

```bash
python -m cli validate <workflow.json> [options]
```

#### Options

| Option | Description | Default |
|--------|-------------|---------|
| `-p, --prompts <path>` | Path to prompts directory | `workflows/prompts` |

#### What It Checks

✅ **JSON Syntax** - Valid JSON structure
✅ **Schema Compliance** - Matches Pydantic workflow schema
✅ **Unique Step IDs** - No duplicate step identifiers
✅ **Step Dependencies** - Valid execution order
✅ **Transform Operations** - All operations are registered
✅ **External Services** - Services exist and are configured
✅ **Prompt Files** - Template files exist for LLM steps
✅ **Variable References** - `${namespace.path}` syntax is valid

#### Example

```bash
# Validate emergency contacts workflow
python -m cli validate workflows/definitions/emergency_contacts.json

# Validate with custom prompts directory
python -m cli validate workflows/definitions/my_workflow.json \
  --prompts /custom/prompts/path
```

#### Output

```
╭──────────────────────── Workflow Validation ────────────────────────╮
│                                                                      │
│  Workflow: emergency_contacts v2.0.0                               │
│  Description: Generate personalized emergency contacts              │
│                                                                      │
╰──────────────────────────────────────────────────────────────────────╯

✓ JSON syntax valid
✓ Schema validation passed
✓ All step IDs are unique
✓ Prompt files exist
✓ External services registered
✓ Variable references valid

╭──────────────────────── Validation Summary ─────────────────────────╮
│                                                                      │
│  Info:      12                                                      │
│  Warnings:   4                                                      │
│  Errors:     0                                                      │
│                                                                      │
│  ✓ Validation PASSED                                               │
│                                                                      │
╰──────────────────────────────────────────────────────────────────────╯
```

#### Common Validation Errors

**Error**: `Unknown external service 'servicename'`
**Fix**: Check service is registered in `app/workflows/services/__init__.py`

**Error**: `Prompt template not found: path/to/prompt.md`
**Fix**: Verify file exists at `workflows/prompts/path/to/prompt.md`

**Error**: `Unknown transform operation 'operation'`
**Fix**: Check operation name matches `TRANSFORMATION_REGISTRY` in `app/workflows/transformations.py`

**Error**: `Duplicate step ID: step_name`
**Fix**: Ensure all step IDs are unique within the workflow

---

### `dry-run` - Execution Preview

Previews workflow execution without making actual API calls. Shows execution plan, variable flow, resource estimates, and cost projections.

#### Usage

```bash
python -m cli dry-run <workflow.json> [options]
```

#### Options

| Option | Description | Example |
|--------|-------------|---------|
| `-i, --input <file.json>` | Input data for workflow context | `test_input.json` |

#### What It Shows

📋 **Workflow Metadata** - Name, version, description, timeout
🎯 **Execution Plan** - Step-by-step execution tree
🔄 **Variable Flow** - Available variables at each step
⚡ **Resource Estimates** - API calls, duration, retries
💰 **Cost Estimates** - Token counts, USD pricing

#### Example

```bash
# Preview emergency contacts workflow
python -m cli dry-run workflows/definitions/emergency_contacts.json

# Preview with custom input data
python -m cli dry-run workflows/definitions/my_workflow.json \
  --input test_data.json
```

#### Sample Input File (`test_data.json`)

```json
{
  "city": "San Francisco",
  "state": "CA",
  "lat": 37.7749,
  "lng": -122.4194,
  "scenarios": ["earthquake"],
  "family_size": 4,
  "duration": "72_hours"
}
```

#### Output

```
╭────────────────────── Workflow Dry Run ──────────────────────╮
│                                                              │
│  Workflow: emergency_contacts v2.0.0                        │
│  Description: Generate personalized emergency contacts      │
│  Timeout: 120 seconds                                       │
│                                                              │
╰──────────────────────────────────────────────────────────────╯

🎯 Execution Plan:

  1. fetch_weather (external_api)
     ├── 🌐 Service: weatherapi
     ├── ⚡ Operation: current
     └── 📥 Input: lat=${input.lat}, lng=${input.lng}

  2. fetch_hospitals (external_api)
     ├── 🌐 Service: google_places
     ├── ⚡ Operation: nearby_search
     └── 📥 Input: location=${input.lat},${input.lng}, type=hospital

  3. generate_contacts (llm)
     ├── 🤖 Model: anthropic/claude-3.5-sonnet
     ├── 📄 Prompt: emergency-contacts/workflow-prompt.md
     └── 📥 Variables: weather=${steps.fetch_weather.data}

🔄 Variable Flow:

  Step 1 (fetch_weather):
    Available: ${input.*}

  Step 2 (fetch_hospitals):
    Available: ${input.*}, ${steps.fetch_weather.*}

  Step 3 (generate_contacts):
    Available: ${input.*}, ${steps.fetch_weather.*}, ${steps.fetch_hospitals.*}

💰 Cost Estimates:

  ┏━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━┓
  ┃ Step                ┃ Tokens    ┃ Cost (USD) ┃
  ┡━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━┩
  │ generate_contacts   │  2,000    │  $0.0180   │
  └─────────────────────┴───────────┴────────────┘

  Total Estimated Cost: $0.0180
  Total Estimated Time: 15-20 seconds
  External API Calls: 2 (weatherapi, google_places)
```

---

### `diagram` - Visual Documentation

Generates Mermaid flowchart diagrams using LLM analysis of workflow structure.

#### Usage

```bash
python -m cli diagram <workflow.json> [options]
```

#### Options

| Option | Description | Default |
|--------|-------------|---------|
| `-o, --output <file.mmd>` | Output file path | `workflows/diagrams/<name>.mmd` |

#### Example

```bash
# Generate diagram for emergency contacts workflow
python -m cli diagram workflows/definitions/emergency_contacts.json

# Save to custom location
python -m cli diagram workflows/definitions/my_workflow.json \
  --output docs/diagrams/my_workflow.mmd
```

#### How It Works

1. **Analyzes** workflow JSON structure
2. **Calls LLM** (Claude Sonnet 3.5) to generate Mermaid diagram code
3. **Saves** diagram to file
4. **Provides** viewing instructions

#### Output

```
╭──────────────────── Workflow Diagram Generator ────────────────────╮
│                                                                    │
│  Analyzing workflow structure...                                  │
│  Generating Mermaid diagram with Claude Sonnet 3.5...            │
│  Saved diagram to: workflows/diagrams/emergency_contacts.mmd      │
│                                                                    │
╰────────────────────────────────────────────────────────────────────╯

Generated Mermaid Diagram:

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ flowchart TD                                          ┃
┃     Start([Workflow Start]) --> Step1                ┃
┃     Step1[Fetch Weather Data] --> Step2              ┃
┃     Step2[Search Nearby Hospitals] --> Step3         ┃
┃     Step3{{Generate Emergency Contacts}} --> End     ┃
┃     End([Workflow Complete])                         ┃
┃                                                       ┃
┃     classDef llmStep fill:#e1f5ff,stroke:#0066cc     ┃
┃     classDef apiStep fill:#fff4e6,stroke:#ff9900     ┃
┃     class Step3 llmStep                               ┃
┃     class Step1,Step2 apiStep                         ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

How to view your diagram:
1. Visit https://mermaid.live/
2. Paste the diagram code from the file
3. View the visual representation

Cost: ~$0.003 (uses LLM for generation)
```

---

## Workflow JSON Reference

### Basic Structure

```json
{
  "name": "workflow_name",
  "version": "1.0.0",
  "description": "Human-readable description",
  "timeout_seconds": 120,
  "steps": [
    {
      "id": "unique_step_id",
      "type": "llm|external_api|transform",
      "config": { /* step-specific config */ },
      "error_mode": "fail|continue"
    }
  ],
  "outputs": {
    "result": "${steps.final_step.data}"
  }
}
```

### Step Types

#### 1. LLM Step

Calls language models (Claude, GPT, etc.) for text generation.

```json
{
  "id": "generate_text",
  "type": "llm",
  "config": {
    "model": "anthropic/claude-3.5-sonnet",
    "prompt_template": "path/to/prompt.md",
    "temperature": 0.7,
    "max_tokens": 4000,
    "variables": {
      "weather": "${steps.fetch_weather.data}",
      "location": "${input.city}"
    }
  },
  "error_mode": "fail"
}
```

**Available Models** (via OpenRouter):
- `anthropic/claude-3.5-sonnet` - Best quality ($3/1M tokens)
- `anthropic/claude-3-haiku` - Fast and cheap ($0.25/1M tokens)
- `openai/gpt-4o` - OpenAI's latest ($5/1M tokens)
- `openai/gpt-3.5-turbo` - Fast and affordable ($0.50/1M tokens)

See [OpenRouter models](https://openrouter.ai/models) for full list.

#### 2. External API Step

Calls third-party APIs (weather, maps, custom services).

```json
{
  "id": "fetch_weather",
  "type": "external_api",
  "config": {
    "service": "weatherapi",
    "operation": "current",
    "config": {
      "lat": "${input.lat}",
      "lng": "${input.lng}",
      "aqi": false
    },
    "cache_ttl": 3600
  },
  "error_mode": "fail"
}
```

**Available Services**:

| Service | Operations | Use Case |
|---------|-----------|----------|
| `weatherapi` | `current` | Current weather data |
| `google_places` | `nearby_search`, `text_search`, `place_details` | Location search, nearby services |

#### 3. Transform Step

Applies data transformations (filter, map, template, etc.).

```json
{
  "id": "format_output",
  "type": "transform",
  "config": {
    "operation": "template",
    "config": {
      "input": "${steps.generate_text.text}",
      "template": "Formatted: ${value}"
    }
  },
  "error_mode": "continue"
}
```

**Available Transformations**:

| Operation | Description | Example Use Case |
|-----------|-------------|------------------|
| `extract_fields` | JSONPath field extraction | Extract specific fields from API response |
| `filter` | Condition-based filtering | Filter results by criteria |
| `map` | Transform array elements | Apply function to each item |
| `join` | Combine array into string | Create comma-separated list |
| `sort` | Sort array | Order results by field |
| `unique` | Remove duplicates | Deduplicate results |
| `regex_extract` | Pattern extraction | Extract phone numbers, emails |
| `markdown_to_json` | Parse markdown | Convert LLM markdown to JSON |
| `template` | String templating | Format output strings |
| `merge` | Combine objects | Merge multiple data sources |

---

## Variable System

### Syntax

Use `${namespace.path.to.value}` to reference variables:

```json
{
  "variables": {
    "user_location": "${input.city}, ${input.state}",
    "temperature": "${steps.fetch_weather.data.current.temp_c}",
    "llm_response": "${steps.generate.text}"
  }
}
```

### Variable Namespaces

| Namespace | Description | Example |
|-----------|-------------|---------|
| `${input.*}` | Workflow input data | `${input.city}`, `${input.lat}` |
| `${steps.<id>.*}` | Previous step output | `${steps.fetch_weather.data}` |
| `${steps.<id>.text}` | LLM response text | `${steps.generate.text}` |
| `${steps.<id>.data}` | API response data | `${steps.api_call.data.results[0]}` |
| `${metadata}` | Execution metadata | `${metadata.job_id}` |

### Advanced Variable Usage

**Array Access**:
```json
"${steps.fetch_places.data.results[0].name}"
```

**Nested Objects**:
```json
"${steps.weather.data.current.condition.text}"
```

**Multiple Variables**:
```json
{
  "template": "${input.city} has ${steps.count.total} results at ${steps.weather.data.current.temp_c}°C"
}
```

---

## Error Handling

### Error Modes

Each step can specify how to handle errors:

| Mode | Behavior | Use Case |
|------|----------|----------|
| `fail` (default) | Stop workflow immediately, mark as failed | Critical steps that must succeed |
| `continue` | Log error, continue to next step | Optional enhancements, non-critical data |

### Example

```json
{
  "steps": [
    {
      "id": "critical_data",
      "type": "external_api",
      "error_mode": "fail",
      "config": { /* must succeed */ }
    },
    {
      "id": "optional_enhancement",
      "type": "external_api",
      "error_mode": "continue",
      "config": { /* can fail safely */ }
    }
  ]
}
```

### Error Context

When workflows fail, comprehensive error context is provided:

```json
{
  "error": {
    "type": "TimeoutError",
    "category": "EXTERNAL_ERROR",
    "message": "WeatherAPI request timed out",
    "retryable": true,
    "retry_after": 30,
    "step_id": "fetch_weather",
    "details": {
      "service": "weatherapi",
      "operation": "current",
      "suggestions": [
        "Retry the request after 30 seconds",
        "Check WeatherAPI service status at status.weatherapi.com"
      ]
    }
  }
}
```

---

## Best Practices

### 1. Always Validate Before Deploying

```bash
# Validate workflow structure
python -m cli validate workflows/definitions/my_workflow.json

# Check for:
# - Schema compliance
# - Missing prompt files
# - Invalid service references
# - Variable reference errors
```

### 2. Preview Execution with Dry-Run

```bash
# Preview with test data
python -m cli dry-run workflows/definitions/my_workflow.json \
  --input test_input.json

# Review:
# - Step execution order
# - Resource requirements
# - Cost estimates
# - Variable flow
```

### 3. Use Descriptive Step IDs

```json
// ✅ GOOD - Clear, descriptive IDs
{
  "steps": [
    {"id": "fetch_weather_data", "type": "external_api"},
    {"id": "generate_contacts_list", "type": "llm"},
    {"id": "format_final_output", "type": "transform"}
  ]
}

// ❌ BAD - Generic, unclear IDs
{
  "steps": [
    {"id": "step1", "type": "external_api"},
    {"id": "api_call", "type": "llm"},
    {"id": "transform", "type": "transform"}
  ]
}
```

### 4. Set Appropriate Error Modes

```json
{
  "steps": [
    // Critical: User authentication
    {
      "id": "verify_user",
      "error_mode": "fail"
    },
    // Optional: Weather enhancement
    {
      "id": "fetch_weather",
      "error_mode": "continue"
    }
  ]
}
```

### 5. Use Caching for External APIs

```json
{
  "id": "fetch_places",
  "type": "external_api",
  "config": {
    "service": "google_places",
    "cache_ttl": 3600  // Cache for 1 hour
  }
}
```

**Benefits**:
- 70-90% cost reduction on repeated requests
- Faster response times
- Reduced API quota usage

### 6. Optimize LLM Token Usage

```json
{
  "id": "generate_summary",
  "type": "llm",
  "config": {
    // Use cheaper model for simple tasks
    "model": "anthropic/claude-3-haiku",  // $0.25/1M vs $3/1M for Sonnet

    // Limit output tokens
    "max_tokens": 500,  // Instead of 4000 for summaries

    // Lower temperature for factual content
    "temperature": 0.3  // 0.0-0.5 for facts, 0.7-1.0 for creativity
  }
}
```

---

## Troubleshooting

### Common Issues

#### Validation Errors

**Problem**: `Unknown external service 'myservice'`
**Solution**:
1. Check service is registered in `app/workflows/services/__init__.py`
2. Import service in `SERVICES` dictionary
3. Verify service name matches exactly (case-sensitive)

**Problem**: `Prompt template not found: path/to/prompt.md`
**Solution**:
1. Verify file exists at `workflows/prompts/path/to/prompt.md`
2. Check path is relative to prompts directory
3. Ensure file extension is `.md`

**Problem**: `Unknown transform operation 'operation'`
**Solution**:
1. Check `TRANSFORMATION_REGISTRY` in `app/workflows/transformations.py`
2. Verify operation name spelling and case
3. Ensure operation is imported and registered

#### Dry-Run Issues

**Problem**: `WorkflowStep object has no attribute 'field'`
**Solution**:
1. Schema mismatch - update CLI code or workflow JSON
2. Check field names match Pydantic schema in `app/workflows/schema.py`
3. Verify step type supports the field

**Problem**: `Cost calculation failed for model 'model-name'`
**Solution**:
1. Model not in `MODEL_COSTS` dictionary
2. Add custom pricing to `app/services/cost_calculator.py`
3. Check model name matches OpenRouter exactly

#### Diagram Generation Issues

**Problem**: `OPENROUTER_API_KEY not set`
**Solution**:
1. Set `OPENROUTER_API_KEY` in `.env.local`
2. Verify API key is valid
3. Check environment variable is loaded

**Problem**: `Diagram generation timeout`
**Solution**:
1. Simplify workflow (reduce number of steps)
2. Increase timeout in CLI code
3. Retry with better network connection

---

## Related Documentation

### Core Documentation

- **[README.md](README.md)** - Main project documentation, installation, deployment
- **[API_GUIDE.md](API_GUIDE.md)** - Complete API reference, webhooks, authentication
- **[WORKFLOW_SCHEMA.md](WORKFLOW_SCHEMA.md)** - Detailed workflow JSON schema
- **[TESTING_GUIDE.md](TESTING_GUIDE.md)** - Testing strategies, test suite
- **[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)** - Production deployment instructions

### Workflow Resources

- **[workflows/definitions/](workflows/definitions/)** - Example workflow files
- **[workflows/prompts/](workflows/prompts/)** - Prompt templates
- **[cli/README.md](cli/README.md)** - Original CLI documentation

### Code References

- **[app/workflows/schema.py](app/workflows/schema.py)** - Pydantic workflow schema
- **[app/workflows/transformations.py](app/workflows/transformations.py)** - Transformation operations
- **[app/workflows/services/](app/workflows/services/)** - External service executors
- **[app/services/cost_calculator.py](app/services/cost_calculator.py)** - Token cost calculations

---

## Development Workflow

Recommended workflow for creating and deploying new workflows:

### 1. Create Workflow

Create a new JSON file in `workflows/definitions/`:

```bash
touch workflows/definitions/my_workflow.json
```

Edit with your preferred editor or use the interactive editor (future feature).

### 2. Validate Structure

```bash
python -m cli validate workflows/definitions/my_workflow.json
```

Fix any errors reported by the validator.

### 3. Preview Execution

```bash
# Create test input
echo '{"key": "value"}' > test_input.json

# Run dry-run
python -m cli dry-run workflows/definitions/my_workflow.json \
  --input test_input.json
```

Review execution plan, variable flow, and cost estimates.

### 4. Generate Documentation

```bash
python -m cli diagram workflows/definitions/my_workflow.json
```

View diagram at https://mermaid.live/ for workflow visualization.

### 5. Test with Real API

Start the LLM Processing Server and submit a test workflow:

```bash
# In separate terminal: Start server
docker-compose up

# Submit workflow
curl -X POST http://localhost:8000/api/v1/workflow \
  -H "Content-Type: application/json" \
  -H "X-API-Secret: your-secret" \
  -d @test_input.json
```

### 6. Monitor Execution

Check job status and results:

```bash
# Get job status
curl http://localhost:8000/api/v1/jobs/<job-id> \
  -H "X-API-Secret: your-secret"

# View Flower dashboard
open http://localhost:5555
```

---

## Support

For issues or questions:

1. **Check Documentation**: Review this guide and related docs
2. **Examine Examples**: See `workflows/definitions/` for working examples
3. **Review Schema**: Check `app/workflows/schema.py` for field definitions
4. **GitHub Issues**: [Report issues](https://github.com/your-org/llm-processing-server/issues)

---

**Version**: 1.0.0
**Last Updated**: 2025-01-06
**Part of**: [LLM Processing Server](README.md)
