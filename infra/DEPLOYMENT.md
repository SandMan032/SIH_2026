# Deployment Direction — MediScribe AI / AI Clinical Documentation Assistant

**Status:** Agreed direction. This file is the single source of truth for infrastructure.
**Audience:** Six developers and any coding agent working on this repo. Assumes you know Python and
Docker. Assumes you have never run production infrastructure.
**Companion:** [`docs/structure-decisions.md`](../docs/structure-decisions.md) records the repository
layout decisions. This file records the deployment decisions. Where either conflicts with an older
document, these two win.

Following the SRS §1.2 source-discipline convention, judgement calls not supported by the source
documents are marked **[engineering decision]**.

---

## 1. Goals and Non-Goals

### Read this first

This is a **Smart India Hackathon MVP running on synthetic data**. It is not a compliant clinical
deployment, and nothing in this document should be read as claiming otherwise.

| | |
|---|---|
| **No real patient data.** | Every patient record is synthetic. Do not upload a real medical document to this system, not even to test OCR. |
| **No real ABHA / ABDM credentials.** | Tier 1 "verified" facts come from a simulated ABHA fixture (`backend/seeds/abha_tier1.json`). There is no ABDM integration and no sandbox registration. |
| **Not HIPAA or DPDP compliant.** | No BAA with AWS, no DPO, no consent artefacts, no data-retention policy, no breach process, no audit certification. SRS §34 says the same thing: this is an engineering specification, not a regulatory assessment. |
| **Not a production security posture.** | Security controls here (§5) exist to avoid leaking *our own* API keys and to demonstrate correct practice. They are not sufficient for real health data. |
| **Hard budget ceiling: $200 in AWS credits.** | There is no payment method behind this beyond the credits. Exhausting them stops the project, so every sizing decision below is cost-constrained. See §13 — and note that the single biggest lever is **stopping the instance when nobody is using it**, not choosing a smaller one. |

If this project ever moves toward real patient data, deployment must be redesigned from scratch —
encryption key management, access logging, data residency, consent, and retention are all out of
scope here and none of them are "add later" items.

### Goals

1. A judge can walk the full journey — login → create patient → upload document → extraction review →
   memory write → conflict surfaces → retrieval → SOAP draft → physician approval → memory updated —
   without anything crashing.
2. Deploy is repeatable. Any team member can redeploy from a clean instance using this document alone.
3. A bad deploy can be rolled back in under two minutes (§8.4).
4. The application stays structurally ready for Kubernetes without building Kubernetes (§9).

### Non-goals

Multi-tenancy, horizontal scaling, high availability, zero-downtime deploys, disaster recovery,
autoscaling, service mesh, GPU inference, and blue/green rollout. None of these are being built. Each
would be a reasonable ask for a product and an unreasonable ask for a six-person hackathon team.

---

## 2. The Decision: Docker Compose on One EC2 Instance

**We deploy the demo with Docker Compose on a single EC2 instance. Kubernetes (EKS) is documented as
the target architecture in §10 and is deliberately not built.**

This is a sizing decision, not a capability gap. State it that way if a judge asks.

### Why

| Consideration | Finding |
|---|---|
| **Actual demo load** | A handful of judges exercising one patient journey, sequentially, for a few minutes. Peak concurrency is realistically under five requests. Nothing about that workload requires an orchestrator. |
| **Unfamiliar failure modes** | EKS adds a control plane, IRSA trust policies, an ingress controller, node group sizing, and liveness/readiness probe tuning. Each is a new way for the demo to break, and each fails in a way this team has not debugged before. Under time pressure that is the dominant risk. |
| **Opportunity cost** | Hours spent on cluster operations are hours not spent on the Patient Memory Engine — the trust-tiered, append-only, conflict-aware longitudinal memory that is the project's actual research contribution. The infrastructure is not what is being evaluated; the memory engine is. |
| **Nothing required it** | Kubernetes was not required by faculty, by the SIH evaluation criteria, or by any rubric we have been given. It was a self-imposed direction from earlier working notes. On inspection, the scale does not justify it. |
| **Budget** | We have $200 in credits, total. An EKS control plane, two nodes, a NAT gateway and an ALB run about **$244/month — the entire credit gone in 25 days**, before a single line of application work. This alone settles it (§13.7). |

### How to defend it

> "We sized the infrastructure to the problem. The demo is a single-node workload, so we ran it on a
> single node with Compose, and spent the saved time on the memory engine. We documented the EKS
> topology and the constraints the application already satisfies, so migration is a
> manifest-writing exercise rather than a refactor."

That is a stronger and more honest position than an unjustified cluster. An EKS deployment serving
five sequential requests invites the harder question — *why?* — and we would not have a good answer.

**What would change our minds** is in §10.3. It is a short and specific list.

---

## 3. Conflicts Between Source Documents — Resolved

The source documents disagree. Each conflict is resolved below. Superseded guidance is marked
**SUPERSEDED** with a one-line reason. Do not silently follow a superseded document.

### 3.1 Deployment target

| Source | Says |
|---|---|
| SRS §26.2 | Internet → Next.js → FastAPI → PostgreSQL / Redis+Celery / S3+Textract / Gemini. Implies EC2 + Docker, no orchestrator. |
| Earlier working notes | Proposed EKS. |

**Resolution: Docker Compose on a single EC2 instance for the demo. EKS documented as target
architecture only (§10).**

> **SUPERSEDED —** the EKS-now proposal in earlier working notes. Reason: demo load is a handful of
> judges on one patient journey; an orchestrator adds failure modes and consumes hours that belong to
> the Patient Memory Engine, and no rubric requires it.

SRS §26 is compatible with this and needs no change.

### 3.2 Application topology

| Source | Says |
|---|---|
| SRS §8.1 | "Use a modular monolith for the MVP with asynchronous workers… Avoid premature microservices; extract services only if scale or deployment requirements justify it." |
| `hackathon-structure-and-endpoints.md` | One FastAPI app, four step modules; Step 4 calls Step 3 in-process, "same monolith, no HTTP hop needed." |
| `api-endpoint-contracts.md` | Four independently-deployable step services, `/api/v1/step1/…` … `/step4/…`; §3 preamble says "Step 3 and Step 4 services independently deployable and testable in isolation during parallel development." |

**Resolution: modular monolith. One FastAPI image containing all four step modules. One `worker`
image (same code, different entrypoint). Steps call each other as Python function calls, not HTTP.**

> **SUPERSEDED —** the four-independently-deployable-services topology and the `/api/v1/stepN/…` path
> prefixes in `api-endpoint-contracts.md`. Reason: SRS §8.1 explicitly calls the modular monolith, and
> four services means four images, four deploys, four sets of network failures between steps — all
> cost, no benefit at this scale.

**What survives from `api-endpoint-contracts.md`, and it is the valuable part:** the *schemas*.
`Step1Output`, `ClinicalEvent`, `RetrievedContext` and the enums remain the frozen contract between
teams — they are now Pydantic models in `backend/app/schemas.py` and function signatures rather than
HTTP boundaries. The document's stated purpose, letting four teams build in parallel against a stable
interface, is fully preserved. Only the transport changed.

Deployed URL paths follow SRS §15–18 (`/api/v1/documents`, `/api/v1/documentation/generate`, …), which
is what `backend/app/api/v1/` already implements.

### 3.3 Async processing

| Source | Says |
|---|---|
| SRS §20.2, §20.3 | Celery + Redis. `POST /documents` → ProcessingJob → Redis queue → Celery worker → extract → NLP → validate → persist → update job → frontend polls. Eight job states. |
| `hackathon-structure-and-endpoints.md` | A generic in-process job/poll helper in `core.py`, "ONE mechanism, reused by Step 1 and Step 2." |

**Resolution: Celery + Redis, with a real worker container.**

> **SUPERSEDED —** the in-process job/poll helper. Reason: BioClinicalBERT inference and Gemini calls
> take seconds, and running them in the API process blocks request threads — the UI stops responding
> mid-demo, including the poll requests that are supposed to report progress. This holds regardless of
> orchestrator; it is a concurrency decision, not a Kubernetes decision.

**This refines decision 4 in `docs/structure-decisions.md`.** That decision said "Celery structured for
real, run eagerly in development." To be precise:

- **Deployed stack (EC2, and any demo):** a real `worker` container and a real Redis broker. Never eager.
- **Local development and unit tests:** `CELERY_TASK_ALWAYS_EAGER=true` is permitted as a convenience
  so contributors need not run a broker.

Eager mode in a deployed demo would reintroduce exactly the blocking problem this resolution exists to
prevent. `docker-compose.yml` must not set it.

The job state machine is SRS §20.3 verbatim: `QUEUED`, `PROCESSING`, `EXTRACTED`, `NLP_PROCESSING`,
`VALIDATING`, `COMPLETED`, `FAILED`, `REVIEW_REQUIRED`.

### 3.4 Frontend

| Source | Says |
|---|---|
| SRS §9 | Next.js + TypeScript + Tailwind + shadcn/ui. Eleven named screens (§9.1). |
| `hackathon-structure-and-endpoints.md` | A shared Streamlit app at `demo_ui/` with three pages. |

**Resolution: Next.js is deployed for the demo. There is no Streamlit UI.**

> **SUPERSEDED —** the Streamlit `demo_ui/`. Reason: the team chose Next.js only; `demo_ui/` has been
> removed from the repository (see `docs/structure-decisions.md` decision 6).

Neither option is "aspirational" — Next.js is the deployed artefact, and Streamlit no longer exists in
this repo.

