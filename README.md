```mermaid
flowchart TB
    accTitle: Studio Assistant
    subgraph frame[" "]
        title[["Studio Assistant"]]
    end
    style frame fill:#0A1532,stroke:#395F9D,stroke-width:3px
    style title fill:#1B3970,stroke:#88C6F5,color:#F5FBFF,stroke-width:4px,font-size:34px,font-weight:bold,filter:drop-shadow(5px 6px 0px #071027)
```

<p align="center"><strong>AI-powered change request automation</strong></p>

---

| Request classification | AI Auto | Request tracking |
| :---: | :---: | :---: |
| Assign categories and subcategories | Execute requests automatically | Follow each request through closure |

## Overview

Studio Assistant is a portal that helps teams submit, classify, and track requests for change (RFCs) through closure. I built a two-stage pipeline that uses machine learning to assign the main category and a large language model to identify the subcategory. I also designed a multi-agent workflow. The agents first validate the request, then turn it into structured data and prepare it for execution.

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
