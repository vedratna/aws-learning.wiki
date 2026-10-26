# AWS Architecture Guide: Ultimate GenAI & SageMaker Specialty Terminology Reference

This master reference guide isolates and contrasts the primary machine learning, orchestration, validation, and production monitoring services within the AWS Generative AI and Amazon SageMaker AI ecosystems.

---

## 📊 Pre-Deployment Evaluation Matrix

| Feature / Dimension | SageMaker Clarify | Amazon Bedrock Model Evaluation |
| :--- | :--- | :--- |
| **Model Type Target** | Traditional Machine Learning models (Tabular, Classification, Regression) and custom pipelines. | Generative AI Foundation Models (LLMs, text-to-image models). |
| **Primary Evaluation Core** | Detects pre-training data bias, post-training model bias, and **explainability via SHAP values**. | Evaluates **generative performance metrics** (Toxicity, accuracy, semantic robustness, hallucination drop). |
| **Execution Mechanics** | Algorithmic statistical checks compiled during dataset exploration or model build states. | **Automated** programmatic runs using test files or **Human-in-the-loop workflows**. |

### 🎯 AWS Exam Shortcuts:
*   **Choose SageMaker Clarify when:** The problem specifies **SHAP values**, **feature attribution**, or checking if a loan assessment model exhibits algorithmic bias against specific demographics.
*   **Choose Bedrock Model Evaluation when:** You need to compare the performance baseline between two raw Bedrock FMs or deploy human review verification teams to evaluate chat response formats.

---

## 📊 Live Production Monitoring Matrix

| Feature / Dimension | SageMaker Model Monitor | CloudWatch Real User Monitoring (RUM) | CloudWatch Synthetics |
| :--- | :--- | :--- | :--- |
| **Operational Plane** | **The Data Plane** (Evaluates feature vectors flowing into and out of model endpoints). | **The Client/User Plane** (Executes directly inside the user's web browser or mobile software context). | **The Network Plane** (Independent synthetic execution testing external ingress endpoints). |
| **Primary Metric Tracked** | **Data drift** and **concept drift** relative to training base data distributions. | Real-world client degradation: **Core Web Vitals (LCP, CLS)**, client exceptions, and mobile application crashes. | External connectivity, system path uptime, broken application buttons, and API route connection limits. |
| **Telemetry Collection** | Captures real-time raw arrays from SageMaker Data Capture S3 configurations. | Assembles browser/mobile device information via an embedded telemetry script tag. | Launches headless browser container processes (**Canaries**) on a rigid 24/7 calendar cadence. |

### 🎯 AWS Exam Shortcuts:
*   **Choose SageMaker Model Monitor when:** The question requires identifying when **live inference inputs drift** away from training norms, demanding automated model retraining pipelines.
*   **Choose CloudWatch RUM when:** The prompt explicitly states you need to calculate **actual end-user experience**, capture frontend mobile app crashes, or isolate browser network performance issues.
*   **Choose CloudWatch Synthetics when:** You need to construct **24/7 automated canary scripts** to ensure endpoints or database login pages are alive before true traffic attempts to access them.

---

## 🛠️ Specialized Architectural Components

### 1. Low-Rank Adaptation (LoRA)
*   **Primary Domain:** Parameter-Efficient Fine-Tuning (PEFT)
*   **Core Logic:** Freezes the foundational weights of an LLM and inserts tiny, trainable rank decomposition matrices into the attention layers to adapt the model to new domains without catastrophic forgetting.
*   **Exam Framing:** Look for requirements demanding **minimized storage footprints for custom weights**, fine-tuning large scale models on restricted memory hardware, or hot-swapping task-specific adapters instantly on a shared base model.

### 2. Amazon Bedrock Re-Ranker
*   **Primary Domain:** Retrieval-Augmented Generation (RAG) Quality Optimization
*   **Core Logic:** Intercepts raw database outputs and applies a deep cross-encoder evaluation to sort the most semantically relevant text blocks to the top of the context window.
*   **Exam Framing:** Look for problems where **pure vector search returns too many irrelevant documents** or the LLM's accuracy drops because critical reference facts are pushed out of the model prompt window.

### 3. Amazon Bedrock Prompt Flows
*   **Primary Domain:** Serverless Application Graph Orchestration
*   **Core Logic:** A visual developer dashboard used to sequence multi-step data routing loops, validation gates, system prompts, and custom computing workers without manual code coordination.
*   **Exam Framing:** Look for requirements demanding the **orchestration of multi-agent validation states (like ReAct patterns)** or connecting multiple foundational prompt transformations with the *least custom code infrastructure*.

### 4. Chain of Thought (CoT)
*   **Primary Domain:** Prompt Engineering Strategy
*   **Core Logic:** Directs the underlying language model to layout its step-by-step internal reasoning path before printing its conclusive value selection.
*   **Exam Framing:** Look for questions where an **LLM makes logical validation errors or calculations fail** during multi-step analysis tasks, and you need to force transparent mathematical tracking within the context window.

### 5. Bedrock Guardrails: Contextual Grounding Check
*   **Primary Domain:** Real-Time Safety & Hallucination Mitigation
*   **Core Logic:** Natively parses the model's generation against the retrieved source inputs to ensure no outside facts are invented.
*   **Exam Framing:** Look for constraints to **detect and block factual hallucinations in real time** with *minimal custom development and configuration effort*.

### 6. Amazon SageMaker Inference Recommender
*   **Primary Domain:** Performance and Machine Learning Infrastructure Provisioning
*   **Core Logic:** Automatically handles performance benchmarking by sending simulated loads against model models across various compute tiers to calculate price-to-performance recommendations.
*   **Exam Framing:** Look for scenarios where engineers are **unsure whether to provision ml.g5 vs inf2 instances for a custom container model** and want to mathematically right-size resources according to performance metrics.
