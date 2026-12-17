# Architecture Topology

> [!NOTE]
> For the expanded architecture reference, see [System Architecture](SYSTEM_ARCHITECTURE.md) and [Backend Architecture](BACKEND_ARCHITECTURE.md).

RecoverAI is built as a modular monolith in Python using FastAPI and SQLite, designed to isolate untrusted AI reasoning from deterministic financial execution.

## High-Level Topology

```mermaid
flowchart TD
    subgraph Provider
        RZ["Razorpay Test Mode API"]
    end

    subgraph External
        WH["Webhooks"]
        N8N["n8n / Human Approval"]
    end

    subgraph RecoverAIAPI["RecoverAI API"]
        API["FastAPI Endpoints"]
        MCP["MCP Tools (/mcp/execute)"]
    end

    subgraph CoreApplication["Core Application"]
        CM["RecoveryCaseManager"]
        RAS["RecoveryActionService"]
    end

    subgraph Intelligence
        RIA["RevenueIntelligenceAnalyzer"]
        GW["ConcreteLLMGateway"]
        GEM["Gemini (gemini-3.6-flash default)<br/>Groq / HF / Fallback"]
    end

    subgraph PolicyVerification["Policy & Verification"]
        PE["PolicyEngine"]
        VE["VerificationEngine"]
    end

    subgraph Persistence
        DB[("SQLite DB (WAL)")]
    end

    WH -->|"POST /webhooks/razorpay/{merchant_id}"| API
    N8N --> MCP
    API --> CM
    MCP --> RAS

    CM --> RIA
    RIA --> GW
    GW --> GEM

    RIA -.->|"InterventionPlan"| PE
    PE -->|"APPROVE"| RAS
    RAS --> RZ

    API -->|"PAYMENT_LINK_PAID"| VE
    VE --> DB
    RAS --> DB
```
