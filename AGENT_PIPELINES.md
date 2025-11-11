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

## Pipeline 3: Text Editor AI with Tone Control

### Purpose
Provide AI-powered text editing capabilities within the editor with tone control, allowing users to adjust the formality level of AI responses.

### Use Case
Users working in the text editor can:
- Ask AI to process selected text with specific tone
- Transform text between casual and professional styles
- Perform custom text operations with tone preferences
- Get AI assistance while maintaining desired writing style

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INTERACTION                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. User selects text in editor
                                │    Example: "hey this is cool"
                                │
                                │ 2. Opens "Ask Pi" menu
                                │
                                │ 3. Selects tone:
                                │    - Default (balanced)
                                │    - Professional 💼
                                │    - Casual 😃
                                │
                                │ 4. Enters instruction
                                │    Placeholder: "Tell Pi what to do..."
                                │    Example: "Make this sound better"
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND COMPONENT                            │
│  File: apps/web/ce/components/pages/editor/ai/menu.tsx          │
│        apps/web/ce/components/pages/editor/ai/                  │
│        ask-pi-menu.tsx                                           │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ Tone Processing:
                                │
                                │ IF tone === "professional":
                                │   casual_score = 0
                                │   formal_score = 10
                                │
                                │ ELSE IF tone === "casual":
                                │   casual_score = 10
                                │   formal_score = 0
                                │
                                │ ELSE (default):
                                │   casual_score = 5
                                │   formal_score = 5
                                │
                                │ Data Prepared:
                                │ {
                                │   task: AI_EDITOR_TASKS.ASK_ANYTHING,
                                │   text_input: "Make this sound better",
                                │   casual_score: 0,
                                │   formal_score: 10
                                │ }
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER                               │
│  File: apps/web/core/services/ai.service.ts                     │
│  Method: performEditorTask(workspaceSlug, data)                 │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTP POST Request:
                                │ Endpoint: /api/workspaces/{slug}/
                                │           rephrase-grammar/
                                │
                                │ NOTE: Different endpoint than other
                                │       pipelines! This one supports
                                │       tone parameters.
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND API ENDPOINT                          │
│  File: apps/api/plane/app/views/external/base.py                │
│  (Endpoint handling for tone-aware requests)                    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Validate permissions
                                │ 2. Check rate limit
                                │ 3. Extract parameters:
                                │    - task
                                │    - text_input
                                │    - casual_score (optional)
                                │    - formal_score (optional)
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   PROMPT CONSTRUCTION                            │
│  (Tone parameters influence LLM behavior)                       │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ Prompt includes tone context:
                                │
                                │ For Professional (formal_score=10):
                                │ "Make this sound better
                                │  [Use formal, professional tone]
                                │  hey this is cool"
                                │
                                │ For Casual (casual_score=10):
                                │ "Make this sound better
                                │  [Use casual, friendly tone]
                                │  This functionality requires..."
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LLM PROVIDER                                │
│  Provider: OpenAI / Anthropic / Gemini                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ Professional Response:
                                │ "This feature demonstrates
                                │  impressive capabilities."
                                │
                                │ Casual Response:
                                │ "This feature is really awesome!"
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   RESPONSE PROCESSING                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Convert to HTML
                                │ 2. Increment request counter
                                │ 3. Format for editor
                                │
                                │ Response:
                                │ {
                                │   "response": "plain text",
                                │   "response_html": "html formatted"
                                │ }
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND DISPLAY                              │
│  Component: Editor with AI response                             │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1. Replace selected text or
                                │ 2. Insert at cursor position
                                │ 3. User can continue editing
                                │
                                ▼
                        [Text Updated in Editor]
