# AI Prompts Documentation

> Comprehensive documentation of all AI prompts and configurations used in the Plane application

## Table of Contents

1. [AI Configuration & Setup](#1-ai-configuration--setup)
2. [Issue Description Generation](#2-issue-description-generation)
3. [General AI Assistant](#3-general-ai-assistant)
4. [Text Editing with Tone Control](#4-text-editing-with-tone-control)
5. [API System Prompts](#5-api-system-prompts)

---

## 1. AI Configuration & Setup

### 1.1 Supported LLM Providers

**Description:** Plane supports multiple LLM providers that can be configured through environment variables or admin interface. Each provider has its own set of models with different capabilities and pricing.

**Location:** `apps/api/plane/utils/instance_config_variables/core.py:89-135`

**Configuration Variables:**

```python
llm_config_variables = [
    {
        "key": "LLM_API_KEY",
        "value": os.environ.get("LLM_API_KEY"),
        "category": "AI",
        "is_encrypted": True,
    },
    {
        "key": "LLM_PROVIDER",
        "value": os.environ.get("LLM_PROVIDER", "openai"),
        "category": "AI",
        "is_encrypted": False,
    },
    {
        "key": "LLM_MODEL",
        "value": os.environ.get("LLM_MODEL", "gpt-4o-mini"),
        "category": "AI",
        "is_encrypted": False,
    },
    {
        "key": "GPT_ENGINE",  # Deprecated, use LLM_MODEL
        "value": os.environ.get("GPT_ENGINE", "gpt-3.5-turbo"),
        "category": "AI",
        "is_encrypted": False,
    },
]
```

### 1.2 OpenAI Provider Configuration

**Description:** OpenAI is the default LLM provider. Supports multiple models including GPT-4o, GPT-3.5-turbo, and O1 series.

**Location:** `apps/api/plane/utils/instance_config_variables/core.py:15-45`

**Default Model:** `gpt-4o-mini`

**Available Models:**

```python
openai_models = [
    {
        "key": "gpt-3.5-turbo",
        "name": "GPT-3.5 Turbo",
    },
    {
        "key": "gpt-4o-mini",
        "name": "GPT-4o Mini",
    },
    {
        "key": "gpt-4o",
        "name": "GPT-4o",
    },
    {
        "key": "o1-mini",
        "name": "O1 Mini",
    },
    {
        "key": "o1-preview",
        "name": "O1 Preview",
    },
]
```

### 1.3 Anthropic Claude Provider Configuration

**Description:** Anthropic's Claude models offer alternative AI capabilities with different strengths in reasoning and safety.

**Location:** `apps/api/plane/utils/instance_config_variables/core.py:47-87`

**Default Model:** `claude-3-sonnet-20240229`

**Available Models:**

```python
anthropic_models = [
    {
        "key": "claude-3-5-sonnet-20240620",
        "name": "Claude 3.5 Sonnet",
    },
    {
        "key": "claude-3-haiku-20240307",
        "name": "Claude 3 Haiku",
    },
    {
        "key": "claude-3-opus-20240229",
        "name": "Claude 3 Opus",
    },
    {
        "key": "claude-3-sonnet-20240229",
        "name": "Claude 3 Sonnet",
    },
    {
        "key": "claude-2.1",
        "name": "Claude 2.1",
    },
    {
        "key": "claude-2",
        "name": "Claude 2",
    },
    {
        "key": "claude-instant-1.2",
        "name": "Claude Instant 1.2",
    },
    {
        "key": "claude-instant-1",
        "name": "Claude Instant 1",
    },
]
```

### 1.4 Google Gemini Provider Configuration

**Description:** Google's Gemini models provide multimodal capabilities and integration with Google's AI ecosystem.

**Location:** `apps/api/plane/utils/instance_config_variables/core.py:137-162`

**Default Model:** `gemini-pro`

**Available Models:**

```python
gemini_models = [
    {
        "key": "gemini-pro",
        "name": "Gemini Pro",
    },
    {
        "key": "gemini-1.5-pro-latest",
        "name": "Gemini 1.5 Pro",
    },
    {
        "key": "gemini-pro-vision",
        "name": "Gemini Pro Vision",
    },
]
```

---

