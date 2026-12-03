---
page_type: sample
languages:
- azdeveloper
- python
- bicep
- typescript
- html
products:
- azure
- azure-openai
- azure-container-apps
- document-intelligence
- azure-monitor
name: Multi-Agent Banking Assistant
description: A sample conversational banking assistant built with Microsoft Agent Framework, MCP, and Azure.
---

<div align="center">

![Banking assistant agents](./docs/assets/robot-agents-small.png)

</div>

# Multi-Agent Banking Assistant

This repository is a reference implementation of a conversational banking assistant. A React banking experience sends chat requests to a Python API. A supervisor agent routes each request to an account, transaction-history, or payment agent; those agents call domain services through the Model Context Protocol (MCP).

The sample demonstrates agent handoffs, streamed responses, invoice extraction, and user approval before a payment tool runs. It is intended for learning and prototyping—not as a real banking application or financial advice. The domain services contain synthetic sample data and do not connect to a bank or payment network.

### Banking application dashboard

![Home Banking Assistant dashboard showing the banking overview and chat assistant](./docs/assets/home-banking-dashboard.png)

## What you can do

- Ask about sample account balances, cards, payment methods, and beneficiaries.
- Search sample transaction history by recipient or ask about recent activity.
- Upload an invoice or bill image and have Azure Document Intelligence extract fields such as the vendor, invoice number, date, and total.
- Review the extracted payment details and approve or reject the payment tool request in the chat.
- Observe agent handoffs and progress in the streaming chat interface.

The sample account service includes users such as `bob.user@contoso.com` (account `1010`), `alice.user@contoso.com` (account `1000`), and `charlie.user@contoso.com` (account `1020`). Data and available operations are illustrative and can change with the sample implementation.

## How the application works

```mermaid
flowchart LR
    U[User] --> WEB[React banking-web]
    WEB -->|ChatKit requests and SSE stream| API[FastAPI agent backend]
    API --> SUP[Supervisor / triage agent]
    SUP --> ACC[Account agent]
    SUP --> TX[Transaction agent]
    SUP --> PAY[Payment agent]
    ACC -->|MCP over HTTP| ACCT[Account service]
    TX -->|MCP over HTTP| ACCT
    TX -->|MCP over HTTP| TRANS[Transaction service]
    PAY -->|MCP over HTTP| ACCT
    PAY -->|MCP over HTTP| TRANS
    PAY -->|MCP over HTTP, after approval| PAYAPI[Payment service]
    PAY -->|Invoice extraction| DI[Azure Document Intelligence]
    API -->|Thread, item, attachment metadata| COSMOS[Azure Cosmos DB for NoSQL]
    API -->|Invoice file bytes| BLOB[Azure Blob Storage]
    API --> MON[Azure Monitor / Application Insights]
```

### Request and payment flows

1. The banking web app sends a ChatKit request to the backend's `/chatkit` endpoint.
2. The backend translates the chat request into Microsoft Agent Framework messages. A supervisor agent classifies the request and hands it to the relevant specialist.
3. The specialist calls one or more domain tools exposed by the account, transaction, or payment service using MCP over HTTP. The services return sample business data; the agent turns it into a conversational answer.
4. The backend maps agent events to ChatKit events and streams them to the browser as Server-Sent Events (SSE). The UI renders message updates, agent progress, and interactive widgets.
5. For a bill, the browser first creates attachment metadata and then uploads the file bytes. The backend stores the file in Blob Storage. The payment agent can call the invoice scanner, which reads the file and uses the `prebuilt-invoice` model in Azure Document Intelligence to extract invoice fields.
6. The payment agent asks the user to confirm the extracted information. The `processPayment` tool is configured to require approval; the payment agent proceeds only after the user responds through the approval widget. The demo payment service then records the operation against its sample service data.

ChatKit threads, items, and attachment metadata use Cosmos DB when it is configured. Local development and tests can fall back to SQLite. Workflow checkpoints used by the handoff orchestrator are held in process memory, so they are not durable across backend restarts or shared across replicas.

## System design