```

### Tone Selection Flow

```
                    ┌─────────────────┐
                    │  User Selects   │
                    │   "Ask Pi"      │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
    ┌───────▼──────┐  ┌──────▼──────┐  ┌─────▼──────┐
    │   Default    │  │ Professional│  │   Casual   │
    │   (No Icon)  │  │     💼      │  │     😃     │
    └───────┬──────┘  └──────┬──────┘  └─────┬──────┘
            │                │                │
    ┌───────▼──────┐  ┌──────▼──────┐  ┌─────▼──────┐
    │ casual: 5    │  │ casual: 0   │  │ casual: 10 │
    │ formal: 5    │  │ formal: 10  │  │ formal: 0  │
    └───────┬──────┘  └──────┬──────┘  └─────┬──────┘
            │                │                │
            └────────────────┼────────────────┘
                             │
                    ┌────────▼────────┐
                    │  User Enters    │
                    │  Instruction    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  API Request    │
                    │  with Tone      │
                    │  Parameters     │
                    └─────────────────┘
```

### Data Flow Details

**Step 1: Tone Selection**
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
```

**Step 2: Query Input**
```typescript
// From apps/web/ce/components/pages/editor/ai/ask-pi-menu.tsx

const [query, setQuery] = useState("");
const [casualScore, setCasualScore] = useState(5);
const [formalScore, setFormalScore] = useState(5);

// Placeholder
const placeholder = "Tell Pi what to do...";

// Loading state
const loadingText = "Pi is generating response";
```

**Step 3: Service Call with Tone**
```typescript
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

**Step 4: Request Payload Structure**
```typescript
// Type definition from packages/services/src/ai/ai.service.ts
type TTaskPayload = {
  casual_score?: number;    // 0-10 (0=formal, 10=casual)
  formal_score?: number;    // 0-10 (0=casual, 10=formal)
  task: AI_EDITOR_TASKS;    // ASK_ANYTHING
  text_input: string;       // User query + selected text
};

// Example payload for professional tone:
{
  task: "ASK_ANYTHING",
  text_input: "Make this more formal\nhey this is cool",
  casual_score: 0,
  formal_score: 10
}
```

### Tone Transformation Examples

**Example 1: Casual → Professional**
```
Input Text: "hey this is pretty cool tbh"
Tone: Professional (💼)
User Query: "Make this sound more professional"

Request:
{
  task: "ASK_ANYTHING",
  text_input: "Make this sound more professional\nhey this is pretty cool tbh",
  casual_score: 0,
  formal_score: 10
}

AI Response:
"This feature demonstrates impressive capabilities and functionality."
```

**Example 2: Professional → Casual**
```
Input Text: "The implementation of this functionality requires comprehensive analysis"
Tone: Casual (😃)
User Query: "Make this friendlier"

Request:
{
  task: "ASK_ANYTHING",
  text_input: "Make this friendlier\nThe implementation of this functionality requires comprehensive analysis",
  casual_score: 10,
  formal_score: 0
}

AI Response:
"So to get this feature working, we need to look at it more closely"
```

**Example 3: Balanced Tone**
```
Input Text: "This needs improvement"
Tone: Default (balanced)
User Query: "Expand this into a full paragraph"

Request:
{
  task: "ASK_ANYTHING",
  text_input: "Expand this into a full paragraph\nThis needs improvement",
  casual_score: 5,
  formal_score: 5
}

AI Response:
"This section requires further refinement to meet the expected standards.
We should review the current implementation and identify areas where
improvements can be made."
```

### Tone Score Matrix

```
┌──────────────┬──────────────┬──────────────┬─────────────────┐
│ Tone Preset  │ Casual Score │ Formal Score │ Use Case        │
├──────────────┼──────────────┼──────────────┼─────────────────┤
│ Default      │      5       │      5       │ Balanced output │
│              │              │              │ Most versatile  │
├──────────────┼──────────────┼──────────────┼─────────────────┤
│ Professional │      0       │     10       │ Business docs   │
│     💼       │              │              │ Formal reports  │
├──────────────┼──────────────┼──────────────┼─────────────────┤
│ Casual       │     10       │      0       │ Friendly msgs   │
│     😃       │              │              │ Blog posts      │
└──────────────┴──────────────┴──────────────┴─────────────────┘
```

### Key Differences from Other Pipelines

| Aspect | Editor AI Pipeline | Other Pipelines |
|--------|-------------------|-----------------|
| **Endpoint** | `/rephrase-grammar/` | `/ai-assistant/` |
| **Tone Control** | Yes (casual/formal scores) | No |
| **Request Type** | `TTaskPayload` | `{ task, prompt }` |
| **Integration** | Inline editor | Modal dialogs |
| **Task Type** | Fixed (`ASK_ANYTHING`) | User-defined string |
| **Response Handling** | Direct editor insertion | Modal display |

### Error Handling

```
┌─────────────────────┐
│   Error Scenarios   │
└─────────────────────┘
         │
         ├─ Empty Query
         │  └─> Early return, no API call
         │
         ├─ Missing Workspace
         │  └─> Early return, no API call
         │
         ├─ Rate Limit (429)
         │  └─> Toast: Rate limit message
         │       Editor state preserved
         │
         ├─ API Error
         │  └─> Caught in catch block
         │       Show error state
         │
         └─ Network Error
            └─> Generic error handling
                User can retry