**Stated risk, because this document is meant to be trustworthy:** dropping Streamlit removed the
fallback demo path. The dashboard is now on the critical path — if it slips, there is no UI to
present. Treat frontend slippage as a schedule risk, not a polish item. **[engineering decision]** If
it is genuinely at risk 48 hours out, the cheapest recovery is FastAPI's built-in Swagger UI at
`/docs` walked manually, which is unimpressive but proves the pipeline. Decide that early rather than
on demo morning.

---

## 4. AWS Service Inventory

| Service | Holds / does | Why this and not the alternative |
|---|---|---|
| **EC2** — single instance, Docker + Compose | Runs `api`, `worker`, `frontend`, `redis`, `caddy` | §2. One node, one `docker compose up`, one thing to debug. |
| **ECR** | Built container images, tagged by commit SHA | Images build in CI, never on the box. Building on EC2 means a slow, memory-hungry build competing with the running demo, and a box whose state nobody can reproduce. |
| **PostgreSQL** (container, on the instance) | System of record — all 12 tables | See §4.1. **Revised under the budget constraint** — RDS is ~$14/month for a database holding a few thousand synthetic rows, and the invariant it was protecting can be protected for free. |
| **Redis** (container) | Celery broker + result backend | Queue state is disposable — a lost queue costs a re-upload. In-container is fine. ElastiCache is the scale-up swap and buys nothing today. |
| **S3** | Uploaded source documents (PDF/JPG/PNG) | Private bucket, SSE enabled, Block Public Access on, no public policy. Uploads go here from day one — never to container local disk (§9). |
| **Textract** | OCR for the **typed-document pathway only** | Handwritten and multilingual input route to Gemini 2.5 Pro VLM instead, per the Input Processing design and `api-endpoint-contracts.md` §1.1–1.3. Textract is not asked to read handwriting. |
| **SSM Parameter Store** (SecureString) | Gemini API key, DB credentials, JWT signing key | Free at our volume; Secrets Manager (~$0.40/secret/month) is equally fine and adds rotation we will not use. **[engineering decision]** Either is acceptable — pick one and be consistent. |
| **CloudWatch Logs** | Container logs shipped off the box | So a crashed container's logs survive the crash (§8.2). Set a **retention policy** (7 days) — the default is "never expire", which bills forever. |
| **ACM + Route 53** | TLS certificate and DNS, *if* a domain is used | Optional — see the open decision in §15. ACM certificates are free; a Route 53 hosted zone is $0.50/month. Without a domain, the demo runs over plain HTTP on the instance's public DNS. |

### 4.0 Services we are deliberately **not** using

Under a $200 ceiling, the expensive mistakes are architectural defaults that quietly bill by the hour.
None of these is needed at demo scale:

| Avoid | Why it would cost us | Do instead |
|---|---|---|
| **NAT Gateway** | ~$33/month plus data processing, billed hourly whether or not traffic flows. The classic way a student AWS budget evaporates. | Put the instance in a **public subnet** with a restrictive security group. No NAT required. |
| **Application Load Balancer** | ~$16/month base plus LCU charges | Caddy on the instance (§6). |
| **Elastic IP** | Billed ~$0.005/hr (~$3.60/month) even while attached | Use the instance's public DNS name. If a stable address is genuinely needed, accept the charge knowingly. |
| **Multi-AZ RDS / read replicas** | Doubles database cost | Not applicable — see §4.1. |
| **EKS** | ~$244/month all-in (§13.7) | §2. |

### 4.1 The append-only invariant, and why it does not require RDS

> **Revised.** An earlier version of this document recommended RDS over a Postgres container. That
> reasoning was sound but was written without a budget constraint. Under a $200 ceiling the
> recommendation changes; the invariant does not.

**The invariant, unchanged.** Step 3's core guarantee is that `patient_memory_event` is **append-only**
— corrections and trust-tier changes are new rows, never edits. The Step 3 dev spec states this is
*"enforced at the DB layer, not just app logic — revoke `UPDATE`/`DELETE` grants on this table for the
application role"* (§2.1), and its guardrail regression tests (§6.3) require that a raw SQL `UPDATE` or
`DELETE` from the application role **fails at the database permission level**, not merely that the
application avoids issuing one.

This is demo-critical. "The database rejects it" is a materially stronger claim than "our code does not
do it," and the append-only guarantee is one of the specific things the memory engine is evaluated on.

**Why I originally reached for RDS.** A throwaway container makes the grant setup easy to lose
*silently*: it typically lives in a `docker-entrypoint-initdb.d` script, which **only runs when the
data directory is empty** — so it no-ops on every restart with an existing volume — or it vanishes
entirely on a `docker compose down -v` during debugging. The failure mode is nasty: the guardrail test
passes on the laptop where someone applied grants by hand, and fails on the instance where nobody did.

**Why that no longer justifies the cost.** The risk is real but it is **mitigable for free**, and the
mitigation is better engineering regardless of budget: *apply the grants in the migration path, not an
init script.*

```sql
-- backend/alembic/grants.sql — idempotent, applied on EVERY deploy by the `migrate` service (§5)
DO $$ BEGIN
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'mediscribe_app') THEN
    CREATE ROLE mediscribe_app LOGIN PASSWORD :'app_password';
  END IF;
END $$;

GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO mediscribe_app;
REVOKE UPDATE, DELETE ON patient_memory_event FROM mediscribe_app;   -- the invariant
-- conflict_log stays mutable by design (Step 3 spec §2.3 — status transitions are administrative state)
```

Because `migrate` runs on every `docker compose up -d` (§5.1), the grants are **re-asserted on every
deploy**. A wiped volume gets a fresh database *and* fresh grants in the same step. The silent-loss
failure mode is designed out rather than paid around.

Two further safeguards, both cheap:

1. **The Step 3 §6.3 guardrail test runs in CI** — it attempts a raw `UPDATE` on `patient_memory_event`
   as `mediscribe_app` and asserts it fails. A missing grant becomes a red build, not a demo surprise.
2. **The pre-demo smoke check re-runs it against the deployed instance** (§10.5).

**Roles.** Alembic and `grants.sql` run as the **superuser**; the application connects as
`mediscribe_app`. This is why §7.3 carries two connection strings. A role that cannot `DELETE` from
`patient_memory_event` also cannot cleanly roll a migration back, so the migrator must not be the app
role — that part is unchanged from the RDS design, and it is why switching between the two is only a
`DATABASE_URL` change.

**[engineering decision]** Postgres 16 container, named volume, `mem_limit: 512m`. Back the demo state
up with `pg_dump` to S3 before judging (§13.6) — that replaces the RDS snapshot, costs cents, and takes
one command.

**When to switch back to RDS.** If the budget turns out to have headroom (§13.2) and you want managed
snapshots and a database that survives instance termination, `db.t4g.micro` single-AZ is ~$14/month.
Because the grant mechanism is identical either way, switching is a `DATABASE_URL` change and nothing
more. Keep that door open; do not walk through it by default.

### 4.2 EC2 instance sizing — driven by worker memory, not CPU

The binding constraint is the **worker's resident memory**, because it loads BioClinicalBERT and
scispaCy into the process and keeps them there.

| Component in `worker` | Approximate resident memory |
|---|---|
| PyTorch CPU runtime | ~800 MB – 1 GB |
| BioClinicalBERT (BERT-base, ~110M params, fp32) | ~450 MB weights + activation overhead |
| scispaCy / spaCy pipeline | ~300 – 600 MB depending on model |
| Tokenizers, Celery, app code, headroom | ~500 MB |
| **Realistic worker RSS, `--concurrency=1`** | **~2.5 – 3.5 GB** |

**Celery concurrency multiplies this, and that is the sizing trap.** Celery's default prefork pool
forks N child processes. Copy-on-write shares the model pages briefly, but PyTorch writes into those
tensors during inference and CoW breaks, so in steady state **each child holds its own copy of the
model**. `--concurrency=2` means roughly 5–7 GB of worker, not 3.

Run **`--concurrency=1`**. At five sequential demo requests there is nothing to parallelise, and it is
the difference between fitting on an 8 GB box and not.

Budget for: `worker` 4 GB, `api` 0.75 GB, `frontend` 0.75 GB, `postgres` 0.5 GB, `redis` 0.25 GB,
`caddy` 64 MB — about 6.3 GB of containers, plus ~1 GB for the host OS and Docker daemon.

**Recommendation: `t3.large` (2 vCPU, 8 GB), stopped when not in use.** **[engineering decision]**
Revised down from `t3.xlarge` — at $0.083/hr it is half the cost, and with `--concurrency=1` the memory
fits. The instance type matters far less than the uptime discipline in §13.

| Option | $/hr | 80 hrs (realistic total) | Always-on month | Verdict |
|---|---|---|---|---|
| `t3.medium` (2 vCPU, 4 GB) | 0.042 | $3.33 | $30 | **Too small.** The worker alone needs 3 GB+. Will OOM. |
| **`t3.large` (2 vCPU, 8 GB)** | 0.083 | **$6.66** | $61 | **Recommended.** Fits with `--concurrency=1`. |
| `t3.xlarge` (4 vCPU, 16 GB) | 0.166 | $13.31 | $121 | Only if a rehearsal shows real memory pressure. |

- **Fallback if 8 GB proves tight:** first drop the `frontend` container by serving a Next.js static
  export directly from Caddy (§6) — that frees ~750 MB for free. Resize the instance only if that is
  not enough. Resizing is a stop/change-type/start, about two minutes, so this is a reversible decision
  and not worth agonising over up front.
