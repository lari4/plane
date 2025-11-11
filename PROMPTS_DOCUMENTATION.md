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

## 2. Issue Description Generation

### 2.1 Auto-Generate Issue Description ("I'm feeling lucky" button)

**Description:** When creating or editing an issue, users can click the "I'm feeling lucky" button to automatically generate a detailed description based on the issue title. The AI receives the issue name as input and creates a comprehensive, properly formatted description.

**Location:** `apps/web/core/components/issues/issue-modal/components/description-editor.tsx:119-122`

**Use Case:** Helps users quickly create detailed issue descriptions without manually typing everything, saving time and ensuring consistency.

**User Interaction:**
1. User enters an issue title (e.g., "Add dark mode support")
2. User clicks "I'm feeling lucky" button
3. AI generates description and inserts it into the description editor

**API Endpoint:** `POST /api/workspaces/{workspaceSlug}/ai-assistant/`

**Request Payload:**
```typescript
{
  prompt: string,  // The issue title/name
  task: string     // The instruction for the AI
}
```

**Actual Prompt Template:**

```typescript
// Task instruction (sent as 'task' parameter)
const task = "Generate a proper description for this work item.";

// Content to process (sent as 'prompt' parameter)
const prompt = issueName;  // e.g., "Add dark mode support"

// Final prompt sent to LLM (concatenated on backend):
// "Generate a proper description for this work item.\n{issueName}"
```

**Example Full Prompt:**
```
Generate a proper description for this work item.
Add dark mode support
```

**Response Format:**
```typescript
{
  response: string,          // Plain text response
  response_html: string,     // HTML formatted with <br/> for newlines
  count: number,             // Number of AI requests made by user
  project_detail: object,    // Project metadata
  workspace_detail: object   // Workspace metadata
}
```

**Code Implementation:**
```typescript
// From apps/web/core/components/issues/issue-modal/components/description-editor.tsx
const handleAutoGenerateDescription = async () => {
  if (!workspaceSlug || !issueName) return;

  setIsFetchingDescription(true);

  await aiService
    .createGptTask(workspaceSlug.toString(), {
      prompt: issueName,
      task: "Generate a proper description for this work item.",
    })
    .then((res) => {
      if (res.response === "") {
        throw new Error("No response from AI");
      }

      onChange(res.response_html);
    })
    .catch((err) => {
      const error = err?.data?.error;
      setToast({
        type: TOAST_TYPE.ERROR,
        title: "Error!",
        message: error || "Please try again later.",
      });
    })
    .finally(() => setIsFetchingDescription(false));
};
```

**Rate Limiting:** Subject to the 50 requests per month per user limit.

**Error Handling:**
- Empty response: Shows error toast "No response from AI"
- API errors: Displays error message from backend
- Network errors: Shows "Please try again later"

---

## 3. General AI Assistant

### 3.1 GPT Assistant Popover (Generic AI for Any Content)

**Description:** A versatile AI assistant modal that can be triggered from various parts of the application. Users can ask the AI to perform any task on selected content or ask general questions. This is the most flexible AI feature in the application.

**Location:** `apps/web/core/components/core/modals/gpt-assistant-popover.tsx`

**Use Cases:**
- Analyze any text content
- Generate suggestions or improvements
- Answer questions about content
- Perform custom transformations
- General Q&A without specific context

**User Interaction:**
1. User selects content or opens AI assistant without content
2. Modal appears with appropriate placeholder text
3. User types their instruction/question
4. AI processes the request and returns response

**API Endpoint:** `POST /api/workspaces/{workspaceSlug}/ai-assistant/`

**Placeholders (Context-Aware):**
```typescript
// When content is selected/provided:
placeholder = "Tell AI what action to perform on this content..."

// When no content is available:
placeholder = "Ask AI anything..."
```

**Request Payload:**
```typescript
{
  task: string,    // User's instruction/question
  prompt: string   // Optional: content to process (empty string if no content)
}
```

**Prompt Structure:**

```typescript
// User provides both task and content
{
  task: "Summarize this in bullet points",
  prompt: "Long article text here..."
}
// Final prompt to LLM: "Summarize this in bullet points\nLong article text here..."

// User asks general question without content
{
  task: "What are the best practices for API design?",
  prompt: ""
}
// Final prompt to LLM: "What are the best practices for API design?\n"
```

**Example Usage Scenarios:**

**Scenario 1: Content Analysis**
```
User Input (task): "Find potential security issues in this code"
Content (prompt): "function authenticate(user, pass) { eval(user + pass); }"

Full Prompt to LLM:
Find potential security issues in this code
function authenticate(user, pass) { eval(user + pass); }
```

**Scenario 2: General Question**
```
User Input (task): "How do I implement rate limiting in Node.js?"
Content (prompt): ""

Full Prompt to LLM:
How do I implement rate limiting in Node.js?

```

**Code Implementation:**
```typescript
// From apps/web/core/components/core/modals/gpt-assistant-popover.tsx
const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();

  if (!workspaceSlug || !prompt) return;

  setInvalidResponse(false);
  setIsSubmitting(true);

  aiService
    .createGptTask(workspaceSlug.toString(), {
      prompt: content || "",  // Selected content or empty
      task: prompt,           // User's instruction
    })
    .then((res) => {
      setResponse(res.response_html);
    })
    .catch((error) => {
      if (error.status === 429) {
        // Rate limit exceeded
        setToast({
          type: TOAST_TYPE.ERROR,
          title: "Error!",
          message: "You have exceeded the maximum number of requests.",
        });
      } else {
        setInvalidResponse(true);
      }
    })
    .finally(() => setIsSubmitting(false));
};
```

**Rate Limiting:**
- Maximum: 50 requests per month per user
- HTTP Status 429: "You have exceeded the maximum number of requests"

**Response Display:**
- Results shown in modal
- HTML formatted response
- User can copy response or close modal

**Privacy Notice:**
```typescript
// Shown in the UI
"This feature uses external APIs. By using this, you agree to share
content with third-party AI service provider."
```

**Service Layer:**
```typescript
// From packages/services/src/ai/ai.service.ts
export class AIService extends APIService {
  async prompt(
    workspaceSlug: string,
    data: { prompt: string; task: string }
  ): Promise<any> {
    return this.post(
      `/api/workspaces/${workspaceSlug}/ai-assistant/`,
      data
    )
    .then((response) => response?.data)
    .catch((error) => {
      throw error?.response;
    });
  }
}

// From apps/web/core/services/ai.service.ts
export class AIService extends APIService {
  async createGptTask(
    workspaceSlug: string,
    data: { prompt: string; task: string }
  ): Promise<any> {
    return this.post(
      `/api/workspaces/${workspaceSlug}/ai-assistant/`,
      data
    )
    .then((response) => response?.data)
    .catch((error) => {
      throw error?.response?.data;
    });
  }
}
```

**Features:**
- Works with or without selected content
- Generic enough for any use case
- Rate limited to prevent abuse
- Clear error messages for users
- Privacy-conscious with explicit user consent notice

---

