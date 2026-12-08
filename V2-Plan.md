# MedRAG V2: Agentic Radiology Evidence Review System

## 1. Project Overview

MedRAG V2 is a clinical evidence review application that helps clinicians review radiology studies using a curated library of existing cases.

A user uploads a radiology image and its corresponding report. The system retrieves relevant cases using multimodal and lexical search, evaluates the supporting evidence, and generates a structured review containing observations, possible discrepancies, and proposed report edits.

The system is designed to support clinical decision-making, not replace it. It must clearly communicate uncertainty, distinguish retrieved evidence from observations about the current study, and allow clinicians to accept, reject, or edit every proposed change. It must never present its output as a confirmed diagnosis or automatically modify the original report.

### Primary objectives

- Support radiology image and report uploads.
- Retrieve relevant cases using image, text, and lexical search.
- Generate structured evidence-backed review suggestions.
- Communicate uncertainty and abstain when evidence is insufficient.
- Allow clinicians to review and manage every proposed change.
- Maintain traceability across uploaded studies, retrieved evidence, model outputs, and clinician decisions.

## 2. System Architecture

The application will use a containerized, service-oriented architecture.

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React | Study upload, review workspace, evidence presentation, and clinician feedback |
| API | FastAPI | Request handling, validation, job creation, and review APIs |
| Workflow orchestration | Pydantic AI | Typed model interactions, tool execution, and workflow control |
| Background workers | Python | Asynchronous review and retrieval processing |
| Database | PostgreSQL | Persistent application data and source of truth |
| Vector search | FAISS | Dense image and text similarity search |
| Lexical search | ParadeDB `pg_search` | BM25-based retrieval |
| Object storage | MinIO | Original uploads and derived image storage |
| LLM inference | llama-server | Local model inference through a provider-neutral interface |
| Reverse proxy | Nginx | Public entry point, frontend serving, and API routing |
| Monitoring | Prometheus and Grafana | Metrics collection, dashboards, and service monitoring |
| Documentation | Sphinx and GitHub Pages | Technical documentation and project reference |

All services will run in Docker containers. Persistent data will be stored in named Docker volumes.

Nginx will be the only publicly exposed service. PostgreSQL, MinIO, inference services, workers, and monitoring endpoints will remain on private Docker networks.

Non-secret configuration will be maintained in a validated YAML configuration file. Passwords, API credentials, and other sensitive settings will be supplied through Docker secrets.

### High-level architecture

```text
                         User
                          |
                          v
                    React Frontend
                          |
                          v
                    Nginx Gateway
                          |
                          v
                      FastAPI
                          |
             +------------+------------+
             |            |            |
             v            v            v
         PostgreSQL     MinIO      Job Queue
             |                         |
             |                         v
             |                    Background
             |                      Worker
             |                         |
             |              +----------+----------+
             |              |          |          |
             |              v          v          v
             |            FAISS     PostgreSQL  llama-server
             |          Retrieval   BM25 Search   |
             |              |          |          |
             |              +----------+----------+
             |                         |
             |                         v
             |                   Evidence Pack
             |                         |
             |                         v
             |                    Final Review
             |                         |
             +-------------------------+
                          |
                          v
                  Clinician Review
```

## 3. API and Background Job Architecture

The review workflow involves multiple model calls, retrieval operations, and potentially expensive inference tasks. These operations must not depend on the lifetime of an HTTP request.

### 3.1 Persistent job processing

Use a PostgreSQL-backed job queue initially, avoiding the need to introduce Redis, Celery, or additional infrastructure before they become necessary.

Workers will claim jobs using:

```sql
SELECT ...
FROM jobs
WHERE status = 'queued'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

Job claiming and state transitions must be performed transactionally. Workers should use leases so that jobs abandoned by crashed workers can be recovered.

The submission workflow will be:

```text
POST /api/reviews
        |
        v
Validate request
        |
        v
Store original uploads in MinIO
        |
        v
Create review and job records
        |
        v
Return job_id
        |
        v
Background worker processes job
        |
        v
Persist progress and final review
        |
        v
