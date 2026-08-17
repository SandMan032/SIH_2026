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
| **RDS PostgreSQL** | System of record — all 12 tables | See §4.1. Not a Postgres container. This one is load-bearing. |
| **Redis** (container) | Celery broker + result backend | Queue state is disposable — a lost queue costs a re-upload. In-container is fine. ElastiCache is the scale-up swap and buys nothing today. |
| **S3** | Uploaded source documents (PDF/JPG/PNG) | Private bucket, SSE enabled, Block Public Access on, no public policy. Uploads go here from day one — never to container local disk (§9). |
| **Textract** | OCR for the **typed-document pathway only** | Handwritten and multilingual input route to Gemini 2.5 Pro VLM instead, per the Input Processing design and `api-endpoint-contracts.md` §1.1–1.3. Textract is not asked to read handwriting. |
| **SSM Parameter Store** (SecureString) | Gemini API key, DB credentials, JWT signing key | Free at our volume; Secrets Manager (~$0.40/secret/month) is equally fine and adds rotation we will not use. **[engineering decision]** Either is acceptable — pick one and be consistent. |
| **CloudWatch Logs** | Container logs shipped off the box | So a crashed container's logs survive the crash (§8.2). |
| **ACM + Route 53** | TLS certificate and DNS, *if* a domain is used | Optional — see the open decision in §12. Without a domain, the demo runs over plain HTTP on the instance's public DNS. |

### 4.1 Why RDS and not a Postgres container

This is the least obvious choice here, so the reasoning is written out.

Step 3's core guarantee is that `patient_memory_event` is **append-only** — corrections and trust-tier
changes are new rows, never edits. The Step 3 dev spec states that this is
*"enforced at the DB layer, not just app logic — revoke `UPDATE`/`DELETE` grants on this table for the
application role"* (§2.1), and its guardrail regression tests (§6.3) require that a raw SQL `UPDATE`
or `DELETE` from the application role **fails at the database permission level**, not merely that the
application avoids issuing one.

That requires a dedicated least-privilege application role, separate from the master user, with
`UPDATE`/`DELETE` explicitly revoked on that table:

```sql
-- Illustrative. Runs once, after migrations, as the master user.
CREATE ROLE mediscribe_app LOGIN PASSWORD '<from-parameter-store>';
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO mediscribe_app;
REVOKE UPDATE, DELETE ON patient_memory_event FROM mediscribe_app;   -- the invariant
-- conflict_log stays mutable by design (Step 3 spec §2.3 — status transitions are administrative state)
```

Note that Alembic must run as the **master user**, not `mediscribe_app` — a role that cannot `DELETE`
from `patient_memory_event` also cannot cleanly roll a migration back.

A throwaway Postgres container makes this grant setup easy to lose: it lives in an init script that
silently no-ops when the volume already exists, or it vanishes entirely on a `docker compose down -v`
during debugging. The failure is silent — the append-only test passes locally where someone ran the
grants by hand, and fails on the deployed instance where nobody did. **This is a demo-critical
invariant**: the append-only guarantee is one of the specific things the memory engine is being
evaluated on, and "we enforce it in application code" is a materially weaker claim than "the database
rejects it."

RDS gives us a database whose lifecycle is independent of `docker compose down`, with the role setup
applied once and a snapshot to restore from.

**[engineering decision]** `db.t4g.micro` (2 vCPU burstable, 1 GB) is sufficient for demo data volume;
`db.t4g.small` (2 GB) if seeding turns out to be slow. Postgres 16, single-AZ, **not** publicly
accessible, in the same VPC as the instance, reachable only from the EC2 security group.

### 4.2 EC2 instance sizing — driven by worker memory, not CPU

The binding constraint is the **worker's resident memory**, because it loads BioClinicalBERT and
scispaCy into the process and keeps them there.

| Component in `worker` | Approximate resident memory |
|---|---|
| PyTorch CPU runtime | ~800 MB – 1 GB |
| BioClinicalBERT (BERT-base, ~110M params, fp32) | ~450 MB weights + activation overhead |
| scispaCy / spaCy pipeline | ~300 – 600 MB depending on model |
| Tokenizers, Celery, app code, headroom | ~500 MB |
| **Realistic worker RSS** | **~2.5 – 3.5 GB** |

