# AWS Generative AI Architecture Study Notes & Practice Questions

A curated set of AWS Generative AI architecture scenarios, exam-style questions, and deep-dive implementation guides covering **Amazon Bedrock**, **SageMaker Clarify**, **Guardrails**, **Prompt Management**, and **RAG**.

---

## Table of Contents
1. [Q1: Real-Time Fairness Evaluation & Bias Monitoring](#q1-real-time-fairness-evaluation--bias-monitoring)
2. [Q2: Enforcing Regulatory Controls with Amazon Bedrock Guardrails](#q2-enforcing-regulatory-controls-with-amazon-bedrock-guardrails)
3. [Q3: Enterprise Prompt Governance & Version Control](#q3-enterprise-prompt-governance--version-control)
4. [Deep Dive: Cross-Region Prompt Replication Strategies](#deep-dive-cross-region-prompt-replication-strategies)
5. [Q4: Fixing Hallucinated Product Recommendations & High Latency](#q4-fixing-hallucinated-product-recommendations--high-latency)
6. [Q5: Automated Canary Deployment Strategy for Bedrock Models](#q5-automated-canary-deployment-strategy-for-bedrock-models)
7. [Q6: Low-Latency AI Advisory with Step-by-Step Reasoning & Citations](#q6-low-latency-ai-advisory-with-step-by-step-reasoning--citations)
8. [Q7: Reducing Hallucinations in High-Throughput Technical Summarization](#q7-reducing-hallucinations-in-high-throughput-technical-summarization)
9. [Deep Dive: Zero-Shot Chain-of-Thought (CoT) with Explicit Fact Verification](#deep-dive-zero-shot-chain-of-thought-cot-with-explicit-fact-verification)

---

## Q1: Real-Time Fairness Evaluation & Bias Monitoring

### Scenario
A retail company has a generative AI (GenAI) product recommendation application that uses Amazon Bedrock. The application suggests products to customers based on browsing history and demographics.
* Implement fairness evaluation across multiple demographic groups to detect and measure bias between two prompt approaches.
* Collect and monitor fairness metrics in real time.
* Receive an alert if fairness metrics show a discrepancy of **> 15%** between demographic groups.
* Receive weekly reports comparing the performance of the two prompt approaches.
* **Goal:** Meet requirements with the **LEAST custom development effort**.

### Options
* **A.** Configure an Amazon CloudWatch dashboard to display default metrics from Amazon Bedrock API calls. Create custom metrics based on model outputs. Set up Amazon EventBridge rules to invoke AWS Lambda functions that perform post-processing analysis on model responses and publish custom fairness metrics.
* **B.** Create the two prompt variants in Amazon Bedrock Prompt Management. Use Amazon Bedrock Flows to deploy the prompt variants with defined traffic allocation. Configure Amazon Bedrock guardrails that have content filters to monitor demographic fairness. Set up Amazon CloudWatch alarms on the `GuardrailContentSource` dimension that use `InvocationsIntervened` metrics to detect recommendation discrepancy threshold violations.
* **C.** Set up Amazon SageMaker Clarify to analyze model outputs. Publish fairness metrics to Amazon CloudWatch. Create CloudWatch composite alarms that combine SageMaker Clarify bias metrics with Amazon Bedrock latency metrics to provide a comprehensive fairness evaluation dashboard.
* **D.** Create an Amazon Bedrock model evaluation job to compare fairness between the two prompt variants. Enable model invocation logging in Amazon CloudWatch. Set up CloudWatch alarms for `InvocationsIntervened` metrics with a dimension for each demographic group.

### Correct Answer: **C**

* **Purpose-built fairness analysis:** **Amazon SageMaker Clarify** evaluates bias and fairness metrics across demographic groups on model outputs, avoiding custom bias-calculation code.
* **CloudWatch integration:** Publishing fairness metrics to **Amazon CloudWatch** enables metric tracking, threshold alerting, and scheduled reporting/dashboards with minimal custom development.
* **Why others fail:**
  * **A:** Requires building and maintaining custom post-processing logic in AWS Lambda.
  * **B:** Bedrock Guardrails (`InvocationsIntervened`) block harmful content categories; they do not measure statistical recommendation disparity across demographic groups.
  * **D:** Model evaluation jobs run as batch evaluation workflows rather than continuous real-time production monitoring.

---

## Q2: Enforcing Regulatory Controls with Amazon Bedrock Guardrails

### Scenario
A finance company is developing an AI assistant to help clients plan investments and manage their portfolios. The assistant must:
1. Avoid providing inappropriate financial advice (e.g., specific stock recommendations or guaranteed returns).
2. Avoid generating content about competitors.
3. Avoid making claims that are not factually grounded in the company's approved financial guidance.

**Goal:** Select **three** configuration steps using **Amazon Bedrock Guardrails**.

### Options
* **A.** Add the high-risk conversation patterns to a denied topics guardrail.
* **B.** Configure a content filter guardrail to filter prompts that contain the high-risk conversation patterns.
* **C.** Configure a content filter guardrail to filter prompts that contain competitor names.
* **D.** Add the names of competitors as custom word filters. Set the input and output actions to block.
* **E.** Set a low grounding score threshold.
* **F.** Set a high grounding score threshold.

### Correct Answers: **A, D, and F**

* **A (Denied topics):** Uses natural language definitions and sample phrases to detect and block undesirable conversation themes (such as specific stock picks or guaranteed returns) on inputs and outputs.
* **D (Custom word filters):** Blocks exact words or phrases (such as competitor brand names) in both user prompts (input) and model responses (output).
* **F (High grounding score threshold):** **Contextual grounding checks** evaluate whether a response is factually anchored in the provided reference source. A high threshold (closer to `1.0`) enforces strict adherence and blocks hallucinations.
* **Why others fail:**
  * **B & C:** Content filters moderate predefined harmful categories (Hate, Insults, Sexual, Violence, Misconduct, Prompt Attacks), not custom business domains or competitor names.
  * **E:** A low grounding threshold (closer to `0.0`) is overly permissive and lets ungrounded claims pass through.

---

## Q3: Enterprise Prompt Governance & Version Control

### Scenario
A media company uses Amazon Bedrock to manage hundreds of prompt templates across multiple teams and AWS Regions. Requirements:
* Version control with approval workflows and notifications for pending reviews.
* Detailed audit trails documenting prompt activities.
* Consistent prompt parameterization to enforce quality standards.

### Options
* **A.** Configure Amazon Bedrock Studio prompt templates. Use Amazon CloudWatch to create dashboards that display prompt usage metrics. Store the approval status of content in Amazon DynamoDB. Use AWS Lambda functions to enforce approvals.
* **B.** Use Amazon Bedrock Prompt Management to implement version control. Configure AWS CloudTrail for audit logging. Use IAM policies to control approval permissions. Create parameterized prompt templates by specifying variables.
* **C.** Use AWS Step Functions to create an approval workflow. Store prompts as documents in Amazon S3. Use tags to implement version control. Use Amazon EventBridge to send notifications.
* **D.** Deploy Amazon SageMaker Canvas with prompt templates that are stored in Amazon S3. Use AWS CloudFormation to implement version control. Use AWS Config to enforce approval policies.

### Correct Answer: **B**

* **Native Versioning & Parameterization:** **Amazon Bedrock Prompt Management** stores and versions prompt templates (`DRAFT` vs. immutable numbered versions) and supports parameterization via double-brace variables (e.g., `{{topic}}`).
* **Approval Governance via IAM:** Restricting `bedrock:CreatePromptVersion` to reviewers while allowing developers to edit drafts enforces approval gates before production promotion.
* **Audit Trails:** **AWS CloudTrail** captures all Bedrock control-plane API calls (`CreatePrompt`, `UpdatePrompt`, `CreatePromptVersion`).
* **Why others fail:**
  * **A:** Bedrock Studio is a prototyping workspace rather than an enterprise prompt registry.
  * **C:** Storing prompts as raw S3 files with object tags loses native parameterization and model configuration binding.
  * **D:** SageMaker Canvas is a no-code ML tool for tabular/predictive modeling, and AWS Config evaluates resource compliance rather than acting as an approval workflow.

---

## Deep Dive: Cross-Region Prompt Replication Strategies

**Amazon Bedrock Prompt Management is strictly a Regional service and does not natively replicate prompts across AWS Regions.** To achieve cross-Region replication, synchronize prompt artifacts using Infrastructure as Code (IaC), CI/CD pipelines, or event-driven automation.

### Comparison of Strategies

| Strategy | Best For | Key AWS Services | Trade-offs |
| :--- | :--- | :--- | :--- |
| **1. GitOps / CI/CD Pipeline** *(Recommended)* | Enterprise governance, formal PR approvals, immutable deployments | Git, AWS CodePipeline, Terraform / CloudFormation StackSets | Requires maintaining prompt definitions in Git outside the Bedrock console. |
| **2. Event-Driven Replication** | Teams authoring prompts directly in the Bedrock Console in a primary Region | AWS CloudTrail, Amazon EventBridge, AWS Lambda | Must handle API throttling and filter events strictly to `CreatePromptVersion` to avoid noisy `DRAFT` syncs. |
| **3. Centralized S3 + CRR** | Decoupled architectures fetching prompt text dynamically at runtime | Amazon S3 (Cross-Region Replication), SSM Parameter Store | Bypasses native Bedrock Prompt Management features (model config binding, Bedrock Flows). |

### Key Multi-Region Caveats
* **Regional Prompt ARNs:** Bedrock generates unique prompt IDs per Region (`arn:aws:bedrock:<region>:<account>:prompt/<id>`). Look up prompts by **Name + Version** or store Regional ARNs in **AWS Systems Manager Parameter Store**.
* **Model Availability Parity:** Ensure the bound foundation model is enabled in all target Regions, or use **Cross-Region Inference Profiles** (`us.*`, `eu.*`, `apac.*`).
* **Dependencies:** Replicate referenced **Guardrails** and **Knowledge Bases** in each target Region before deploying prompts.
---

## Q4: Fixing Hallucinated Product Recommendations & High Latency

### Scenario
An e-commerce company uses Amazon Bedrock with Anthropic Claude to recommend products.
* **Issues:** Recommended products are often unavailable/not in the catalog, irrelevant to the customer, and slow to generate.
* **Constraint:** Most interactions between customers and the recommendation solution are unique.

### Options
* **A.** Increase grounding within Amazon Bedrock Guardrails. Enable Automated Reasoning checks. Set up provisioned throughput.
* **B.** Use prompt engineering to restrict the model responses to relevant products. Use streaming techniques such as the `InvokeModelWithResponseStream` action to reduce perceived latency for the customers.
* **C.** Create an Amazon Bedrock knowledge base. Implement Retrieval Augmented Generation (RAG). Set the `PerformanceConfigLatency` parameter to `optimized`.
* **D.** Store product catalog data in Amazon OpenSearch Service. Validate the model's product recommendations against the product catalog. Use Amazon DynamoDB to implement response caching.

### Correct Answer: **C**

* **Fixes unavailable & irrelevant products:** **Amazon Bedrock Knowledge Bases (RAG)** grounds Claude directly in the live product catalog so it only recommends existing, relevant items.
* **Fixes high latency:** Setting `performanceConfig` latency to **`optimized`** invokes latency-optimized inference in Amazon Bedrock for supported models (including Anthropic Claude), accelerating generation speed without requiring Provisioned Throughput.
* **Why others fail:**
  * **A:** Guardrails block bad responses *after* generation, but without RAG the model still doesn't know what is in the catalog.
  * **B:** Prompt engineering cannot keep pace with dynamic inventory, and streaming only improves *perceived* latency (time-to-first-token).
  * **D:** Because most customer interactions are **unique**, response caching in DynamoDB will have near-zero cache hits.

---

## Q5: Automated Canary Deployment Strategy for Bedrock Models

### Scenario
A payment processing API requires a canary deployment strategy for Amazon Bedrock models:
* Automated gradual traffic shifting based on real-time inference metrics, historical traffic, and health.
* Gradually increase traffic when healthy; decrease traffic and roll back automatically without manual intervention if latency/errors degrade.

### Options
* **A.** Use Amazon Bedrock with provisioned throughput to host the versions of the model. Configure an Amazon EventBridge rule to invoke an AWS Step Functions workflow when a new model version is released. Configure the workflow to shift traffic in stages, wait for a specified time period, and invoke an AWS Lambda function to check Amazon CloudWatch performance metrics. Configure the workflow to increase traffic if the metrics meet thresholds and to trigger a traffic rollback if performance metrics fall below thresholds.
* **B.** Use AWS Lambda functions to invoke various Amazon Bedrock model versions. Use an Amazon API Gateway HTTP API with stage variables and weighted routing to shift traffic gradually to new model versions. Use Amazon CloudWatch to monitor performance metrics. Use external logic to adjust traffic between model versions and to roll back if performance falls below thresholds.
* **C.** Use Amazon SageMaker AI endpoint variants to represent multiple Amazon Bedrock model versions. Use variant weights to shift traffic. Use Amazon CloudWatch to monitor performance metrics. Use SageMaker Model Monitor to trigger AWS Lambda functions to roll back a model deployment if performance drops below a specified threshold. Configure an Amazon EventBridge rule to roll back model deployments if an anomaly is detected.
* **D.** Use Amazon OpenSearch Service to track inference logs. Configure OpenSearch Service to invoke an AWS Systems Manager Automation runbook to update Amazon Bedrock model endpoints to shift traffic based on the inference logs.

### Correct Answer: **A**

* **End-to-End Native Orchestration:** **AWS Step Functions** (triggered by **Amazon EventBridge**) explicitly covers every operational requirement using managed AWS services: staged rollout, bake periods (`Wait` state), automated health evaluation (Lambda checking **Amazon CloudWatch** metrics), progressive traffic promotion, and zero-touch rollback.
* **How Traffic Splitting Works with Provisioned Throughput:** While Amazon Bedrock Provisioned Throughput allocates dedicated inference capacity to separate model ARNs rather than natively splitting percentages on a single endpoint, Step Functions updates a lightweight routing configuration (such as an AWS AppConfig profile, Parameter Store value, or Lambda weighted alias) that directs requests between the old and new model ARNs.
* **Why others fail:**
  * **B:** API Gateway **HTTP APIs** do not support native percentage-based weighted canary routing out of the box (native canary stages exist only on **REST APIs**), and offloading core state management, bake timers, and rollback automation to vague *"external logic"* is an anti-pattern when native Step Functions orchestration is available.
  * **C:** SageMaker AI endpoint variants and SageMaker Model Monitor operate on models hosted in SageMaker containers, not serverless Amazon Bedrock foundation models.
  * **D:** OpenSearch Service is a log analytics engine (adding unnecessary latency compared to CloudWatch metrics), and Bedrock does not expose mutable endpoints for SSM Automation to update traffic weights directly.


---

## Q6: Low-Latency AI Advisory with Step-by-Step Reasoning & Citations

### Scenario
An AI advisory application on Amazon Bedrock must:
1. Retrieve information from company data sources.
2. Show step-by-step reasoning for recommendations.
3. Link data claims to specific source documents (citations).
4. Maintain response latency **under 3 seconds** with the **LEAST operational overhead**.

### Options
* **A.** Use Amazon Bedrock Knowledge Bases with source attribution enabled. Use the Anthropic Claude Messages API with RAG to set high-relevance thresholds for source documents. Store reasoning and citations in Amazon S3 for auditing purposes.
* **B.** Use Amazon Bedrock with Anthropic Claude models and extended thinking. Configure a 4,000-token thinking budget. Store reasoning traces and citations in Amazon DynamoDB for auditing purposes.
* **C.** Configure Amazon SageMaker AI with a custom Anthropic Claude model. Use the model's reasoning parameter and AWS Lambda to process responses. Add source citations from a separate Amazon RDS database.
* **D.** Use Amazon Bedrock with Anthropic Claude models and chain-of-thought reasoning. Configure custom retrieval tracking with the Amazon Bedrock Knowledge Bases API. Use Amazon CloudWatch to monitor response latency metrics.

### Correct Answer: **A**

| Requirement | Option A | Option B | Option D |
| :--- | :--- | :--- | :--- |
| **Retrieve company data** | Yes (Knowledge Bases) | No | Yes (Knowledge Bases) |
| **Cite specific sources** | Yes (Native attribution) | No | Yes (Custom tracking) |
| **Step-by-step reasoning** | Yes (Via Claude prompt) | Yes (Extended thinking) | Yes (CoT prompt) |
| **Latency < 3 seconds** | **Yes** | **No** (4k thinking tokens) | Yes |
| **Least operational overhead** | **Yes** (Fully managed) | Moderate | **No** (Custom tracking) |

* **How Option A delivers step-by-step reasoning:** Prompt-guided Chain-of-Thought in the Anthropic Claude Messages API instructs Claude to output concise reasoning steps before its final recommendation, completing well under 3 seconds while preserving native Knowledge Base citations.

---

## Q7: Reducing Hallucinations in High-Throughput Technical Summarization

### Scenario
A company summarizes long technical documents on Amazon Bedrock. Currently, it passes the full document in a single one-shot prompt to a large FM, causing hallucinations and fabricated details.
* **Goals:** Reduce hallucinations, process **> 1,000 documents/hour**, and deliver summaries **within 3 seconds** per document.
* **Select two.**

### Options
* **A.** Implement zero-shot chain-of-thought (CoT) instructions that require step-by-step reasoning with explicit fact verification before the model generates each summary.
* **B.** Use Retrieval Augmented Generation (RAG) with an Amazon Bedrock knowledge base. Apply semantic chunking and tuned embeddings to ground summaries in source content.
* **C.** Configure Amazon Bedrock guardrails to block any generated output that matches patterns that are associated with hallucinated content.
* **D.** Increase the temperature parameter in Amazon Bedrock.
* **E.** Prompt the Amazon Bedrock model to summarize each full document in one pass.

### Correct Answers: **A and B**

* **A (Zero-shot CoT + explicit fact verification):** Forces the model to extract and verify facts step-by-step against the source text before writing the summary, without adding bulky few-shot examples that hurt latency.
* **B (RAG with semantic chunking):** Eliminates the "lost-in-the-middle" issue on long documents by retrieving only coherent, semantically relevant chunks—keeping payloads small enough to hit the **< 3-second** latency SLA at **1,000+ docs/hour**.
* **Why others fail:**
  * **C:** Blocking a response returns an error/block message rather than delivering an accurate summary.
  * **D:** Increasing `temperature` increases randomness and hallucinations.
  * **E:** Single-pass full-document prompting is the current broken approach.

---

## Deep Dive: Zero-Shot Chain-of-Thought (CoT) with Explicit Fact Verification

**Zero-shot Chain-of-Thought (CoT) with explicit fact verification** is a prompt engineering technique that forces a foundation model to reason step-by-step and cross-check every claim against the provided source text *before* generating its final output—without requiring input/output examples in the prompt.

### How It Works
1. **Zero-Shot CoT:** Instructs the model to break complex synthesis into sequential reasoning steps (*"Think step-by-step"*) without bloating the prompt with few-shot examples.
2. **Explicit Fact Verification:** Adds a mandatory self-audit step where the model extracts exact evidence from the source text and discards any claim relying on outside assumptions or unstated inferences.

### Example Prompt Pattern (Amazon Bedrock / Anthropic Claude)

    You are a technical documentation specialist. Summarize the provided <source_text> accurately.

    Follow these steps in order:
    1. <extract_facts>: Identify the core technical facts, metrics, and specifications explicitly stated in the <source_text>. Quote or reference exact phrases.
    2. <verify_claims>: Review each extracted fact against the <source_text>. Remove any detail that relies on outside knowledge, assumptions, or unstated inferences.
    3. <final_summary>: Write a concise, clear technical summary using ONLY the verified facts from step 2.

    <source_text>
    {{retrieved_document_chunks}}
    </source_text>

### Best Practices for Production on Amazon Bedrock
* **Set Low Temperature (`0.0` – `0.1`):** Ensures deterministic fact extraction and summarization.
* **Use XML Delimiters:** Parse out `<extract_facts>` and `<verify_claims>` in your backend (and log them to CloudWatch/S3 for auditability) while returning only `<final_summary>` to end users.
* **Keep Verification Concise:** Ask for short bullet points in `<verify_claims>` to keep output token generation fast and well within latency SLAs.
