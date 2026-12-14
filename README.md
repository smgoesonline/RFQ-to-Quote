---

### `README.md` for `RFQ-to-Quote`

```markdown
# Automated RFQ-to-Quote Pipeline (Hybrid RAG + Reranking + FastAPI)

An end-to-end B2B industrial procurement assistant that parses unstructured Request for Quote (RFQ) emails, retrieves matching SKUs from a parts catalogue using Hybrid Search (BM25 + FAISS Dense Embeddings + Cross-Encoder Reranking), enforces deterministic spec validation, and exposes a FastAPI endpoint with human-in-the-loop audit logging.

## Architecture & Workflow
1. **Catalogue Ingestion & Indexing:** Parses structured product pages (`ball bearings`, `oil seals`, `hex bolts`, `v-belts`, `gate valves`) into SKU chunks with page provenance, indexed via both **BM25 (`rank-bm25`)** and **`all-MiniLM-L6-v2` + FAISS (`IndexFlatIP`)**.
2. **Two-Stage Hybrid Retrieval:** Fuses sparse keyword and dense semantic rankings using **Reciprocal Rank Fusion (RRF)** and reranks top candidates with **`cross-encoder/ms-marco-MiniLM-L-6-v2`** to handle industry aliases (e.g., `SS316` → `stainless steel`, `NBR` → `nitrile`, `DN25` → `25 mm gate valve`) and typos.
3. **Rule-Based Spec Extraction & Guardrails:** Extracts part type, dimensions (`mm`, `M`, `DN`), material, and quantity via regex patterns, classifying each line item into `MATCHED`, `REVIEW`, or `NO_MATCH` to prevent false-positive auto-quotes on out-of-catalogue specs.
4. **Retrieval Benchmarking:** Evaluates `bm25`, `vector`, `hybrid` (RRF), and `rerank` across **Hit@1**, **Hit@3**, **MRR**, and **latency (ms/query)**, alongside end-to-end exact-match accuracy and false-accept rates on adversarial out-of-catalogue queries.
5. **Human-in-the-Loop Approval & API:** Exposes a `/quote` REST endpoint via **FastAPI** and enforces an approval gate (`audit_log.jsonl`) requiring all `REVIEW` / `NO_MATCH` lines to be resolved before quote sign-off.

## Repository Structure
```text
├── RFQ_to_Quote.ipynb    # Indexing, hybrid search, spec validation, evals & FastAPI demo
└── README.md