- `t3` instances are **burstable** — sustained inference can exhaust CPU credits and throttle you
  mid-demo. Watch `CPUCreditBalance` during a rehearsal. If it drains, `m5.large` (2 vCPU, 8 GB,
  non-burstable) is ~$0.096/hr.
- **No GPU.** BERT-base CPU inference on short clinical text is fast enough at this concurrency, and
  the cheapest GPU instance is roughly $0.50/hr — a quarter of the entire budget for a month of idling.

**Root volume: 30 GB gp3, not the 8 GB default.** **[engineering decision]** Revised down from 50 GB.
Realistic usage is ~12 GB (OS and Docker ~3 GB, worker image ~4 GB, api ~1 GB, frontend ~0.5 GB, plus
rollback tags). Rollback tags are far cheaper on disk than they look — a previous image built from the
same base shares every layer except the application code, so a second tag adds ~100 MB, not another
4 GB. 30 GB gives roughly 2.5× headroom.

**EBS bills while the instance is stopped** — 30 GB is $2.40/month whether or not the box is running.
It is the one line item that uptime discipline does *not* reduce, which is the argument for 30 rather
than 50. An 8 GB root volume still fills partway through the second deploy; do not economise below 30.

---

## 5. Compose Topology

Six services. Each is separate for a stated reason.

| Service | Why separate |
|---|---|
| `api` | FastAPI, stateless. Must stay responsive while inference runs. Scaled and restarted independently. |
| `worker` | Celery. Extraction → NLP → validation. BioClinicalBERT lives here. Isolated so a model OOM kills the worker, not the API — the UI keeps responding and reports the job as `FAILED` instead of the whole site going down. |
| `frontend` | Next.js. Different runtime (Node, not Python), different build, different failure modes. |
| `postgres` | System of record (§4.1). Standard image, named volume, no build. |
| `redis` | Broker. Standard image, no build. |
| `migrate` | **One-shot.** Runs Alembic **and re-asserts the append-only grants** (§4.1), then exits. Not a long-running service, and *not* run on API startup — see below. |
| `caddy` | Reverse proxy (§6). |

### 5.1 Why `migrate` is a one-shot service and not API startup code

Running migrations in the API's startup hook works with exactly one replica and breaks with two — both
processes race to acquire the Alembic version lock, and the loser either crashes or, worse, applies a
partial migration. It also means a bad migration takes the API down with it rather than failing
visibly on its own.

Under Compose this costs nothing to do correctly, and it is a hard requirement for the Kubernetes path,
where migrations must be a `Job` (§9, §10). Build it right the first time.

### 5.2 `docker-compose.yml`

Illustrative and minimal. This is a direction document, not a finished file.

```yaml
# docker-compose.yml — illustrative
x-logging: &default-logging
  driver: awslogs
  options:
    awslogs-region: ${AWS_REGION}
    awslogs-group: /mediscribe/demo
    awslogs-create-group: "true"

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mediscribe
      POSTGRES_PASSWORD: ${POSTGRES_SUPERUSER_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    mem_limit: 512m
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d mediscribe"]
      interval: 10s
      timeout: 5s
      retries: 5
    logging: *default-logging

  migrate:
    image: ${ECR_REGISTRY}/mediscribe-api:${IMAGE_TAG}
    # migrations THEN grants — grants reference tables the migration creates (§4.1)
    command: ["sh", "-c", "alembic upgrade head && psql $$DATABASE_URL -v app_password=$$APP_DB_PASSWORD -f /app/alembic/grants.sql"]
    environment:
      # superuser — a least-privilege role cannot roll a migration back (§4.1)
      DATABASE_URL: ${DATABASE_URL_MIGRATOR}
      APP_DB_PASSWORD: ${APP_DB_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
    restart: "no"                 # one-shot: run, exit, stay exited
    logging: *default-logging

  api:
    image: ${ECR_REGISTRY}/mediscribe-api:${IMAGE_TAG}
    command: ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
    environment:
      DATABASE_URL: ${DATABASE_URL_APP}      # least-privilege role (§4.1)
      REDIS_URL: redis://redis:6379/0
      S3_BUCKET: ${S3_BUCKET}
      AWS_REGION: ${AWS_REGION}
      GEMINI_API_KEY: ${GEMINI_API_KEY}
      JWT_SIGNING_KEY: ${JWT_SIGNING_KEY}
    depends_on:
      migrate:
        condition: service_completed_successfully
      redis:
        condition: service_healthy
    mem_limit: 768m
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8000/readyz"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 20s
    logging: *default-logging

  worker:
    image: ${ECR_REGISTRY}/mediscribe-worker:${IMAGE_TAG}
    # concurrency=1 — each prefork child holds its own copy of BioClinicalBERT (§4.2)
    command: ["celery", "-A", "app.core.celery_app", "worker", "--loglevel=info", "--concurrency=1"]
    environment:
      DATABASE_URL: ${DATABASE_URL_APP}
      REDIS_URL: redis://redis:6379/0
      S3_BUCKET: ${S3_BUCKET}
      AWS_REGION: ${AWS_REGION}
      GEMINI_API_KEY: ${GEMINI_API_KEY}
      # NEVER set CELERY_TASK_ALWAYS_EAGER here — see §3.3
    depends_on:
      migrate:
        condition: service_completed_successfully
      redis:
        condition: service_healthy
    mem_limit: 4g               # BioClinicalBERT + scispaCy; see §4.2 and the OOM note below
    restart: unless-stopped
    logging: *default-logging

  frontend:
    image: ${ECR_REGISTRY}/mediscribe-frontend:${IMAGE_TAG}
    environment:
      NODE_ENV: production
    mem_limit: 768m             # or delete this service entirely — static export served by Caddy (§6)
    restart: unless-stopped
    logging: *default-logging

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--save", "", "--appendonly", "no"]   # queue state is disposable
    mem_limit: 512m
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  caddy:
    image: caddy:2-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on: [api, frontend]
    mem_limit: 128m
    restart: unless-stopped
    logging: *default-logging

volumes:
  caddy_data:
  pgdata:          # never `docker compose down -v` on the instance — that is the demo database
```

**Total `mem_limit` = 6.3 GB on an 8 GB box**, leaving ~1.7 GB for the host OS and Docker daemon.
That is deliberate and has little slack — see §5.3.

### 5.3 Memory limits — read this part

**An under-resourced `worker` will OOM mid-demo, and the failure is confusing.** The container is
killed by the kernel; Docker restarts it; the Celery task that was running is lost. From the UI, the
job sits in `NLP_PROCESSING` forever with no error, because nothing got the chance to write a `FAILED`
status. You will look for a bug in the pipeline code and it will not be there.

- Set `worker` `mem_limit` to **at least 4 GB**, and keep `--concurrency=1` (§4.2). Raising concurrency
  without raising memory is the single most likely way to break the demo.
- Confirm the limits leave headroom: the sum of all `mem_limit` values must be comfortably under
  instance RAM, because the host OS and Docker daemon need their share. On `t3.large` the budget in
  §5.2 leaves ~1.7 GB, which is enough but not generous.
- `docker stats` during a rehearsal upload tells you the real number in about thirty seconds. Do this
  once, before demo day, with a realistic multi-page PDF.
- If you see exit code **137**, that is the OOM killer. It is not a Python bug.
- **Never `docker compose down -v` on the instance.** `-v` deletes named volumes, which now includes
  `pgdata` — the demo database. Use `docker compose down` or `restart`. The grants survive a wipe
  (§4.1); the patient data does not.

### 5.4 Restart policies

- `restart: unless-stopped` on `api`, `worker`, `frontend`, `redis`, `caddy` — they come back after a
  crash and after an instance reboot, and stay down when deliberately stopped.
- `restart: "no"` on `migrate` — a one-shot must exit and stay exited. `unless-stopped` would put it
  in a restart loop re-running `alembic upgrade head` forever.

### 5.5 Logging

Use the `awslogs` driver so logs survive the container (§4, §8.2). Requires the instance role to
permit `logs:CreateLogStream` and `logs:PutLogEvents`.

**[engineering decision]** If CloudWatch proves fiddly under time pressure, fall back to
`json-file` with `max-size: 10m, max-file: 3` — but set those options explicitly. The default
`json-file` driver has **no rotation**, and an unbounded log file on a 30 GB volume is a slow-motion
disk-full failure. Losing logs when a container dies is the cost of this fallback; take it knowingly.

---

## 6. Reverse Proxy and Routing

**Recommendation: Caddy in front, path-routed on a single host.** **[engineering decision]**

```
https://<host>/          → frontend:3000
https://<host>/api/*     → api:8000
```

```caddyfile
# Caddyfile — illustrative
{$SITE_ADDRESS} {
    handle /api/* {
        reverse_proxy api:8000
    }
    handle {
        reverse_proxy frontend:3000
    }
}
```

Caddy over Nginx because it obtains and renews TLS certificates automatically when a real domain is
present, which removes an entire manual step. Nginx is a fine substitute if someone already knows it —
the routing decision matters, the proxy choice does not.

### 6.1 Why one host and not two — the payoff is concrete

