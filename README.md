# RomeroOps-AI

![RomeroOps AI Operations Platform](assets/portfolio-banner.svg)

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge) ![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge) ![RAG](https://img.shields.io/badge/RAG-12616E?style=for-the-badge)

## Animated architecture overview

![Animated AWS architecture](assets/animated-architecture.svg)

*Simplified illustrative flow, not live telemetry. Existing service icon assets are reused. See the interactive architecture for detailed request and return paths.*

## Architecture — static technical reference

```mermaid
flowchart TD
    U["Slack operator"] --> S["Slack"]
    S --> E["Amazon EC2<br/>Node.js · Slack Bolt"]
    SM["AWS Secrets Manager"] -. credentials .-> E
    E -->|/compliment| B["Amazon Bedrock"]
    B -. model .-> GLM["LLM · GLM 4.7 Flash"]
    B -->|AI response| E
    E -->|reply| S
    E -->|/investigate| API["Amazon API Gateway"]
    WEB["Browser dashboard"] --> API
    API --> R["AWS Lambda<br/>RAG investigator"]
    R --> KB["RAG · Amazon Bedrock<br/>Knowledge Base"]
    KB -. historical documents .-> H["Amazon S3"]
    R -->|historical matches| API
    APP["Simulated monitored application"] --> CW["Amazon CloudWatch"]
    CW --> EB["Amazon EventBridge"]
    EB --> I["AWS Lambda<br/>Incident investigator"]
    I --> B
    B -. incident model .-> N["LLM · Amazon Nova Lite"]
    B -->|analysis| I
    I --> REPORT["Amazon S3<br/>Investigation reports"]
    I --> SNS["Amazon SNS"]
    SNS --> MAIL["Responder email"]
    classDef input fill:#204776,stroke:#91b9e8,color:#fff
    classDef compute fill:#48318b,stroke:#b7a5ff,color:#fff
    classDef model fill:#95551b,stroke:#ffbd70,color:#fff
    classDef rag fill:#125c68,stroke:#75d9e6,color:#fff
    classDef security fill:#17594d,stroke:#78c9b6,color:#fff
    classDef event fill:#71344c,stroke:#ed98b6,color:#fff
    class U,S,WEB,APP,MAIL input
    class E,I,R compute
    class B,GLM,N model
    class API,KB,H,REPORT rag
    class SM security
    class CW,EB,SNS event
```

## Live Interactive Architecture

[🚀 Explore the RomeroOps-AI Interactive Architecture](https://romeromicheaux.github.io/RomeroOps-AI/architecture/)

RomeroOps-AI is a Slack-based AI operations assistant built with Node.js and Amazon Bedrock. It allows a user to submit a prompt through a Slack slash command and receive an AI-generated response directly inside Slack.

## Connected platform capabilities

The existing interactive architecture documents three distinct workflows: Slack AI operations on EC2 (Bedrock model `zai.glm-4.7-flash`), historical RAG through API Gateway and Lambda using a Bedrock Knowledge Base backed by S3, and automated incident investigation through CloudWatch, EventBridge, Lambda and Bedrock Amazon Nova Lite, with S3 reports and SNS email notifications. Slack credentials are retrieved from Secrets Manager. These are separate workflows sharing the Bedrock platform, not a multi-agent messaging system.

## How It Works

1. A user submits a request in Slack using the `/compliment` slash command.
2. RomeroOps-AI receives the request through the Slack application.
3. The Node.js application sends the prompt to Amazon Bedrock.
4. Amazon Bedrock generates an AI response.
5. RomeroOps-AI returns the response directly to the Slack channel.

**Workflow:** Slack → RomeroOps-AI → Amazon Bedrock → Slack

## Technology Stack

- Node.js
- Slack API / Slack Bot
- Amazon Bedrock
- AWS SDK for JavaScript
- Environment variables for credential protection

## Security

Sensitive credentials and configuration values are stored locally in a `.env` file and are excluded from this public repository. The `node_modules` directory is also excluded.

## Project Purpose

This project demonstrates an AI-powered operations workflow integrating Slack with Amazon Bedrock. It showcases cloud AI integration, API-based application development, secure credential handling, and human interaction with an AI assistant.

## Status

Functional prototype. The Slack-to-Amazon-Bedrock-to-Slack workflow has been tested successfully.
