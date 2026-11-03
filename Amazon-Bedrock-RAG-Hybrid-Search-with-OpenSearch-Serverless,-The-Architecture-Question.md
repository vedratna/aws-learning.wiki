# AWS Generative AI Specialty: RAG Hybrid Search with OpenSearch Serverless

A technical architectural scenario and breakdown focusing on high-dimensional vector embeddings, hybrid search queries, and serverless data streaming constraints within the Amazon OpenSearch ecosystem.

---

## ❓ The Architecture Question

A media archive company is building a RAG search service for transcripts and captions. The embedding model produces 12,288-dimension vectors. Search requests must combine semantic similarity with keyword terms and nested rights metadata. New documents must be searchable within 30 seconds. The team wants to minimize index-engine tuning and shard management.

### Which TWO architecture choices meet these requirements? (Select TWO.)

1. Create a managed OpenSearch Service domain with `knn_vector` fields and tune primary shards for low-latency search.
2. Create separate managed k-NN indexes for transcripts, captions, and rights metadata with application-side result merging.
3. **Run vector retrieval with full-text clauses and nested rights filters in the same Serverless vector collection.** *(Correct)*
4. **Create an OpenSearch Serverless NextGen vector search collection for the embedding indexes.** *(Correct)*
5. Create a Classic Serverless vector collection and rely on its default refresh interval for new documents.

---

## 💡 Detailed Explanation of the Solution

The requirements outline a need to support massive high-dimensional vector embeddings (**12,288 dimensions**), execute complex **hybrid queries** (semantic k-NN similarity combined with lexical keyword terms and metadata filtering), make new documents searchable **within 30 seconds**, and **minimize index tuning and shard management** overhead.

Here is why **Choices 3 and 4** represent the ideal AWS solution architecture:

### 🚀 Choice 4: OpenSearch Serverless NextGen Vector Search
To completely eliminate manual primary shard provisioning, index tuning, and cluster capacity scaling, the team should leverage **Amazon OpenSearch Serverless**. 

Specifically, the newer **NextGen** serverless vector architecture delivers a significantly faster data ingestion-to-search visibility refresh rate (a **5-second refresh interval** for vector search collections). This comfortably beats the strict requirement for new documents to be searchable **within 30 seconds**.

### 🔍 Choice 3: Single Collection Co-location
The vector search engine in OpenSearch Serverless easily accommodates high dimensions (supporting up to **16,000 dimensions** natively). 

Furthermore, it natively allows the co-location of dense vectors alongside descriptive text data types (captions/transcripts) and structural metadata fields (nested rights matrices). This enables developers to execute high-performance, single-pass hybrid queries containing vector distance operators, full-text clauses, and Boolean metadata filters simultaneously inside the exact same collection—eliminating the need for duplicate or separated indexes.

---

## ⚖️ Evaluation of Options

### Option 3 is CORRECT
* **Unified Query Execution:** Co-locating your dense vectors with standard text and boolean metadata fields eliminates data duplication, avoids cross-index synchronization delays, and enables unified hybrid searches.

### Option 4 is CORRECT
* **Zero-Management Scaling:** Serverless completely abstracts away shard configurations and capacity management. The NextGen vector engine features a rapid 5-second data visibility refresh rate, satisfying the 30-second searchable constraint.

### Option 1 is INCORRECT
* **High Operational Overhead:** Using a standard OpenSearch Service managed domain forces the engineering team to manually design sharding strategies, map node instance types, and continuously fine-tune index configurations, violating the explicit requirement to *minimize index-engine tuning and shard management*.

### Option 2 is INCORRECT
* **High Complexity & Poor Performance:** Distributing transcripts, captions, and rights fields across individual separate k-NN indexes and attempting to manually write application-side logic to stitch, normalize, and rank results together adds massive engineering debt and latency compared to a native single-index hybrid query execution layer.

### Option 5 is INCORRECT
* **Fails Latency Threshold:** The "Classic" (prior generation) OpenSearch Serverless vector collection architecture uses a much slower data visibility refresh interval of **60 seconds**. New documents indexed into a Classic collection would fail to meet the strict requirement of being searchable within 30 seconds.

---

## 📖 Sources & Technical References

* **Amazon OpenSearch Serverless User Guide — Working with vector search collections:** Validates that OpenSearch Serverless supports up to 16,000 dimensions and details the 5-second index refresh rate on NextGen vector collections.
* **AWS Big Data Blog — Next generation of Amazon OpenSearch Serverless:** Confirms the structural performance gains, real-time data ingestion visibility, and architectural benefits of the built-from-scratch serverless vector engine for AI agents and RAG systems.