Add `api` (~0.5–1 GB), `frontend` (~0.5–1 GB), `redis` (~0.25 GB), `caddy` (~64 MB), plus the host OS
and Docker daemon, and the floor is around 6–7 GB.

**Recommendation: `t3.xlarge` (4 vCPU, 16 GB).** **[engineering decision]**

- `t3.large` (2 vCPU, 8 GB) is the absolute floor and leaves almost no headroom. A second concurrent
  upload during judging can push the worker into the OOM killer.
- `t3` instances are **burstable** — sustained inference can exhaust CPU credits and throttle you
  mid-demo. If that is observed during a rehearsal, move to `m5.xlarge` (4 vCPU, 16 GB, non-burstable).
- **No GPU.** BERT-base CPU inference on short clinical text is fast enough at this concurrency, and a
  GPU instance costs roughly ten times as much for no demo-visible benefit.

**Root volume: 50 GB gp3, not the 8 GB default.** **[engineering decision]** The worker image is large
(§6) — with the previous image retained for rollback, plus Docker layer cache, plus logs, an 8 GB root
volume fills partway through the second deploy. A full disk on demo day looks exactly like a broken
application and takes far longer to diagnose than it should.

---

## 5. Compose Topology

Six services. Each is separate for a stated reason.

| Service | Why separate |
|---|---|
| `api` | FastAPI, stateless. Must stay responsive while inference runs. Scaled and restarted independently. |
| `worker` | Celery. Extraction → NLP → validation. BioClinicalBERT lives here. Isolated so a model OOM kills the worker, not the API — the UI keeps responding and reports the job as `FAILED` instead of the whole site going down. |
| `frontend` | Next.js. Different runtime (Node, not Python), different build, different failure modes. |
| `redis` | Broker. Standard image, no build. |
| `migrate` | **One-shot.** Runs Alembic, exits. Not a long-running service, and *not* run on API startup — see below. |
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
  migrate:
    image: ${ECR_REGISTRY}/mediscribe-api:${IMAGE_TAG}
    command: ["alembic", "upgrade", "head"]
    environment:
      # master user — a least-privilege role cannot roll a migration back (§4.1)
      DATABASE_URL: ${DATABASE_URL_MIGRATOR}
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
    mem_limit: 1g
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
    command: ["celery", "-A", "app.core.celery_app", "worker", "--loglevel=info", "--concurrency=2"]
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
    mem_limit: 5g               # BioClinicalBERT + scispaCy; see §4.2 and the OOM note below
    restart: unless-stopped
    logging: *default-logging

  frontend:
    image: ${ECR_REGISTRY}/mediscribe-frontend:${IMAGE_TAG}
    environment:
      NODE_ENV: production
    mem_limit: 1g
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
```

### 5.3 Memory limits — read this part

**An under-resourced `worker` will OOM mid-demo, and the failure is confusing.** The container is
killed by the kernel; Docker restarts it; the Celery task that was running is lost. From the UI, the
job sits in `NLP_PROCESSING` forever with no error, because nothing got the chance to write a `FAILED`
status. You will look for a bug in the pipeline code and it will not be there.

- Set `worker` `mem_limit` to **at least 4 GB**, 5 GB recommended on a 16 GB instance.
- Confirm the limits leave headroom: the sum of all `mem_limit` values must be comfortably under
  instance RAM, because the host OS and Docker daemon need their share.
- `docker stats` during a rehearsal upload tells you the real number in about thirty seconds. Do this
  once, before demo day, with a realistic multi-page PDF.
- If you see exit code **137**, that is the OOM killer. It is not a Python bug.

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
`json-file` driver has **no rotation**, and an unbounded log file on a 50 GB volume is a slow-motion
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
/mediscribe/demo/gemini_api_key      SecureString
/mediscribe/demo/db_url_app          SecureString   # least-privilege role (§4.1)
/mediscribe/demo/db_url_migrator     SecureString   # master user, migrations only
/mediscribe/demo/jwt_signing_key      SecureString
/mediscribe/demo/s3_bucket            String
```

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
- Keep ECR in the **same region** as the instance. Cross-region image pulls are slower and incur data
  transfer charges.