### Agent orchestration

The backend is a FastAPI service using Microsoft Agent Framework. The handoff workflow starts with a triage agent:

- **Account agent** handles account details, balances, cards, payment methods, and beneficiaries.
- **Transaction-history agent** retrieves recent transactions and searches by recipient.
- **Payment agent** handles bill payment conversations, invokes invoice scanning when a document is attached, and requests approval before calling the payment tool.
- **Triage agent** routes supported requests to a specialist and responds to requests outside the sample's banking scope.

Agents connect to domain tools through MCP Streamable HTTP clients. The workflow can hand a specialist response back to triage when further routing is needed. The backend supports `azure_chat` and `foundry_v2` agent client configurations; `infra/main.parameters.json` currently selects `azure_chat`. The model deployment and agent type are configurable.

### Frontend and chat protocol

The deployed frontend is `app/frontend/banking-web`: a React 18, TypeScript, and Vite single-page application styled with Tailwind CSS, shadcn/ui, and Radix UI. Its reusable chat UI implements the ChatKit protocol, including thread management, attachments, SSE streaming, progress events, and human approval widgets.

`app/frontend/simple-chat` is an alternative frontend for the custom chat endpoint. It is commented out in the current `azure.yaml` configuration; changing frontends requires selecting the matching backend entry point in `app/backend/Dockerfile` as well.

## Services and Azure resources

### Application services

| Service | Implementation | Responsibility |
|---|---|---|
| Web frontend | React/TypeScript, served by Nginx | Banking UI and streaming chat client |
| Agent backend | Python, FastAPI, Microsoft Agent Framework | ChatKit endpoint, handoff orchestration, invoice scanning integration, and Azure service access |
| Account API | Python, FastAPI, FastMCP | Sample account, card, payment-method, and beneficiary operations |
| Transaction API | Python, FastAPI, FastMCP | Sample transaction search and history |
| Payment API | Python, FastMCP | Sample payment operation; called by the payment agent after approval |

`azure.yaml` configures these five Python/web services as Azure Container Apps. Java versions of the business services are also present under `app/business-api/java`, but the current `azd` service configuration deploys the Python versions.

### Azure resources provisioned by Bicep

| Azure service | How this sample uses it |
|---|---|
| **Azure Container Apps** | Runs the web app, agent backend, and three business APIs in a shared Container Apps environment. |
| **Azure Container Registry (ACR)** | Stores the container images deployed to Container Apps. |
| **Azure AI Foundry** | Hosts the project and configured chat model deployment used by the agents. The current parameter file selects the `gpt-5.2` deployment; model availability, version, region, and quota depend on the target subscription. |
| **Azure Document Intelligence** | Uses the invoice prebuilt model to extract structured invoice fields from uploaded files. |
| **Azure Blob Storage** | Stores uploaded invoice/receipt bytes in the private `content` container. Public blob access is disabled in the Bicep configuration. |
| **Azure Cosmos DB for NoSQL** | Stores ChatKit threads, items, and attachment metadata in the `chatkit` database. The containers are partitioned by `/user_id`; local/key-based authentication is disabled in the provisioned account. |
| **Azure Monitor, Application Insights, and Log Analytics** | Collects application telemetry and logs. OpenTelemetry instrumentation is enabled in the backend when configured. |
| **Managed identities and Azure RBAC** | Give deployed services identity-based access to the Azure resources they need, avoiding service credentials in application configuration. |

The actual resources and settings are defined in `infra/main.bicep`, its Bicep modules, and `infra/main.parameters.json`. Names, regions, model availability, quotas, and pricing are subscription- and region-dependent; review and adjust the parameters before deployment.

## Technology and implementation techniques