Clinician reviews result
```

The API should return `202 Accepted` with a `job_id` for successfully submitted asynchronous reviews.

### 3.2 Job lifecycle and reliability

Implement the following capabilities:

- **Idempotency:** Accept idempotency keys to prevent duplicate review submissions.
- **Retries:** Use controlled retry policies with exponential backoff for transient failures.
- **Worker leases:** Allow abandoned jobs to be recovered after worker failures.
- **Dead-letter handling:** Move permanently failed jobs into a terminal failure state for inspection.
- **Cancellation:** Allow users to cancel jobs that have not completed.
- **Timeouts:** Define execution timeouts for individual stages and the overall workflow.
- **Persistent progress:** Store job state and progress events in PostgreSQL.
- **Recovery:** Resume or safely restart eligible jobs after API, worker, or inference service failures.

Define explicit job states, such as:

`queued → running → completed`

Additional terminal or intermediate states should include `failed`, `cancelled`, and `awaiting_clinician_review`.

### 3.3 API endpoints

The initial API should include:

| Endpoint | Purpose |
|---|---|
| `POST /api/reviews` | Submit a study for review |
| `GET /api/reviews/{review_id}` | Retrieve a review |
| `GET /api/jobs/{job_id}` | Retrieve job status and progress |
| `GET /api/jobs/{job_id}/events` | Subscribe to job progress using SSE |
| `POST /api/jobs/{job_id}/cancel` | Request job cancellation |
| `POST /api/reviews/{review_id}/decisions` | Submit clinician decisions |
| `GET /api/cases/{case_id}` | Retrieve supporting case information |

The API must validate all incoming data using Pydantic schemas.

### 3.4 Server-Sent Events

Use Server-Sent Events (SSE) for real-time progress updates. The workflow primarily requires one-way communication from the backend to the frontend.

Example progress stages:

1. Job created
2. Validating input
3. Generating search plan
4. Retrieving evidence
5. Reranking evidence
6. Evaluating evidence sufficiency
7. Generating review
8. Awaiting clinician review
9. Completed

Implement heartbeat events, automatic reconnection, and event replay using event IDs. Support the `Last-Event-ID` header so that a refreshed browser can retrieve missed events.

Polling through `GET /api/jobs/{job_id}` should remain available as a fallback.

Configure Nginx to disable proxy buffering for SSE endpoints and set appropriate connection and proxy timeouts.

## 4. Agent Workflow and Model Architecture

Use Pydantic AI for typed model interactions, structured outputs, and workflow orchestration.

The agent must operate within a controlled set of approved tools. It must not generate SQL, execute arbitrary commands, or access unrestricted application functionality.

### 4.1 Input validation

The workflow begins by validating the submitted image, report, and associated metadata.

The system should verify:

- Required input fields are present.
- Uploaded files have supported formats and valid content.
- Image and report data can be processed.
- The request satisfies configured file-size and input constraints.

Original uploads must remain unchanged.

### 4.2 Search plan generation

Use **Qwen 3.5 0.8B** to generate a structured search plan.

The plan should contain:

- Text search queries.
- Relevant keywords.
- Important clinical concepts.
- Required evidence fields.
- Search constraints derived from the submitted report.

Validate the generated plan using Pydantic before executing any retrieval operations.

The agent may only invoke explicitly approved retrieval tools.

### 4.3 Evidence retrieval

Execute the following retrieval operations in parallel:

1. Dense image search using FAISS and MedSigLIP embeddings.
2. Dense text search using FAISS and MedSigLIP embeddings.
3. BM25 lexical search using PostgreSQL and ParadeDB's `pg_search` extension.

The retrieval module should expose a consistent interface independent of the underlying search implementation.

### 4.4 Ranking and reranking

Use Reciprocal Rank Fusion (RRF) to combine the retrieved rankings.

RRF is appropriate because it combines ranked lists without assuming that raw scores from different retrieval systems are directly comparable.

For text candidates, apply the medical text cross-encoder:

`ncbi/MedCPT-Cross-Encoder`

The cross-encoder must only receive supported text inputs. Do not pass image embeddings into the model.

Keep image similarity, text relevance, BM25 relevance, and cross-encoder scores as separate retrieval signals. Do not treat these scores as interchangeable.

After ranking and reranking:

- Remove duplicate cases.
- Select the strongest relevant candidates.
- Preserve case IDs and retrieval metadata.
- Extract compact report excerpts and relevant evidence.
- Construct a structured evidence pack for the final review stage.

### 4.5 Evidence sufficiency assessment

Before generating the final review, evaluate whether the retrieved evidence is sufficient and relevant.

The system should be able to return an explicit insufficient-evidence outcome.

A lack of strong retrieval results must not be compensated for by generating more confident or speculative claims.

### 4.6 Final review generation

Use **Qwen 3.5 0.8B** to generate the final structured review using:

- The submitted radiology image.
- The original report.
- The validated evidence pack.
- The evidence sufficiency assessment.

The output schema should distinguish:

| Field | Description |
|---|---|
| Observations | Findings identified in the submitted study |
| Possible discrepancies | Potential inconsistencies or omissions in the original report |
| Proposed edits | Suggested changes to report wording |
| Supporting evidence | Retrieved case IDs and relevant excerpts |
| Uncertainty | Confidence limitations and unresolved questions |
| Evidence sufficiency | Whether sufficient supporting evidence was retrieved |
| Review status | Pending clinician review, accepted, rejected, or edited |

The system must distinguish observations about the current study from findings reported in retrieved cases. Similarity to an existing case is not proof that the same finding exists in the submitted image.

### 4.7 Output validation and safety

Validate the final response against its Pydantic schema.

Additionally:

- Confirm that every cited case ID exists.
- Confirm that important claims are supported by the supplied evidence pack.
- Ensure proposed edits are linked to their supporting evidence.
- Preserve uncertainty and insufficient-evidence outcomes.
- Prevent unsupported claims from being presented as established findings.
- Require clinician review before any proposed edit is accepted.

The original report must remain unchanged. Clinician decisions and edited versions must be stored separately.

## 5. Inference Architecture

Use a provider-neutral LLM interface so that the application, prompts, output schemas, and frontend do not depend on a specific inference provider.

The initial inference implementation will use `llama-server`.

### 5.1 Model integration

The initial model configuration will use quantized GGUF distributions of Qwen 3.5 0.8B.

The inference adapter must provide a consistent contract for:

- Model initialization and readiness.
- Text generation.
- Multimodal input where supported.
- Structured output generation.
- Timeout and error handling.
- Model metadata and version reporting.

### 5.2 Multimodal compatibility validation

The GGUF distribution and llama.cpp multimodal capabilities must be verified before committing to the final inference architecture.

Specifically, validate:

- The exact Qwen 3.5 model version.
- GGUF conversion compatibility.
- Image preprocessing and input requirements.
- llama.cpp build and multimodal support.
- Compatibility with JSON-schema or grammar-constrained generation.

Multimodal support in llama.cpp must not be assumed to work identically across model versions and builds.

If the selected model and runtime combination cannot reliably support the required image input path, the inference adapter should allow an alternative compatible provider without requiring changes to the application workflow.

### 5.3 Structured generation

Use JSON-schema constrained decoding or grammar-based generation when supported by the selected model and runtime.

Pydantic validation remains mandatory because constrained decoding does not guarantee factual correctness or evidence support.

### 5.4 Model lifecycle

- Store model weights in persistent cache volumes.
- Avoid downloading weights on every container restart.
- Warm models before marking the inference service ready.
- Expose health and readiness endpoints.
- Track model versions and inference configuration with each review.

## 6. Data and Retrieval Architecture

### 6.1 PostgreSQL

PostgreSQL will be the primary source of truth for application data.

It should store:

- Case metadata.
- Study and series metadata.
- Original report content.
- Findings and annotations.
- Object-storage references.
- Evidence references.
- Job states and progress events.
- Generated review results.
- Clinician decisions and edits.
- Model and retrieval index versions.

FAISS must not be treated as the authoritative case database.

### 6.2 MinIO

MinIO will provide S3-compatible object storage.

It will store:

- Original radiology uploads.
- Original report files, where applicable.
- Derived images and image representations.
- Any other generated artifacts required by the workflow.

Preserve the original source bytes. Store object keys, metadata, and relationships in PostgreSQL.

### 6.3 FAISS

FAISS will provide dense vector search for image and text retrieval.

Treat each FAISS index as a persistent, versioned artifact managed through a dedicated retrieval module.

Maintain an index manifest containing:

```json
{
  "index_name": "medsiglip_image_v1",
  "embedding_model": "google/medsiglip-448",
  "embedding_dimension": 0,
  "metric": "cosine",
  "normalization": "l2",
  "index_version": 1,
  "created_at": "...",
  "case_count": 10000
}
```

The embedding dimension shown above is a placeholder. Confirm it against the actual selected model implementation before creating the index.

The manifest should also record relevant model and preprocessing versions so that indexes can be reproduced and rebuilt when necessary.

### 6.4 BM25 search

Use PostgreSQL with ParadeDB's `pg_search` extension for BM25 lexical retrieval.

Keep the lexical-search interface independent of ParadeDB so that the underlying implementation can be replaced without changing the agent workflow.

## 7. Frontend and Clinician Review Workspace

Build the frontend in React as a focused workspace for reviewing the original study, generated suggestions, and supporting evidence.

Organize the interface into four primary areas:

| Section | Content |
|---|---|
| Original study | Uploaded radiology image and study metadata |
| Original report | Unmodified submitted report |
| AI review | Observations, possible discrepancies, uncertainty, and proposed edits |
| Supporting evidence | Retrieved cases, report excerpts, images, and retrieval signals |

### 7.1 Evidence presentation

Each evidence card should display:

- Case ID.
- Relevant image or image preview.
- Report excerpt.
- Retrieval rank.
- Image similarity.
- Text retrieval relevance.
- BM25 and cross-encoder signals, where applicable.

Display retrieval signals separately rather than combining them into an unexplained confidence score.

### 7.2 Review interactions

For every proposed edit, the clinician must be able to:

- Accept the suggestion.
- Reject the suggestion.
- Edit the suggested wording.

Persist each decision and associate it with the relevant review and proposed change.

The interface must clearly distinguish AI-generated content from the original report and clinician-edited content.

### 7.3 Workflow visibility

Display progress through the review stages, including validation, search planning, retrieval, reranking, evidence assessment, and generation.

Provide an explicit inconclusive or insufficient-evidence state.

The user should be able to refresh or revisit a review without losing its status or progress history.

## 8. Testing and Evaluation

Automated testing must be included from the beginning of development and integrated into CI.

### 8.1 Unit tests

Cover:

- Configuration validation.
- Pydantic input and output schemas.
- Search plan validation.
- RRF ranking logic.
- Duplicate removal.
- Evidence selection.
- Job creation and state transitions.
- Retry and lease behavior.
- Clinician decision handling.

### 8.2 Integration tests

Test interactions between:

- FastAPI and PostgreSQL.
- FastAPI and MinIO.
- Background workers and the persistent job queue.
- Retrieval modules and FAISS.
- BM25 search and ParadeDB.
- Inference adapters and llama-server.

Use mock model responses where deterministic testing is required.

### 8.3 End-to-end tests

Cover the complete workflow:

```text
Upload image and report
          |
          v