| Benefit | What it avoids |
|---|---|
| **Same-origin, so no CORS** | No `CORSMiddleware` allow-list to maintain, and no class of bug that appears only in the browser and not in `curl`. CORS misconfiguration is a classic demo-morning failure. |
| **Simple JWT cookie handling** | An `HttpOnly; Secure; SameSite=Lax` cookie just works. Cross-origin needs `SameSite=None`, which needs HTTPS, plus `credentials: "include"` on every fetch and exact-origin CORS with `allow_credentials`. Same-origin removes all of it. |
| **Next.js `NEXT_PUBLIC_*` inlining stops mattering** | This is the sharp one. `NEXT_PUBLIC_*` variables are **inlined at build time**, so an image built with `NEXT_PUBLIC_API_URL=http://localhost:8000` has that string baked into the JavaScript bundle and ignores whatever you set at runtime. Same-origin means the browser calls the relative path `/api/v1/...`, so there is no host to configure and no build-time/runtime mismatch to debug. |

That last point is worth being blunt about: it is a genuinely common way for a working local build to
fail on a deployed instance, the symptom is a browser console full of connection-refused errors to
`localhost`, and the fix requires a **rebuild**, not a restart. Same-origin routing makes the failure
impossible rather than recoverable.

### 6.2 The alternative, and what it costs

Separate hosts (`app.example.com` and `api.example.com`) is the more conventional production layout —
it lets the frontend go to a CDN and the API scale independently, and it is what an ALB Ingress would
naturally give you under EKS (§10).

For this demo it costs: a CORS allow-list, `SameSite=None; Secure` cookies (so TLS becomes mandatory,
not optional), `credentials: "include"` discipline on every frontend fetch, a second DNS record and
certificate, and a build-time API URL that must be correct in the image. Every one of those is a
plausible demo-morning failure, and none of them buys anything at five concurrent users.

---

## 7. Configuration and Secrets

Ties to SRS §24 (security) and §26.3 (*"inject secrets only through deployment configuration"*).

### 7.1 Rules

1. **All configuration from environment variables.** No hardcoded hosts, ports, bucket names, or
   credentials anywhere in application code. Read once in `backend/app/core/config.py` (a Pydantic
   `BaseSettings`) and import from there — do not scatter `os.getenv` through the codebase.
2. **No `localhost` in application code.** Ever. `localhost` is correct on a laptop, correct-looking
   under Compose, and wrong the moment anything moves. Service names (`redis`, `api`) come from env
   vars so a Kubernetes Service name can replace them without a code change (§9).
3. **Secrets are never committed and never baked into images.** `.env` is gitignored; `.env.example`
   holds placeholder keys and is committed. A secret in a Docker layer is extractable by anyone who
   can pull the image, and rebuilding does not remove it from history.
4. **Secrets pulled from Parameter Store at deploy time**, written to a `.env` file on the instance
   with `chmod 600`, and injected as env vars by Compose.
5. **No static AWS keys on the box.** The instance gets an **EC2 instance role**; the AWS SDK picks up
   credentials from the instance metadata service automatically. There is no `AWS_ACCESS_KEY_ID` in
   `.env`, no `~/.aws/credentials`, and nothing to leak or rotate.

### 7.2 Instance role permissions

Least privilege — scope to specific resources, not `*`:

| Permission | Resource |
|---|---|
| `s3:GetObject`, `s3:PutObject` | `arn:aws:s3:::<bucket>/*` |
| `textract:DetectDocumentText`, `textract:AnalyzeDocument` | `*` (Textract does not support resource-level permissions) |
| `ssm:GetParameter`, `ssm:GetParametersByPath` | `arn:aws:ssm:<region>:<account>:parameter/mediscribe/*` |
| `kms:Decrypt` | the KMS key backing the SecureString parameters |
| `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` | the ECR repositories |
| `logs:CreateLogStream`, `logs:PutLogEvents` | `arn:aws:logs:<region>:<account>:log-group:/mediscribe/*` |

### 7.3 Parameters

```
/mediscribe/demo/gemini_api_key            SecureString
/mediscribe/demo/db_url_app                SecureString   # least-privilege role (§4.1)
/mediscribe/demo/db_url_migrator           SecureString   # superuser, migrations + grants only
/mediscribe/demo/postgres_superuser_pw     SecureString
/mediscribe/demo/app_db_password           SecureString   # password for the mediscribe_app role
/mediscribe/demo/jwt_signing_key           SecureString
/mediscribe/demo/s3_bucket                 String
```

Parameter Store **Standard** parameters are free (Advanced are $0.05/parameter/month). Seven standard
parameters cost nothing; do not enable Advanced.

**The JWT signing key must be generated, not chosen.** `openssl rand -hex 32`. A guessable signing key
means forged tokens, and a placeholder like `"changeme"` surviving into the demo is the kind of thing
a security-minded judge will look for.

---

## 8. Model Artifact Strategy

**Recommendation: bake BioClinicalBERT and the scispaCy model into the `worker` image at build
time.** **[engineering decision]**

| | Bake into image | Pull at container start |
|---|---|---|
| Image size | Large — roughly **3–4 GB** | Small — ~800 MB |
| Container start | Fast, seconds | Slow — 1–3 min downloading weights |
| Reproducibility | Exact weights pinned in the image; identical every run | Depends on HuggingFace availability and whether the upstream repo changed |
| Network dependency at runtime | None | **Every restart needs the network.** A HuggingFace outage or rate-limit means the worker cannot start |
| Failure timing | At build, in CI, where it is cheap | At container start — potentially during the demo |
| ECR storage | ~4 GB/tag, a few cents/month | Negligible |

Baking wins because it moves the failure to CI. A worker that cannot start because HuggingFace is rate-limiting
is a failure you cannot fix in the five minutes before judging; a build that fails in CI is one you fix
the day before. Reproducibility matters here too — a silently updated upstream model would change NER
output between rehearsal and demo, which is a nightmare to diagnose.

### 8.1 The ECR pull-time consequence — plan for it

A 3–4 GB image takes **several minutes** to pull on first deploy. This is the direct cost of baking, and
it is manageable if you expect it:

- **Deploy well before the demo, never during it.** Treat "pull the new image" as a ten-minute
  operation, not a ten-second one.
- After the first pull, only changed layers transfer. Put model downloads in an **early** Dockerfile
  layer, above the application code copy, so routine code changes reuse the cached model layer and
  redeploys are fast. If the model download sits below `COPY . .`, every code change re-downloads
  gigabytes — a slow, avoidable, self-inflicted wound.
- Keep ECR in the **same region** as the instance. Same-region pulls to EC2 are **free**; cross-region
  pulls are slower *and* incur data-transfer charges. This is a real budget item, not just latency.
- Keep the previous image tag on disk for rollback (§10.4). Cheap — a rollback tag shares every layer
  except application code (§4.2).
- **Set an ECR lifecycle policy** to keep the last 5 images per repository and expire the rest.
  Untagged layers accumulate silently at $0.10/GB-month, and 4 GB images make that add up:

```json
{"rules":[{"rulePriority":1,"selection":{"tagStatus":"any","countType":"imageCountMoreThan",
 "countNumber":5},"action":{"type":"expire"}}]}
```

```dockerfile
# worker Dockerfile — illustrative, layer order is the point
FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Models BEFORE app code, so code changes do not invalidate this layer
RUN python -c "from transformers import AutoModel, AutoTokenizer; \
    m='emilyalsentzer/Bio_ClinicalBERT'; AutoModel.from_pretrained(m); AutoTokenizer.from_pretrained(m)"
RUN pip install --no-cache-dir <scispacy-model-wheel-url>

COPY backend/ /app/          # changes often — keep last
WORKDIR /app
```

Pin the model revision if `transformers` supports it for your chosen checkpoint — "the weights we
tested against" is a stronger guarantee than "whatever `main` is today."

---

## 9. CI/CD

GitHub Actions. Per SRS §26.3: test on PRs, build images in CI, version migrations, inject secrets at
deploy time, protect `main`.

### 9.1 Pipeline

```
PR opened
  └─ lint + pytest (incl. Step 3 guardrail regression tests, dev spec §6.3)

merge to main
  ├─ build api / worker / frontend images, tag with commit SHA
  ├─ push to ECR
  ├─ SSM Send-Command (or SSH) to the instance:
  │     aws ecr get-login-password | docker login …
  │     export IMAGE_TAG=<sha> && docker compose pull
  │     docker compose up -d          # migrate runs first, api waits for it
  └─ post-deploy smoke check: GET /readyz
```

**Tag images with the commit SHA, never only `latest`.** `latest` cannot be rolled back to — there is
no way to say "the previous latest." SHA tags make rollback a one-line change (§10.4).

**Prefer SSM Send-Command over SSH.** No inbound port 22, no key distribution, and the command is
audited in CloudTrail. **[engineering decision]** SSH is acceptable if SSM proves fiddly, but then
restrict port 22 to team IPs — never `0.0.0.0/0`.

### 9.2 Credentials in CI

Use **GitHub OIDC** to assume an AWS role — no long-lived access keys in GitHub secrets. **[engineering
decision]** Static keys in Actions secrets work and are the common shortcut; if you take it, scope the
IAM user to ECR push and SSM send-command only, and rotate after the event. See the open decision in
§12.

### 9.3 Branch protection

`main` protected, PRs required, tests must pass. This matters more than usual here: `backend/app/schemas.py`
is the frozen contract six people build against, and an unreviewed change to it breaks everyone at once.

---

## 10. Observability and Demo-Day Operations

### 10.1 Health endpoints — build them now

| Endpoint | Returns 200 when | Checks |
|---|---|---|
| `GET /healthz` | The process is alive | Nothing external. Must not touch DB or Redis. |
| `GET /readyz` | The app can serve traffic | `SELECT 1` against Postgres; Redis `PING`. |