- **Python 3.11+**, FastAPI, Uvicorn, Pydantic, and `uv` for the backend and business APIs.
- **Microsoft Agent Framework** for agent creation, MCP tool use, handoff orchestration, streaming events, and approval requests.
- **FastMCP** for exposing business services as MCP tools over HTTP.
- **OpenAI ChatKit protocol** for chat requests, attachment operations, structured events, and SSE streaming.
- **React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, and Radix UI** for the banking web experience.
- **Azure Identity** for local Azure CLI authentication and deployed managed identity authentication.
- **Azure SDKs** for Blob Storage, Cosmos DB, Document Intelligence, and Azure AI integration.
- **Dependency Injector** for backend service wiring and shared clients.
- **Bicep** for infrastructure as code; **Azure Developer CLI (`azd`)** for provisioning and deployment; **Docker** for container packaging and remote image builds.
- **GitHub Actions** for change-filtered container build/deploy workflows and optional `azd` provisioning via GitHub's Azure federated credentials.

## Try the application

### Deploy to Azure

#### Prerequisites

- An Azure subscription with quota for the selected resources and model in the chosen regions.
- An account with permission to create resources and role assignments (for example, Owner or User Access Administrator).
- Git, Azure Developer CLI (`azd`), Python 3.11+, `uv`, and Node.js for local development.

#### Provision and deploy

From the repository root:

```bash
azd auth login
azd up
```

`azd up` prompts for an environment name and Azure location, then uses the `azure.yaml` service definitions and Bicep under `infra/` to provision the resources, build and publish the service images, and deploy the applications. When it finishes, open the web URL printed by `azd`.

To redeploy application code after changing a service, run `azd deploy`. If you change infrastructure or `azure.yaml`, run `azd up` to re-provision and deploy. To remove the Azure environment and its resources when finished, use `azd down` after reviewing the data-retention implications.

The model, agent implementation, resource locations, and resource names can be adjusted in `infra/main.parameters.json` and the Bicep parameters. Check Azure model availability and quota before provisioning; the configured model may not be available in every region or subscription.

### Use the banking assistant

Open the deployed web app and ask a question in the chat, for example:

- “What is Bob's account balance?”
- “Show my recent transactions.”
- “When was the last time I paid Contoso?”
- “Can you help me pay this bill?”

For a bill-payment demonstration:

1. Start a payment conversation and attach a supported invoice or bill image.
2. Review the invoice details extracted by Document Intelligence and confirm or correct them in the conversation.
3. Select the payment method and review the proposed payment.
4. Approve or reject the payment request in the approval widget.

The sample's data and payment implementation are demonstrations only. A successful sample tool response does not represent a transfer of real funds.

### Run the services locally

Local development requires an Azure AI endpoint/model and Azure CLI authentication for any Azure services you enable. From `app/backend`, copy `.env.dev.example` to `.env.dev`, then set the required Azure model endpoint/deployment and service settings. The backend uses Azure CLI credentials when `PROFILE=dev`; run `az login` first. Configure the three MCP service base URLs to match the local services (the backend adds the `/mcp` path).

Run each command in its own terminal:

```bash
# Terminal 1: account MCP/API
cd app/business-api/python/account
uv sync
PROFILE=dev uv run python main.py
```

```bash
# Terminal 2: transaction MCP/API
cd app/business-api/python/transaction
uv sync
PROFILE=dev uv run python main.py
```

```bash
# Terminal 3: payment MCP service
cd app/business-api/python/payment
uv sync
PROFILE=dev uv run python main.py
```

