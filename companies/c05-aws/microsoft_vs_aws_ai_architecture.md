* [microsoft_vs_aws_ai_architecture](http://localhost:5476/chat/microsoft-has-an-ai-architecture-like-this-mermaid?sid=chat-1-1796497703)

---
# Session

| Field | Value |
| --- | --- |
| Agent | kirocrew |
| Exported | 2026-12-05T19:25:40.094902+00:00 |
| Approval policy | interactive |
| Workspace | default |
| Project | [redacted-path] |
| Produced by | kirocrew/0.14.2 |
| Messages | 2 |

---

## User — 2026-12-05T19:20:32.568179+00:00

Microsoft has an AI architecture like this:
```mermaid
flowchart TD

    User[Users]

    UX[Power Apps<br/>Teams<br/>M365 Copilot]

    Agent[Copilot Studio<br/>Foundry Agents]

    IQ[Work IQ<br/>Foundry IQ<br/>Fabric IQ]

    Purview[Microsoft Purview]

    Data[Enterprise Systems<br/>SharePoint<br/>Dataverse<br/>SAP<br/>SQL]

    Foundry[Microsoft Foundry]

    User --> UX
    UX --> Agent
    Agent --> IQ
    IQ --> Purview
    Purview --> Data
    Agent --> Foundry
```
Which AI architecture similar does aws have?

---

## Assistant — 2026-12-05T19:20:59.709615+00:00

Here's the AWS equivalent, mapped layer-by-layer to your Microsoft diagram:

```mermaid
flowchart TD

    User[Users]

    UX[Amplify Apps<br/>Connect<br/>Q Business]

    Agent[Bedrock Agents<br/>Bedrock AgentCore]

    IQ[Bedrock Knowledge Bases<br/>SageMaker AI]

    Purview[AWS Macie<br/>Lake Formation<br/>IAM / Guardrails]

    Data[Enterprise Systems<br/>S3 / Redshift<br/>RDS / DynamoDB<br/>SAP / on-prem]

    Foundry[Amazon Bedrock<br/>Nova / Claude / Llama]

    User --> UX
    UX --> Agent
    Agent --> IQ
    IQ --> Purview
    Purview --> Data
    Agent --> Foundry
```

| Microsoft | AWS | Job |
|---|---|---|
| Power Apps / Teams / M365 Copilot | Amplify / Connect / Q Business | User-facing front-end |
| Copilot Studio / Foundry Agents | Bedrock Agents / AgentCore | Build & run agents |
| Work IQ / Foundry IQ / Fabric IQ | Bedrock Knowledge Bases / SageMaker | RAG, reasoning, search |
| Microsoft Purview | Macie + Lake Formation + Guardrails | Governance & data policy |
| Enterprise Systems / SharePoint / SAP | S3 / RDS / DynamoDB / SAP | Raw data |
| Microsoft Foundry (models) | Amazon Bedrock (models) | LLM foundation |

The shapes match closely. The main difference: AWS splits governance across three services (Macie for data classification, Lake Formation for access control, Bedrock Guardrails for agent-level policy) where Purview is a single pane.
