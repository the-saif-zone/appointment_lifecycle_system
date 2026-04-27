# CRM Appointment Lifecycle System
Managed automation infrastructure for Go HighLevel (GHL) agencies. Six modular n8n workflows handling appointment confirmation, timed reminders, no-show detection, and re-engagement — backed by PostgreSQL state tracking, retry logic, and a dead-letter queue. Eliminates no-shows, automates follow-up, and maintains a full audit trail without manual intervention.

**Demo:** Coming Soon | **Stack:** n8n · PostgreSQL · Supabase · GoHighLevel API

---

## Business Problem

Service-based businesses lose significant revenue to no-shows and manual follow-up gaps. Most GHL agencies rely on static GHL automations with no state tracking, no retry logic, and no visibility into what failed and why.

This system replaces that with a fully managed, multi-workflow automation layer that handles the entire appointment lifecycle — from booking to re-engagement — with production-grade reliability.

---

## System Architecture

Six modular n8n workflows, each independently deployable and demonstrable:

```
GHL Webhook (Appointment Booked)
        │
        ▼
┌─────────────────────┐
│  1. Intake          │  Webhook ingestion, deduplication, Postgres insert
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  2. Confirmation    │  GHL API → send confirmation, update state
└─────────────────────┘

         ┌─────────────────────────────────────────┐
         │  Scheduled Workflows (independent crons) │
         └─────────────────────────────────────────┘
                    │              │              │
                    ▼              ▼              ▼
         ┌──────────────┐  ┌────────────┐  ┌──────────────────┐
         │  3. Reminder │  │  4. No-Show│  │  5. Reconciliation│
         │  Sequence    │  │  Handler   │  │  (Retry + DLQ)   │
         └──────────────┘  └────────────┘  └──────────────────┘

┌─────────────────────┐
│  6. Backfill        │  One-time manual sync of existing GHL appointments
└─────────────────────┘

         ┌─────────────────────────────────────────┐
         │         PostgreSQL via Supabase          │
         │  appointment_events · workflow_runs      │
         │  dead_letter_queue                       │
         └─────────────────────────────────────────┘
```

---

## Workflow Breakdown

### 1. Intake
- Receives GHL appointment webhook via POST
- Deduplicates on `appointment_id` before any write
- Normalises payload into internal schema
- Inserts into `appointment_events` with status `received`
- Triggers Workflow 2 via `Execute Workflow` node
- Logs execution to `workflow_runs`

### 2. Confirmation
- Called by Workflow 1 via internal trigger
- Fetches contact details from GHL API
- Sends confirmation message (SMS or email) via GHL REST API
- Updates `appointment_events` status: `confirming` → `confirmed`
- On failure: increments `retry_count`, sets `next_retry_at`, logs error

### 3. Reminder Sequence
- Cron trigger (every 10 minutes)
- Queries `appointment_events` for confirmed appointments within 24h and 2h windows
- Processes in batches via Loop Over Items to prevent API bursts
- Sends reminders via GHL API per window
- Updates `reminder_1_sent` / `reminder_2_sent` flags on completion
- Logs each reminder event to `workflow_runs`

### 4. No-Show Handler
- Cron trigger (every hour)
- Queries for appointments past their scheduled time with non-terminal status
- Cross-checks appointment status against GHL API before marking no-show
- Updates `appointment_events` status to `no_show`
- Fires re-engagement message via GHL API
- Tags contact as `no-show` in GHL
- Updates opportunity stage in GHL pipeline
- Logs outcome to `workflow_runs`

### 5. Reconciliation
- Cron trigger (every 30 minutes)
- Queries `appointment_events` for failed events where `retry_count < 3` and `next_retry_at < NOW()`
- Re-triggers the relevant workflow via stored `failed_workflow_url`
- Increments `retry_count`, resets `next_retry_at` on retry
- After 3 failures: marks status `failed`, moves payload to `dead_letter_queue`, fires alert
- Logs all retry and escalation events to `workflow_runs`

### 6. Backfill
- Manual trigger — run once per client at onboarding
- Fetches existing and upcoming appointments from GHL API in batches
- Upserts into `appointment_events` with `source = 'backfill'`
- Prevents duplicate processing of pre-existing appointments
- Disabled after successful initial sync

---

## Database Schema

<details>
<summary>Database Schema</summary>

### `appointment_events`
Primary state table. One row per appointment, updated throughout lifecycle.

| Column | Type | Notes |
|---|---|---|
| appointment_id | TEXT UNIQUE | Business key, used for dedup |
| event_id | TEXT | GHL event reference |
| idempotency_key | TEXT | Composite dedup key |
| contact_id | TEXT | Used for all GHL API calls |
| event_type | TEXT | booked, cancelled, rescheduled |
| client_id | TEXT NOT NULL | Internal multi-tenant identifier |
| platform | TEXT NOT NULL | ghl, hubspot, etc. |
| source | TEXT | webhook or backfill |
| status | TEXT | received → confirming → confirmed → no_show → failed |
| retry_count | INT | Incremented on each retry attempt |
| last_error | TEXT | Last failure message |
| next_retry_at | TIMESTAMP | Cleared on permanent failure |
| failed_workflow_url | TEXT | Webhook URL for retry re-trigger |
| payload | JSONB | Raw event payload for replay |
| appointment_time | TIMESTAMP | Appointment scheduled time |
| reminder_1_sent | BOOLEAN | 24h reminder dispatched |
| reminder_2_sent | BOOLEAN | 2h reminder dispatched |
| created_at | TIMESTAMP | Immutable |
| updated_at | TIMESTAMP | Updated on every state change |