Keep them distinct. A liveness probe that checks the database will restart a perfectly healthy API
during a brief DB blip, turning a two-second hiccup into a restart loop.

**These are lightly used under Compose** — only the `api` healthcheck and the post-deploy smoke check
consume them. Build them anyway: they are **required** for the Kubernetes path (§11), they cost
roughly twenty lines, and retrofitting them later means revisiting startup and dependency wiring under
time pressure. This is the clearest example of the §11 principle — cheap now, expensive later.

### 10.2 Where logs land

CloudWatch log group `/mediscribe/demo`, one stream per container (§5.5). On the box:

```bash
docker compose logs -f --tail=100 worker
docker compose ps            # what is up, what is restarting
docker stats --no-stream     # live memory — first stop for a suspected OOM
```

A container in a restart loop shows as repeatedly `Restarting` in `docker compose ps`. Check the exit
code before reading Python tracebacks — **137 is the OOM killer** (§5.3), not an application bug.

### 10.3 Inspecting a stuck Celery job

A job stuck in `NLP_PROCESSING` has three usual causes. Work through them in order:

```bash
# 1. Is the worker alive and consuming? If this hangs or errors, the worker is the problem.
docker compose exec worker celery -A app.core.celery_app inspect active

# 2. Is the queue backed up, or is nothing being consumed at all?
docker compose exec redis redis-cli LLEN celery

# 3. Did the worker die mid-task? Exit code 137 = OOM (§5.3).
docker compose ps worker
docker inspect --format='{{.State.ExitCode}} {{.State.OOMKilled}}' $(docker compose ps -q worker)
```

| Symptom | Cause | Action |
|---|---|---|
| `inspect active` empty, queue length > 0 | Worker died or is not consuming | `docker compose restart worker`, then check memory |
| Exit code 137 / `OOMKilled: true` | Worker exceeded `mem_limit` | Raise `mem_limit`, restart. Root cause is §4.2 sizing |
| Task active for minutes | Gemini call hanging | Confirm API key and quota; check for a missing request timeout |
| Queue length 0, job still `QUEUED` in DB | Task never enqueued | Bug in the API's enqueue path, not infrastructure |

**Set an explicit timeout on every Gemini and Textract call.** A hung external call with no timeout
holds a worker slot indefinitely and looks exactly like a crash from the UI.

### 10.4 Rollback in under two minutes

Because images are SHA-tagged (§9.1):

```bash
# On the instance. <previous-sha> is the last known-good tag.
export IMAGE_TAG=<previous-sha>
docker compose up -d
curl -fsS localhost/api/readyz && echo "rolled back OK"
```

Roughly thirty seconds if the previous image is still on disk — which is why we do not prune images
during the event and why the root volume is 30 GB rather than the 8 GB default (§4.2).

**Know the last-good SHA before you need it.** Write it on the whiteboard after the final rehearsal.
Looking it up in the Actions history while judges wait is not a two-minute operation.

**Database migrations do not roll back with the image.** If a deploy included a destructive migration,
reverting the image leaves the schema ahead of the code. **[engineering decision]** During the demo
window, treat the schema as frozen: no migrations on demo day. If one is unavoidable, make it purely
additive.

### 10.5 Pre-demo smoke check

Run this **before judging, on the deployed instance**, not on a laptop. Roughly five minutes.

```bash
# Infrastructure
docker compose ps                        # all Up; migrate Exited(0)
curl -fsS localhost/api/healthz          # 200
curl -fsS localhost/api/readyz           # 200 — DB and Redis both reachable
docker stats --no-stream                 # worker well under its mem_limit
df -h /                                  # disk not near full

# The append-only invariant, against the DEPLOYED database (§4.1).
# This MUST fail with a permission error. If it succeeds, the grants did not apply.
docker compose exec api psql "$DATABASE_URL_APP" \
  -c "UPDATE patient_memory_event SET normalized_concept='tampered' WHERE true;" \
  && echo "INVARIANT BROKEN — grants missing" || echo "append-only enforced OK"
```

Then the application path, through the UI as a judge would:

- [ ] Log in as the demo physician
- [ ] Open the synthetic patient; current state and timeline render
- [ ] Upload a typed document → job reaches `COMPLETED` (Textract path)
- [ ] Upload the handwritten sample → confidence gating fires, item appears in the review queue (Gemini VLM path)
- [ ] Approve a Tier 3 fact → it shows as Tier 2 on the next retrieval
- [ ] Trigger the seeded allergy conflict → surfaces `unresolved` at `high` risk
- [ ] Query an unrelated clinical domain → the active allergy still appears (safety hard-include)
- [ ] Generate a SOAP draft → verified and unverified context render as **separate blocks**
- [ ] Approve the draft → memory updates

The last three are the Step 3 dev spec §6.4 demo acceptance checks. They are also the project's
distinctive claims, so they are the ones worth verifying last and most carefully.

**Have a fallback ready.** Screen-record a complete successful run the night before. If the demo breaks
in a way you cannot fix in two minutes, a recording of the real system beats live debugging.

---

## 11. Kubernetes-Readiness Checklist

These constraints keep an EKS migration a manifest-writing exercise rather than a refactor. **Every one
is cheap now and expensive to retrofit** — that asymmetry is the entire reason to bother, given we are
not building the cluster.

| # | Constraint | Cheap now because | Expensive later because |
|---|---|---|---|
| 1 | **All config from env vars; no hardcoded service hostnames** | You are writing `config.py` anyway | Hunting `localhost` and `redis://redis:6379` through a mature codebase, with the ones in rarely-run paths found last — in the cluster |
| 2 | **`api` and `worker` fully stateless; nothing demo-critical on local disk; uploads go to S3 from day one** | You are integrating S3 anyway (§4) | Pods are ephemeral and do not share a filesystem. A local-disk upload path means the file is on the pod that received it and invisible to every other replica — an intermittent bug that only appears with >1 replica |
| 3 | **Migrations are a standalone command, never on application startup** | It is a separate Compose service (§5.1) | Multiple replicas race the Alembic version lock on every rollout |
| 4 | **Real `/healthz` and `/readyz`** | ~20 lines (§10.1) | Without them K8s cannot tell "starting" from "wedged" — it routes traffic to pods that are not ready, or restart-loops ones that are fine |
| 5 | **One image per workload, built in CI, pushed to ECR** | Already the pipeline (§9) | A cluster can only pull from a registry. Compose pulling the same tagged images a cluster would means the images are already proven |
| 6 | **Secrets injected at runtime, never baked** | Parameter Store is already wired (§7) | A secret in a layer must be rotated *and* the image rebuilt, and it stays in registry history |
| 7 | **No reliance on container-name DNS that would not exist as a K8s Service** | Name env vars now | Compose resolves `redis` by container name; K8s resolves by Service name. Keep it in `REDIS_URL` and the value changes, not the code |

**Constraint 2 deserves emphasis.** It is the one that silently looks fine under Compose — a single
container has a stable filesystem, so local-disk writes work perfectly right up until the day there are
two replicas. Uploads go to S3 from the first commit, not "once it works locally."

---

## 12. Target Architecture: EKS (Documented, Not Built)

**This is not being built for the hackathon.** It is recorded so the migration path is known and so the
decision in §2 is visibly a choice rather than an omission.

### 12.1 Topology

| Compose today | EKS eventually |
|---|---|
| `api` service | `Deployment` + `Service`, 2+ replicas behind the Ingress |
| `worker` service | `Deployment`, scaled on queue depth (KEDA or HPA) |
| `frontend` service | `Deployment` + `Service` |
| `migrate` one-shot | `Job`, run as a pre-upgrade hook |
| `caddy` | ALB Ingress Controller + ACM certificate |
| EC2 instance role | **IRSA** — per-ServiceAccount IAM roles, so `worker` gets Textract and `api` does not |
| `redis` container | ElastiCache, or a Redis chart if it stays in-cluster |
| `postgres` container | **RDS** — a container on a node is not acceptable in a cluster. One `DATABASE_URL` change (§4.1) |
| S3 | **Unchanged.** Already external, which is exactly why the migration is small |

S3 being unchanged is the point of §11 — uploads already live outside the compute layer, so moving
compute is a compute-only problem. The Postgres container is the one piece that must become managed,
and §4.1 deliberately kept that a connection-string change rather than a code change.

### 12.2 Illustrative manifests

Minimal, to show shape only.

```yaml
# api Deployment — illustrative
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mediscribe-api
spec:
  replicas: 2
  selector:
    matchLabels: {app: mediscribe-api}
  template:
    metadata:
      labels: {app: mediscribe-api}
    spec:
      serviceAccountName: mediscribe-api      # IRSA: S3 read, no Textract
      containers:
        - name: api
          image: <account>.dkr.ecr.<region>.amazonaws.com/mediscribe-api:<sha>
          ports: [{containerPort: 8000}]
          envFrom:
            - secretRef: {name: mediscribe-secrets}   # External Secrets ← Parameter Store
          livenessProbe:
            httpGet: {path: /healthz, port: 8000}
            initialDelaySeconds: 15
          readinessProbe:
            httpGet: {path: /readyz, port: 8000}      # §11 constraint 4 pays off here
            initialDelaySeconds: 5
          resources:
            requests: {memory: 512Mi, cpu: 250m}
            limits:   {memory: 1Gi,   cpu: "1"}
```