```

### Key Files

| Component | File Path | Purpose |
|-----------|-----------|---------|
| AI Menu | `apps/web/ce/components/pages/editor/ai/menu.tsx` | Tone selection menu |
| Ask Pi Menu | `apps/web/ce/components/pages/editor/ai/ask-pi-menu.tsx` | Query input interface |
| Service | `apps/web/core/services/ai.service.ts` | Editor task service (method: `performEditorTask`) |
| Service (Package) | `packages/services/src/ai/ai.service.ts` | Shared service (method: `rephraseGrammar`) |
| Constants | `apps/web/ce/constants/ai.ts` | Task types and loading texts |
| Types | `packages/types/src/ai.ts` | Type definitions |

### UI Components

**Loading State:**
```typescript
// From apps/web/ce/constants/ai.ts
const LOADING_TEXTS = {
  [AI_EDITOR_TASKS.ASK_ANYTHING]: "Pi is generating response",
};
```

**Tone Icons:**
- **Professional:** 💼 (Briefcase)
- **Casual:** 😃 (Smile)
- **Default:** No icon

**Placeholder:**
```typescript
placeholder = "Tell Pi what to do..."
```

### Performance Characteristics

- **Average Response Time:** 2-6 seconds
- **Rate Limit:** 50 requests per month per user (shared with other AI features)
- **Editor State:** Preserved during API call
- **Tone Processing:** No additional latency
- **Integration:** Seamless with editor workflow

### Use Cases

1. **Documentation Writing:**
   - Use Professional tone for technical docs
   - Use Balanced for general documentation
   - Use Casual for blog posts

2. **Communication:**
   - Convert formal emails to casual messages
   - Make casual notes more professional
   - Adjust tone for different audiences

3. **Content Refinement:**
   - Improve clarity while maintaining tone
   - Expand brief notes into full paragraphs
   - Summarize long text with specific tone

---

## Complete System Architecture

### Overview

This section provides a holistic view of the entire AI system in the Plane application, showing how all three pipelines integrate and share common infrastructure.

### High-Level Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                         PLANE APPLICATION                           │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │                    FRONTEND LAYER                             │ │
│  ├──────────────────────────────────────────────────────────────┤ │
│  │                                                               │ │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐ │ │
│  │  │ Issue Modal    │  │ AI Assistant   │  │ Text Editor    │ │ │
│  │  │                │  │ Popover        │  │ "Ask Pi"       │ │ │
│  │  │ - Title Input  │  │ - Generic Q&A  │  │ - Tone Select  │ │ │
│  │  │ - "I'm feeling │  │ - Content      │  │ - Professional │ │ │
│  │  │   lucky" btn   │  │   Analysis     │  │ - Casual       │ │ │
│  │  └────────┬───────┘  └────────┬───────┘  └────────┬───────┘ │ │
│  │           │                   │                   │          │ │
│  │           │ Pipeline 1        │ Pipeline 2        │ Pipeline │ │
│  │           │                   │                   │    3     │ │
│  └───────────┼───────────────────┼───────────────────┼──────────┘ │
│              │                   │                   │             │
│  ┌───────────▼───────────────────▼───────────────────▼──────────┐ │
│  │                    SERVICE LAYER                              │ │
│  ├──────────────────────────────────────────────────────────────┤ │
│  │                                                               │ │
│  │  AIService:                                                   │ │
│  │  - createGptTask()         (Pipeline 1 & 2)                  │ │
│  │  - performEditorTask()     (Pipeline 3)                      │ │
│  │  - prompt()                (Generic method)                  │ │
│  │  - rephraseGrammar()       (Tone control)                    │ │
│  │                                                               │ │
│  └───────────┬───────────────────┬───────────────────┬──────────┘ │
│              │                   │                   │             │
└──────────────┼───────────────────┼───────────────────┼─────────────┘
               │                   │                   │
               │ HTTP POST         │ HTTP POST         │ HTTP POST
               │                   │                   │
┌──────────────▼───────────────────▼───────────────────▼─────────────┐
│                         BACKEND API LAYER                           │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │                    API ENDPOINTS                              │ │
│  ├──────────────────────────────────────────────────────────────┤ │
│  │                                                               │ │
│  │  POST /api/workspaces/{slug}/ai-assistant/                   │ │
│  │  ├─> Used by: Pipeline 1 & 2                                 │ │
│  │  ├─> Handler: WorkspaceGPTIntegrationEndpoint                │ │
│  │  └─> Payload: { task, prompt }                               │ │
│  │                                                               │ │
│  │  POST /api/workspaces/{slug}/projects/{id}/ai-assistant/     │ │
│  │  ├─> Used by: Project-level requests                         │ │
│  │  ├─> Handler: GPTIntegrationEndpoint                         │ │
│  │  └─> Payload: { task, prompt }                               │ │
│  │                                                               │ │
│  │  POST /api/workspaces/{slug}/rephrase-grammar/               │ │
│  │  ├─> Used by: Pipeline 3                                     │ │
│  │  ├─> Handler: RephrasGrammarEndpoint (tone-aware)            │ │
│  │  └─> Payload: { task, text_input, casual_score,              │ │
│  │                  formal_score }                               │ │
│  │                                                               │ │
│  └───────────────────────────┬──────────────────────────────────┘ │
│                              │                                     │
│  ┌───────────────────────────▼──────────────────────────────────┐ │
│  │                SHARED PROCESSING LOGIC                        │ │
│  ├──────────────────────────────────────────────────────────────┤ │
│  │                                                               │ │
│  │  1. Permission Validation                                     │ │
│  │     - Check user role (ADMIN or MEMBER)                      │ │
│  │     - Verify workspace/project access                        │ │
│  │                                                               │ │
│  │  2. Rate Limiting                                             │ │
│  │     - Check request count (50/month/user)                    │ │
│  │     - Increment counter                                       │ │
│  │     - Return 429 if exceeded                                  │ │
│  │                                                               │ │
│  │  3. Prompt Construction                                       │ │
│  │     - Concatenate: final_text = task + "\n" + prompt         │ │
│  │     - Add tone context if applicable                          │ │
│  │     - Format as LLM message                                   │ │
│  │                                                               │ │
│  └───────────────────────────┬──────────────────────────────────┘ │
│                              │                                     │
└──────────────────────────────┼─────────────────────────────────────┘
                               │
┌──────────────────────────────▼─────────────────────────────────────┐
│                    LLM PROVIDER INTEGRATION                         │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐    │
│  │   OpenAI     │      │  Anthropic   │      │   Google     │    │
│  │              │      │   Claude     │      │   Gemini     │    │
│  ├──────────────┤      ├──────────────┤      ├──────────────┤    │
│  │ gpt-4o-mini  │      │ claude-3-5   │      │ gemini-pro   │    │
│  │ gpt-4o       │      │ -sonnet      │      │ gemini-1.5   │    │
│  │ gpt-3.5-turbo│      │ claude-3     │      │ -pro         │    │
│  │ o1-mini      │      │ -haiku       │      │ gemini-pro   │    │
│  │ o1-preview   │      │ claude-3     │      │ -vision      │    │
│  │              │      │ -opus        │      │              │    │
│  └──────────────┘      └──────────────┘      └──────────────┘    │
│         │                      │                      │            │
│         └──────────────────────┼──────────────────────┘            │
│                                │                                   │
│                      [AI Response]                                 │
│                                │                                   │
└────────────────────────────────┼───────────────────────────────────┘
                                 │
┌────────────────────────────────▼───────────────────────────────────┐
│                    RESPONSE PROCESSING                              │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. Format Conversion                                               │
│     - Plain text response                                           │
│     - HTML conversion (newlines → <br/>)                            │
│                                                                     │
│  2. Metadata Addition                                               │
│     - Request count                                                 │
│     - Project details (if applicable)                               │
│     - Workspace details                                             │
│                                                                     │
│  3. JSON Response Construction                                      │
│     {                                                               │
│       "response": "...",                                            │
│       "response_html": "...",                                       │
│       "count": n,                                                   │
│       "project_detail": {...},                                      │
│       "workspace_detail": {...}                                     │
│     }                                                               │
│                                                                     │
└────────────────────────────────┬───────────────────────────────────┘
                                 │
                                 │ HTTP Response
                                 │
┌────────────────────────────────▼───────────────────────────────────┐
│                    FRONTEND DISPLAY                                 │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Pipeline 1: Insert into issue description editor                  │
│  Pipeline 2: Display in AI assistant modal                         │
│  Pipeline 3: Insert into text editor at cursor                     │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### Data Flow Comparison

```
┌─────────────────────────────────────────────────────────────────┐
│                    PIPELINE COMPARISON                           │
└─────────────────────────────────────────────────────────────────┘

