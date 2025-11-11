# Agent Pipelines Documentation

> Comprehensive documentation of all AI agent workflows, pipelines, and data flows in the Plane application

## Table of Contents

1. [Overview](#overview)
2. [Pipeline 1: Issue Description Generation](#pipeline-1-issue-description-generation)
3. [Pipeline 2: General AI Assistant](#pipeline-2-general-ai-assistant)
4. [Pipeline 3: Text Editor AI with Tone Control](#pipeline-3-text-editor-ai-with-tone-control)
5. [Complete System Architecture](#complete-system-architecture)

---

## Overview

The Plane application implements three main AI pipelines, each designed for specific use cases. All pipelines follow a similar architecture but differ in:
- Input data structure
- API endpoints used
- Response handling
- User interface integration

**Common Pipeline Architecture:**
```
User Input → Frontend Component → Service Layer → API Endpoint →
Prompt Construction → LLM Provider → Response Processing →
Frontend Display
```

**Shared Components:**
- All pipelines use the same backend prompt construction logic
- All pipelines support multiple LLM providers (OpenAI, Anthropic, Gemini)
- All pipelines share the same rate limiting (50 requests/month/user)
- All pipelines use similar response formatting

---

## Pipeline 1: Issue Description Generation

### Purpose
Automatically generate detailed issue descriptions based on issue titles using the "I'm feeling lucky" button.

### Use Case
When creating or editing an issue, users can click "I'm feeling lucky" to have AI generate a comprehensive description from just the issue title.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERACTION                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. User enters issue title
                                │    Example: "Add dark mode support"
                                │
                                │ 2. User clicks "I'm feeling lucky" button
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND COMPONENT                            │
│  File: apps/web/core/components/issues/issue-modal/             │
│        components/description-editor.tsx                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ Data Prepared:
                                │ {
                                │   prompt: "Add dark mode support",
                                │   task: "Generate a proper description
                                │          for this work item."
                                │ }
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER                               │
│  File: apps/web/core/services/ai.service.ts                     │
│  Method: createGptTask(workspaceSlug, data)                     │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTP POST Request:
                                │ Endpoint: /api/workspaces/{slug}/
                                │           ai-assistant/
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND API ENDPOINT                          │
│  File: apps/api/plane/app/views/external/base.py                │
│  Class: WorkspaceGPTIntegrationEndpoint                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Validate permissions
                                │    (ADMIN or MEMBER role)
                                │
                                │ 2. Extract parameters:
                                │    task = request.data['task']
                                │    prompt = request.data['prompt']
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   PROMPT CONSTRUCTION                            │
│  Function: get_llm_response()                                   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ final_text = task + "\n" + prompt
                                │
                                │ Result:
                                │ "Generate a proper description for
                                │  this work item.
                                │  Add dark mode support"
                                │
                                │ Message Format:
                                │ [{
                                │   "role": "user",
                                │   "content": final_text
                                │ }]
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LLM PROVIDER                                │
│  Provider: OpenAI / Anthropic / Gemini                          │
│  Model: Configured in settings (e.g., gpt-4o-mini)              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ AI generates response:
                                │ "This feature will implement dark mode
                                │  support across the application.
                                │
                                │  Requirements:
                                │  - Add theme toggle in settings
                                │  - Create dark color palette
                                │  - Update all components to support themes
                                │  - Persist user preference..."
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   RESPONSE PROCESSING                            │
│  Backend: apps/api/plane/app/views/external/base.py             │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Convert newlines to <br/> tags
                                │ 2. Count user requests
                                │ 3. Add metadata
                                │
                                │ Response Format:
                                │ {
                                │   "response": "plain text...",
                                │   "response_html": "html with <br/>...",
                                │   "count": 5,
                                │   "project_detail": {...},
                                │   "workspace_detail": {...}
                                │ }
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND DISPLAY                              │
│  Component: description-editor.tsx                               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Receive response_html
                                │ 2. Insert into description editor
                                │ 3. User can edit or save
                                │
                                ▼
                        [Issue Saved with AI-Generated Description]
```

### Data Flow Details

**Step 1: User Input**
- **Location:** Issue creation/edit modal
- **Input:** Issue title (string)
- **Trigger:** Click "I'm feeling lucky" button
- **State:** `isFetchingDescription = true`

**Step 2: Frontend Service Call**
```typescript
// Component: description-editor.tsx:119-122
await aiService.createGptTask(workspaceSlug.toString(), {
  prompt: issueName,  // "Add dark mode support"
  task: "Generate a proper description for this work item."
});
```

**Step 3: API Request**
- **Method:** POST
- **URL:** `/api/workspaces/{workspaceSlug}/ai-assistant/`
- **Headers:** Authorization token
- **Body:**
```json
{
  "prompt": "Add dark mode support",
  "task": "Generate a proper description for this work item."
}
```

**Step 4: Backend Processing**
- **Permission Check:** User must be ADMIN or MEMBER
- **Rate Limit Check:** Count < 50 requests/month
- **Prompt Assembly:**
```python
task = "Generate a proper description for this work item."
prompt = "Add dark mode support"
final_text = task + "\n" + prompt
# Result: "Generate a proper description for this work item.\nAdd dark mode support"
```

**Step 5: LLM API Call**
- **Provider:** As configured (OpenAI, Anthropic, or Gemini)
- **Model:** As configured (e.g., gpt-4o-mini)
- **Messages:**
```json
[
  {
    "role": "user",
    "content": "Generate a proper description for this work item.\nAdd dark mode support"
  }
]
```

**Step 6: Response Processing**
```python
# Backend receives LLM response
llm_response = "This feature will implement...\n\nRequirements:\n- Add theme..."

# Convert to HTML
response_html = llm_response.replace("\n", "<br/>")

# Build response
response = {
    "response": llm_response,
    "response_html": response_html,
    "count": user.ai_request_count,
    "project_detail": project_data,
    "workspace_detail": workspace_data
}
```

**Step 7: Frontend Update**
```typescript
// Component receives response
.then((res) => {
  if (res.response === "") {
    throw new Error("No response from AI");
  }

  // Insert HTML into editor
  onChange(res.response_html);
})
```

### Error Handling

```
┌─────────────────────┐
│   Error Scenarios   │
└─────────────────────┘
         │
         ├─ Empty Response
         │  └─> Toast: "No response from AI"
         │
         ├─ Rate Limit (429)
         │  └─> Toast: "You have exceeded the maximum number of requests"
         │
         ├─ Permission Denied (403)
         │  └─> Toast: Error message from API
         │
         ├─ Network Error
         │  └─> Toast: "Please try again later"
         │
         └─ Invalid API Key
            └─> Toast: Error message from API
```

### Key Files

| Component | File Path | Purpose |
|-----------|-----------|---------|
| UI Component | `apps/web/core/components/issues/issue-modal/components/description-editor.tsx` | Issue description editor with "I'm feeling lucky" button |
| Service | `apps/web/core/services/ai.service.ts` | Frontend service for AI API calls |
| API Endpoint | `apps/api/plane/app/views/external/base.py` | Backend API endpoint handler |
| URL Config | `apps/api/plane/app/urls/external.py` | API route configuration |

### Performance Characteristics

- **Average Response Time:** 2-5 seconds (depends on LLM provider)
- **Rate Limit:** 50 requests per month per user
- **Timeout:** Standard HTTP timeout (30 seconds)
- **Caching:** No caching (each request is unique)

---

## Pipeline 2: General AI Assistant

### Purpose
Provide a versatile AI assistant that can handle any user query or content analysis task through a generic modal interface.

### Use Case
Users can open the AI assistant modal from various places in the application to:
- Ask general questions
- Analyze selected content
- Perform custom transformations
- Get help with any task

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERACTION                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ SCENARIO A: With Content
                                │ 1. User selects text/content
                                │    Example: "function auth() { ... }"
                                │
                                │ 2. Opens AI Assistant modal
                                │    Placeholder: "Tell AI what action to
                                │                 perform on this content..."
                                │
                                │ 3. Enters instruction
                                │    Example: "Find security issues"
                                │
                                │ OR
                                │
                                │ SCENARIO B: Without Content
                                │ 1. Opens AI Assistant modal
                                │    Placeholder: "Ask AI anything..."
                                │
                                │ 2. Enters question
                                │    Example: "How do I implement OAuth?"
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND COMPONENT                            │
│  File: apps/web/core/components/core/modals/                    │
│        gpt-assistant-popover.tsx                                 │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ Data Prepared:
                                │
                                │ SCENARIO A (with content):
                                │ {
                                │   task: "Find security issues",
                                │   prompt: "function auth() { ... }"
                                │ }
                                │
                                │ SCENARIO B (no content):
                                │ {
                                │   task: "How do I implement OAuth?",
                                │   prompt: ""
                                │ }
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER                               │
│  File: apps/web/core/services/ai.service.ts                     │
│  Method: createGptTask(workspaceSlug, data)                     │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTP POST Request:
                                │ Endpoint: /api/workspaces/{slug}/
                                │           ai-assistant/
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND API ENDPOINT                          │
│  File: apps/api/plane/app/views/external/base.py                │
│  Class: WorkspaceGPTIntegrationEndpoint                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Validate permissions
                                │ 2. Check rate limit (50/month)
                                │ 3. Extract parameters
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   PROMPT CONSTRUCTION                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ SCENARIO A Construction:
                                │ final_text =
                                │   "Find security issues\n" +
                                │   "function auth() { ... }"
                                │
                                │ SCENARIO B Construction:
                                │ final_text =
                                │   "How do I implement OAuth?\n"
                                │
                                │ Message Format:
                                │ [{
                                │   "role": "user",
                                │   "content": final_text
                                │ }]
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LLM PROVIDER                                │
│  Provider: OpenAI / Anthropic / Gemini                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ SCENARIO A Response:
                                │ "Security Issues Found:
                                │  1. No input validation
                                │  2. Missing authentication check..."
                                │
                                │ SCENARIO B Response:
                                │ "To implement OAuth, follow these steps:
                                │  1. Register your app with provider
                                │  2. Implement authorization endpoint..."
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   RESPONSE PROCESSING                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Convert to HTML
                                │ 2. Increment request counter
                                │ 3. Add metadata
                                │
                                │ Response:
                                │ {
                                │   "response": "plain text",
                                │   "response_html": "html",
                                │   "count": 12
                                │ }
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND DISPLAY                              │
│  Component: gpt-assistant-popover.tsx                           │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Display response in modal
                                │ 2. User can copy response
                                │ 3. User can close or ask follow-up
                                │
                                ▼
                          [AI Response Displayed]
```

### Data Flow Details

**Step 1: Modal Opening**
```typescript
// State management
const [content, setContent] = useState<string>("");  // Selected content
const [prompt, setPrompt] = useState<string>("");    // User instruction
const [response, setResponse] = useState<string>(""); // AI response

// Dynamic placeholder
const placeholder = content
  ? "Tell AI what action to perform on this content..."
  : "Ask AI anything...";
```

**Step 2: User Input Handling**
```typescript
// User types instruction/question
const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();

  if (!workspaceSlug || !prompt) return;

  setIsSubmitting(true);

  // Prepare request
  const requestData = {
    task: prompt,           // User's instruction
    prompt: content || ""   // Selected content or empty
  };
}
```

**Step 3: Service Call Examples**

**Example A: Content Analysis**
```typescript
await aiService.createGptTask(workspaceSlug, {
  task: "Explain what this code does",
  prompt: "const sum = (a, b) => a + b;"
});

// Backend receives:
// final_text = "Explain what this code does\nconst sum = (a, b) => a + b;"
```

**Example B: General Question**
```typescript
await aiService.createGptTask(workspaceSlug, {
  task: "What is the difference between REST and GraphQL?",
  prompt: ""
});

// Backend receives:
// final_text = "What is the difference between REST and GraphQL?\n"
```

**Step 4: Response Handling**
```typescript
.then((res) => {
  setResponse(res.response_html);
  // Display in modal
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
```

### Branching Logic

```
                    ┌─────────────────┐
                    │  User Opens AI  │
                    │    Assistant    │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
       ┌────────▼────────┐       ┌───────▼────────┐
       │  Has Selected   │       │  No Selected   │
       │     Content     │       │     Content    │
       └────────┬────────┘       └───────┬────────┘
                │                        │
    ┌───────────▼───────────┐  ┌─────────▼──────────┐
    │ Placeholder:          │  │ Placeholder:       │
    │ "Tell AI what action  │  │ "Ask AI anything..." │
    │  to perform..."       │  │                    │
    └───────────┬───────────┘  └─────────┬──────────┘
                │                        │
                │  User enters task      │
                │                        │
    ┌───────────▼───────────┐  ┌─────────▼──────────┐
    │ Request:              │  │ Request:           │
    │ {                     │  │ {                  │
    │   task: "...",        │  │   task: "...",     │
    │   prompt: "content"   │  │   prompt: ""       │
    │ }                     │  │ }                  │
    └───────────┬───────────┘  └─────────┬──────────┘
                │                        │
                └────────────┬───────────┘
                             │
                    ┌────────▼────────┐
                    │  Same Backend   │
                    │   Processing    │
                    └─────────────────┘
```

### Error Handling

```
┌─────────────────────┐
│   Error Scenarios   │
└─────────────────────┘
         │
         ├─ Rate Limit (429)
         │  └─> Toast: "You have exceeded the maximum number of requests"
         │       Modal stays open
         │
         ├─ Invalid Response
         │  └─> setInvalidResponse(true)
         │       Shows error state in modal
         │
         ├─ Network Error
         │  └─> Caught in catch block
         │       Shows generic error
         │
         ├─ Empty Prompt
         │  └─> Early return (validation)
         │       No API call made
         │
         └─ Missing Workspace
            └─> Early return (validation)
                No API call made
```

### Privacy Notice

```
┌─────────────────────────────────────────────────────────────┐
│  Privacy Warning (shown to user before first use)           │
├─────────────────────────────────────────────────────────────┤
│  "This feature uses external APIs. By using this, you       │
│   agree to share content with third-party AI service        │
│   provider."                                                 │
└─────────────────────────────────────────────────────────────┘
```

### Key Files

| Component | File Path | Purpose |
|-----------|-----------|---------|
| UI Component | `apps/web/core/components/core/modals/gpt-assistant-popover.tsx` | AI assistant modal interface |
| Service (Generic) | `packages/services/src/ai/ai.service.ts` | Shared AI service (method: `prompt`) |
| Service (Web) | `apps/web/core/services/ai.service.ts` | Web-specific AI service (method: `createGptTask`) |
| API Endpoint | `apps/api/plane/app/views/external/base.py` | Backend endpoint handler |

### Use Cases & Examples

**Use Case 1: Code Review**
```
Input (task): "Review this code for best practices"
Input (prompt): "function getData() { return fetch('/api/data'); }"

Output: "Code Review:
- Missing error handling
- Should use async/await
- No response validation..."
```

**Use Case 2: Text Improvement**
```
Input (task): "Make this more professional"
Input (prompt): "hey, can u help me with this?"

Output: "Hello, could you please assist me with this matter?"
```

**Use Case 3: General Question**
```
Input (task): "Explain microservices architecture"
Input (prompt): ""

Output: "Microservices architecture is a design pattern where..."
```

### Performance Characteristics

- **Average Response Time:** 2-8 seconds (varies by query complexity)
- **Rate Limit:** 50 requests per month per user
- **Modal State:** Persists during API call
- **Copy Feature:** One-click copy of AI response

---