```yaml
# Alembic as a Job — never an initContainer on the API, and never in startup code (§5.1)
apiVersion: batch/v1
kind: Job
metadata:
  name: mediscribe-migrate-<sha>
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      serviceAccountName: mediscribe-migrator
      containers:
        - name: migrate
          image: <account>.dkr.ecr.<region>.amazonaws.com/mediscribe-api:<sha>
          command: ["alembic", "upgrade", "head"]
          env:
            - name: DATABASE_URL                       # master user, not the app role (§4.1)
              valueFrom:
                secretKeyRef: {name: mediscribe-secrets, key: db_url_migrator}
```

### 12.3 What would justify building it

Concrete triggers. If none of these is true, §2 stands.

**Note the budget precondition:** at ~$244/month (§13.7) EKS is not affordable on a $200 credit under
*any* of the triggers below. Each of them would first require a funded account — so treat "who is
paying" as part of the trigger, not an afterthought.

1. **A rubric, mentor, or faculty requirement** naming Kubernetes as an evaluation criterion. Not
   assumed — stated, by someone who evaluates us.
2. **GPU-backed worker replicas under concurrent load** — if BioClinicalBERT throughput becomes a real
   bottleneck with multiple simultaneous users, scheduling GPU nodes and scaling workers on queue depth
   is a genuine orchestrator problem.
3. **Real multi-user traffic** — an actual pilot with concurrent clinicians, where HA and rolling
   deploys stop being theoretical.

**Explicitly not on that list: advancing to a later hackathon round.** Round progression is not a
technical trigger. A later round is still a demo with judges, and the workload is unchanged. If a
later round brings one of the three conditions above, that condition is the trigger — not the round.
This is worth stating plainly because "we made it to the next round, we should Kubernetes it" is a
tempting and unexamined instinct, and acting on it would repeat exactly the reasoning §2 rejected.

---

## 13. Cost and Budget Governance

**Ceiling: $200 in AWS credits, total.** Not per month — total. **Order-of-magnitude figures only;
verify current pricing**, which varies by region and changes.

### 13.1 What actually threatens the budget

The instinct under a budget constraint is to pick a smaller instance. That is the *wrong lever* here,
and getting this right is most of the savings:

| Lever | Saving | Notes |
|---|---|---|
| **Stopping the instance when nobody is using it** | **~$54/month** | `t3.large` always-on is $61/month; run 80 hours and it is $6.66. **This is the dominant lever — roughly 8× the instance-size decision.** |
| Choosing `t3.large` over `t3.xlarge` | ~$7 over the project | Real but secondary. Do it, then stop worrying about it. |
| Postgres container instead of RDS (§4.1) | ~$14/month | Meaningful over a multi-month project. |
| Avoiding NAT / ALB / EIP (§4.0) | ~$52/month | These cost the same whether you use them or not. |

**The EC2 instance is not a development environment.** Developers run `docker compose up` on their own
laptops against a local Postgres. The instance exists for integration rehearsals and the demo. That is
realistically 60–100 hours of uptime across the whole project — not 2,000.

```bash
# End of every session. Make it a habit; it is the whole budget strategy.
aws ec2 stop-instances --instance-ids <instance-id>
```

Stopped instances bill **$0 for compute** — only the EBS volume (§4.2) continues, at $2.40/month.

### 13.2 Revised estimate

Assuming a 3-month project, ~100 hours of instance uptime, `t3.large`, Postgres in a container:

| Item | Basis | 3-month total |
|---|---|---|
| EC2 `t3.large` | $0.083/hr × 100 hrs | ~$8 |
| EBS 30 GB gp3 | $2.40/mo × 3 (bills while stopped) | ~$7 |
| S3 | demo volume | <$1 |
| ECR, lifecycle policy in place (§8.1) | ~15 GB × $0.10/GB-mo | ~$5 |
| Textract, bounded (§13.4) | see below | ~$5 |
| CloudWatch Logs, 7-day retention | low volume | ~$2 |
| Parameter Store (Standard) | free | $0 |
| Data transfer out | demo volume | ~$2 |
| **Total** | | **~$30 of $200** |

That leaves roughly $170 of headroom, which is the point: **the architecture is not what threatens the
budget — forgetting to stop things is.** A single `t3.xlarge` left running for two months is $243 and
the project is over.

Contingencies the headroom comfortably covers, should you want them: RDS for demo month (~$14),
`t3.xlarge` if rehearsals show memory pressure (+$8 at these hours), or a Route 53 hosted zone
($0.50/month).

### 13.3 Guardrails — set these up on day one, not after the first surprise

1. **AWS Budgets alert at $50, $100 and $150** (25% / 50% / 75%). Email the whole team, not one person.
2. **A Budgets *action* that stops EC2 instances at $150.** This is the safety net that makes the
   difference between overspending and losing the project — it acts even if nobody reads the email.
3. **A billing alarm on forecasted spend**, not just actual. Forecast catches a runaway on day two
   rather than day twenty.
4. **CloudWatch Logs retention: 7 days.** The default is never-expire.
5. **ECR lifecycle policy** (§8.1).
6. **Check the Cost Explorer weekly.** Five minutes, every Monday, one named owner.
7. **Verify the credit expiry date.** Credits typically expire on a fixed date regardless of balance —
   if they expire before the event, that is a planning problem you want to find now (§15).
8. **A nightly scheduled auto-stop.** The Budgets action in item 2 catches a runaway at $150 — weeks
   too late. This catches "we forgot to stop it on Tuesday" the same night, and it is the highest-value
   guardrail here because forgetting to stop the instance is the single largest budget risk (§13.1).

```bash
# EventBridge Scheduler calling the EC2 API directly — no Lambda, no code to maintain (§13.9).
aws scheduler create-schedule \
  --name mediscribe-nightly-stop \
  --schedule-expression "cron(0 2 * * ? *)" \
  --flexible-time-window '{"Mode":"OFF"}' \
  --target '{
      "Arn":"arn:aws:scheduler:::aws-sdk:ec2:stopInstances",
      "RoleArn":"arn:aws:iam::<account>:role/<scheduler-role>",
      "Input":"{\"InstanceIds\":[\"<instance-id>\"]}"
    }'
```

The 30-second version, if that is fiddly: `0 2 * * * /sbin/shutdown -h now` in the instance's root
crontab. An EBS-backed instance with the default shutdown behaviour stops (not terminates), and
compute billing stops with it. Less robust — it cannot help if the box is wedged — but far better than
nothing. Pick one **today**; an unset guardrail protects nothing.

### 13.4 Textract — the one service that can surprise you

| API | Rate | 200 pages | 1,000 pages |
|---|---|---|---|
| `DetectDocumentText` | ~$1.50/1k pages | ~$0.30 | ~$1.50 |
| `AnalyzeDocument` (FORMS + TABLES) | ~$50/1k pages | ~$10 | **~$50** |

`AnalyzeDocument` is roughly **33× more expensive per page**. A careless bulk test — a loop over a few
hundred scanned pages, or a retry storm on a failing job — could consume a quarter of the budget in an
afternoon.

- Default to `DetectDocumentText` (see the open decision in §15).
- **Cap the test corpus** at a documented page count. Nobody runs a bulk extraction test without saying
  so in the team channel first.
- **Put a retry limit on Textract calls.** An unbounded retry loop against a failing document bills
  every attempt.

### 13.5 The AWS credit does **not** cover Gemini

**Gemini is billed by Google, not AWS.** The $200 AWS credit does not apply to it, and Gemini usage is
therefore a **separate budget with a separate owner and a separate payment method**.

This matters because Gemini is on the critical path in three places — VLM handwriting extraction, the
dual-run second pass on low-confidence fields, and contextualization plus document generation. A
suspended Gemini key breaks the demo exactly as thoroughly as a stopped instance.

- Confirm whether the team is on Google's free tier (rate-limited) or paid billing.
- **The dual-run second pass doubles Gemini calls** for fields in the 0.80–0.89 confidence band, by
  design. Factor that into any quota estimate.
- Rate limits, not cost, are the likelier failure at this scale — a free-tier quota exhausted during
  rehearsal will also be exhausted during judging. See §15.

### 13.6 Tear down after judging

In order:

1. **`pg_dump` the demo database to S3.** This replaces the RDS snapshot (§4.1) and is the only copy of
   the demo state. One command, cents per month to keep.
2. **Stop the EC2 instance.** Stop, not terminate, until you are certain nothing further is needed —
   stopped costs only the EBS volume.
3. **Once certain: terminate, and confirm the EBS volume is deleted.** Orphaned volumes from terminated
   instances keep billing indefinitely and are easy to miss.
4. **Delete unused ECR tags** — the lifecycle policy handles this if configured.
5. **Leave S3 alone.** Demo volume costs under a dollar and the source documents are useful evidence.
6. **Check for orphans:** unattached EBS volumes, unattached Elastic IPs, old snapshots. Cost Explorer,
   filtered to the last week, shows anything still billing.

### 13.7 What EKS would have cost

Supporting the §2 decision, now decisively:

| Item | Approx. monthly |
|---|---|
| EKS control plane | ~$73 — charged hourly whether or not any workload runs |
| Worker nodes (2 × `t3.large` for scheduling headroom) | ~$121 |
| NAT gateway (private node egress) | ~$33 + data transfer |
| Application Load Balancer | ~$16 + LCU charges |
| **Total** | **~$244/month** |

**The entire $200 credit would be consumed in about 25 days** — by infrastructure serving five
sequential requests, before any application work, and before counting the engineering hours on IRSA,
ingress and probe tuning. The Compose setup costs roughly $30 for the whole project.

The cost comparison, the risk comparison and the opportunity-cost argument all point the same way. §2
was already the right call on engineering grounds; the budget makes it the only viable one.