PIPELINE 1: Issue Description Generation
──────────────────────────────────────────
Input:
  ├─ Source: Issue title field
  ├─ Format: { task: "Generate...", prompt: "Issue title" }
  └─ Endpoint: /ai-assistant/

Processing:
  ├─ Prompt: "Generate a proper description for this work item.\nIssue title"
  └─ Tone: N/A (no tone control)

Output:
  ├─ Destination: Issue description editor
  └─ Format: HTML with <br/> tags


PIPELINE 2: General AI Assistant
──────────────────────────────────────────
Input:
  ├─ Source: Modal text input + optional content
  ├─ Format: { task: "User question", prompt: "Content or empty" }
  └─ Endpoint: /ai-assistant/

Processing:
  ├─ Prompt: "User question\nContent (if any)"
  └─ Tone: N/A (no tone control)

Output:
  ├─ Destination: Modal display
  └─ Format: HTML in modal with copy button


PIPELINE 3: Text Editor AI
──────────────────────────────────────────
Input:
  ├─ Source: Editor selection + tone selection + query
  ├─ Format: { task: "ASK_ANYTHING", text_input: "Query",
  │            casual_score: 0-10, formal_score: 0-10 }
  └─ Endpoint: /rephrase-grammar/

Processing:
  ├─ Prompt: "Query\nSelected text" + tone context
  └─ Tone: Professional (0,10) | Casual (10,0) | Default (5,5)