The local business services listen on ports `8070`, `8071`, and `8072`, respectively. In a separate terminal, run the backend on port `8080` (the Vite development proxy's default):

```bash
cd app/backend
uv sync --extra dev
PROFILE=dev uv run uvicorn app.main_chatkit_server:app --reload --host 0.0.0.0 --port 8080
```

Then start the banking frontend:

```bash
cd app/frontend/banking-web
npm ci
npm run dev
```

Open the Vite URL shown in the terminal (normally `http://localhost:5170`). The Vite configuration proxies chat and account/transaction API requests to the local services. For the chat flow, configure the local Azure model deployment and Azure services used by the backend; Cosmos DB can be omitted to use the local SQLite metadata store, but invoice storage and scanning require Blob Storage and Document Intelligence.

## Configuration and testing

- `PROFILE=dev` loads development environment files; Azure credentials are obtained from the Azure CLI. Do not commit `.env` files or credentials.
- `AGENTS_TYPE` selects `azure_chat` or `foundry_v2`. The current infrastructure parameter file selects `azure_chat`.
- `ACCOUNT_MCP_URL`, `TRANSACTION_MCP_URL`, and `PAYMENT_MCP_URL` configure the banking service endpoints.
- `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_CHAT_DEPLOYMENT_NAME` configure the Azure chat client. Foundry-based agents use `AZURE_AI_PROJECT_ENDPOINT` and `AZURE_AI_MODEL_DEPLOYMENT_NAME`.
- `AZURE_DOCUMENT_INTELLIGENCE_SERVICE`, `AZURE_STORAGE_ACCOUNT`, `AZURE_STORAGE_CONTAINER`, `AZURE_COSMOSDB_ENDPOINT`, and `AZURE_COSMOSDB_DATABASE` configure the connected Azure services.
- `APPLICATIONINSIGHTS_CONNECTION_STRING` enables Azure Monitor export. Without it, backend telemetry export is disabled.

Backend tests can be run with:

```bash
cd app/backend
uv sync --extra dev
uv run pytest
```

The ChatKit integration tests start mock MCP services, but call the configured Azure model. They require a valid Azure model endpoint and deployment in the development environment; without one, those tests are skipped.

## Repository map

| Path | Contents |
|---|---|
| `app/backend/` | FastAPI chat server, agent implementations, Azure integrations, and tests |
| `app/business-api/python/` | Active sample account, payment, and transaction MCP/API services |
| `app/business-api/java/` | Alternative Java business-service implementations |
| `app/frontend/banking-web/` | Primary React banking experience and ChatKit client |
| `app/frontend/simple-chat/` | Alternative lightweight chat frontend |
| `infra/` | Bicep templates for Azure resources and service deployments |
| `data/` | Sample invoices, receipts, and demo assets |
| `docs/` | Protocol, architecture, deployment, and troubleshooting documentation |
| `.github/workflows/` | GitHub Actions validation, container build, and deployment workflows |

## Security, privacy, and production limitations

This is a proof of concept and is **not production-ready for real customer or financial data**:

- End-user authentication and authorization are not implemented. The web app is not protected by an application login by default.
- The backend uses a fixed mock user profile (`bob-user-123`) rather than authenticated identity claims. Cosmos DB's `/user_id` partitioning is not a substitute for real user authentication or tenant isolation in this configuration.
- Account, transaction, and payment services use demonstration data and in-memory service state. They are not connected to a bank or payment network.
- Workflow checkpoints are held in backend process memory, so they are not durable across restarts or coordinated across replicas.
- A payment approval widget demonstrates a human-in-the-loop pattern; it is not a complete banking authorization, fraud-prevention, or audit control.

Before adapting this sample for production, implement and test identity integration, authorization at every data and tool boundary, per-user data isolation, durable workflow state, audit trails, appropriate network and data protections, and applicable financial/privacy compliance controls. Do not expose the unprotected demo to the public internet with real customer data.

## Further reading

- [Technical architecture](./docs/technical-architecture.md)
- [Chat server protocol](./docs/chat-server-protocol.md)
- [Deployment guide](./docs/deployment-guide.md)
- [Client-managed widgets](./docs/client-managed-widgets.md)
- [Server-managed widgets](./docs/server-managed-widgets.md)
- [Troubleshooting](./docs/troubleshooting.md)
- [FAQ](./docs/faq.md)
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
- [Azure AI Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/what-is-azure-ai-foundry)

## Responsible AI and disclaimers

This sample is provided “as is” under the MIT license. Evaluate the safety, security, and legal requirements of any solution you build from it. AI output can be incomplete or incorrect; users must verify financial details and payment actions. This software is not financial advice, is not designed for high-risk use, and should not be used as a substitute for a qualified financial professional.

This project welcomes contributions. See [CONTRIBUTING.md](./CONTRIBUTING.md) and [SECURITY.md](./SECURITY.md) for contribution and security-reporting guidance.
