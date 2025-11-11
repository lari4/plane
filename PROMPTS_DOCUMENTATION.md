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

## 4. Text Editing with Tone Control

### 4.1 "Ask Pi" Editor AI Menu

**Description:** An AI-powered text editor feature called "Ask Pi" that allows users to perform various operations on selected text with tone control. Users can adjust the formality level of AI responses from casual to professional.

**Location:** `apps/web/ce/components/pages/editor/ai/menu.tsx`

**Use Cases:**
- Text transformation with specific tone
- Content refinement (casual or professional)
- Custom text operations via AI
- Context-aware text editing

**Available AI Tasks:**
```typescript
// From packages/constants/src/ai.ts and apps/web/ce/constants/ai.ts
export enum AI_EDITOR_TASKS {
  ASK_ANYTHING = "ASK_ANYTHING",
}

export const LOADING_TEXTS = {
  [AI_EDITOR_TASKS.ASK_ANYTHING]: "Pi is generating response",
};
```

**Tone Control Options:**

The system uses two score parameters to control tone:
- `casual_score`: 0-10 (0 = formal, 10 = casual)
- `formal_score`: 0-10 (0 = casual, 10 = formal)

**Three Tone Presets:**

```typescript
1. Default (Balanced)
   - casual_score: 5
   - formal_score: 5
   - No icon

2. Professional 💼
   - casual_score: 0
   - formal_score: 10
   - Icon: Briefcase

3. Casual 😃
   - casual_score: 10
   - formal_score: 0
   - Icon: Smile
```

**API Endpoint:** `POST /api/workspaces/{workspaceSlug}/rephrase-grammar/`

**Request Payload Type:**
```typescript
export type TTaskPayload = {
  casual_score?: number;    // Optional: 0-10 (0=formal, 10=casual)
  formal_score?: number;    // Optional: 0-10 (0=casual, 10=formal)
  task: AI_EDITOR_TASKS;    // Required: ASK_ANYTHING
  text_input: string;       // Required: The text to process
};
```

**User Interaction Flow:**

1. User selects text in the editor
2. User clicks "Ask Pi" button or uses keyboard shortcut
3. Menu appears with tone options (Default, Professional 💼, Casual 😃)
4. User selects a tone
5. Input field appears: "Tell Pi what to do..."
6. User types their instruction
7. AI processes with selected tone
8. Response appears in the editor

**Prompt Structure:**

```typescript
// Example 1: Professional tone
{
  task: "ASK_ANYTHING",
  text_input: "hey can u make this sound better",
  casual_score: 0,
  formal_score: 10
}

// Example 2: Casual tone
{
  task: "ASK_ANYTHING",
  text_input: "Transform this technical documentation into a friendly blog post",
  casual_score: 10,
  formal_score: 0
}

// Example 3: Balanced (default)
{
  task: "ASK_ANYTHING",
  text_input: "Summarize this paragraph",
  casual_score: 5,
  formal_score: 5
}
```

**Code Implementation:**

```typescript
// From apps/web/ce/components/pages/editor/ai/menu.tsx
const handleAskPi = (tone?: "professional" | "casual") => {
  let casual_score = 5;
  let formal_score = 5;

  if (tone === "professional") {
    casual_score = 0;
    formal_score = 10;
  } else if (tone === "casual") {
    casual_score = 10;
    formal_score = 0;
  }

  onAskPi(casual_score, formal_score);
};

// From apps/web/ce/components/pages/editor/ai/ask-pi-menu.tsx
const handleSubmit = async () => {
  if (!query || !workspaceSlug) return;

  setIsGenerating(true);

  try {
    const response = await aiService.performEditorTask(
      workspaceSlug.toString(),
      {
        task: AI_EDITOR_TASKS.ASK_ANYTHING,
        text_input: query,
        casual_score: casualScore,
        formal_score: formalScore,
      }
    );

    // Insert response into editor
    onResponse(response.response_html);
  } catch (error) {
    // Error handling
  } finally {
    setIsGenerating(false);
  }
};
```

