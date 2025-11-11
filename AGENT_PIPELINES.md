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

