---
name: ruby-rails-api-implementation
description: Build and fix Ruby on Rails APIs using RSpec, FactoryBot, serializers, services, Active Job, secure tenant scoping, and safe database changes. Use for coding and applying review fixes.
argument-hint: "[API change, bug, or review finding]"
---

# Implement Ruby on Rails APIs

Implement the requested behavior in the repository. Use the companion ruby-rails-code-review skill when the user requests a review without implementation.

1. Read the repository instructions, Ruby and Rails versions, lockfile, routes, schema, CI and verification commands. Trace the endpoint and its callers through authorization, queries, domain operations, serialization and async processing. Confirm the actual route, schema column types, defaults and constraints, and read a neighboring implementation and spec. Reuse the existing API envelope, naming, dependency seams and layout. Detect API-only versus full-stack Rails from the app configuration before choosing middleware or controller APIs.
2. Define the externally observable contract, including successful and rejected outcomes, side effects, ownership and compatibility. For a bug, identify the smallest existing spec to extend or add a focused regression example at the boundary. When feasible, run it before the fix and confirm it fails for the expected reason. For refactors, use existing behavior coverage and add tests only for a specific gap.
3. Implement a complete vertical slice. Use the references below when the corresponding boundary changes. Keep changes small and avoid unrelated cleanup, extra layers, dependencies and redundant tests. Account for old records, concurrent requests, retries, and mixed deployment versions where applicable.
4. Run the repository's focused checks and the broader checks required by impact and project policy. Verify actual request, persistence and async behavior at the level warranted by the change. Inspect the final diff for missing coverage, dead code, secret exposure and contract drift. Report commands and outcomes, any unverified behavior, and rollout sequencing if applicable.