**Service Layer:**

```typescript
// From packages/services/src/ai/ai.service.ts
export class AIService extends APIService {
  async rephraseGrammar(
    workspaceSlug: string,
    data: TTaskPayload
  ): Promise<any> {
    return this.post(
      `/api/workspaces/${workspaceSlug}/rephrase-grammar/`,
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
  async performEditorTask(
    workspaceSlug: string,
    data: TTaskPayload
  ): Promise<any> {
    return this.post(
      `/api/workspaces/${workspaceSlug}/rephrase-grammar/`,
      data
    )
    .then((response) => response?.data)
    .catch((error) => {
      throw error?.response?.data;
    });
  }
}
```

**Example Usage Scenarios:**

**Scenario 1: Make Text More Professional**
```
Selected Text: "hey this feature is pretty cool tbh"
User Action: Select Professional tone (💼)
User Query: "Make this sound more professional"

Request to API:
{
  task: "ASK_ANYTHING",
  text_input: "Make this sound more professional\nhey this feature is pretty cool tbh",
  casual_score: 0,
  formal_score: 10
}

Possible AI Response:
"This feature demonstrates impressive capabilities and functionality."
```

**Scenario 2: Make Text More Casual**
```
Selected Text: "The implementation of this functionality requires..."
User Action: Select Casual tone (😃)
User Query: "Make this friendlier"

Request to API:
{
  task: "ASK_ANYTHING",
  text_input: "Make this friendlier\nThe implementation of this functionality requires...",
  casual_score: 10,
  formal_score: 0
}

Possible AI Response:
"So, to get this feature working, you'll need to..."
```

**UI Elements:**

```typescript
// Placeholder text
placeholder = "Tell Pi what to do..."

// Loading message
loadingText = "Pi is generating response"

// Menu items
- "Ask Pi" (Default tone)
- "Ask Pi" + 💼 (Professional)
- "Ask Pi" + 😃 (Casual)
```

**Features:**
- Three tone presets for different contexts
- Context-aware (uses selected text)
- Inline editor integration
- Real-time response insertion
- Clear visual indicators (icons) for tone selection

**Rate Limiting:** Subject to the same 50 requests per month per user limit as other AI features.

---

## 5. API System Prompts

### 5.1 Backend API Endpoints

**Description:** The backend provides two main API endpoints for AI functionality - one at project level and one at workspace level. Both endpoints process prompts in the same way but differ in scope.

**Locations:**
- Endpoint Views: `apps/api/plane/app/views/external/base.py`
- URL Configuration: `apps/api/plane/app/urls/external.py`

**Available Endpoints:**

```python
# Project-level AI Assistant
POST /api/workspaces/<slug>/projects/<project_id>/ai-assistant/

# Workspace-level AI Assistant
POST /api/workspaces/<slug>/ai-assistant/

# Editor-specific AI (tone control)
POST /api/workspaces/<slug>/rephrase-grammar/
```

**Endpoint Classes:**

```python
# From apps/api/plane/app/views/external/base.py

class GPTIntegrationEndpoint(BaseAPIView):
    """
    Project-level GPT integration
    Requires: ADMIN or MEMBER role at project level
    """
    permission_classes = [
        ProjectBasePermission,
    ]

    def post(self, request, slug, project_id):
        # Processes AI requests for a specific project
        pass


class WorkspaceGPTIntegrationEndpoint(BaseAPIView):
    """
    Workspace-level GPT integration
    Requires: ADMIN or MEMBER role at workspace level
    """
    permission_classes = [
        WorkspaceBasePermission,
    ]

    def post(self, request, slug):
        # Processes AI requests for entire workspace
        pass
```

### 5.2 Prompt Processing Logic

**Description:** The backend concatenates the task and prompt parameters before sending to the LLM. This is the core prompt construction logic.

**Location:** `apps/api/plane/app/views/external/base.py`

**Prompt Construction:**

