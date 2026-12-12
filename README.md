<div align="center">
  <h1>Studio Assistant</h1>
  <p><strong>Change request classification and workflow automation</strong></p>
  <p><a href="#overview">Overview</a> · <a href="#workflow">Workflow</a> · <a href="#my-contribution">My contribution</a> · <a href="#technology-stack">Technology stack</a></p>
</div>

| Request classification | AI Auto | Request tracking |
| :---: | :---: | :---: |
| Assign categories and subcategories | Execute requests automatically | Follow each request through closure |

## Overview

Studio Assistant helps teams classify, review, and track requests for change. It brings routine workflow steps into one place and lets teams see where each request stands.

## Workflow

```mermaid
flowchart LR
    A[Submit request] --> B[Classify request]
    B --> M["Execution mode: AI Auto"]
    M --> D[Execute request]
    D --> E[Track closure]

    classDef standard fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef automatic fill:#CFFAFE,stroke:#0E7490,color:#083344,stroke-width:3px
    classDef complete fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px
    class A,B,D standard
    class M automatic
    class E complete
```

## My contribution

- Built a request classification pipeline that assigns categories and subcategories using machine learning and LLM prompting.
- Developed portal features that let teams submit requests and track their status through execution and closure.
- Designed agent workflows that help validate and prepare requests for execution.

## Technology stack

| Area | Technologies |
| --- | --- |
| Backend and APIs | Python, REST APIs |
| Data | SQL, Oracle Database |
| AI and orchestration | LangGraph, LangChain, MCP, tool calling, machine learning, LLMs, prompt engineering |
| Cloud and delivery | Oracle Cloud Infrastructure (OCI), CI/CD |

> Portfolio summary of employer-owned work.
