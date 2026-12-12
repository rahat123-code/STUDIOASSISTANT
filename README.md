# Studio Assistant

**Change request classification and workflow automation**

[Overview](#overview) · [Workflow](#workflow) · [My contribution](#my-contribution) · [Technology stack](#technology-stack)

## Overview

Studio Assistant helps teams classify, review, and track requests for change. It brings routine workflow steps into one place and lets teams see where each request stands.

## Workflow

```mermaid
flowchart LR
    A[Submit request] --> B[Classify request]
    B --> C{Execution mode}
    C -->|AI Auto| D[Execute automatically]
    C -->|Manual| E[Review and approve]
    E --> F[Execute approved request]
    D --> G[Track closure]
    F --> G
```

## My contribution

- Built a request classification pipeline that assigns categories and subcategories using machine learning and LLM prompting.
- Developed portal features that let teams submit requests and track their status through review and closure.
- Designed agent workflows that validate and prepare requests for automatic or manual execution.

## Technology stack

| Area | Technologies |
| --- | --- |
| Backend and APIs | Python, REST APIs |
| Data | SQL, Oracle Database |
| AI and orchestration | LangGraph, LangChain, MCP, tool calling, machine learning, LLMs, prompt engineering |
| Cloud and delivery | Oracle Cloud Infrastructure (OCI), CI/CD |

> Portfolio summary of employer-owned work.