```python
def get_llm_response(task: str, prompt: str, api_key: str, model: str, provider: str):
    """
    Helper function to get LLM completion response

    Args:
        task: The instruction/task for the AI
        prompt: The content to process (can be empty string)
        api_key: LLM provider API key
        model: Model name (e.g., "gpt-4o-mini")
        provider: Provider name ("openai", "anthropic", "gemini")

    Returns:
        Response from the LLM
    """

    # CRITICAL: This is how the final prompt is constructed
    final_text = task + "\n" + prompt

    # Creates message in standard chat format
    messages = [
        {
            "role": "user",
            "content": final_text
        }
    ]

    # Send to configured LLM provider
    # (OpenAI, Anthropic, or Gemini)
    response = send_to_llm_provider(messages, api_key, model, provider)

    return response
```

**Key Points:**
- Task and prompt are always concatenated with a newline character
- Format: `"{task}\n{prompt}"`
- Both empty strings and content are handled
- No system prompts are added by the application
- The LLM provider's default behavior is relied upon

**Example Transformations:**

```python
# Example 1: Issue description generation
task = "Generate a proper description for this work item."
prompt = "Add dark mode support"

final_prompt = "Generate a proper description for this work item.\nAdd dark mode support"

# Example 2: General AI assistant with content
task = "Summarize this in bullet points"
prompt = "Long article text here..."

final_prompt = "Summarize this in bullet points\nLong article text here..."

# Example 3: General AI assistant without content
task = "What are best practices for API design?"
prompt = ""

final_prompt = "What are best practices for API design?\n"
```

### 5.3 Request/Response Flow

**Description:** Complete flow from frontend to backend to LLM and back.

**Request Flow:**

```
┌─────────────┐
│   Frontend  │
│   Component │
└──────┬──────┘
       │
       │ HTTP POST { task, prompt }
       │
       ▼
┌─────────────────────────────────┐
│   API Endpoint                  │
│   - GPTIntegrationEndpoint      │
│   - WorkspaceGPTIntegration     │
└──────┬──────────────────────────┘
       │
       │ Validate permissions
       │ Extract parameters
       │
       ▼
┌─────────────────────────────────┐
│   Prompt Construction           │
│   final_text = task + "\n" +    │
│                prompt            │
└──────┬──────────────────────────┘
       │
       │ Send to LLM Provider
       │
       ▼
┌─────────────────────────────────┐
│   LLM Provider                  │
│   - OpenAI                      │
│   - Anthropic                   │
│   - Google Gemini               │
└──────┬──────────────────────────┘
       │
       │ AI Response (text)
       │
       ▼
┌─────────────────────────────────┐
│   Response Formatting           │
│   - Convert to HTML             │
│   - Add metadata                │
│   - Count requests              │
└──────┬──────────────────────────┘
       │
       │ HTTP Response
       │
       ▼
┌─────────────┐
│   Frontend  │
│   Display   │
└─────────────┘
```

**Response Format:**

```typescript
interface IGptResponse {
  response: string;          // Plain text response from LLM
  response_html: string;     // HTML formatted (newlines → <br/>)
  count: number;             // User's total AI request count
  project_detail: {          // Project metadata (if applicable)
    id: string;
    name: string;
    // ...
  };
  workspace_detail: {        // Workspace metadata
    id: string;
    name: string;
    // ...
  };
}
```

### 5.4 Admin Configuration Interface

**Description:** Admin panel for configuring AI settings across all workspaces.

**Location:** `apps/admin/app/(all)/(dashboard)/ai/`

**Configuration Form:**

```typescript
// From apps/admin/app/(all)/(dashboard)/ai/form.tsx

interface IFormData {
  LLM_MODEL: string;      // Model name
  LLM_API_KEY: string;    // API key (encrypted)
}

// Form fields:
1. LLM_MODEL
   - Type: Text input
   - Placeholder: "gpt-4o-mini"
   - Description: "Choose an OpenAI engine"
   - Help Link: https://platform.openai.com/docs/models/overview

2. LLM_API_KEY
   - Type: Password input
   - Placeholder: "sk-asddassdfasdefqsdfasd23das3dasdcasd"
   - Description: Link to https://platform.openai.com/api-keys
   - Encrypted: true
```

