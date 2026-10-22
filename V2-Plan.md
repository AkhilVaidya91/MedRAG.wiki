# MedRAG V2: Agentic Radiology Evidence Review System

## Purpose and system design

Build MedRAG V2 from an empty repository as a clinical evidence review application. A user uploads a radiology image and report. The application searches a curated case library and returns a structured review with proposed changes and supporting evidence. It must show uncertainty and allow a clinician to accept, reject, or edit each proposed change. It must not present its output as a confirmed diagnosis.

Use FastAPI for the public API, and React for the interface. PostgreSQL in Docker stores case metadata, reports and image paths. FAISS stores dense search embedding indexes. MinIO provides S3-compatible storage for images. Run all services in Docker and persist data in named Docker volumes. Keep non-secret settings in one validated YAML configuration file. Supply passwords and credentials through Docker secrets.

Nginx as the single public entry point for the application, serving the React frontend and reverse-proxying API requests to FastAPI. Configure upload size limits, HTTPS termination, and suitable proxy timeouts, with buffering disabled for server-sent event endpoints. Expose only Nginx publicly and keep PostgreSQL, MinIO, inference services, and monitoring endpoints on private Docker networks.

## Agent workflow and model roles

Use Pydantic AI for typed model calls and workflow control. First validate the request and input its image and report. Ask Gemma 3 4B to return a structured search plan with text queries, keywords and required evidence fields. Validate the plan and execute only approved tools. The agent must not generate SQL or call arbitrary tools.

Run dense image search, dense text search, and BM25 lexical search in parallel. For text and image embeddings, MedSigLip is used. Combine the ranked lists with Reciprocal Rank Fusion (RRF), which uses ranks instead of assuming that different raw scores are comparable. Apply a medical text cross-encoder, `ncbi/MedCPT-Cross-Encoder`, to rerank the strongest text candidates. Keep image similarity and text relevance as separate signals. Remove duplicates and pass a compact evidence pack with case IDs and report excerpts to the next stage.

Use Kev as a decision service, not as the model that writes the clinical review. Its Qwen3.5-based model family, LoRA adapter, and pointer head can support bounded choices such as `search_again`, `evidence_sufficient`, or `abstain`. Connect through its TypeSafe-compatible `/v1/systemone` endpoint. Hide this API behind a typed adapter. Run the selected Kev model on the target CPU or production GPU hardware. This will be a separate service of its own, just like the embedding model MedSigLIP would be an independent service not on the same web server.

Gemma 3 4B generates the final structured review from the image, report, and selected evidence. Separate observations, possible discrepancies, proposed edits, supporting case IDs, uncertainty, and review status. Include an insufficient-evidence outcome. Validate the output schema, confirm that cited cases exist, and check that each important claim is supported by the evidence pack. A similar case is not proof that the same finding exists in the current image.

## Interchangeable inference services

Provide one provider-neutral LLM interface with two backends. Development uses a containerized llama.cpp CPU server. Production uses a containerized vLLM GPU server. The application, prompts, schemas, and frontend must use the same contract. Select the backend in the central YAML file.

Use structured decoding to reduce malformed outputs. vLLM supports JSON-schema constrained output for supported model and runtime combinations. Verify it with the pinned Gemma 3 and vLLM versions at startup. Use llama.cpp's supported JSON-schema or grammar mode if nd where compatible. Keep Pydantic validation because constrained decoding does not guarantee factual correctness. Store model weights in a persistent cache volume, warm the model before readiness, and do not download weights on each restart.

## Data and retrieval

Store original uploads and derived images in MinIO. Keep object keys and metadata in PostgreSQL and preserve the source bytes. Build FAISS indexes for vector store and RAG. Use PostgreSQL with ParadeDB's `pg_search` extension for BM25. Keep the lexical-search interface independent of the underlying implementation.

## Interface and review workflow

Build a focused workspace that shows the image, original report, proposed review, and evidence cards. Each evidence card should show the case ID, image, report excerpt, rank, and retrieval signals. Display progress through validation, retrieval, reranking, decision, and generation. Include an inconclusive result. Return a job ID for long requests and use polling or server-sent events to show progress.

## Tests and evaluation

Include automated tests from the start. Unit tests cover configuration, RRF, query planning, output schemas, and job-state changes. Integration tests cover PostgreSQL, MinIO, FAISS, and model adapters. End-to-end tests cover upload through final review, including timeouts, empty retrieval, invalid output, and abstention.

## Monitoring, deployment, and delivery

Run Prometheus, Grafana, and log collection in Docker, with persistent volumes. Provision dashboards and data sources from version-controlled files. Use structured JSON logs with request IDs, job IDs, model and index versions, and stage timings. Monitor service health, queue length, retrieval activity, model latency, errors, abstentions, and GPU memory when available. Use Loki and Grafana Alloy for logs. Avoid high-cardinality Prometheus labels such as raw queries and case IDs. Finally, the code documentation for this project will be available in Sphinx documentation - hosted on github pages and the release will be indexed in Zendo with a DOI.