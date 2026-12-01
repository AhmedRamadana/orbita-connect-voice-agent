# Orbita Connect — AI-Powered Voice Customer Support

An AI-powered, real-time voice customer support agent for a fictional telecom operator. Orbita Connect supports Egyptian Arabic and English conversations, allowing customers to verify their accounts, ask policy-related questions, and manage support tickets through a browser-based voice experience.

The system combines Azure Communication Services, Azure Speech, Azure OpenAI, Azure AI Search, Redis, and Azure SQL to deliver an interruptible, tool-enabled conversational experience.

> **Demo:** [Open Orbita Connect WebCall](https://callctr-staging-orch-gbg3.azurewebsites.net/call)
> The hosted experience is a browser-based WebCall demo. It does not require a PSTN phone number.

---

## Key Features

- **Real-time voice conversations** with support for Egyptian Arabic (`ar-EG`) and English.
- **Customer verification** using customer account information.
- **Knowledge-grounded answers** based on the telecom policy knowledge base.
- **Support ticket workflows**, including ticket lookup, creation, and resolution.
- **Callback requests** and escalation workflows.
- **Interruptible conversations (barge-in)**, allowing users to interrupt the assistant while it is speaking.
- **Streaming speech processing** for responsive conversations.
- **Hybrid knowledge retrieval** combining lexical and vector search, with optional semantic ranking.
- **Session management and idempotency** using Redis and database-backed processing.
- **Post-call processing** using event-driven Azure services.

---

## Architecture

The real-time conversation follows this high-level flow:

```mermaid
flowchart TD
    A["Browser WebCall"] --> B["Azure Communication Services"]
    B --> C["Event Grid Webhook"]
    C --> D["FastAPI Application"]
    D --> E["Bidirectional Media WebSocket"]

    E --> F["VAD / Endpointing"]
    F --> G["Azure Speech STT"]
    G --> H["Conversation Orchestrator"]

    H --> I["Azure OpenAI"]
    I --> J["Backend Tools"]

    J --> K["Azure SQL"]
    J --> L["Azure AI Search"]
    H <--> M["Redis Session State"]

    I --> N["Azure Speech TTS"]
    N --> O["Audio Playback"]
    O --> A

    D --> P["Post-call Events"]
    P --> Q["Event Grid / Service Bus"]
    Q --> R["Azure Functions"]
```

### Conversation Pipeline

1. A customer starts a browser-based voice call.
2. Azure Communication Services handles the call and media connection.
3. Event Grid delivers the incoming-call event to the FastAPI application.
4. The application establishes a bidirectional media WebSocket.
5. Voice activity detection and endpointing identify customer speech.
6. Azure Speech converts speech to text.
7. The orchestrator sends the conversation context to Azure OpenAI.
8. The model uses backend tools when customer data, policies, or ticket operations are needed.
9. Azure Speech generates the response audio.
10. The audio is streamed back to the browser, where the customer can interrupt the assistant.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn |
| Real-time communication | WebSockets, Azure Communication Services |
| Speech recognition | Azure AI Speech STT |
| Speech generation | Azure AI Speech TTS |
| LLM | Azure OpenAI — GPT-4.1-mini |
| Retrieval | Azure AI Search, BM25, Vector Search, RRF |
| Session state | Redis |
| Database | Azure SQL |
| Event processing | Event Grid, Service Bus, Azure Functions |
| Storage | Azure Blob Storage |
| Infrastructure | Docker, Azure Container Registry, Azure App Service |
| Monitoring | Application Insights |

---

## Knowledge Retrieval and Grounding

The knowledge base is designed to answer telecom policy questions using retrieved source documents rather than relying only on the language model's general knowledge.

The retrieval implementation includes:

- Document ingestion for PDF, DOCX, and TXT files.
- Text extraction and chunking.
- Embedding generation.
- Azure AI Search index configuration.
- BM25 lexical retrieval.
- Vector retrieval.
- Hybrid retrieval using Reciprocal Rank Fusion (RRF).
- Optional semantic ranking.
- Grounding checks to prevent unsupported policy claims.

The system also includes confidence-based handling for missing or insufficient policy evidence.

### Offline Retrieval Evaluation

The verification report documents an offline lexical evaluation using 75 scored queries from a labelled evaluation dataset.

| Metric | BM25 Raw Text | BM25 + Normalization |
|---|---:|---:|
| Recall@5 | 0.802 | **0.809** |
| MRR | 0.769 | **0.792** |
| nDCG@5 | 0.730 | **0.746** |
| Failures | 11 | **10** |

Normalization improved retrieval for diacritized queries and orthographic variants.

**Important:** These are offline lexical-proxy results, not Azure AI Search production measurements. Live BM25, vector, hybrid, and semantic retrieval evaluation is a separate verification step.

---

## Backend Capabilities

The conversational agent uses backend tools for structured customer-support operations, including:

- Customer verification and registration.
- Knowledge-base search.
- Ticket matching and lookup.
- Ticket creation and resolution.
- Callback requests.
- Escalation and handoff workflows.

These operations help keep customer-specific information and support actions grounded in backend data.

---

## Reliability and Security

The implementation includes several mechanisms to improve reliability and protect application workflows:

- Redis-backed session state and coordination.
- Idempotent processing for ticket and event workflows.
- HMAC-based callback authentication.
- Signed callback validation.
- Sensitive-data masking and redaction.
- AES-GCM encryption support.
- Request validation and application-level authorization.
- Health and readiness endpoints.

Never commit `.env`, Azure credentials, API keys, connection strings, signing keys, or other secrets to source control.

---

## Testing and Verification

The implementation and verification report dated **November 6, 2026** documents the following results:

| Check | Reported Result |
|---|---|
| Ruff linting and formatting | Clean — 130 files |
| Mypy strict checking | No issues — 92 files |
| Unit, integration, and E2E tests | **229 passed, 0 failed** |
| Isolated performance tests | 2 passed |
| Alembic migration checks (SQLite) | Passed |
| pip-audit | No known vulnerabilities |
| Docker build and Linux image checks | Passed |

The report also documents real Redis and Azurite-based testing, database repository tests, WebSocket workflows, interruption handling, and post-call processing tests.

A separate WebCall deployment test run after the UI changes reported **16 passing tests** for `tests/unit/test_demo_call.py`.

### Verification Scope

Passing local tests does not automatically prove that every external Azure integration has been verified.

The verification report explicitly identifies additional live checks for Azure AI Search, embedding deployments, semantic ranking, Azure SQL, Blob Storage, and other Azure dependencies.

---

## Deployment

The application is containerized and can be deployed to Azure App Service using Azure Container Registry.

A typical deployment workflow is:

1. Build the Docker image.
2. Push the image to Azure Container Registry.
3. Configure the Azure App Service to use the new image.
4. Restart the application.
5. Verify the health and readiness endpoints.
6. Open the WebCall route and perform a browser-based test call.

### Health Endpoints

| Endpoint | Purpose |
|---|---|
| `/health/live` | Checks whether the application process is alive |
| `/health/ready` | Checks application readiness and configured dependencies |
| `/call` | Browser-based WebCall demo |

The hosted staging deployment was previously verified with successful HTTP 200 responses from `/health/live`, `/health/ready`, and `/call`.

For deployment configuration and environment variables, see:

- [Deployment Guide](docs/deployment.md)
- [Environment Configuration](docs/environment.md)
- [Troubleshooting](docs/troubleshooting.md)

---

## Project Structure

```text
.
├── app/
│   ├── api/
│   ├── audio/
│   ├── cache/
│   ├── core/
│   ├── database/
│   ├── events/
│   ├── intelligence/
│   ├── llm/
│   ├── orchestrator/
│   ├── retrieval/
│   ├── speech/
│   ├── static/
│   ├── storage/
│   ├── telephony/
│   ├── tools/
│   └── workers/
├── data/
│   └── seed/
├── docs/
├── functions/
├── infra/
│   └── bicep/
├── scripts/
├── tests/
├── tools/
│   └── webcall/
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── pyproject.toml
├── requirements.txt
└── README.md
```

---

## Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | System architecture and components |
| [Pipeline](docs/pipeline.md) | Real-time audio and conversation pipeline |
| [API Reference](docs/api.md) | API endpoints and behavior |
| [Deployment](docs/deployment.md) | Deployment instructions |
| [Environment](docs/environment.md) | Environment variables and configuration |
| [Troubleshooting](docs/troubleshooting.md) | Common issues and troubleshooting |
| [Verification Report](docs/verification-report.md) | Implementation status, test results, and known limitations |

---

## Important Notes and Limitations

- The hosted WebCall experience is browser-based; it should not be described as a publicly available PSTN phone service.
- Human-agent transfer depends on a correctly configured transfer target and should not be assumed available in every environment.
- Azure integration status varies by service and environment. Refer to the verification report before treating a feature as live-verified.
- Offline retrieval metrics must not be interpreted as production Azure AI Search metrics.
- Scanned PDFs require OCR before ingestion.
- Real-world audio may require additional VAD and endpointing tuning.
- The historical ticket dataset contains test customer records and should not be published without a separate data-safety review.

---

## Disclaimer

Orbita Connect is an AI customer-support project built around a fictional telecom operator and synthetic demonstration scenarios. It is intended for demonstration, development, and evaluation purposes, not as a production telecom customer-support service.