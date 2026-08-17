# Structure Decisions

Two source documents describe this project and they disagree in several places:

- `AI_Clinical_Documentation_Assistant_Brief_SRS_Full_System_Specification.pdf` — the SRS
- `hackathon-structure-and-endpoints.md` — a trimmed hackathon build plan

SRS §34 states that endpoint names, table names and folder names are engineering decisions,
and that if the team changes them the SRS should be versioned so developers and AI coding
tools share one source of truth. This file records the decisions taken. **Where this file
and the hackathon markdown disagree, this file wins.**

## Decisions

### 1. Naming follows the SRS, not the pipeline steps

The hackathon doc named packages `step1_input`, `step2_nlp`, `step3_memory`, `step4_docgen`.
Dropped. Every endpoint, database table and SRS module is domain-named, and step numbering
does not survive contact with the code — "Step 3" is already three separate concerns
(memory / conflicts / retrieval). One vocabulary: the module list in SRS §10.

### 2. Layers hold shared state; modules hold behaviour

SRS §10.1's tree lists both layer directories (`schemas/`, `models/`, `repositories/`) and
feature directories (`memory/`, `conflicts/`, `retrieval/`), which leaves "where does the
memory schema live?" undefined. Resolved as:

- `schemas.py`, `models.py`, `repositories.py`, `core/` — shared, cross-module, frozen early
- `services/*.py` — one file per domain module, holds that module's behaviour
- `api/v1/*.py` — routers only, no business logic

### 3. File count is sized for 2–3 developers

`ai/` is flat files rather than the four sub-packages in SRS §10.1, and `models`, `schemas`
and `repositories` are single files rather than directories. Fewer, larger files beat deep
trees at this team size. Split any file that genuinely becomes a merge-conflict hotspot.

### 4. Celery is structured for real, run eagerly in development

Pipeline work lives in `app/workers/` as real Celery tasks (SRS §20), but development runs
them eagerly in-process so there is no broker to debug during the build. Redis is in
`docker-compose.yml` from day one. Flipping to a real broker is a config change, not a
rewrite.

### 5. AWS S3 + Textract are the storage and extraction path

Confirmed available, so `ai/s3.py` and `ai/textract.py` are real adapters rather than
placeholders behind an abstraction. Gemini VLM handles handwriting and multilingual input;
Gemini LLM handles contextualization and generation.

### 6. Next.js only — no Streamlit

The hackathon doc proposed a shared Streamlit app at `demo_ui/`. Dropped in favour of the
Next.js dashboard in SRS §9. There is no fallback demo UI, so the dashboard is on the
critical path — treat any slip there as a schedule risk, not a polish item.

### 7. Endpoints follow the SRS

`/documents`, `/documents/{id}/status`, `/documentation/*` and the rest of SRS §15–18. The
hackathon doc's `/ingest/*` and `/nlp/*` are not used.

## Freeze order

Contracts before code, per SRS §29: `schemas.py` and `models.py` are frozen first. After the
freeze, backend, AI and frontend work proceed in parallel. Do not silently change a frozen
schema — change it in a reviewed PR that updates this repo and the SRS together.