### 13.8 Considered and rejected

Recorded so nobody spends a day rediscovering these:

| Option | Why not |
|---|---|
| **Spot instances** (~70% cheaper) | Two-minute interruption notice. Fine for a build box, unacceptable for a demo — and the saving on ~100 hours is about $5. Not worth the risk. |
| **Graviton `t4g.large`** (~20% cheaper) | Requires arm64 images. GitHub Actions runners are x86, so this means QEMU cross-builds (3–5× slower) or ARM runners. Saves ~$1.50. Not worth the build complexity. |
| **Reserved Instances / Savings Plans** | 1–3 year commitments. Absurd for a hackathon, and they cannot be cancelled. |
| **Free-tier `t3.micro`** | 1 GB RAM. The worker needs 3 GB+ (§4.2). No amount of tuning fits BioClinicalBERT into it — do not spend a day trying. |
| **Fargate instead of EC2** | Per-second billing sounds cheaper, but 4 GB tasks running during rehearsals cost more than a stopped EC2 instance, and it adds task definitions and a load balancer. |
| **Skipping AWS entirely, demoing on a laptop** | Genuinely free, and a real fallback if credits run dry. Rejected as the *default* because the SRS specifies AWS, S3 and Textract need AWS regardless, and judges may want a URL. Keep it in your pocket. |
| **AWS Lambda for the pipeline worker** | Compute would be free at our volume — but cold starts make it demo-hostile, and fixing that costs 9× the entire EC2 plan. Full treatment in §13.9. |

### 13.9 Serverless (Lambda) — evaluated, and mostly rejected

Worth writing out, because the intuition under a budget constraint is that Lambda must be cheaper. At
our volume it *is* — and that still does not make it the right choice.

#### Lambda as the Celery worker

The obvious candidate: replace the `worker` container with a container-image Lambda running the
extraction → NLP → validation pipeline. It clears the technical bars — 10 GB memory ceiling (we need
4 GB), 15-minute timeout (jobs take ~30 s), 10 GB container image limit (ours is ~4 GB).

**Cost is not the objection. It is free:**

| Volume | GB-seconds | Cost |
|---|---|---|
| 50 jobs (demo day) | 6,000 | ~$0.10 — inside the always-free 400,000 GB-s/month |
| 500 jobs (whole project) | 60,000 | ~$1.00 — still inside the free tier |
| 5,000 jobs | 600,000 | ~$10 |

**The objections are operational:**

1. **Cold starts, in front of judges.** A ~4 GB image plus loading BioClinicalBERT into memory is a
   realistic **15–45 second** cold start. Lambda keeps an environment warm for only 5–15 minutes of
   inactivity, so the natural rhythm of judging — a burst of activity, a gap while judges talk, another
   burst — hits cold starts *repeatedly*, and hits one on the first upload of the session.
2. **Fixing that costs more than everything else combined.** Provisioned Concurrency keeps one
   environment warm at ~**$44/month** for a 4 GB function — versus ~$15 for the entire EC2 plan across
   three months. Roughly **9× the monthly cost** to solve a problem the EC2 worker does not have.
3. **It saves almost nothing anyway.** `api`, `frontend`, `postgres`, `redis` and `caddy` still need the
   instance — that is 2.4 GB, so the box could drop from `t3.large` to `t3.medium` and save **$4.16**
   across the project. Four dollars, for a second deployment mechanism.
4. **Development friction, on a 2–3 developer team.** Debugging a Celery task locally is `docker compose
   up` and a breakpoint. Debugging a container Lambda locally means SAM or LocalStack, and a second way
   to run the same code that must be kept in sync.
5. **It contradicts the SRS and breaks portability.** SRS §20 specifies Celery. More importantly, a
   Celery task is the *same code* under Compose and under Kubernetes (§11, §12) — one image, three
   targets. A Lambda handler is a different programming model, portable to neither without adaptation,
   so adopting it now means rewriting twice rather than once.

**Verdict: no.** Free compute does not compensate for a demo that stalls 30 seconds on first use.

#### Full serverless (API Gateway + Lambda + S3/CloudFront), evaluated

FastAPI runs on Lambda via Mangum, and the frontend would sit happily on S3 + CloudFront. It fails on
the database: Lambda cannot talk to a Postgres container, so this forces RDS (~$14/month) or Aurora
Serverless v2, which bills a **0.5 ACU minimum (~$43/month)** even at zero traffic. Redis becomes
ElastiCache or a rewrite onto SQS.

The result costs *more* than the current plan, requires rewriting the modular monolith the SRS §8.1
explicitly calls for, and reintroduces cold starts on the API path. Rejected.

#### Where Lambda genuinely would fit — and still is not needed

The one good fit is the **scheduled auto-stop** guardrail (§13.3, item 8): a tiny function on a nightly
schedule that stops the instance if someone forgot. It targets the single largest budget risk, and at
128 MB × 3 s × 30 days it is ~11 GB-seconds/month — comfortably free forever.

But **EventBridge Scheduler can call `ec2:StopInstances` directly as a universal target**, with no
function and no code to maintain. Same outcome, less to go wrong. So even here the answer is "Lambda
would work, and something simpler works better."

**[engineering decision]** If a genuinely event-driven need appears later — an S3-triggered hook, an
async Textract completion handler via SNS — Lambda is the right tool and should be used. Nothing here
argues against Lambda generally; it argues against Lambda for a long-running, model-loading, latency-
sensitive workload that already has a home.

---

## 14. Account Portability

**Goal:** if one account's credits are exhausted, stand the whole estate up in another team member's
account and continue, without a rewrite and without archaeology.

### 14.0 One rule that keeps this legitimate

**Each account must belong to a different real person, using their own identity and payment method.**
Six developers with six personal AWS accounts is normal and fine. **One person registering multiple
accounts to harvest repeated free-tier credits is a breach of the AWS Customer Agreement**, and the
enforcement — account suspension, potentially mid-demo — would be far worse than running out of
credits.

So: *"we moved the project to Priya's account when mine ran dry"* is fine. *"I made six accounts"* is
not. Keep it the first thing.

### 14.1 Perspective first — you will probably not need this

At ~$30 for three months (§13.2), **one $200 credit covers this project roughly six times over.** The
realistic path to exhausting an account is not normal usage; it is a *mistake* — an instance left
running for a month, a NAT gateway, a Textract loop.

That has two consequences worth stating plainly:

1. **The guardrails in §13.3 are the better investment.** They prevent the situation that migration
   recovers from. Do those first.
2. **Build portability, not multi-account orchestration.** What follows is a rehearsed *procedure*,
   not a live multi-account architecture. Anything more elaborate — cross-account roles, an
   organization, replicated state — is over-engineering for a risk that a nightly auto-stop mostly
   eliminates.

The good news is that everything portability requires is also just *reproducibility*, which is worth
having anyway. Nothing below is wasted effort even if you never migrate.

### 14.2 What must be true (mostly already is)

| Requirement | Status |
|---|---|
| No hardcoded account IDs, ARNs, bucket names, or endpoints anywhere in code, Compose, or CI | Mostly satisfied by §7 — config comes from env vars. **Audit for it explicitly**, including in `.github/workflows/` |
| Region identical across accounts | Keep the §15 region decision uniform — a different region changes AMI IDs and every ARN |
| Images rebuildable from source | Yes — CI builds from the repo (§9). **Rebuild in the new account; do not copy images across accounts** |
| Uploads in S3, not on local disk | Yes — §11 constraint 2 |
| Database state exportable | Yes — `pg_dump` (§13.6) |
| Secrets re-creatable, not recovered | Yes — §7. Most are regenerated; only the Gemini key carries over, and it is Google-side so account-independent |

**Derive resource names from the account ID** so nothing collides and nothing needs editing:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="mediscribe-docs-${ACCOUNT_ID}"     # S3 names are globally unique — this makes them collision-proof
```

### 14.3 Bootstrap as a script, not a runbook

This is the one piece of real work, and the only reason migration is otherwise hard: the estate must be
creatable by **one idempotent script**, not by clicking through the console.

`infra/bootstrap_account.sh` — run against any account, creates everything, safe to re-run:

```bash
#!/usr/bin/env bash
# Stands up the full demo estate in whichever account the profile points at.
set -euo pipefail
: "${AWS_PROFILE:?set this}" "${AWS_REGION:?set this}"
PROJECT=mediscribe
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="${PROJECT}-docs-${ACCOUNT_ID}"

echo "Bootstrapping ${PROJECT} in account ${ACCOUNT_ID} / ${AWS_REGION}"

# 1. S3 — private, encrypted, public access blocked (§4)
aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION" \
  --create-bucket-configuration LocationConstraint="$AWS_REGION" 2>/dev/null || true
aws s3api put-public-access-block --bucket "$BUCKET" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-encryption --bucket "$BUCKET" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

# 2. ECR + lifecycle policy (§8.1)
for repo in api worker frontend; do
  aws ecr create-repository --repository-name "${PROJECT}-${repo}" 2>/dev/null || true
  aws ecr put-lifecycle-policy --repository-name "${PROJECT}-${repo}" \
    --lifecycle-policy-text '{"rules":[{"rulePriority":1,"selection":{"tagStatus":"any",
      "countType":"imageCountMoreThan","countNumber":5},"action":{"type":"expire"}}]}'
done