**Admin Page Content:**

```typescript
// From apps/admin/app/(all)/(dashboard)/ai/page.tsx

Title: "AI features for all your workspaces"

Description:
"Configure your AI API credentials so Plane AI features are
turned on for all your workspaces."

Features:
- Centralized configuration for all workspaces
- Encrypted API key storage
- Support for multiple LLM providers
- Model selection
```

### 5.5 Type Definitions

**Backend Types:**
```python
# From apps/api/plane/utils/instance_config_variables/core.py

llm_config_variables = [
    {
        "key": "LLM_API_KEY",
        "value": str,
        "category": "AI",
        "is_encrypted": True,
    },
    {
        "key": "LLM_PROVIDER",
        "value": str,  # "openai" | "anthropic" | "gemini"
        "category": "AI",
        "is_encrypted": False,
    },
    {
        "key": "LLM_MODEL",
        "value": str,  # Model name based on provider
        "category": "AI",
        "is_encrypted": False,
    },
]
```

**Frontend Types:**
```typescript
// From packages/types/src/instance/ai.ts
export type TInstanceAIConfigurationKeys = "LLM_API_KEY" | "LLM_MODEL";

// From packages/types/src/ai.ts
export interface IGptResponse {
  response: string;
  response_html: string;
  count: number;
  project_detail: IProjectLite;
  workspace_detail: IWorkspaceLite;
}

// From packages/constants/src/ai.ts
export enum AI_EDITOR_TASKS {
  ASK_ANYTHING = "ASK_ANYTHING",
}

// From packages/services/src/ai/ai.service.ts
export type TTaskPayload = {
  casual_score?: number;
  formal_score?: number;
  task: AI_EDITOR_TASKS;
  text_input: string;
};
```

### 5.6 Rate Limiting & Security

**Rate Limiting:**
- **Limit:** 50 requests per month per user
- **Scope:** Per user across all workspaces
- **HTTP Status:** 429 (Too Many Requests)
- **Error Message:** "You have exceeded the maximum number of requests."

**Security & Privacy:**
- API keys are encrypted in database (`is_encrypted: True`)
- User consent notice before using AI features
- Permission checks (ADMIN or MEMBER role required)
- Content is sent to third-party AI providers (disclosed to users)

**Permissions:**
```python
# Project-level endpoint
permission_classes = [ProjectBasePermission]
# Required: User must be ADMIN or MEMBER of the project

# Workspace-level endpoint
permission_classes = [WorkspaceBasePermission]
# Required: User must be ADMIN or MEMBER of the workspace
```

**Environment Variables:**
```bash
# Core AI configuration
LLM_PROVIDER=openai          # or "anthropic", "gemini"
LLM_MODEL=gpt-4o-mini        # Model name
LLM_API_KEY=sk-xxxxx         # API key (encrypted)

# Deprecated (use LLM_MODEL instead)
GPT_ENGINE=gpt-3.5-turbo
OPENAI_API_KEY=sk-xxxxx
OPENAI_API_BASE=https://api.openai.com/v1
```

---

## Summary

This Plane application implements a flexible AI system with the following characteristics:

**Architecture:**
- Multi-provider support (OpenAI, Anthropic, Google Gemini)
- Simple prompt construction (task + prompt)
- No complex system prompts or chains
- Direct LLM API integration

**Features:**
1. Auto-generate issue descriptions
2. General AI assistant for any content
3. Text editing with tone control (casual/professional)

**Prompt Pattern:**
All prompts follow the same basic pattern:
```
{task instruction}
{content to process}
```

**Rate Limits:**
- 50 requests per user per month
- Enforced at API level
- Clear error messages

**Configuration:**
- Centralized admin panel
- Per-instance settings
- Encrypted API keys
- Multiple model options per provider

