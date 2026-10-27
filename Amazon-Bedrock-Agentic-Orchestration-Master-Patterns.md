# AWS Architecture Guide: Agentic Orchestration Master Patterns

This master reference guide breaks down the four primary orchestration patterns used to engineer multi-agent, prompt-chaining, and workflow-resilient generative AI systems on AWS. 

---

## 💡 The Ingestion & Orchestration Ecosystem at a Glance

*   **AWS Step Functions:** The **Deterministic Infrastructure Machine**. Follows rigid, developer-defined logic gates (If/Then, Parallel splits, Loops) mapped via Amazon States Language (ASL). It runs at the infrastructure layer, providing enterprise-grade audit logging and resilient exception error handling natively.
*   **Amazon Bedrock Prompt Flows:** The **Low-Code Prompt Pipeline**. A visual developer canvas (DAG graph) designed strictly to chain prompt templates, foundation model nodes, lightweight data transformations, and text streams together into a serverless GenAI micro-application.
*   **Bedrock Multi-Agent Collaboration:** The **Managed Cognitive Layer**. Employs a fully serverless, managed "Supervisor Agent" inside Amazon Bedrock that dynamically delegates tasks to specialized "Worker Agents" at runtime based on natural language descriptions of their core capabilities.
*   **Strands Agents SDK (Agent Squad):** The **Code-First Open-Source Framework**. An open-source, model-agnostic AI agent SDK created by AWS. It utilizes an "Agent Squad Router" to coordinate an ensemble of highly isolated "Strands Worker Agents" running custom Python tool chains and OpenTelemetry tracking loops.

---

## 📊 Comprehensive Orchestration Head-to-Head Comparison

| Feature / Dimension | AWS Step Functions | Amazon Bedrock Prompt Flows | Bedrock Multi-Agent Collaboration | Strands Agents (Agent Squad) |
| :--- | :--- | :--- | :--- | :--- |
| **Orchestration Paradigm** | **Deterministic / Infrastructure-Driven:** You map the exact execution flow using code definitions. | **Structural / Content-Driven:** Visually charts text input/output mutations and model mappings. | **Managed Autonomous / Cognitive:** Supervisor LLM dynamically routes logic paths at runtime. | **Code-First Autonomous / Model-Agnostic:** Code-managed autonomous worker routing loops. |
| **Traffic Routing Gates** | Rigid Boolean expressions evaluated inside native **`Choice` states**. | Programmatic parameters inside native canvas **Condition Nodes**. | **Semantic Intent:** Supervisor LLM matches prompt intents against textual agent descriptions. | **Programmatic Router:** Custom python logic or model-driven semantic code handlers. |
| **Error Handling & Resiliency** | **Enterprise Infrastructure Plane:** Pre-built `Retry` and `Catch` blocks with native exponential backoff parameters. | **Basic Canvas Exceptions:** Relies on client-side error checking or immediate node execution failures. | **Cognitive Corrections:** The supervisor LLM can evaluate worker faults and issue recursive re-prompts. | **Code-Defined:** Requires implementing custom try/catch loops, policy managers, or code-level handlers. |
| **Operational History Ledger** | **Extreme High:** Complete execution history graphs tracking every step latency and state payload. | **Medium:** Tracks data flow steps visually across active nodes but lacks long-term analytics logs. | **Trace Events:** Captures dense operational logs outlining the internal reasoning rationale of the model. | **OpenTelemetry (OTel):** Native support for distributed tracing and structured microservice metrics logs. |
| **Deployment Footprint** | Fully Managed Serverless AWS State Infrastructure. | Fully Managed Serverless Bedrock Canvas Interface. | Fully Managed Serverless Bedrock Agent Cluster. | **Custom Compute:** Packaged as custom containers or scripts hosted on AWS Lambda, ECS, or EC2. |

---

## 🎯 How to Choose in an AWS Exam Scenario

### Scenario A: The workflow requires strict predictability, compliance histories, or infrastructure resilience
*   **Keywords to look for:** *Per-report execution history, managed retries with exponential backoffs for transient tool errors, pause for human approval weeks later, parallel state processing.*
*   **The Winner:** **AWS Step Functions**
*   **Reasoning:** If your workflow handles rigid business logic, requires handling transient network errors cleanly, or needs a clear visual compliance ledger for individual executions, Step Functions is the tool for the job. It operates at the infrastructure plane, providing reliable stability that LLM-based orchestrators cannot match.

### Scenario B: The goal is rapid, low-code layout design for prompt chaining and text transformations
*   **Keywords to look for:** *Visual developer canvas, map multi-variable prompt templates into consecutive model steps, string parsing node execution routers, low-code text-streaming layout.*
*   **The Winner:** **Amazon Bedrock Prompt Flows**
*   **Reasoning:** Bedrock Flows are built explicitly for prompt engineering optimization. If your application takes an input, feeds it to Model A, transforms the string text using a small expression, and feeds it directly to Model B without needing heavy external system auditing, a Step Function is massive overkill. Bedrock Flows handle this lightweight text routing cleanly in a visual dashboard.

### Scenario C: Serverless multi-agent routing where the sequence of steps cannot be predicted upfront
*   **Keywords to look for:** *Fully serverless supervisor agent manages worker capabilities, open-ended research workflows, dynamic ReAct loops where the next tool step depends entirely on model reasoning, supervisor reviews output.*
*   **The Winner:** **Amazon Bedrock Multi-Agent Collaboration**
*   **Reasoning:** If you want a fully serverless, managed AWS configuration where an LLM supervisor intelligently decides which sub-agent handles a task based on descriptions, choose Bedrock's native multi-agent collaboration tool. It provides managed cognitive routing with zero server infrastructure overhead.

### Scenario D: High-Customization Code Pipelines requiring Multi-Model support and OpenTelemetry
*   **Keywords to look for:** *Open-source AI agent SDK, model-agnostic agent framework (mix Bedrock, OpenAI, local models), OpenTelemetry instrumentation for distributed agent tracing, containerized agent squad router with custom Python tools.*
*   **The Winner:** **Strands Agents SDK (Agent Squad)**
*   **Reasoning:** If the architecture dictates building an open-source, code-first agent workflow that isn't locked strictly into the Amazon Bedrock managed service, Strands is the framework. Choose it when the application requires deep integration with OpenTelemetry for microservice tracing or needs to mix local open-source models with AWS services natively in custom code repositories.