# 3. Secrets — GENERATED fresh per account, never copied (§7.3)
put() { aws ssm put-parameter --name "/${PROJECT}/demo/$1" --value "$2" --type "$3" --overwrite; }
put jwt_signing_key        "$(openssl rand -hex 32)" SecureString
put postgres_superuser_pw  "$(openssl rand -hex 24)" SecureString
put app_db_password        "$(openssl rand -hex 24)" SecureString
put s3_bucket              "$BUCKET"                 String
# Gemini key is Google-side and account-independent — supplied by the operator, not generated
put gemini_api_key         "${GEMINI_API_KEY:?export this before running}" SecureString

# 4. IAM instance role (§7.2), 5. security group, 6. EC2 instance,
# 7. Budgets alarms + nightly auto-stop schedule (§13.3)
#    ... same pattern: create-if-absent, always idempotent

echo "Bootstrap complete. Bucket=${BUCKET}"
```

**[engineering decision]** Bash over Terraform. Terraform is the better tool in general, but its state
file has to live *somewhere* — and a state file in the account you are migrating *away from* is exactly
the coupling this section exists to avoid. Remote state per account, or local state passed between
laptops, both add failure modes worth more than the tool is worth here. An idempotent script has no
state to lose. If the project outlives the hackathon, Terraform is the right upgrade.

### 14.4 State that must actually move

Only two things. Everything else is regenerated.

```bash
# --- In the OLD account: export ---
./infra/export_state.sh            # wraps the two commands below
#   pg_dump "$DATABASE_URL_MIGRATOR" -Fc -f mediscribe-$(date +%F).dump
#   aws s3 sync "s3://$OLD_BUCKET" ./s3-backup/ --profile old-account

# --- In the NEW account: bootstrap, then import ---
AWS_PROFILE=new-account ./infra/bootstrap_account.sh
./infra/import_state.sh            # wraps:
#   aws s3 sync ./s3-backup/ "s3://$NEW_BUCKET" --profile new-account
#   docker compose up -d postgres && pg_restore -d "$DATABASE_URL_MIGRATOR" mediscribe-*.dump
#   docker compose up -d           # migrate re-asserts the append-only grants (§4.1)
```

Sync S3 **via a laptop**, not cross-account bucket policies. At demo volume it is a few hundred
megabytes, and setting up cross-account access is more work than the download.

**Do not copy ECR images across accounts.** Point CI at the new account's registry and rebuild — the
images are reproducible from source, and a cross-account ECR pull needs a repository policy you would
then have to remember to remove.

**The append-only grants re-apply automatically** because they live in the `migrate` one-shot (§4.1).
This is a concrete payoff of that design: migrating accounts does not risk the invariant. Still run the
§10.5 assertion afterwards.

### 14.5 Switching CI and DNS

| Thing | Action |
|---|---|
| GitHub Actions credentials | If OIDC (§9.2): add a trust policy in the new account, change the role ARN in one repository variable. If static keys: replace both secrets |
| `ECR_REGISTRY` | One repository variable — `<new-account>.dkr.ecr.<region>.amazonaws.com` |
| Demo URL | Changes if you use the EC2 public DNS. **If a domain is in play, keep the Route 53 zone in one "stable" account** and only repoint the A record — a $0.50/month hosted zone that survives every migration is the cheapest insurance here |
| Local CLI | One named profile per account (`--profile mediscribe-a`). Never juggle default credentials during a migration |

### 14.6 Rehearse it once, early

**Migrating accounts for the first time during demo week is a disaster.** Do a full dry run in the
first fortnight, while nothing is at stake:

- [ ] Bootstrap account B from the script — nothing manual, nothing from memory
- [ ] Export from A, import into B
- [ ] Point CI at B, deploy, run the §10.5 smoke check including the append-only assertion
- [ ] **Time it.** If it exceeds an hour, fix the script now rather than discovering the gap later
- [ ] Write the actual measured duration into this document
- [ ] Switch back to A and carry on

The rehearsal's real output is not the ability to migrate — it is finding the three hardcoded things
the audit in §14.2 missed. There will be some.

### 14.7 Knowing when to switch

Assign each account an owner and a position in the order **before you need it**:

| Account | Owner | Role | Credit remaining |
|---|---|---|---|
| A | *(name)* | Primary — dev and demo | *(check weekly, §13.3)* |
| B | *(name)* | Standby — rehearsed, bootstrapped | |
| C | *(name)* | Reserve — untested | |

Switch at **~$150 consumed** (75%), not at $200. Migrating with $50 of headroom is calm; migrating at
zero means the instance is already stopped and possibly inaccessible, and Budgets data lags real usage
by several hours.

**Never run two accounts simultaneously "to be safe."** That doubles the burn and gives you two
databases drifting apart — precisely the conflicting-state problem this project is about.

---

## 15. Open Decisions

Unresolvable from the source documents. **No answers invented.** Assign an owner and a date; an
undecided item on demo morning is a decision made badly.

| # | Question | Why it matters | Who decides |
|---|---|---|---|
| 1 | **AWS region** — `ap-south-1` (Mumbai) or a US region? | Latency to judges, data-residency optics for an Indian health project, and per-service pricing and availability all differ. Everything else assumes one region throughout. | Team lead |
| 2 | **Domain name and TLS, or raw EC2 public DNS over HTTP?** | Determines whether cookies can be `Secure`, whether Caddy can auto-provision a certificate, and how the demo URL looks. Needs deciding early — DNS propagation is not a demo-morning task. | Team lead |
| 3 | **Textract API: `DetectDocumentText` or `AnalyzeDocument` (FORMS/TABLES)?** | Large per-page cost difference, and materially different extraction quality on tabular lab reports — which is a core Step 1 use case. | Step 1 / M1 owner |
| 4 | **Pin an exact Gemini model version, or track `gemini-2.5-pro`?** | An upstream model update between rehearsal and demo changes extraction and generation behaviour with no code change. Pinning trades freshness for reproducibility. | AI/NLP owner |
| 5 | **Who owns the AWS account, and what is the budget cap?** | Nobody can provision anything until this exists. Also determines who receives billing alerts and who can tear down after judging (§13.1). | Team lead — genuinely unresolvable from any document |
| 6 | **Is the demo database reseeded between judging rounds?** | If judges mutate state (approve facts, resolve conflicts), round two starts from a different state than round one. Reseeding needs a script and a runbook step; not reseeding needs a rehearsal that accounts for drift. | Step 3 / M3 owner |
| 7 | **Next.js as an SSR Node server, or static export behind Caddy?** | Changes the `frontend` container, its memory limit, and whether server-side API calls exist at all. Affects §5 and §6. | Frontend owner |
| 8 | **CI credentials: GitHub OIDC or static IAM access keys?** | OIDC is correct and takes an hour to wire. Static keys take ten minutes and are a long-lived credential in GitHub. A real trade-off under time pressure (§9.2). | Team lead |
| 9 | **When do the $200 credits expire, and is that before or after the event?** | Credits typically expire on a fixed date regardless of remaining balance. If they lapse before the final round, the whole plan needs re-costing — and that is a problem to find now, not in the last week (§13.3). | Team lead — **answer this first** |
| 10 | **Is the $200 one shared account for all six developers, or per person?** | Changes the effective budget by 6×, and determines whether developers need IAM users in a shared account with scoped permissions. Everything in §13 assumes **one shared account**. | Team lead |
| 11 | **Gemini: free tier or paid billing, and who owns that budget?** | Not covered by the AWS credit (§13.5). Free-tier rate limits exhausted during rehearsal will also be exhausted during judging, and the dual-run second pass doubles calls in the 0.80–0.89 confidence band. | AI/NLP owner + team lead |
| 12 | **Who is the named owner of the weekly Cost Explorer check?** | A guardrail with no owner is not a guardrail (§13.3). One name, not "the team". | Team lead |
| 13 | **Which team members are providing standby accounts, in what order?** | §14.7's table is empty until this is answered, and the answer must exist *before* it is needed. Each must be that person's own account (§14.0). | Team lead |
| 14 | **Is a domain worth $0.50/month to keep the demo URL stable across a migration?** | A Route 53 zone held in one stable account means migrating changes an A record rather than the URL judges were given (§14.5). Interacts with decision 2. | Team lead |
| 15 | **When is the account-migration rehearsal scheduled?** | An unrehearsed migration is not a fallback (§14.6). Needs a date in the first fortnight, not an intention. | Team lead |

---

## 16. Document Provenance

| Source | Used for |
|---|---|
| SRS §8 (architecture), §20 (AWS/queue/worker), §24 (security), §26 (deployment/CI-CD) | Baseline topology, job states, security posture, CI requirements |
| `hackathon-structure-and-endpoints.md` | Simplified structure; async helper **superseded** (§3.3); Streamlit UI **superseded** (§3.4) |
| `api-endpoint-contracts.md` | Schemas retained as the frozen contract; four-service topology **superseded** (§3.2) |
| `step3-patient-memory-engine-dev-spec.md` §2.1, §6.3, §6.4 | The append-only DB-grant design (§4.1) and the demo smoke check (§10.5) |
| Design PDFs — Research Gap, Input Processing, Clinical NLP, Patient Memory Engine, SOAP/Discharge | Model inventory (BioClinicalBERT, scispaCy, Gemini 2.5 Pro VLM) driving worker sizing (§4.2) and the artifact strategy (§8); Textract-vs-Gemini pathway split (§4) |
| `docs/structure-decisions.md` | Repository layout; frontend decision (§3.4); refines async decision 4 (§3.3) |

Per SRS §34: if the team changes any decision recorded here, update this file in the same pull request
so developers and coding agents continue to share one source of truth.