### `workflow_runs`
Append-only execution log. Never updated.

| Column | Type | Notes |
|---|---|---|
| workflow_name | TEXT | Exact n8n workflow name |
| event_id | TEXT | Linked appointment event |
| client_id | TEXT | Multi-tenant filter |
| platform | TEXT | CRM identifier |
| status | TEXT | complete, failed, retried |
| error | TEXT | Null on happy path |
| execution_time_ms | INT | Optional performance tracking |
| created_at | TIMESTAMP | |

### `dead_letter_queue`
Permanent failure store. Never updated.

| Column | Type | Notes |
|---|---|---|
| event_id | TEXT | |
| payload | JSONB | Full event payload for manual replay |
| failure_reason | TEXT | |
| retry_count | INT | Always 3 at time of insert |
| replay_status | TEXT | pending, replayed, abandoned |
| client_id | TEXT | |
| platform | TEXT | |
| created_at | TIMESTAMP | |

</details>

---

## Key Engineering Decisions

**Idempotency**
Every incoming webhook is checked against `appointment_id` before any processing begins. Duplicate webhook deliveries are silently dropped at the intake layer.

**State machine design**
`appointment_events.status` follows a strict progression. No workflow advances state without reading current state first. Status is never assumed — always read from Postgres.

**CRM-agnostic data layer**
`client_id` is the system's internal identifier — not GHL's `locationId`. All queries filter by `client_id`. `platform` column enables multi-CRM reporting without schema changes.

**Retry architecture**
Failed events are not immediately dead. Reconciliation retries up to 3 times with 30-minute intervals via `next_retry_at`. Only after 3 failures is the event escalated to `dead_letter_queue` and an alert fired.

**Dead-letter queue**
Permanently failed events are moved out of `appointment_events` to keep the primary table clean. Each DLQ record retains the full original payload for manual inspection and replay.

**Outbound message delivery**
No email or SMS is sent from n8n directly. All messages are dispatched via GHL REST API using `contact_id`. GHL handles delivery infrastructure, channel routing, and opt-out compliance.

**Batch processing**
Scheduled workflows use n8n's 'Loop Over Items' node with batch size 1 to prevent concurrent GHL API calls and stay within rate limits.

**Template deployment model**
All workflows are built with placeholders (`{{CLIENT_ID}}`, `{{PLATFORM}}`, `{{GHL_API_KEY}}`). New client onboarding = clone workflows, replace placeholders, create credential, run Backfill once.

---

## API Integration

All GHL communication uses the v1 REST API with Header Auth:

```
Authorization: Bearer {{GHL_API_KEY}}
```

Endpoints used:
- `POST /v1/conversations/messages` — send SMS or email
- `GET /v1/appointments/:id` — verify appointment status
- `POST /v1/contacts/:id/tags` — tag contact
- `PUT /v1/opportunities/:id` — update pipeline stage
- `GET /v1/appointments` — backfill sync

Credentials are stored as named n8n credentials per client. Never hardcoded in workflow nodes.

---

## Error Handling

Error flows are handled in a dedicated pass across all workflows after happy paths are complete. Pattern applied consistently:

```
Node failure
    │
    ▼
IF retry_count < 3
    │
    ├── True → increment retry_count
    │          set next_retry_at = NOW() + 30 min
    │          log to workflow_runs (status: retried)
    │
    └── False → update status = 'failed'
                insert into dead_letter_queue
                fire alert (Slack / email)
                log to workflow_runs (status: failed)
```

---

## Testing & Validation

- **End-to-end test:** Book appointment in GHL → trace through all 6 workflows → verify Postgres state at each step
- **Idempotency test:** Send identical webhook twice → confirm single row in `appointment_events`
- **Retry test:** Manually trigger a failure → confirm `retry_count` increments → confirm DLQ insert on 3rd failure
- **Dead-letter replay:** Update `next_retry_at` to `NOW()` on a failed row → confirm Reconciliation picks it up
- **Postman collection:** One request per workflow trigger, documented with expected responses

---

## Deployment (Per Client)

1. Collect `client_id`, GHL API key, message channel preference, message content
2. Clone all 6 workflows into client's n8n Cloud instance
3. Replace `{{CLIENT_ID}}`, `{{PLATFORM}}`, `{{GHL_API_KEY}}` across all workflows
4. Create Header Auth credential with client's GHL API key
5. Run Workflow 6 (Backfill) once — disable after successful sync
6. Confirm GHL webhook is live and fire a test appointment end-to-end

---

## Tech Stack

| Layer | Tool |
|---|---|
| Workflow orchestration | n8n Cloud |
| Database | PostgreSQL via Supabase |
| DB management | Postico |
| CRM | GoHighLevel (GHL) |
| API testing | Postman |
| Demo recording | OBS, CapCut |
| Hosting | Client n8n Cloud instance |

---
