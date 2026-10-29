# AWS Bedrock Evaluation Ecosystem: Architectural Reference Guide

This reference matrix clarifies the different evaluation job types available in Amazon Bedrock for the **AWS Certified Generative AI Developer - Professional** and **AWS Certified AI Specialty** examinations.

---

## 1. The Complete Evaluation Ecosystem
To ensure comprehensive testing, an AWS AI Architect must differentiate between evaluation targets across raw models, data retrieval pipelines, and interactive orchestration layers:

*   **Bedrock Model Evaluation Jobs (Automatic):** Evaluates standalone, raw foundation models or custom fine-tuned models across deterministic benchmarks or qualitative attributes using an LLM-as-a-Judge approach.
*   **Bedrock Model Evaluation Jobs (Human):** Leverages human evaluation panels (AWS Managed Workforce or Private Workteams via Amazon SageMaker Ground Truth) to score subjective text properties such as brand voice, friendliness, and creative nuance.
*   **Bedrock Knowledge Base Retrieve-Only Evaluation Jobs:** Scores the isolated performance of vector database search pipelines, chunking configurations (semantic, hierarchical, fixed-size), and metadata filtering before text generation occurs.
*   **Bedrock Knowledge Base Retrieve-and-Generate Evaluation Jobs:** Evaluates end-to-end RAG workflows, inspecting how well the synthesis model translates retrieved contextual chunks into grounded, hallucinatory-free answers.
*   **Amazon Bedrock AgentCore Evaluations:** Evaluates multi-turn orchestration loops, rational planning, and tool-calling sequencing across continuous live monitoring streams or offline batch trace datasets.

---

## 2. Terminology Mapping & Structural Subtypes
Several overlapping marketing and programmatic definitions collapse into single systems or child abstractions:

| **Familiar Exam Term** | **True Architecture / Identity** | **Operational Relationship** |
| :--- | :--- | :--- |
| **AgentCore Evaluations** | Amazon Bedrock Agent evaluations | **Programmatic Duplicate.** "AgentCore" is the underlying engine name providing the managed Batch, Online, and On-Demand agent logging and evaluator suite (`agentcore-cli`). |
| **Bedrock RAG evaluation jobs** | Knowledge Base Evaluation Jobs | **Parent Category.** Splits explicitly at creation time into either *Retrieve-Only* or *Retrieve-and-Generate* variants. |
| **Bedrock Model Evaluation** | Standalone FM Benchmarking | **Target Specific Subtype.** Originally referred to testing generic text generation tasks (Summarization, QA, Classification) without RAG state or tool plugins. |

---

## 3. Deep-Dive Comparison Matrix

```text
┌────────────────────────────────────────────────────────┐
│ 1. Standalone FM Evaluation (Bedrock Model Evaluation) │
│    [Prompt In] ────────────────► [Model Response Out]  │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ 2. Knowledge Bases RAG Evaluation                      │
│    A. Retrieve-Only:                                   │
│       [Query] ────────► [Retrieved Chunks Only]        │
│    B. Retrieve-and-Generate:                           │
│       [Query] ────────► [Chunks] ────────► [Answer]    │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ 3. Multi-Turn / Multi-Step (AgentCore Evaluations)     │
│    [User Goal] ◄──► [Thought / Reasoning]              │
│                     [Tool 1 ──► Tool 2 ──► Tool 3]     │
│                     [Final Resolution]                 │
└────────────────────────────────────────────────────────┘
```

### A. Bedrock Model Evaluation Jobs (Standalone FMs)
*   **Evaluation Target:** Isolated downstream language capabilities of a model variant without conversational history, dynamic memory buffers, or external API execution.
*   **Dataset Schema:** `.jsonl` lines stored in S3 containing test prompts (`prompt`) and optional expert answers (`referenceResponse`).
*   **Scoring Approaches:**
    *   *Algorithmic (Deterministic):* Evaluates text using exact NLP patterns yielding metrics like **ROUGE**, **BERTScore**, **BLEU**, or **NLP-F1**.
    *   *LLM-as-a-Judge (Automated):* Utilizes a highly capable evaluator model (e.g., Claude 3.5 Sonnet or Amazon Nova Pro) to rate abstract dimensions like **Correctness**, **Completeness**, **Toxicity**, and **Coherence** against custom definitions.

### B. Bedrock Knowledge Base RAG Evaluation Jobs (Retrieval Pipelines)
*   **Evaluation Target:** Vector space indexing configurations, embedding model alignments, and text chunk extraction layouts.
*   **The Two Distinct Modes:**
    1.  **Retrieve-Only:** Evaluated using query sets coupled with expert ground-truth answer files (`referenceResponses`). It skips the final text generation step. Key metrics are **ContextRelevance** (measuring precision and noise elimination) and **ContextCoverage** (measuring query fact recall).
    2.  **Retrieve-and-Generate:** Evaluates both the initial search footprint and the subsequent FM output synthesis. Key metrics are **Faithfulness** (measuring factual grounding vs. retrieved text to ensure zero hallucinations) and **CitationCoverage** (measuring how accurately text segments cite source documents).

### C. Amazon Bedrock AgentCore Evaluations (Orchestration & Agents)
*   **Evaluation Target:** Multi-turn conversation systems, action groups, tool invocations, and agent reasoning traces.
*   **Core Architectural Evaluators:**
    *   **Trajectory Evaluators:** Validates function-calling paths against expected gold-standard behaviors:
        *   *TrajectoryExactOrderMatch:* Strict verification that all listed tools were invoked in exact, chronological succession without insertions.
        *   *TrajectoryInOrderMatch:* Verifies structural milestones are achieved sequentially while permitting intermediate exploratory tool checks.
        *   *TrajectoryAnyOrderMatch:* Ensures all requested data lookup tools were triggered by session end, irrespective of execution timing.
    *   **Session-Level Evaluators:** Aggregates overall conversation resolution using macro properties like **GoalSuccessRate**, **Helpfulness**, and **ResolutionRate** over the entire chat timeline.
*   **Deployment Options:** Can ingest trace pools asynchronously via offline batch jobs mapped to specific **Amazon CloudWatch Logs** prefixes, or process samples in real-time from active runtime streams.

---

## 💡 Quick Exam Architectural Cheat-Sheet

*   **Scenario Blueprint:** *Evaluating chunk sizes, overlap windows, semantic chunking boundaries, or metadata vector filtering before text synthesis.*  
    👉 **Answer:** **Bedrock Knowledge Base Retrieve-Only Evaluation Job** (`ContextRelevance`, `ContextCoverage`).
*   **Scenario Blueprint:** *Auditing systemic hallucinations, reference source verification, or citation metrics within an interactive document lookup tool.*  
    👉 **Answer:** **Bedrock Knowledge Base Retrieve-and-Generate Evaluation Job** (`Faithfulness`, `CitationCoverage`).
*   **Scenario Blueprint:** *Validating specific tool invocation sequences, verification compliance order, or conversational goal resolution over multi-turn interactions.*  
    👉 **Answer:** **Amazon Bedrock AgentCore Evaluations** (Trajectory or Goal Evaluators).
*   **Scenario Blueprint:** *Benchmarking basic linguistic capability, summarization limits, or toxicity levels of a newly fine-tuned base model.*  
    👉 **Answer:** **Bedrock Automatic Model Evaluation Job**.
*   **Scenario Blueprint:** *Assessing nuanced elements like alignment with corporate brand voice, emotional empathy, or highly fluid stylistic constraints.*  
    👉 **Answer:** **Bedrock Model Evaluation Job using a Human Workforce** (Private or AWS Managed).