- Keep the previous image tag on disk for rollback (§9.4) — this is part of why the root volume is
  50 GB (§4.2).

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
during the event and why the root volume is 50 GB (§4.2).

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
| RDS, S3 | **Unchanged.** Both are already external, which is exactly why the migration is small |

RDS and S3 being unchanged is the point of §11 — the stateful parts are already outside the compute
layer, so moving compute is a compute-only problem.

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

## 13. Cost Note

**Order of magnitude only. Verify current pricing** — rates vary by region and change. Figures below
are indicative for a low-cost region, in USD.

| Item | Rate (approx.) | 3-day demo window | Monthly if left running |
|---|---|---|---|
| EC2 `t3.xlarge` | ~$0.17/hr | ~$12 | ~$120 |
| RDS `db.t4g.micro`, single-AZ | ~$0.02/hr | ~$1.50 | ~$15 |
| EBS 50 GB gp3 | ~$0.08/GB-mo | ~$0.40 | ~$4 |
| S3 | negligible at demo volume | <$1 | <$1 |
| ECR (~8 GB across tags) | ~$0.10/GB-mo | ~$0.10 | ~$0.80 |
| Textract | ~$1.50/1k pages (text detection) | <$2 | — |
| Gemini API | per-token | <$5 | — |
| CloudWatch Logs | ~$0.50/GB ingested | <$1 | — |
| **Total** | | **roughly $20–25** | **roughly $140–160** |

**Textract has a large price spread** — forms-and-tables analysis (`AnalyzeDocument`) costs
substantially more per page than plain text detection (`DetectDocumentText`). At demo volume the
absolute difference is small, but confirm which API the Step 1 pathway calls before running a bulk
test. See the open decision in §14.

### 13.1 Tear down after judging

In this order:

1. **Stop or terminate the EC2 instance** — the largest line item by far.
2. **Take a final RDS snapshot, then delete the instance.** The snapshot is cents per month and lets
   you restore the exact demo state later. Deleting without a snapshot loses the demo data
   irrecoverably.
3. **Delete unused ECR image tags** — keep the demo-day tag.
4. **Leave S3 alone** — demo volume costs under a dollar and the source documents are useful evidence.
5. **Set a billing alarm now, not later.** ~$50/month is a reasonable threshold. A forgotten instance
   running for a month is the classic student AWS bill, and it is entirely avoidable.

### 13.2 What EKS would have added

Supporting the §2 decision:

| Item | Approx. monthly |
|---|---|
| EKS control plane | ~$73 (~$0.10/hr, charged whether or not anything runs) |
| Worker nodes (2 × `t3.large` for scheduling headroom) | ~$120 |
| NAT gateway (private node egress) | ~$33 + data transfer |
| Application Load Balancer | ~$16 + LCU charges |
| **Additional** | **~$240/month over the Compose setup** |

Roughly **three times the cost** — before counting engineering hours on IRSA, ingress, and probe
tuning, which is the larger expense at this team size. For a workload of five sequential requests, the
cost comparison and the risk comparison point the same way.

---

## 14. Open Decisions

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

---

## 15. Document Provenance

| Source | Used for |
|---|---|
| SRS §8 (architecture), §20 (AWS/queue/worker), §24 (security), §26 (deployment/CI-CD) | Baseline topology, job states, security posture, CI requirements |
| `hackathon-structure-and-endpoints.md` | Simplified structure; async helper **superseded** (§3.3); Streamlit UI **superseded** (§3.4) |
| `api-endpoint-contracts.md` | Schemas retained as the frozen contract; four-service topology **superseded** (§3.2) |
| `step3-patient-memory-engine-dev-spec.md` §2.1, §6.3, §6.4 | The RDS / DB-grant justification (§4.1) and the demo smoke check (§10.5) |
| Design PDFs — Research Gap, Input Processing, Clinical NLP, Patient Memory Engine, SOAP/Discharge | Model inventory (BioClinicalBERT, scispaCy, Gemini 2.5 Pro VLM) driving worker sizing (§4.2) and the artifact strategy (§8); Textract-vs-Gemini pathway split (§4) |
| `docs/structure-decisions.md` | Repository layout; frontend decision (§3.4); refines async decision 4 (§3.3) |

Per SRS §34: if the team changes any decision recorded here, update this file in the same pull request
so developers and coding agents continue to share one source of truth.