Validate input
          |
          v
Create review job
          |
          v
Generate search plan
          |
          v
Retrieve and rerank evidence
          |
          v
Assess evidence sufficiency
          |
          v
Generate structured review
          |
          v
Validate output
          |
          v
Clinician accepts, rejects, or edits
```

Include failure scenarios such as:

- Invalid uploads.
- Empty retrieval results.
- Duplicate submissions.
- Inference timeouts.
- Inference service failures.
- Worker restarts.
- Invalid model output.
- Missing or invalid evidence references.
- Job cancellation.
- Insufficient evidence and abstention.

### 8.4 Retrieval and model evaluation

Maintain a curated evaluation dataset with appropriate data governance and access controls.

Evaluate retrieval quality using metrics such as Recall@K, Precision@K, MRR, and nDCG.

Evaluate the generated reviews for:

- Evidence support.
- Accuracy of cited case references.
- Relevance of proposed edits.
- Unsupported or speculative claims.
- Appropriate uncertainty and abstention.
- Consistency of structured output.

Record latency, throughput, resource usage, and failure rates for the retrieval and inference stages.

Establish evaluation criteria before using the system in any clinical workflow. Passing software tests alone does not establish clinical validity.

## 9. Monitoring, Logging, and Deployment

Use Docker Compose or an equivalent container orchestration setup for local deployment.

### 9.1 Monitoring

Deploy Prometheus and Grafana with persistent storage.

Provision dashboards and data sources through version-controlled configuration files.

Monitor:

- Service availability and health.
- Job queue length and processing times.
- Job success and failure rates.
- Retrieval activity and latency.
- Model inference latency.
- Evidence sufficiency and abstention rates.
- Worker activity.
- Memory and CPU utilization.
- Storage utilization.

Avoid high-cardinality Prometheus labels such as raw search queries, report contents, job IDs, or case IDs.

### 9.2 Logging

Use structured JSON logs containing relevant operational metadata:

- Request IDs.
- Job IDs.
- Review IDs.
- Workflow stage.
- Model and index versions.
- Stage execution times.
- Error categories and details.

Do not place raw patient information, report text, or other sensitive clinical data in ordinary application logs.

### 9.3 Deployment and security

- Expose only Nginx publicly.
- Keep internal services on private Docker networks.
- Configure HTTPS termination at Nginx.
- Apply upload size limits and suitable proxy timeouts.
- Disable proxy buffering for SSE endpoints.
- Use Docker secrets for credentials.
- Persist PostgreSQL, MinIO, FAISS, and model cache data using named volumes.
- Implement authentication and authorization before exposing clinical data to users.
- Maintain an audit trail of review access and clinician decisions.

## 10. Documentation and CI

Use Sphinx to maintain the project's technical documentation and publish it through GitHub Pages.

Documentation should include:

- Project overview and architecture.
- Service responsibilities and deployment instructions.
- API reference.
- Configuration and environment setup.
- Database and storage design.
- Agent workflow and model integration.
- Retrieval and indexing architecture.
- Testing methodology and results.
- Retrieval and inference benchmarks.
- Known limitations and compatibility requirements.

Set up CI to run automated checks on every relevant pull request and code update.

The CI pipeline should include:

- Formatting and linting.
- Static checks and type validation.
- Unit tests.
- Integration tests where supported.
- Application and container build checks.

Display the CI test status using a badge in the repository README.

## 11. Implementation Phases

### Phase 1: Foundation and Infrastructure

- Create the repository structure.
- Establish the Docker environment.
- Configure FastAPI and React.
- Set up PostgreSQL and MinIO.
- Implement validated YAML configuration and Docker secrets.
- Configure Nginx and private service networking.
- Establish CI and initial automated tests.

**Deliverable:** A running application foundation with persistent database and object storage.

### Phase 2: Persistent Job Processing

- Implement review and job records.
- Build the PostgreSQL-backed job queue.
- Add worker leasing, retries, idempotency, and cancellation.
- Implement persistent progress events.
- Add job-status and SSE endpoints.
- Implement frontend progress tracking.

**Deliverable:** An asynchronous review workflow that can recover from service and worker restarts.

### Phase 3: Retrieval Infrastructure

- Integrate the selected MedSigLIP model.
- Implement image and text embedding generation.
- Build FAISS indexes and version manifests.
- Configure ParadeDB BM25 search.
- Implement parallel retrieval.
- Add RRF ranking, MedCPT reranking, and duplicate removal.
- Build the structured evidence pack.

**Deliverable:** A working multimodal and lexical retrieval pipeline.

### Phase 4: Agent and Inference Integration

- Validate Qwen 3.5 0.8B and its GGUF distribution.
- Verify multimodal compatibility with the selected llama.cpp build.
- Implement the provider-neutral inference adapter.
- Integrate Pydantic AI.
- Implement structured search planning.
- Implement evidence sufficiency assessment.
- Generate and validate structured review outputs.

**Deliverable:** An end-to-end agent workflow that generates evidence-backed review suggestions and supports abstention.

### Phase 5: Frontend Review Workspace

- Build the study and image viewer.
- Display the original report.
- Implement AI review and proposed edits.
- Build supporting evidence cards.
- Add clinician accept, reject, and edit interactions.
- Persist clinician decisions and review history.

**Deliverable:** A complete clinician-facing review workspace.

### Phase 6: Evaluation, Monitoring, and Documentation

- Expand unit, integration, and end-to-end test coverage.
- Build the retrieval and model evaluation pipeline.
- Integrate Prometheus and Grafana.
- Add structured logging and operational dashboards.
- Benchmark retrieval and inference performance.
- Complete Sphinx documentation and GitHub Pages deployment.
- Finalize CI and the repository README.

**Deliverable:** A tested, monitored, documented, and reproducible V2 application.

## 12. Key Technical Constraints and Decisions

The following items must be verified or maintained throughout implementation:

1. **Multimodal inference compatibility:** Confirm that the chosen Qwen 3.5 GGUF model, llama.cpp build, and image processing path work together before finalizing the inference architecture.

2. **Model output reliability:** Use constrained decoding where supported, but always perform Pydantic validation and evidence-support checks.

3. **Retrieval separation:** Keep image similarity and text relevance as distinct signals. The MedCPT cross-encoder is used for text reranking, not image embeddings.

4. **Database as source of truth:** PostgreSQL owns application and case metadata. FAISS indexes are rebuildable, versioned retrieval artifacts.

5. **Persistent workflow execution:** Reviews must survive API and worker restarts. Do not rely on in-process background tasks for the main workflow.

6. **Clinical oversight:** The system provides evidence review and suggested report edits, not autonomous diagnosis or report modification. Clinician decisions remain explicit and auditable.

7. **Evaluation before deployment:** Retrieval quality, evidence support, abstention behavior, and model performance must be measured on a governed evaluation dataset before considering clinical use.

## 13. Expected Outcome

MedRAG V2 will provide an end-to-end radiology evidence review workflow combining multimodal retrieval, lexical search, agent-driven orchestration, and structured LLM generation.

The final system will provide clinicians with relevant historical cases, transparent retrieval signals, evidence-linked review suggestions, and explicit uncertainty indicators. Persistent job processing, data versioning, automated testing, monitoring, and documentation will make the application reproducible, maintainable, and extensible.