# Frontend — Doctor Dashboard

Next.js + TypeScript + Tailwind CSS + shadcn/ui, per SRS §9.

This directory is intentionally empty apart from this file. Scaffold it in place so the
generator owns its own layout rather than fighting placeholder stubs:

    npx create-next-app@latest . --typescript --tailwind --eslint --app

Then add shadcn/ui:

    npx shadcn@latest init

## Screens to build (SRS §9.1)

| Screen | Purpose |
|---|---|
| Login | Authentication |
| Dashboard | Patients, encounters and pending reviews |
| Patient List | Search / open patients |
| Patient Profile | Demographics, current state and history |
| Clinical Timeline | Longitudinal memory events |
| Document Upload | Upload and monitor processing |
| Extraction Review | Inspect low-confidence extraction and provenance |
| Conflict Center | View / resolve conflicts |
| Consultation Workspace | Enter current encounter data |
| Documentation Review | Edit / approve / reject SOAP or discharge |
| Audit / History | Authorized activity view |

## Hard boundary (SRS §9)

The frontend never connects to PostgreSQL directly and never holds S3, Textract or Gemini
credentials. Every read and write goes through the backend at `/api/v1`, which is the
authorization and business-rule boundary.

The frontend also never chooses a trust tier (SRS §17). Trust transitions are backend
business rules derived from source and verification state.