Output:
  ├─ Destination: Editor at cursor position
  └─ Format: HTML inserted directly
```

### Shared Infrastructure

```
┌─────────────────────────────────────────────────────────────────┐
│                  SHARED COMPONENTS                               │
└─────────────────────────────────────────────────────────────────┘

CONFIGURATION
─────────────
  ├─ LLM Provider Selection (OpenAI, Anthropic, Gemini)
  ├─ Model Selection (per provider)
  ├─ API Key Management (encrypted)
  └─ Admin Configuration Panel


RATE LIMITING
─────────────
  ├─ Global Limit: 50 requests/month/user
  ├─ Scope: All pipelines combined
  ├─ Storage: User model (ai_request_count)
  └─ Error: HTTP 429 with message


SECURITY
─────────────
  ├─ Permission Checks
  │  ├─ Workspace: ADMIN or MEMBER
  │  └─ Project: ADMIN or MEMBER
  │
  ├─ API Key Encryption
  │  └─ is_encrypted: True
  │
  └─ Privacy Notice
     └─ "Content shared with third-party AI service"


SERVICE LAYER
─────────────
  ├─ AIService (packages/services/src/ai/ai.service.ts)
  │  ├─ prompt()
  │  └─ rephraseGrammar()
  │
  └─ AIService (apps/web/core/services/ai.service.ts)
     ├─ createGptTask()
     └─ performEditorTask()


