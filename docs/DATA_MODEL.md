# Data Model & Persistence

RecoverAI persists state in SQLite (`sqlite:///recoverai.db` by default) managed by `TransactionManager` (`recoverai/persistence/connection.py`).

## Connection & Transaction Semantics

- **WAL Mode:** For file-backed databases, `PRAGMA journal_mode = WAL;` is enabled on connection creation.
- **Foreign Keys:** `PRAGMA foreign_keys = ON;` is enforced on every connection.
- **Transactions:** `TransactionManager.transaction()` opens a connection, executes `BEGIN`, commits on exit, rolls back on exception, and closes the connection.
- **Migrations:** Sequential `.sql` files in `recoverai/persistence/migrations/` tracked in `schema_migrations`:
  - `001_initial.sql`: Core domain tables and uniqueness indexes.
  - `002_add_workflow_state.sql`: Adds `workflow_state` and `version` columns to `recovery_cases` with a validation trigger.
  - `003_audit.sql`: Creates `audit_events` and indexes on `case_id` and `action_id`.
  - `004_add_plan_snapshot.sql`: Adds `plan_snapshot` column to `recovery_actions`.

---

## Core Tables & Constraints

| Table | Primary Key | Key Columns & Constraints |
|:---|:---|:---|
| `merchants` | `merchant_id` | `display_name`, `default_currency`, `status`, `external_reference` |
| `customers` | `customer_id` | `merchant_id` (FK), `display_name`, `contact_reference` |
| `revenue_events` | `event_id` | `event_type`, `source_type`, `source_event_id`, `merchant_id`, `amount_minor`, `currency`, `external_reference`, `metadata` (JSON). Unique index `idx_revenue_events_source` on `(source_type, source_event_id) WHERE source_event_id IS NOT NULL` |
| `recovery_cases` | `case_id` | `merchant_id`, `customer_id`, `revenue_source`, `amount_at_risk_minor`, `amount_at_risk_currency`, `status` (`OPEN`/`CLOSED`), `workflow_state`, `outcome_type`, `recovered_amount_minor`, `version` |
| `case_source_events` | `(case_id, event_id)` | Join table linking cases to `revenue_events` |
| `risk_assessments` | `assessment_id` | `case_id`, `recovery_probability`, `expected_recovery_minor`, `model_name`, `model_version` |
| `cause_assessments` | `cause_assessment_id` | `case_id`, `category`, `confidence`, `analysis_type`, `evidence_references_json` |
| `intervention_candidates` | `candidate_id` | `case_id`, `action_type`, `expected_recovery_probability`, `expected_recovery_minor`, `eligibility_status` |
| `intervention_plans` | `plan_id` | `case_id`, `selected_action_type`, `selection_reason`, `selection_model_version` |
| `policy_decisions` | `policy_decision_id` | `case_id`, `action_id_or_proposal_id`, `decision`, `policy_version`, `matched_rules_json`, `reason_codes_json` |
| `recovery_actions` | `action_id` | `case_id`, `action_type`, `policy_decision_id`, `idempotency_key`, `workflow_execution_reference`, `external_reference`, `attempt_number`, `status`, `failure_reason`, `plan_snapshot`. Unique indexes on `idempotency_key` and `(case_id, action_type, attempt_number)` |
| `verification_records` | `verification_id` | `action_id`, `case_id`, `verification_source`, `verified_state`, `external_reference`, `evidence_reference_json` |
| `audit_events` | `audit_event_id` | `timestamp`, `event_type`, `actor_type`, `actor_id`, `case_id`, `action_id`, `decision_reference`, `previous_state`, `new_state`, `metadata` |

---

## Entity Relationships

```mermaid
erDiagram
    merchants ||--o{ customers : has
    merchants ||--o{ revenue_events : receives
    merchants ||--o{ recovery_cases : owns
    recovery_cases ||--o{ case_source_events : links
    revenue_events ||--o{ case_source_events : referenced_by
    recovery_cases ||--o{ risk_assessments : has
    recovery_cases ||--o{ cause_assessments : has
    recovery_cases ||--o{ intervention_plans : has
    recovery_cases ||--o{ policy_decisions : evaluated_by
    recovery_cases ||--o{ recovery_actions : executes
    recovery_actions ||--o{ verification_records : verified_by
    recovery_cases ||--o{ audit_events : audited_in
```