| Change | Read |
| --- | --- |
| Routes, controllers, authorization, serializers, errors or webhooks | [API boundaries](#api-boundaries) |
| Domain logic, Active Record, PostgreSQL, tenancy or deployment | [Domain and persistence](#domain-and-persistence) |
| Background jobs, retries, integrations or external effects | [Jobs and integrations](#jobs-and-integrations) |
| Specs, factories, regressions, or final verification | [RSpec and verification](#rspec-and-verification) |

For a new Rails API, use RSpec and FactoryBot (formerly FactoryGirl). On an existing Rails API, follow the repository's documented architecture, runtime versions and verification entry points. Apply Coexa conventions where its policy is confirmed. Perform defensive implementation and safe regression verification with synthetic local or test data.

# API boundaries

- Route through the project's API version and resource conventions. Use explicit parameter allowlists and validate nested shapes, pagination limits, filter/sort identifiers and inputs before using them. Use Rails APIs supported by the locked version. Keep actor, tenant, privileged attributes and protected state server-controlled.
- Authenticate the actor, resolve the tenant and membership, scope record lookup, and authorize the action. Apply equivalent controls to nested lookups, bulk actions, exports and signed download links. Use policies and scopes already present in the project. Keep status mapping for forbidden versus absent resources consistent with the API contract.
- Keep controllers responsible for HTTP inputs, authorization and rendering. Move domain operations to the appropriate model or established service boundary. Map domain outcomes to appropriate existing status codes and stable error codes. Follow the project's i18n conventions for user-facing messages. Keep private details and exceptions out of responses and logs.
- Use the existing serializer or representation pattern. Explicitly select public attributes and association fields. Follow the existing external ID contract, including UUIDs for Coexa. Preserve existing response shapes, optional or nullable fields, and types. Avoid queries inside serializers. Preload needed associations on the relation before rendering and apply bounded pagination with a stable order.
- For browser sessions preserve CSRF protection and cookie rules. For webhooks use the provider's maintained verification library against the original request bytes and follow its freshness checks. Deduplicate delivery events durably. Bind SQL values, allowlist structural SQL input, preserve output escaping, protect sensitive data, and validate ownership and limits for private uploads.
- For a new endpoint, cover the relevant transport contract with a request spec and verify through routes, authorization, serializer and persistence. For existing clients, prefer additive changes compatible with old clients and existing data.

## Version changes and client contracts

- Identify affected clients and their current version before changing an endpoint. Keep compatible additions on the existing version. For an authorized breaking change, preserve the old version during the agreed transition, use the established routing/versioning strategy, and update the API contract or OpenAPI source when the project maintains one.
- Resolve versions through explicit routes or an allowlisted mapping. Preserve the documented default and unsupported-version behavior. Give each supported version a focused contract check where its behavior differs, including response fields, status, and errors. Keep shared domain behavior behind the existing seam.
- If retiring a version, use the project's established deprecation and sunset mechanism, communicate the agreed timeline, and verify affected clients can transition before removal.
- When policy logic changes, cover distinct permission rules at the policy boundary and use a focused request example to prove the endpoint wires the policy and scope correctly. Reuse existing checks for unchanged roles.

## Contracts under load and retries

- Keep filtering, sorting, authorization and page boundaries in the same relation. Preserve existing pagination semantics. When a deep or write-heavy collection warrants keyset pagination, use a stable sort plus a unique tiebreaker, and bind the cursor to the relevant filter and scope context. Test boundary pages, duplicate sort values, and malformed cursors.
- For retryable POSTs with an idempotency contract, scope the key by tenant and operation and include the actor if required by the authorization model. Enforce uniqueness in the database. Return the existing operation outcome for matching replays and use the API's conflict response for differing payloads with the same key. Define what happens while the first request is in progress. Recheck authorization on replay and preserve response visibility.
- Use the established cache or rate-limit infrastructure. Bound expensive operations with request, page or export limits that match the contract. For authenticated caching, verify cache keys and HTTP cache rules preserve tenant and viewer visibility. Include a rate-limit response and retry hint only where the API contract defines them.
- When Rswag or another contract generator is already configured, update the contract-owning request examples, regenerate or validate the tracked OpenAPI output with the project command, and check the relevant clients for drift. Reuse those examples as coverage when they verify the same behavior.

# Domain and persistence

- Keep record invariants close to their model or domain object. Use a service for a cohesive workflow across records or adapters, following existing call and result conventions. Pass explicit inputs and avoid coupling domain code to HTTP params or response types. Use query objects where reusable query complexity warrants them. Use callbacks for intrinsic persistence behavior and keep cross-domain orchestration explicit.
- Own transactions at the workflow boundary. Use database constraints for enforceable invariants, with model validation for meaningful feedback. Use atomic conditional updates, unique constraints or deliberate locking when concurrency affects correctness. Review lock ordering and the behavior of bulk APIs that skip validations, callbacks and timestamps. Handle expected constraint failures at a safe transaction boundary.
- Keep queries composable and scoped. Push suitable filtering and aggregation into SQL, use bounded pages and batches, and match indexes to actual query predicates and ordering. Verify join cardinality and serializer-induced N+1s. Keep caches scoped to the tenant and visibility inputs and invalidate them across relevant mutations and permission changes.
- For tenant isolation, propagate tenant identity through request and job entry points. Use the project's RLS connection lifecycle and app role. Confirm behavior with absent context and cleanup on connection reuse. Use transaction-local context only inside an existing transaction on the same connection. Keep elevated database code narrowly scoped with least-privilege owners and grants, explicit trusted search paths, and controlled outputs. Avoid broadening access to get tests passing.
- For Coexa, respect its documented UUID API, tenant-consistent foreign keys and structure.sql conventions. Preserve reporting rules such as historical attribution and current visibility where applicable.
- Make production migrations compatible with old code and existing rows. Check locks, table scans or rewrites, index build behavior and schema dump. For risky changes use expand, migrate, contract, with a resumable backfill, observable completion, a later constraint or removal, and an actual rollback or recovery strategy. Verify upgrade and schema rebuild when affected. Avoid running production migrations as part of implementation verification.

## Choosing implementation boundaries

- For typed inputs or multi-field validation independent of a database row, consider an existing form object or a plain Ruby object with ActiveModel where the repository already uses it. Keep request params out of the domain and represent repeatable business concepts with domain names. Use composition around real responsibilities and preserve established service naming.
- When a query feeds a serializer, load associations on the authorized paginated scope. If compatible with the stack, use strict loading on the relevant relation or spec to surface unexpected association access. Preserve intentional loading behavior and confirm the final response using realistic records.

## Scale-sensitive query and migration decisions

- Match the query projection to how the results are consumed. Use existence queries for presence checks and scalar reads where callbacks and model behavior are unnecessary. If returning partial model records to a serializer, include every attribute and association key it reads. Compare query count, rows read, and indexing against representative local or test data before claiming a performance gain.
- For PostgreSQL, choose concurrent index builds or staged constraint validation when appropriate to the operation, adapter, version and table size. Account for transaction compatibility, lock and statement budgets, and failed or invalid index cleanup. Use the repository's migration safety checks where configured. Keep batching, throttling and abort criteria tied to measured table and replica behavior.
- Design backfills to resume after interruptions and preserve concurrent changes. Check how new writes are handled during the backfill, verify completion before adding the constraint, and describe which deploy can be rolled back after each step. Preserve existing migrations that have already run in shared environments.

# Jobs and integrations

- Use the configured Active Job adapter and project queue conventions. Keep job arguments small and stable across deployments. Resolve current records and tenant membership at perform time where required. Define how to handle deleted records, revoked access, obsolete arguments and stale events.
- Tie enqueueing to committed state using the project's backend-aware mechanism. When an event must survive the gap between commit and publication, use the established outbox or reconciliation mechanism. Keep network calls outside short database locks.
- Assume jobs may run twice or be interrupted. Give each durable business operation a stable identity. Pair a database uniqueness or state-transition guard with the provider's supported idempotency mechanism where applicable. Reconcile an ambiguous timeout before repeating an irreversible external effect. Deal explicitly with concurrent execution, partial success and event ordering.
- Configure timeouts and bounded retry for transient errors. Treat permanent errors distinctly, account for backend retry behavior, and record terminal or stuck state with safe correlation identifiers. Keep the provider boundary mockable or injectable through existing seams. Never require live integrations for routine tests.
- Verify enqueueing when timing or arguments matter, and verify performed behavior separately when the job changes state or makes an external call. Exercise duplicate delivery and the most consequential failure mode when they affect the business invariant.

## Long-running and recurring work

- For resumable jobs, persist progress with the configured backend or use Active Job continuations when the Rails version supports them and the project embraces them. Checkpoint progress after durable work in bounded steps. Make repeated steps safe and verify resumption after an interruption.
- Keep recurring jobs in the existing scheduler configuration. Verify queue ownership, timezone, overlap and missed-run behavior when schedule changes affect the API contract.

## Operational verification

- For important async work, carry a safe request or operation correlation identifier across the API, database and job. Reuse the application's structured logging and instrumentation. Record state transitions, retry or terminal outcomes, and duration without raw payloads, credentials or sensitive identifiers.
- Use low-cardinality metric dimensions, such as operation name or outcome. Keep IDs in approved logs or traces where policy allows them. For critical or long-running workflows, make stuck state visible through existing queue lag, failure and completion signals. Describe what confirms the rollout is healthy and what condition requires intervention.

# RSpec and verification

- Use RSpec and FactoryBot, called FactoryGirl in legacy projects. Use describe for the contract, context for conditions, let for lazy setup, let! for intentionally eager records, and before for shared setup that performs an action. Use shared examples for repeated contracts with explicit inputs, such as two provider adapters or a repeated permission matrix.
- Favor request specs for routes, auth, status and serialization, model specs for domain rules and database behavior, service specs for orchestration, and job specs for enqueueing and resulting effects. Exercise real Active Record and app-role PostgreSQL when database constraints, transactions or RLS are the feature. Stub external services at the adapter boundary. Use deterministic time helpers and controlled job processing. For factories, use lean defaults, semantic traits and build or build_stubbed only where persisted behavior is irrelevant.
- Cover the successful case and the distinct failure modes that can regress, such as invalid input, insufficient privilege or cross-tenant access, missing records, stale or duplicate events, or old-data compatibility. Assert observable results and relevant persisted state. Test query growth at the actual endpoint when N+1 is a regression concern.
- Check existing coverage before adding examples. Keep one example per distinct scenario where practical. Merge cases only if the surviving example catches the same regression at the relevant boundary. Remove dead helpers, unused stubs and redundant factories after tracing shared hooks and implicit Rails or FactoryBot use. An unread let! can still create required state. A green suite alone does not show that deleted tests had equivalent coverage.
- Prefer repo scripts and locked tool versions. If Coexa's P-0014 applies, use its Docker-backed scripts/verify --impact and use --broad for high-risk changes according to repository policy. Start with the targeted spec or the affected contract. Run other configured lint, security, schema and integration checks where relevant. Report skipped or unavailable execution and why.

## Outside-in implementation

- For a new public behavior, start from the smallest request example that demonstrates the contract when HTTP behavior matters. Descend to a focused model, service, or job spec only when that layer owns a distinct rule. Implement one observable slice at a time and refactor after verification.
- Capture the actual initial failure and final result when both runs are possible. A setup error is a blocked check, and inspection can continue alongside in-scope implementation. Distinguish an unrun check from observed output in the handoff.
- Test state changes with precise expectations and reload persisted records where needed. Keep examples isolated. Assert important branches without mirroring internal messages or creating a second suite that repeats the same behavior.

## Decision-driven checks

For each changed boundary, pick the lightest check that would fail if the implementation were wrong. For an idempotent endpoint, verify the response and persisted operation on a replay and test conflicting payloads when applicable. For an indexed cursor endpoint, verify same-sort records cross a page boundary without duplicates or omissions. For a migration, verify both an upgrade with representative old rows and the final constraint behavior. For queue durability and concurrency invariants, use the real adapter or database when the guarantee depends on it and explain gaps when the environment cannot exercise it.