TYPE DEFINITIONS
─────────────
  ├─ IGptResponse (response format)
  ├─ TTaskPayload (editor tasks)
  ├─ AI_EDITOR_TASKS (task enum)
  └─ TInstanceAIConfigurationKeys (config)
```

### Pipeline Selection Logic

```
┌────────────────────────────────────────────────────────────────┐
│                USER ACTION ROUTING                              │
└────────────────────────────────────────────────────────────────┘

User clicks "I'm feeling lucky"
  │
  └─> Pipeline 1: Issue Description Generation
      ├─ Context: Issue creation/edit modal
      ├─ Input: Issue title
      └─> Endpoint: /ai-assistant/


User opens AI Assistant modal
  │
  └─> Pipeline 2: General AI Assistant
      ├─ Context: Any page with AI button
      ├─ Input: User query + optional content
      └─> Endpoint: /ai-assistant/


User clicks "Ask Pi" in editor
  │
  └─> Pipeline 3: Text Editor AI
      ├─ Context: Text editor (pages, descriptions)
      ├─ Input: Query + selected text + tone
      └─> Endpoint: /rephrase-grammar/
```

### Request Counter Flow

```
┌────────────────────────────────────────────────────────────────┐
│                  RATE LIMIT TRACKING                            │
└────────────────────────────────────────────────────────────────┘

User makes AI request (any pipeline)
  │
  ├─> Backend checks user.ai_request_count
  │
  ├─> IF count >= 50:
  │   └─> Return HTTP 429
  │       └─> Frontend shows: "You have exceeded the maximum
  │                           number of requests"
  │
  └─> IF count < 50:
      ├─> Process request
      ├─> Increment user.ai_request_count
      └─> Return response with new count
```

### Error Propagation

```
┌────────────────────────────────────────────────────────────────┐
│                  ERROR FLOW                                     │
└────────────────────────────────────────────────────────────────┘

[LLM Provider Error]
  │
  └─> Backend catches error
      │
      ├─> Rate Limit (429) → Pass through to frontend
      ├─> API Error → Format error message
      ├─> Timeout → Generic timeout message
      └─> Network Error → Generic error message
          │
          └─> Frontend receives error
              │
              ├─> Pipeline 1: Toast notification
              ├─> Pipeline 2: Modal error state
              └─> Pipeline 3: Editor error state
```

### Configuration Flow

```
┌────────────────────────────────────────────────────────────────┐
│              ADMIN CONFIGURATION                                │
└────────────────────────────────────────────────────────────────┘

Admin accesses /admin/ai
  │
  ├─> Configure LLM_PROVIDER (openai/anthropic/gemini)
  ├─> Configure LLM_MODEL (model name)
  └─> Configure LLM_API_KEY (encrypted)
      │
      └─> Settings saved to instance config
          │
          └─> Applied to ALL workspaces
              │
              └─> Used by ALL three pipelines
```

### Summary

**Three Pipelines, One System:**

1. **Pipeline 1:** Focused, single-purpose (issue descriptions)
2. **Pipeline 2:** Flexible, multi-purpose (general AI assistance)
3. **Pipeline 3:** Context-aware with tone control (text editing)

**Shared Resources:**
- Single rate limit pool (50/month/user)
- Same LLM provider configuration
- Common backend processing logic
- Unified security and permissions

**Key Design Principles:**
- Simple prompt construction (task + content)
- No complex chains or multi-step processes
- Direct LLM integration
- Consistent error handling
- User-friendly interfaces

**Architecture Benefits:**
- Easy to maintain (minimal code duplication)
- Scalable (add new providers easily)
- Secure (centralized permission checks)
- Flexible (multiple use cases with same infrastructure)

