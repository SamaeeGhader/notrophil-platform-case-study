# Engineering Challenges

## Legacy modernization
**Challenge:** The original application was largely monolithic, and dependencies across business domains made maintenance and feature delivery increasingly difficult.

**Approach:** Introduced `app/Modules`, separated newer capabilities by business domain, added module service providers/routes/migrations, moved business logic into service and action layers, and used contracts, DTOs, repositories, policies, and integration boundaries where appropriate. Compatibility with legacy components was preserved.

## Concurrent operator workflows
**Challenge:** Multiple operators could attempt to claim or update the same case in sales, referral, renewal, and call-queue workflows.

**Approach:** Database transactions, `lockForUpdate`, claim records and history, ownership re-checks inside transactions, Redis/cache locks, `WithoutOverlapping`, and controlled lock-release flows.

## Duplicate SMS prevention
**Challenge:** Job retries, network failures, and concurrent execution can create duplicate or ambiguous message outcomes.

**Approach:** Send-intent and event-intent records, deduplication, unique business keys, locks, provider-status synchronization, delivery logs, controlled resend review, and dedicated SMS queues.

## Multi-stage business workflows
**Challenge:** Recruitment, examinations, admission selection, contracts, and sales contain multiple steps and state-dependent business rules.

**Approach:** Explicit lifecycle states and transitions, transition history, audit fields, service-layer validation, DTOs, enums, policies, state-dependent actions, deadlines, eligibility services, and snapshots where needed.

## WordPress and legacy integrations
**Challenge:** User and advisor information was distributed across the core panel, WordPress, and legacy data stores.

**Approach:** Separate database connections, WordPress API services, synchronization commands, mapping/bridge services, batch processing, dry-run support, reconciliation, and operational logs.

## Scope note
The platform uses transactions, snapshots, calculation hashes, audit fields, and background processing in selected operational and financial workflows. This case study does not describe it as a high-volume financial ledger or banking system.
