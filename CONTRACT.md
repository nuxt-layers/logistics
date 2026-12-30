# Logistics public contract

| Item | Definition |
|---|---|
| Artefact | Logistics — Domain capability, service subtype; stateful framework-independent TypeScript core with optional Nuxt HTTP and presentation contribution |
| Package | `@nuxt-layers/logistics` |
| Contract | **1.0.0-target** (compatibility identifier `1`) |
| Status | Target contract only. No implementation, package release, runtime export or verification exists. It is not an accepted operational dependency. |

Logistics plans, despatches, moves, tracks and reconciles goods between sites and external parties. Its users are operators, despatchers, drivers, supervisors, cost reviewers, support staff, recipients, administrators and consuming applications. A single person making a manual delivery and a multi-leg fleet or carrier operation use the same lifecycle.

**Logistics owns** shipments and consignments, transport handling units, legs, despatch waves, carrier selection and tender evidence, route optimisation, transport assignments and itineraries, manifests and loading instructions, custody observations, tracking and estimated arrival, delivery and return proof, transport exceptions, claims and freight cost evidence. Despatch management is part of Logistics; a despatcher is a permission, not another artefact.

**Logistics does not own** commercial commitments or agreed returns (Order); picking, packing and loading (Warehouse, Manufacturing); stock balances, lots and serial genealogy (Inventory); places, site gates and internal circulation (Location, Facility); road-network paths and matrices (a replaceable routing provider); vehicles, reservations, employment and driver eligibility (Asset, Booking, Employment, Workforce Scheduling, Verification); party and contact masters or digital authority (Party, Profile, IAM artefacts); provider credentials and connectors (Integrations); prices, billing, invoices, payments and accounting (their owners); policy, legal clearance, rights and procedures (Policy, Legal Compliance, Privacy, Workflow); byte custody, scanning, search, reporting and notification delivery (Storage, Content Security, Search, Reporting, Notifications).

A carrier report does not prove stock receipt, change of title, fulfilment acceptance, payment, a journal posting or legal compliance. No external booking is presumed confirmed. Terms: **must**, **refuses** and **returns** are mandatory. *Selected* means the host enabled the mode that needs a provider; a selected provider is mandatory for that mode.

## Install

After implementation acceptance, declare `"@nuxt-layers/logistics": "github:nuxt-layers/logistics#master"` and record the resolved commit in the host lockfile. Target output is compiled ESM with TypeScript declarations, without install scripts.

| Export | Holds | Runs in |
|---|---|---|
| `@nuxt-layers/logistics` | `composeLogistics`, `LogisticsRuntime`, `LogisticsService`, `LogisticsError`, every type below | Server |
| `@nuxt-layers/logistics/contracts` | Types, JSON Schemas, permission, setting, error and event declarations | Server and browser; no Node, Nuxt or Vue imports |
| `@nuxt-layers/logistics/adapters` | Adapters between published provider and consumer contracts and Logistics, and Logistics' source contributions | Server |
| `@nuxt-layers/logistics/migrations` | `migrateLogistics` | Server, migration credential |
| `@nuxt-layers/logistics/testing` | `createLogisticsSubstitute` and the conformance suite | Test only |
| `@nuxt-layers/logistics/nuxt` | Optional Nuxt layer: HTTP routes, pages, components, `useLogistics` | Nuxt |
| `@nuxt-layers/logistics/presentation` | Optional Vue components and their prop and event types | Browser |
| `@nuxt-layers/logistics/capability` | `capability.json` | Any |

No other path is public. Never import private files or read the `logistics` database schema. Nuxt, Vue, UI and Theme Manager are optional peers used only by presentation.

### Compose once

```ts
import { composeLogistics, type LogisticsBindings } from '@nuxt-layers/logistics'

export async function startLogistics(bindings: LogisticsBindings) {
  const logistics = await composeLogistics(bindings, { http: false, presentation: false })
  const ready = await logistics.initialise()
  if (ready.state === 'unavailable') throw new Error(ready.reasons.join(','))
  return logistics
}
```

```ts
function composeLogistics(bindings: LogisticsBindings, options?: LogisticsOptions): Promise<LogisticsRuntime>

interface LogisticsOptions {
  http?: boolean            // default false
  presentation?: boolean    // default false; requires http and UI and Theme Manager composed in the host
  schema?: string           // default 'logistics'
}
interface LogisticsRuntime {
  service: LogisticsService
  contextFor(caller: Caller, input?: ContextInput): Promise<Context>
  initialise(): Promise<Readiness>          // checks migrations, role, providers, settings and time; recovers leases
  tasks: readonly { name: string; every: string; run(): Promise<void> }[]   // `every` is five-field cron
  relay(options?: { limit?: number }): Promise<{ delivered: number; failed: number }>   // drains events and audit evidence
  contributions: LogisticsContributions
  shutdown(deadlineMs?: number): Promise<void>   // stops admission, checkpoints jobs, releases leases; default 10000
}
interface ContextInput { controlGroupId?: ID; purpose?: string; correlationId?: ID; deadline?: Instant }
interface Readiness { state: 'ready'|'degraded'|'unavailable'; reasons: string[]
  features: Record<'manual'|'own-fleet'|'carrier'|'multimodal'|'optimisation'|'recipient'|'offline', 'ready'|'disabled'|'unavailable'> }
```

Call `composeLogistics` once per installation. It rejects with `LogisticsCompositionError { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }` when a required binding is absent or malformed. There is no fallback store or provider.

With Nuxt, add `extends: ['@nuxt-layers/logistics/nuxt']`, compose with `{ http: true }`, then call `provideLogisticsRuntime(runtime)` once. Import, composition, bindings and registration together must stay within 50 lines of capability-specific host code.

Before start-up an operator runs `migrateLogistics({ pool: migrationPool, schema: 'logistics', runtimeRole })`. It applies owner migrations, grants and row-level security transactionally and is safe to repeat. The runtime pool must not use the migration role.

## Settings

Declared to Configuration with owner `logistics`, definition version 1, visibility `server` and sensitivity `organisational`; export `logisticsSettingDeclarations`. Configuration owns storage, resolution and change history; Logistics owns validation and meaning. *Platform* is the installation. Logistics offers no user-account override.

| Key (`logistics.` prefix) | Type and default | Bounds; scopes | Effect |
|---|---|---|---|
| `enabled-modes` | set of `manual`, `own-fleet`, `carrier`, `multimodal`; `['manual']` | `manual` cannot be removed; platform, tenant | Modes offered; a mode needs ready providers before it is enabled |
| `service-default` | service reference, none | tenant, group | Planning default only, never an implicit release |
| `default-origin` | place reference, none | tenant, group | Planning default; Checkout delivery options need it |
| `route-objective` | `time`\|`distance`\|`cost`\|`utilisation`, `time` | tenant, group | Next candidate; needs qualified data |
| `max-stops` | integer, 250 | ≤ 1000; platform, tenant may lower | Optimisation admission |
| `max-vehicles` | integer, 25 | ≤ 100; platform, tenant may lower | Optimisation admission |
| `optimisation-seconds` | integer, 30 | ≤ 120; platform, tenant may lower | Solver budget |
| `matrix-max-age-seconds` | integer, 900 | 60–3600; platform, tenant | Older matrices are stale; provider expiry may shorten |
| `eta-max-age-seconds` | integer, 900 | 60–3600; platform, tenant | Older estimates are marked stale |
| `proof-profile-ref` | verified reference, none; **required for release** | tenant | Proof method and verification rules per service |
| `applicable-policy-profile-ref` | verified reference, none; **required for release** | tenant | Which policy applies |
| `operational-zone` | IANA zone; installation zone | tenant, group | Display and planning default |
| `max-page` | integer, 100 | 1–250; platform | Page size |
| `max-batch-rows` | integer, 1000 | 1–10000; platform | Import and batch rows |
| `max-request-bytes` | integer, 1048576 | ≤ 4194304; platform | Command body size |
| `max-units-per-shipment` | integer, 1000 | ≤ 10000; platform, tenant may lower | New or changed plans |
| `max-legs-per-shipment` | integer, 100 | ≤ 500; platform, tenant may lower | New or changed plans |
| `provider-timeout-seconds` | integer, 15 | 1–60; platform, tenant | Next provider call |
| `retry-limit` | integer, 5 | 0–10; platform, tenant | Safe retries only |
| `retry-base-seconds` | integer, 5 | 1–60; platform, tenant | Exponential back-off, capped at 15 minutes |
| `reconciliation-interval-seconds` | integer, 300 | 60–3600; platform, tenant | Unknown carrier outcomes and stale work |
| `stale-work-minutes` | integer, 15 | 1–1440; platform, tenant | Stale-work exception |
| `offline-enabled` | boolean, `false` | tenant | Driver offline mode; disabling purges at next contact |
| `offline-expiry-hours` | integer, 8 | 1–24; tenant | Life of cached route and queued captures |
| `recipient-tracking-enabled` | boolean, `false` | tenant | Needs IAM recipient entitlement |
| `cache-ttl-seconds` | integer, 60 | 0–300; platform | Derived summaries only |
| `retention-profile-ref` | verified reference, none; **required before live use** | platform, tenant | Retention and holds per record class |
| `audit-risk-profile-ref` | verified reference, none; **required before live use** | platform, tenant | Audit capture floors |
| `replay-retention-days` | integer, 30 | 30–365; platform | Longer while an outcome is unresolved |
| `export-expiry-hours` | integer, 24 | 1–72; platform, tenant | Life of export output |
| `per-tenant-active-jobs` | integer, 4 | ≤ 16; platform | Fair job admission |
| `per-tenant-requests-per-minute` | integer, 600 | ≤ 6000; platform | Rate limit; stricter security limits allowed |
| `evidence-max-bytes` | integer, 10485760 | ≤ 52428800; platform, tenant | Proof attachment size; Storage and scanner limits also apply |
| `notification-enabled` | boolean, `false` | tenant | Notice intent; needs Notifications |

Precedence is legal, security and domain invariants, then the platform ceiling, then tenant and group values. A lower level never weakens a mandatory control. A missing required setting, an invalid value or an unreadable revision refuses the affected action. Changes apply prospectively, revalidate affected plans and approvals, and never rewrite actual custody. Settings hold no secrets; provider credentials belong to Integrations.

## Host passes

`LogisticsBindings` is one object. Logistics owns these port shapes: they state what Logistics consumes, not what another artefact exports. `@nuxt-layers/logistics/adapters` maps each published provider as set out under *Provider and consumer reconciliation*, so the host writes no domain adapter, store or relay.

| Binding | Required | Provider | Without it |
|---|---|---|---|
| `installationId` | Yes | Host | Composition refused |
| `database` | Yes | Application PostgreSQL 18 | Every operation refuses `logistics.persistence-unavailable` |
| `resolveCaller` | For HTTP and screens | IAM (Identity, Authentication), for example through IAM Integration | HTTP refuses |
| `decide` | Yes | IAM (Authorisation) | Protected work refuses |
| `clock` | Yes | Clock, with Infrastructure's time-quality evidence | Time-sensitive commands refuse `logistics.time-unavailable` |
| `uuid` | Yes | UUID Generator | New records refuse |
| `cryptography` | Yes | Cryptographic | Intent digests, cursors and restricted evidence refuse |
| `configuration` | Yes | Configuration | Affected actions refuse `logistics.configuration-invalid` |
| `audit` | Yes | Audit | Effects needing prior evidence and sensitive disclosures refuse `logistics.audit-unavailable` |
| `diagnostics` | Yes | Logging | Bounded local buffer; readiness degraded |
| `events` | Yes | Message Queue | Events stay in the outbox; backlog degrades readiness |
| `policy` | For governed actions | Policy | Governed actions are held `logistics.policy-unknown` |
| `workflow` | When policy requires a procedure | Workflow | Those actions refuse `logistics.procedure-required` |
| `constraints` | When duties apply | Privacy, Legal Compliance | Affected movement, disclosure or disposal refuses |
| `obligations` | For source-driven shipments | Order, Party | Source-driven shipments are held; manual intent is unaffected |
| `readiness` | Warehouse and stock modes | Warehouse, Inventory | Release of affected legs is held |
| `sites` | Referenced places and sites | Location, Facility | Referenced places are held; a manual address works only when no source requires the reference |
| `resources` | Own-fleet mode | Asset, Booking, Employment, Workforce Scheduling, Verification | Assignment holds `logistics.assignment-unavailable` |
| `carriers` | Carrier mode | Integrations | No tenders or callbacks; manual and own-fleet work continues |
| `roadNetwork` | For matrix optimisation | Replaceable routing provider | Manual sequencing with unknown travel values |
| `files` | For retained bytes and attachments | Storage, Content Security | Proof that needs an attachment stays pending; exports stream |
| `exporter` | For PDF, XLSX and ODS | Export | Those formats refuse `logistics.export-incompatible`; native formats work |
| `entitlement` | When commercially limited | Subscription | Unknown required entitlement refuses new admission; existing custody is protected |
| `notices`, `tasks` | No | Notifications, Task | Native queues still show the condition |
| `cache` | No | Caching | Reads go to the database |
| `signals` | No | Observability | Health stays available through `getHealth` |

Unattended work also needs a scheduler to run `tasks`. Logistics depends directly on the framework-independent `@nuxt-layers/error-normalisation` library. No provider may call Logistics through a port Logistics depends on.

```ts
interface CallContext { correlationId: ID; deadline: Instant; signal?: AbortSignal }
type PortResult<T> = { state: 'ok'; value: T } | { state: 'denied'|'unavailable'|'unknown'; reference?: string }
type Call<T> = Promise<PortResult<T>>

interface Caller {
  installationId: ID; tenantId: ID; subjectId: ID | null
  kind: 'anonymous'|'person'|'guest'|'service'
  actingGroupId?: ID; delegation?: ExternalReference; service?: ExternalReference; purpose: string
  assurance: { level: string; phishingResistant: boolean; authenticatedAt?: Instant; expiresAt?: Instant }
  correlationId?: ID
}
interface AccessResource { tenantId: ID; control: Control; type: string; id: ID; purpose: string }
interface AccessDecision { allowed: boolean; reason?: string; decisionRef?: string; validUntil?: Instant }

// A qualified fact from another owner. Missing, stale or disputed is never a positive answer.
interface Fact {
  reference: ExternalReference
  outcome: 'satisfied'|'not-satisfied'|'not-applicable'|'unknown'
  validUntil?: Instant; reasons: readonly string[]
}

interface LogisticsBindings {
  installationId: ID
  database: { pool: PgPool; runtimeRole: string }        // `pg`-compatible pool
  resolveCaller?: (event: unknown) => Promise<Caller | null>
  decide: (caller: Caller, action: LogisticsPermission, resource: AccessResource) => Promise<AccessDecision>
  clock: {
    now(): Instant
    resolveLocal(local: string, zone: string, disambiguation?: 'earlier'|'later'|'reject'): { instant: Instant; offset: string } | null
    assurance(c: CallContext): Call<{ instant: Instant; quality: 'qualified'|'degraded'|'unknown'; validUntil: Instant }>
  }
  uuid: { generateUuid(version?: 4 | 7): UuidResult }    // UUID Generator's published operation and result
  cryptography: {
    digest(c: CallContext, bytes: Uint8Array): Call<{ sha256: string }>
    seal(c: CallContext, bytes: Uint8Array, purpose: string): Call<{ sealed: Uint8Array }>
    open(c: CallContext, sealed: Uint8Array, purpose: string): Call<{ bytes: Uint8Array }>
  }
  configuration: {
    effective(c: CallContext, input: { scope: Scope; keys: readonly string[] }): Call<{ values: Record<string, unknown>; revision: string; validUntil: Instant }>
    change(c: CallContext, input: { caller: Caller; scope: Scope; set: Record<string, unknown>; expectedRevision: string; operationKey: string }): Call<{ state: 'applied'|'pending'|'rejected'; revision?: string }>
  }
  audit: {
    submit(c: CallContext, fact: LogisticsAuditFact): Call<AuditCustody>
    reconcile(c: CallContext, fact: LogisticsAuditFact, fingerprint?: string): Call<AuditCustody>
  }
  diagnostics: { submit(input: LogisticsDiagnostic): unknown }   // never awaited by domain work
  events: {
    handoff(c: CallContext, event: LogisticsEvent): Call<{ outcome: 'accepted'|'duplicate'|'refused'|'unknown'; custodyId?: string }>
    reconcile(c: CallContext, eventId: ID): Call<{ outcome: 'accepted'|'duplicate'|'refused'|'unknown'; custodyId?: string }>
  }
  policy?: { evaluate(c: CallContext, facts: PolicyFacts): Call<PolicyDecision> }
  workflow?: {
    request(c: CallContext, input: { binding: ProcedureBinding; validUntil: Instant }): Call<{ case: ExternalReference }>
    outcome(c: CallContext, input: { case: ExternalReference; binding: ProcedureBinding }): Call<{ state: 'pending'|'refused'|'completed'|'unknown'; evidence?: ExternalReference; validUntil?: Instant }>
  }
  constraints?: { check(c: CallContext, input: { scope: Scope; action: 'move'|'release'|'disclose'|'retain'|'dispose'; subject: ExternalReference; facts: Readonly<Record<string, string>> }): Call<Fact> }
  obligations?: {
    read(c: CallContext, obligation: ExternalReference): Call<{ fact: Fact; lines: readonly { lineId: string; quantity: Decimal; unit: string }[] }>
    party(c: CallContext, party: ExternalReference): Call<{ fact: Fact; label?: string }>
  }
  readiness?: {
    physical(c: CallContext, input: { scope: Scope; shipment: ID; lines: readonly CargoLine[] }): Call<Fact>   // picked, packed, staged, handed over
    stock(c: CallContext, input: { scope: Scope; shipment: ID; lines: readonly CargoLine[] }): Call<Fact>      // issue or transfer where the stock owner controls it
  }
  sites?: {
    place(c: CallContext, place: ExternalReference): Call<{ fact: Fact; coordinates?: Coordinates; address?: PostalAddress }>
    passage(c: CallContext, input: { gate: ExternalReference; window: Window; mode: Mode; load?: Capacity }): Call<Fact>
  }
  resources?: {
    eligibility(c: CallContext, input: { kind: 'vehicle'|'driver'; resource: ExternalReference; window: Window; load?: Capacity }): Call<Fact & { capacity?: Capacity; restUntil?: Instant }>
    reservation(c: CallContext, reservation: ExternalReference): Call<Fact>   // verifies only; Logistics never books implicitly
  }
  carriers?: {
    capabilities(c: CallContext, connection: ExternalReference): Call<{ functions: readonly CarrierFunction[]; idempotent: boolean; readBack: boolean }>
    submit(c: CallContext, input: { connection: ExternalReference; operation: CarrierFunction; target: ExternalReference; operationKey: string; payload: CarrierPayload }): Call<CarrierOutcome>
    readBack(c: CallContext, input: { attempt: ExternalReference; reason: string; operationKey: string }): Call<CarrierOutcome>
    acknowledge(c: CallContext, input: { evidence: ExternalReference; disposition: 'accepted'|'rejected'|'conflict'; operationKey: string }): Call<{ receipt: ExternalReference }>
  }
  roadNetwork?: { matrix(c: CallContext, input: { stops: readonly { id: ID; location: StopLocation }[]; mode: Mode; vehicle?: Capacity; departure: Instant }): Call<TravelMatrix> }
  files?: {
    stage(c: CallContext, input: { scope: Scope; subject: ExternalReference; mime: string; size: number; sha256: string; expiresAt: Instant }): Call<{ placement: ExternalReference; upload: unknown }>
    status(c: CallContext, placement: ExternalReference): Call<{ state: 'staged'|'eligible'|'quarantined'|'rejected'|'expired'; digest?: string; storageRef?: ExternalReference }>
    deliver(c: CallContext, storageRef: ExternalReference): Call<ReadableStream<Uint8Array>>
    discard(c: CallContext, placement: ExternalReference): Call<{ disposed: boolean }>
  }
  exporter?: { generateFile: typeof generateFile }          // Export's published root operation
  entitlement?: { check(c: CallContext, input: { scope: Scope; measure: UsageMeasure; quantity: number }): Call<Fact> }
  notices?: { request(c: CallContext, notice: { eventId: ID; type: LogisticsEventType; scope: Scope; subject: ExternalReference }): Call<{ accepted: boolean }> }
  tasks?: { request(c: CallContext, task: { scope: Scope; subject: ExternalReference; reason: string; dueAt?: Instant }): Call<{ task: ExternalReference }> }
  cache?: CacheHandle                                    // Caching's published type, for the `logistics.derived` namespace
  signals?: { record(measure: string, value: number, labels: Readonly<Record<string, string>>): void }
}

type AuditCustody = { status: 'accepted'|'pending'|'rejected'|'uncertain'|'unavailable'; sourceEventId: ID; evidenceId?: string; fingerprint?: string }
type CarrierFunction = 'quote'|'book'|'cancel'
interface CarrierPayload {
  serviceCode?: string; quoteRef?: string; remoteId?: string
  legs: readonly { legId: ID; origin: StopLocation; destination: StopLocation; mode: Mode; window?: Window
    units: readonly { unitCode: string; kind: HandlingUnit['kind']; weightGrams?: number; dimensionsMm?: Capacity['dimensionsMm'] }[] }[]
}
interface CarrierOutcome { disposition: 'accepted'|'rejected'|'pending'|'cancelled'|'unknown'; attempt?: ExternalReference; remoteId?: string; quote?: Money; expiry?: Instant; observedAt: Instant }
interface CarrierEvent { evidence: ExternalReference; operation: string; schemaVersion: string; remoteId: string; remoteRevision: string; occurredAt?: Instant; observedAt: Instant; freshUntil: Instant
  assurance: 'provider-asserted'|'verified'|'unknown'; kind: ObservationKind | 'tender-outcome' | 'charge'; detail: Readonly<Record<string, string>> }
interface TravelMatrix {
  source: ExternalReference; mode: Mode; departure: Instant; coverage: 'complete'|'partial'; validUntil: Instant
  cells: readonly { from: ID; to: ID; seconds: number | null; metres: number | null; uncertaintySeconds?: number }[]
  geometry?: readonly { from: ID; to: ID; line: readonly Coordinates[] }[]
  restrictions: readonly string[]
}
interface PolicyFacts {
  scope: Scope; operation: LogisticsOperation; resource: ExternalReference; operationKey: string; digest: string
  effectiveAt: Instant; mode: Mode; jurisdictions: readonly string[]; cargoRestrictions: readonly string[]
  readiness: readonly Fact[]; proofClass?: ProofMethod
}
interface PolicyDecision {
  outcome: 'allow'|'refuse'|'not-applicable'|'unknown'|'conflict'; rules: readonly ExternalReference[]
  procedures: readonly { requirement: ExternalReference; independentApprover: boolean }[]
  constraints: readonly string[]; validUntil: Instant
}
interface ProcedureBinding {
  operationRef: ExternalReference; operationKey: string; revision: number
  digest: string                 // SHA-256 of the canonical consequential input, lower-case hexadecimal
  requirement: ExternalReference; rules: readonly ExternalReference[]; participants: readonly ExternalReference[]
}
```

`PgPool` is the `pg` pool type; `UuidResult`, `CacheHandle` and `generateFile` are imported as types from their owners' published contracts. `LogisticsAuditFact` and `LogisticsDiagnostic` are defined under *Accountable evidence* and *Diagnostics*.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Client and server functions

### Common boundary

```ts
type ID = string                 // canonical lower-case UUID for records Logistics owns
type Instant = string            // UTC, RFC 3339 with milliseconds
type Decimal = string            // exact, canonical, at most 18 significant digits
type Control = { kind: 'person'|'group'; id: ID }
type Scope = { installationId: ID; tenantId: ID; control: Control }
type Context = { scope: Scope; actor: ExternalReference; purpose: string; correlationId?: ID; deadline: Instant }

interface ExternalReference {
  owner: string; namespace: string; id: string; revision?: string; scope: Scope
  observedAt: Instant; validUntil?: Instant
  qualification: 'confirmed'|'reported'|'disputed'|'stale'|'unknown'
  provenance: string
}

interface Command { idempotencyKey: string; correlationId?: ID; expectedRevision?: number; evidence?: readonly ExternalReference[] }

interface CommandResult {
  receiptId: ID
  state: 'accepted'|'committed'|'pending-provider'|'pending-verification'|'rejected'|'unknown-reconcile'|'cancelled'
  resourceRef?: { type: ResourceType; id: ID }; revision?: number; jobId?: ID
  safeError?: SafeError; requiredActions: readonly RequiredAction[]
  certainty: 'committed'|'not-committed'|'uncertain'
  recordedAt: Instant; correlation: ID
}
interface RequiredAction { kind: 'step-up'|'procedure'|'evidence'|'reconcile'|'acknowledge'; reason: string; reference?: ExternalReference }

interface QueryResult<T> {
  data: T; revision: string; asOf: Instant; completeness: 'complete'|'partial'
  qualifications: readonly string[]; nextCursor?: string
}
interface SafeError { code: `logistics.${string}`; messageKey: string; category: ErrorCategory; retry: 'no'|'conditional'|'unknown'; field?: string; correlation: ID }
class LogisticsError extends Error { safe: SafeError }   // thrown by refused queries

interface Page<T> { items: readonly T[] }
interface ListQuery<F> { filter?: F; cursor?: string; limit?: number; sort?: 'recorded'|'date'|'status'|'reference' }
type ResourceType = 'shipment'|'unit'|'leg'|'despatch'|'assignment'|'service'|'rate'|'tender'|'route'|'observation'|'proof'|'exception'|'claim'|'freight'|'document'|'job'|'disposition'
```

**Trusted context.** Obtain every `Context` from `contextFor(caller, input)` with a caller resolved on the server. The service keeps the association and refuses any other object with `logistics.scope-invalid`, including a copy. `controlGroupId` defaults to the caller's acting group, else the caller personally; `purpose` to the caller's; `deadline` to now plus 5 seconds, which is also the interactive maximum. Request content never supplies scope, actor or authority.

**Commands.** `idempotencyKey` is 1–128 characters from `A-Z a-z 0-9 . _ : -` and binds scope, operation and the digest of the canonical input. The same key and input returns the original receipt or its current qualified result, after a current access check; changed input rejects `logistics.idempotency-conflict`. Keys are kept while an effect or reconciliation is possible and at least `replay-retention-days` after a terminal outcome. `expectedRevision` is mandatory when an existing record is changed; a stale value rejects `logistics.revision-conflict`.

**Results.** `accepted` means a durable job or intent only. `committed` means a change to state Logistics owns, never completion by another owner. For `accepted`, `pending-*` and `unknown-reconcile`, read `getOperation` with `receiptId` or repeat the same key. Never issue a new key to retry. A deadline or cancellation does not prove that nothing happened.

**Queries.** A cursor is opaque, protected and bound to scope, filter, sort and access. Totals the caller may not see are not revealed. A refused query throws `LogisticsError`.

### Values and limits

Quantities are positive decimal strings with a unit code. Distances are integer metres, weights grams, volumes cubic centimetres, durations seconds and dimensions millimetres; all non-negative safe integers. Money never converts or nets across currencies. Local windows carry an IANA zone, local values and offset or disambiguation; the start is inclusive, the end exclusive, and an ambiguous local time is never chosen implicitly. Text is Unicode, trimmed and plain: references at most 200 characters, reasons and instructions at most 2,000. Arrays are bounded by the settings.

### Shared values

```ts
interface Money { amount: Decimal; currency: string }        // ISO 4217
interface Window { zone: string; localStart: string; localEnd: string; disambiguation?: 'earlier'|'later'; start: Instant; end: Instant }
interface Coordinates { latitude: number; longitude: number; precisionMetres?: number }   // WGS 84
interface PostalAddress { country: string; locality: string; postalCode?: string; lines: readonly string[] }
interface Capacity { massGrams?: number; volumeCm3?: number; unitCount?: number; dimensionsMm?: { length: number; width: number; height: number } }
interface StopLocation {
  place?: ExternalReference; address?: PostalAddress; facilityGate?: ExternalReference
  contact?: ExternalReference; contactSnapshot?: { name: string; channel: string }
  instructions?: string; coordinates?: Coordinates
}
```

A stop needs a qualified place or a usable address. Manual mode needs no coordinates.

### Records

Every owned record also carries `Stored`. Child records inherit the owning scope. History is kept: a correction supersedes a fact and never erases it.

```ts
interface Stored { id: ID; scope: Scope; revision: number; recordedAt: Instant; createdBy: ExternalReference; lastChange: ID; disclosure: 'scoped'|'personal'|'operational-restricted'|'commercial' }

type Direction = 'outbound'|'inbound'|'transfer'|'return'
type Mode = 'road'|'rail'|'air'|'sea'|'foot'|'other'
type ShipmentState = 'draft'|'planned'|'active'|'closed'|'cancelled'|'archived'
type ShipmentProgress = 'waiting'|'held'|'released'|'partly-collected'|'in-transit'|'attempted'|'reported-delivered'|'partly-delivered'|'verified-delivered'|'returning'|'returned'|'lost'|'damaged'|'refused'|'disputed'
type LegState = 'planned'|'ready'|'approved'|'released'|'handed-over'|'in-transit'|'reported-delivered'|'verified-delivered'|'terminal-exception'|'cancelled'
type DespatchState = 'planned'|'checking'|'held'|'ready'|'approved'|'released'|'closed'|'cancelled'
type AssignmentState = 'proposed'|'held'|'confirmed'|'released'|'withdrawn'|'unknown'
type TenderState = 'draft'|'submitted'|'pending'|'accepted'|'rejected'|'expired'|'cancel-requested'|'cancelled'|'unknown-reconcile'
type RouteState = 'draft'|'optimising'|'proposed'|'approved'|'published'|'superseded'|'cancelled'
type Condition = 'intact'|'damaged'|'unknown'
type ObservationKind = 'pickup'|'transfer'|'arrival'|'attempt'|'delivery'|'return'|'delay'|'loss'|'damage'|'correction'
type ProofMethod = 'reported'|'witnessed'|'signed'|'photo'|'recipient-acknowledged'|'independent'
type ProofResult = 'pending'|'verified'|'rejected'|'disputed'|'revoked'
type Objective = 'time'|'distance'|'cost'|'utilisation'
type ResultQuality = 'feasible'|'best-found'|'infeasible'|'timed-out'|'unknown'
type FreightKind = 'estimated'|'quoted'|'incurred'|'invoiced'|'disputed'|'adjusted'
type JobState = 'accepted'|'running'|'waiting'|'committed'|'failed'|'cancelled'|'unknown'
type UsageMeasure = 'transports'|'units'|'distance-metres'|'duration-seconds'|'vehicle-uses'

interface Shipment extends Stored {
  reference: string; direction: Direction; requester: ExternalReference; sourceObligation?: ExternalReference
  origin: StopLocation; destination: StopLocation; serviceWindow?: Window; serviceLevel: string; priority: number   // 0–9
  contents: readonly CargoLine[]; state: ShipmentState; progress: readonly ShipmentProgress[]; linkedShipment?: ID
}
interface CargoLine {
  lineId: ID; description: string; product?: ExternalReference; stock?: ExternalReference; sourceLine?: string
  quantity: Decimal; unit: string; declaredWeightGrams?: number; declaredValue?: Money; restrictions: readonly ExternalReference[]
}
interface HandlingUnit extends Stored {
  shipmentId: ID; parentUnitId?: ID; unitCode: string; kind: 'parcel'|'pallet'|'container'|'other'
  contents: readonly { lineId: ID; quantity: Decimal; serials: readonly ExternalReference[] }[]
  weightGrams?: number; dimensionsMm?: Capacity['dimensionsMm']; volumeCm3?: number; measured: boolean
  condition: Condition; externalIds: readonly { namespace: string; value: string }[]
}
interface Leg extends Stored {
  shipmentId: ID; predecessorIds: readonly ID[]; unitIds: readonly ID[]; origin: StopLocation; destination: StopLocation
  mode: Mode; plannedWindow?: Window; assignmentId?: ID; state: LegState
}
interface Despatch extends Stored {
  waveRef: string; legIds: readonly ID[]; releaseWindow: Window; planId?: ID; planRevision?: number
  readiness: readonly ReadinessCheck[]; holdReasons: readonly string[]; state: DespatchState
  approvalEvidence?: readonly ExternalReference[]; releaseEvidence?: readonly ExternalReference[]
}
interface ReadinessCheck { legId: ID; check: 'physical'|'stock'|'measurement'|'resource'|'clearance'|'policy'|'route'; fact: Fact }
interface Assignment extends Stored {
  legIds: readonly ID[]; carrier?: ExternalReference; serviceId?: ID; vehicle?: ExternalReference; drivers: readonly ExternalReference[]
  capacity: Capacity; reservations: readonly ExternalReference[]; tenderId?: ID; validWindow: Window; state: AssignmentState
}
interface Service extends Stored {
  name: string; mode: Mode; providerConnection?: ExternalReference; carrier?: ExternalReference; serviceCode: string
  coverage: readonly string[]; capacityLimits?: Capacity; restrictions: readonly ExternalReference[]; active: boolean
}
interface Rate extends Stored {
  serviceId: ID; currency: string; validWindow: Window; basis: 'flat'|'per-unit'|'per-mass'|'per-distance'|'per-volume'
  base: Money; bands: readonly { lower: Decimal; upper?: Decimal; rate: Money }[]      // lower inclusive, upper exclusive, no overlap
  surcharges: readonly { code: string; basis: Rate['basis']; amount: Money }[]; source: ExternalReference; taxIncluded?: boolean
}
interface Tender extends Stored {
  legIds: readonly ID[]; serviceId: ID; intent: 'quote'|'booking'|'cancellation'; quote?: Money; remoteId?: string
  requestDigest: string; providerKey: string; state: TenderState
  submittedAt?: Instant; lastCheckedAt?: Instant; expiry?: Instant; receipt?: ExternalReference
}
interface RoutePlan extends Stored {
  waveIds: readonly ID[]; objective: Objective; constraints: readonly RouteConstraint[]; matrix?: ExternalReference
  solverRevision?: string; state: RouteState; quality: ResultQuality; vehicles: readonly VehicleRoute[]
  score?: Decimal; infeasible: readonly { stopId: ID; reason: string }[]; priorRevision?: number
  approvedBy?: ExternalReference; publishedAt?: Instant; acknowledgements: readonly { driver: ExternalReference; at: Instant }[]
}
interface RouteConstraint { kind: string; hard: boolean; subject?: ID; value: string; penalty?: Decimal }
interface VehicleRoute { assignmentId: ID; capacity: Capacity; stops: readonly Stop[]; totals?: { distanceMetres: number; durationSeconds: number; cost?: Money } }
interface Stop {
  stopId: ID; location: StopLocation; window?: Window; serviceSeconds: number
  actions: readonly { legId: ID; unitId: ID; action: 'pickup'|'deliver'|'transfer' }[]
  loadAfter: Capacity; predictedArrival?: Instant; actualArrival?: Instant
  visit: 'pending'|'arrived'|'completed'|'skipped'|'failed'
}
interface Observation extends Stored {
  unitIds: readonly ID[]; legId: ID; kind: ObservationKind; occurredAt?: Instant; source: ExternalReference; sourceEventId?: string
  location?: StopLocation; condition?: Condition; custodianFrom?: ExternalReference; custodianTo?: ExternalReference
  evidence: readonly ExternalReference[]; supersedes?: ID
}
interface Proof extends Stored {
  observationId: ID; method: ProofMethod; evidence: readonly ExternalReference[]; claimant: ExternalReference
  recipientRole?: string; result: ProofResult; verifiedBy?: ExternalReference; reason?: string; supersedes?: ID
}
interface TransportException extends Stored {
  shipmentId: ID; legId?: ID; unitIds: readonly ID[]
  type: 'delay'|'refusal'|'loss'|'damage'|'partial'|'dispute'|'hold'|'breakdown'|'temperature'|'customs'|'provider'|'conflict'|'other'
  severity: 'low'|'normal'|'high'|'critical'; openedAt: Instant; owner?: ExternalReference
  status: 'open'|'investigating'|'awaiting'|'resolved'; nextAction?: string; dueAt?: Instant
  evidence: readonly ExternalReference[]; resolution?: string; claim?: Claim
}
interface Claim { counterparty: ExternalReference; amount?: Money; status: 'submitted'|'acknowledged'|'contested'|'settled'|'withdrawn'; outcome?: ExternalReference }
interface FreightEvidence extends Stored {
  shipmentId: ID; legId?: ID; serviceId?: ID; rateRevision?: number; kind: FreightKind; amount: Money
  payer?: ExternalReference; payee?: ExternalReference; source: ExternalReference
  allocation: readonly { unitId?: ID; legId?: ID; amount: Money }[]     // same currency, sums exactly to `amount`
  measuredPeriod?: { start: Instant; end: Instant }; supersedes?: ID
}
type DocumentKind = 'manifest'|'label'|'consignment-note'|'proof'|'claim'|'customs'|'export'
interface TransportDocument extends Stored {
  subject: { type: ResourceType; id: ID; revision: number }; kind: DocumentKind; format: string; templateRevision?: string
  storage?: ExternalReference; sha256?: string; status: 'generated'|'quarantined'|'available'|'revoked'; superseded: boolean
}
interface Job extends Stored {
  operation: LogisticsOperation; requestDigest: string; state: JobState; attempt: number; dueAt?: Instant
  result?: { type: ResourceType; id: ID }; error?: SafeError
  items?: readonly { row: number; state: 'committed'|'refused'|'unknown'; code?: string; receiptId?: ID }[]
}
interface Usage { measure: UsageMeasure; period: { start: Instant; end: Instant }; quantity: Decimal; scope: Scope; beneficiary?: ExternalReference
  subject: { type: ResourceType; id: ID }; revision: number; provenance: readonly ExternalReference[]; completeness: 'complete'|'partial' }
```

`Job` also stands for a command receipt. `Usage` rows are read through `getReportSource` and corrections raise `usage-corrected`; usage measures transport service, never charges. Identifiers Logistics owns are not tracking references: a barcode identifies, it never grants access. External identifiers are unique only within tenant, connection, namespace and kind. A shipment may be drafted without units or legs, but has at least one of each before release. Every active leaf allocation is accounted for exactly once per movement.

### Operations

`LogisticsService` is the interface with one method per row, with signature `(c: Context, input)`. A command returns `Promise<CommandResult>` and its input also has `command: Command`; a query returns `Promise<QueryResult<T>>` and is marked `Q<T>`. Paths are relative to `/api/logistics/v1`. Every permission is in the `resource:action` form declared to Authorisation.

| Method | HTTP | Permission | Input → value |
|---|---|---|---|
| `createShipment` | `POST /shipments` | `logistics.shipment:manage` | `NewShipment` → `CommandResult` |
| `reviseShipment` | `PATCH /shipments/:id` | `logistics.shipment:manage` | `{ id, changes: Partial<NewShipment> }` → `CommandResult` |
| `splitShipment` | `POST /shipments/:id/split` | `logistics.shipment:manage` | `{ id, successors: { intent: NewShipment; allocations: Allocation[] }[] }` → `CommandResult` |
| `consolidateShipments` | `POST /shipments/consolidate` | `logistics.shipment:manage` | `{ sources: { id, revision }[], intent: NewShipment, allocations: Allocation[] }` → `CommandResult` |
| `cancelShipment` | `POST /shipments/:id/cancel` | `logistics.shipment:cancel` | `{ id, reason, unitIds?, withdrawal?: ExternalReference[] }` → `CommandResult` |
| `createReturn` | `POST /shipments/:id/returns` | `logistics.shipment:manage` | `{ id, unitIds, reason, destination: StopLocation, obligation? }` → `CommandResult` |
| `listShipments` | `GET /shipments` | `logistics.shipment:read` | `ListQuery<ShipmentFilter>` → Q<Page<ShipmentSummary>> |
| `getShipment` | `GET /shipments/:id` | `logistics.shipment:read` | `{ id }` → Q<ShipmentDetail> |
| `getTimeline` | `GET /shipments/:id/timeline` | `logistics.shipment:read` | `{ id, cursor?, kinds?: ObservationKind[], during? }` → Q<Page<Observation>> |
| `manageUnit` | `POST /shipments/:id/units` | `logistics.shipment:manage` | `{ id, action: 'create'\|'revise'\|'split'\|'merge'\|'remove', unitIds?, units?: NewUnit[] }` → `CommandResult` |
| `manageLeg` | `POST /shipments/:id/legs` | `logistics.shipment:manage` | `{ id, action: 'create'\|'revise'\|'remove', legId?, leg?: NewLeg }` → `CommandResult` |
| `listServices` | `GET /services` | `logistics.service:read` | `ListQuery<{ active?, mode?, region? }>` → Q<Page<Service>> |
| `saveService` | `PUT /services/:id` | `logistics.service:manage` | `{ id?, service: NewService }` → `CommandResult` |
| `saveRate` | `PUT /rates/:id` | `logistics.service:manage` | `{ id?, rate: NewRate }` → `CommandResult` |
| `listRates` | `GET /rates` | `logistics.cost:read` | `ListQuery<{ serviceId?, validAt?, currency? }>` → Q<Page<Rate>> |
| `estimateFreight` | `POST /estimates` | `logistics.cost:read` | `{ serviceId?, legIds? }` or `{ serviceId?, proposed: ProposedLeg[] }`, with `rateRevision?`, `distanceMetres?` → Q<Estimate[]> |
| `requestTender` | `POST /tenders` | `logistics.carrier:manage` | `{ legIds, serviceId, intent: 'quote'\|'booking', quoteRef? }` → `CommandResult` |
| `cancelTender` | `POST /tenders/:id/cancel` | `logistics.carrier:manage` | `{ id, reason }` → `CommandResult` |
| `reconcileTender` | `POST /tenders/:id/reconcile` | `logistics:reconcile` | `{ id, evidence?: ExternalReference[] }` → `CommandResult` |
| `listTenders` | `GET /tenders` | `logistics.carrier:read` | `ListQuery<{ serviceId?, status?: TenderState, shipmentId? }>` → Q<Page<Tender>> |
| `assignTransport` | `POST /assignments` | `logistics.route:manage` | `NewAssignment` → `CommandResult` |
| `withdrawAssignment` | `POST /assignments/:id/withdraw` | `logistics.route:manage` | `{ id, reason, withdrawal?: ExternalReference[] }` → `CommandResult` |
| `listAssignments` | `GET /assignments` | `logistics.route:read` | `ListQuery<{ date?, vehicle?, serviceId?, status?: AssignmentState }>` → Q<Page<Assignment>> |
| `createDespatch` | `POST /despatches` | `logistics.despatch:manage` | `{ legIds, releaseWindow: Window, planId? }` → `CommandResult` |
| `reviseDespatch` | `PATCH /despatches/:id` | `logistics.despatch:manage` | `{ id, legIds?, releaseWindow?, planId? }` → `CommandResult` |
| `checkReadiness` | `POST /despatches/:id/check` | `logistics.despatch:manage` | `{ id }` → `CommandResult`; read the checks with `getDespatch` |
| `holdDespatch` | `POST /despatches/:id/hold` | `logistics.despatch:hold` | `{ id, reason, legIds? }` → `CommandResult` |
| `approveDespatch` | `POST /despatches/:id/approve` | `logistics.despatch:approve` | `{ id, evidence: ExternalReference[] }` → `CommandResult` |
| `releaseDespatch` | `POST /despatches/:id/release` | `logistics.despatch:release` | `{ id, legIds, evidence: ExternalReference[] }` → `CommandResult` |
| `revokeRelease` | `POST /despatches/:id/revoke` | `logistics.despatch:release` | `{ id, legIds, reason, withdrawal: ExternalReference[] }` → `CommandResult` |
| `listDespatches` | `GET /despatches` | `logistics.despatch:read` | `ListQuery<{ during?, status?: DespatchState, held? }>` → Q<Page<DespatchSummary>> |
| `getDespatch` | `GET /despatches/:id` | `logistics.despatch:read` | `{ id }` → Q<DespatchDetail> |
| `requestOptimisation` | `POST /routes/optimisations` | `logistics.route:manage` | `OptimisationRequest` → `CommandResult` with `jobId` |
| `saveManualRoute` | `POST /routes` | `logistics.route:manage` | `{ vehicles: { assignmentId, stops: NewStop[] }[], matrix?: TravelMatrix }` → `CommandResult` |
| `compareRoutes` | `POST /routes/compare` | `logistics.route:read` | `{ ids: ID[] }` → Q<RouteComparison> |
| `approveRoute` | `POST /routes/:id/approve` | `logistics.route:approve` | `{ id, evidence: ExternalReference[] }` → `CommandResult` |
| `publishRoute` | `POST /routes/:id/publish` | `logistics.route:publish` | `{ id }` → `CommandResult` |
| `acknowledgeRoute` | `POST /routes/:id/acknowledge` | `logistics.driver:act` | `{ id, planRevision }` → `CommandResult` |
| `replanRoute` | `POST /routes/:id/replan` | `logistics.route:manage` | `{ id, trigger: 'delay'\|'breakdown'\|'urgent'\|'failed-delivery'\|'other', changes: Partial<OptimisationRequest> }` → `CommandResult` with `jobId` |
| `cancelRoute` | `POST /routes/:id/cancel` | `logistics.route:manage` | `{ id, reason, assignmentIds?, withdrawal?: ExternalReference[] }` → `CommandResult` |
| `listRoutes` | `GET /routes` | `logistics.route:read` | `ListQuery<{ status?: RouteState, date?, serviceId?, vehicle? }>` → Q<Page<RouteSummary>> |
| `getRoute` | `GET /routes/:id` | `logistics.route:read` | `{ id }` → Q<RoutePlan> |
| `getAssignedWork` | `GET /driver/work` | `logistics.driver:act` | `{ date }` → Q<DriverWork> |
| `recordHandover` | `POST /legs/:id/handovers` | `logistics.custody:record` | `{ id, unitIds, condition: Condition, from: ExternalReference, to: ExternalReference, capture: Capture }` → `CommandResult` |
| `recordCheckpoint` | `POST /legs/:id/checkpoints` | `logistics.tracking:record` | `{ id, unitIds, kind: 'arrival'\|'delay'\|'loss'\|'damage', capture: Capture }` → `CommandResult` |
| `recordAttempt` | `POST /legs/:id/attempts` | `logistics.tracking:record` | `{ id, unitIds, reason, next: 'retry'\|'collect'\|'alternate'\|'return', capture: Capture }` → `CommandResult` |
| `submitProof` | `POST /legs/:id/proofs` | `logistics.proof:submit` | `{ id, unitIds, kind: 'delivery'\|'return', method: ProofMethod, recipientRole?, attachments?: ID[], capture: Capture }` → `CommandResult` |
| `verifyProof` | `POST /proofs/:id/verify` | `logistics.proof:verify` | `{ id, decision: 'verified'\|'rejected'\|'disputed'\|'revoked', reason, evidence }` → `CommandResult` |
| `listProofs` | `GET /proofs` | `logistics.proof:read` | `ListQuery<{ shipmentId?, legId?, unitId?, method?: ProofMethod, result?: ProofResult, during? }>` → Q<Page<ProofSummary>> |
| `getProof` | `GET /proofs/:id` | `logistics.proof:read` | `{ id }` → Q<ProofDetail> |
| `stageProofAttachment` | `POST /legs/:id/proof-attachments` | `logistics.proof:submit` | `{ id, unitIds, kind: 'signature'\|'photo'\|'document', mime, size, sha256 }` → `CommandResult & { staging: { id: ID; upload: unknown; expiresAt: Instant } }`; `staging.id` is what `submitProof` names in `attachments` |
| `getTracking` | `GET /shipments/:id/tracking` | `logistics.shipment:read` | `{ id, precision?: 'coarse'\|'exact' }` → Q<Tracking> |
| `getRecipientTracking` | `GET /recipient/tracking/:id` | `logistics.recipient:track` | `{ id }` → Q<RecipientTracking> |
| `acknowledgeRecipient` | `POST /recipient/tracking/:id/acknowledge` | `logistics.recipient:acknowledge` | `{ id, response: 'acknowledge'\|'refuse', reason?, evidence? }` → `CommandResult` (reported only) |
| `openException` | `POST /exceptions` | `logistics.exception:manage` | `{ shipmentId, legId?, unitIds, type, severity, evidence, dueAt? }` → `CommandResult` |
| `reviseException` | `PATCH /exceptions/:id` | `logistics.exception:manage` | `{ id, owner?, status?, nextAction?, dueAt? }` → `CommandResult` |
| `resolveException` | `POST /exceptions/:id/resolve` | `logistics.exception:resolve` | `{ id, disposition, reason, evidence }` → `CommandResult` |
| `listExceptions` | `GET /exceptions` | `logistics.exception:read` | `ListQuery<{ type?, severity?, status?, dueBefore? }>` → Q<Page<ExceptionSummary>> |
| `getException` | `GET /exceptions/:id` | `logistics.exception:read` | `{ id }` → Q<TransportException> |
| `saveClaim` | `POST /exceptions/:id/claims` | `logistics.exception:manage` | `{ id, claim: Claim, evidence }` → `CommandResult` |
| `recordFreightEvidence` | `POST /freight` | `logistics.cost:manage` | `NewFreightEvidence` → `CommandResult` |
| `listFreightEvidence` | `GET /freight` | `logistics.cost:read` | `ListQuery<{ shipmentId?, legId?, kind?: FreightKind, currency?, during? }>` → Q<Page<FreightEvidence>> |
| `correctFact` | `POST /corrections` | `logistics:reconcile` | `{ fact: { type: ResourceType; id }, replacement, reason, evidence }` → `CommandResult` |
| `reconcileShipment` | `POST /shipments/:id/reconcile` | `logistics:reconcile` | `{ id, discrepancy, evidence, resolution }` → `CommandResult` |
| `generateDocument` | `POST /documents` | `logistics.document:manage` | `{ subject: { type, id, revision }, kind: DocumentKind, format: 'json'\|'csv'\|'html'\|'pdf' }` → `CommandResult` |
| `attachEvidence` | `POST /documents/attachments` | `logistics.document:manage` | `{ subject, storage: ExternalReference, sha256, classification }` → `CommandResult` |
| `listDocuments` | `GET /documents` | `logistics.document:read` | `ListQuery<{ subject?, kind?: DocumentKind, status?, revision? }>` → Q<Page<TransportDocument>> |
| `getDocument` | `GET /documents/:id` | `logistics.document:read` | `{ id, purpose }` → Q<DocumentContent> |
| `importData` | `POST /imports` | `logistics.exchange:manage` | `{ format: 'logistics-import/1', encoding: 'json'\|'csv', content?, storage?, mode: 'dry-run'\|'commit', previewJobId? }` → `CommandResult` with `jobId` |
| `exportData` | `POST /exports` | `logistics.exchange:export` | `{ dataset, filter?, fields: string[], format: 'json'\|'csv'\|'epcis-2.0'\|'xlsx'\|'ods' }` → `CommandResult` with `jobId` |
| `getOperation` | `GET /operations/:id` | `logistics.operation:read` | `{ id }` (receipt or job) → Q<Job> |
| `listOperations` | `GET /operations` | `logistics.operation:read` | `ListQuery<{ operation?, state?: JobState, during? }>` → Q<Page<Job>> |
| `cancelOperation` | `POST /operations/:id/cancel` | `logistics.operation:control` | `{ id, reason }` → `CommandResult`; committed effects stay |
| `retryOperation` | `POST /operations/:id/retry` | `logistics.operation:control` | `{ id, evidence? }` → `CommandResult`; unknown outcomes are reconciled first |
| `archiveShipment` | `POST /shipments/:id/archive` | `logistics.retention:manage` | `{ id, holds: ExternalReference[] }` → `CommandResult` |
| `applyDisposition` | `POST /dispositions` | `logistics.retention:manage` | `{ subject: ExternalReference, action: 'restrict'\|'hold'\|'erase'\|'rectify'\|'access', instruction: ExternalReference }` → `CommandResult`; partial and held items are read with `getDisposition` |
| `getDisposition` | `GET /dispositions/:id` | `logistics.retention:manage` | `{ id }` → Q<DispositionOutcome> |
| `getSummary` | `GET /summary` | `logistics.report:read` | `SummaryQuery` → Q<Summary> |
| `getReportSource` | `GET /report-source` | `logistics.report:read` | `{ fields: string[], cursor?, watermark? }` → Q<ReportRows> |
| `getSettings` | `GET /settings` | `logistics.settings:read` | `{}` → Q<EffectiveSettings> |
| `requestSettingsChange` | `POST /settings/changes` | `logistics.settings:manage` | `{ set: Record<string, unknown>, expectedSettingsRevision }` → `CommandResult` |
| `getHealth` | `GET /health` | `logistics.operations:read_health` | `{}` → Q<Health> |
| `ingestSourceEvidence` | `POST /source-evidence` | `logistics.integration:ingest` | `SourceEnvelope` → `CommandResult` |
| `acceptProviderCallback` | `POST /provider-callbacks/:connection` | `logistics.integration:ingest` | `{ connection: ID, event: CarrierEvent }` → `CommandResult` |
| `getProjection` | `GET /projection` | `logistics.discovery:read` | `{ cursor?, snapshot? }` → Q<ProjectionBatch> |
| `runMaintenance` | `POST /maintenance` | `logistics.operation:control` | `{ task: 'reconcile'\|'retention'\|'overdue'\|'relay'\|'recover', triggerId }` → `CommandResult` with `jobId` |

### Input and projection types

```ts
type NewShipment = Pick<Shipment, 'direction'|'requester'|'sourceObligation'|'origin'|'destination'|'serviceWindow'|'serviceLevel'|'priority'> & {
  reference?: string                       // assigned when absent
  contents: readonly (Omit<CargoLine, 'lineId'> & { lineId?: ID })[]
  units?: readonly NewUnit[]; legs?: readonly NewLeg[]
}
type NewUnit = Omit<HandlingUnit, keyof Stored | 'shipmentId'> & { ref?: string }   // `ref` names a unit within one request
type NewLeg = Pick<Leg, 'predecessorIds'|'unitIds'|'origin'|'destination'|'mode'|'plannedWindow'> & { ref?: string }
interface Allocation { fromUnitId: ID; lineId: ID; quantity: Decimal; toRef: string }
interface ProposedLeg { origin: StopLocation; destination: StopLocation; mode: Mode; window?: Window
  units: readonly { weightGrams?: number; dimensionsMm?: Capacity['dimensionsMm']; volumeCm3?: number; count: number }[] }
type NewService = Omit<Service, keyof Stored>
type NewRate = Omit<Rate, keyof Stored>
type NewAssignment = Omit<Assignment, keyof Stored | 'state' | 'tenderId'> & { tenderId?: ID; declared?: readonly Fact[] }   // verified facts only where no resource owner applies
type NewFreightEvidence = Omit<FreightEvidence, keyof Stored>
interface Capture { occurredAt?: Instant; location?: StopLocation; device?: ExternalReference; offline?: boolean; evidence?: readonly ExternalReference[] }
interface NewStop { location: StopLocation; window?: Window; serviceSeconds: number; priority: number; mandatory: boolean
  actions: Stop['actions'] }
interface OptimisationRequest {
  waveIds: readonly ID[]; objective: Objective; stops: readonly NewStop[]
  vehicles: readonly { assignmentId: ID; start?: StopLocation; end?: StopLocation; open: boolean; shift: Window }[]
  constraints: readonly RouteConstraint[]; matrix?: TravelMatrix | 'from-provider'
}
interface SourceEnvelope {
  eventId: ID; source: ExternalReference; type: string; schemaVersion: number; occurredAt: Instant; recordedAt: Instant
  subjects: readonly ExternalReference[]; facts: Readonly<Record<string, string>>; digest: string
}
interface ShipmentFilter { reference?: string; state?: ShipmentState; progress?: ShipmentProgress; direction?: Direction
  during?: Window; serviceId?: ID; carrier?: ID; routeId?: ID; hasException?: boolean }
interface ShipmentSummary { id: ID; reference: string; direction: Direction; state: ShipmentState; progress: readonly ShipmentProgress[]
  origin: string; destination: string; unitCount: number; serviceLevel: string; eta?: Eta; openExceptions: number; revision: number }
interface Eta { window: { start: Instant; end: Instant } | null; basis: 'planned'|'computed'|'reported'|'unavailable'; asOf: Instant; stale: boolean }
interface ShipmentDetail { shipment: Shipment; units: readonly HandlingUnit[]; legs: readonly Leg[] }
type DespatchSummary = Pick<Despatch, 'id'|'waveRef'|'releaseWindow'|'state'|'holdReasons'|'revision'> & { legCount: number }
interface DespatchDetail { despatch: Despatch; instructions: readonly TransportDocument[] }
type RouteSummary = Pick<RoutePlan, 'id'|'objective'|'state'|'quality'|'revision'|'publishedAt'> & { vehicleCount: number; unassigned: number }
interface RouteComparison { candidates: readonly { id: ID; quality: ResultQuality; score?: Decimal; assigned: number; unassigned: number
  totals: VehicleRoute['totals']; violations: readonly string[] }[]; comparable: boolean }
interface DriverWork { planId?: ID; planRevision?: number; acknowledged: boolean; stops: readonly {
  stopId: ID; location: StopLocation; window?: Window; visit: Stop['visit']
  units: readonly { legId: ID; unitId: ID; unitCode: string; action: Stop['actions'][number]['action']; quantity: Decimal; unit: string }[]
  permitted: readonly LogisticsOperation[] }[] }
type ProofSummary = Pick<Proof, 'id'|'observationId'|'method'|'result'|'recordedAt'> & { evidenceAvailable: 'available'|'pending'|'restricted'|'unavailable' }
interface ProofDetail { proof: Proof; history: readonly Proof[] }
interface Tracking { shipmentId: ID; progress: readonly ShipmentProgress[]; verified: boolean; eta: Eta; lastObservation?: Observation }
interface RecipientTracking { reference: string; milestones: readonly { kind: ObservationKind; at: Instant; verified: boolean }[]
  eta: Eta; allowed: readonly ('acknowledge'|'refuse')[]; support?: string }
type ExceptionSummary = Pick<TransportException, 'id'|'shipmentId'|'type'|'severity'|'status'|'openedAt'|'dueAt'>
interface DocumentContent { document: TransportDocument; data?: unknown; stream?: ReadableStream<Uint8Array> }
interface Estimate { serviceId: ID; rateRevision: number; total: Money; lines: readonly { code: string; basis: Rate['basis']; quantity: Decimal; amount: Money }[]
  taxIncluded?: boolean; assumptions: readonly string[]; expiry?: Instant; eligible: boolean; restrictions: readonly string[] }
interface DispositionOutcome { id: ID; state: 'pending'|'completed'|'partial'|'held'; items: readonly { type: ResourceType; id: ID; outcome: 'done'|'held'|'retained'|'unknown'; reason?: string }[] }
interface SummaryQuery { measures: readonly Measure[]; during: { start: Instant; end: Instant }
  groupBy?: readonly ('direction'|'service'|'carrier'|'mode'|'site'|'route'|'status'|'currency'|'exception-type')[] }
type Measure = 'shipments'|'quantities'|'loss-damage-late-rates'|'on-time'|'utilisation'|'planned-actual'|'exception-age'
  |'carrier-performance'|'freight-variance'|'detention'|'usage'
interface Summary { rows: readonly { group: Readonly<Record<string, string>>; measure: Measure; value: Decimal | null
  numerator?: Decimal; denominator?: Decimal; excluded: number }[]; watermark: string; coverage: 'complete'|'partial' }
interface ReportRows { rows: readonly Readonly<Record<string, string | null>>[]; watermark: string }
interface EffectiveSettings { values: Readonly<Record<string, { value: unknown; source: 'default'|'platform'|'tenant'|'group'; permitted?: string }>>; revision: string }
interface Health extends Readiness { counts: Readonly<Record<'jobs'|'outbox'|'unknownOutcomes'|'auditPending'|'holds', number>>; oldestPendingSeconds: number }
interface ProjectionBatch { items: readonly ({ id: ID; revision: number; scope: Scope; audience: string }
  & ({ reference: string; description?: string; status?: string; serviceName?: string; locationLabel?: string } | { tombstone: true }))[]; cursor: string }
type LogisticsOperation = keyof LogisticsService
```

`Page<T>` sorts by recorded time and ID unless `sort` selects a supported order. A `limit` above `max-page` is refused.

### Operation rules

**Shipments.** Create and revise validate goods, addresses, window, owner, restrictions and allocation. Source-owned obligations keep their source revision and line references. Split and consolidate keep lineage and quantity, and group only compatible scope and handling requirements. A unit belongs to one shipment; containment is acyclic; no serial or quantity is allocated twice. Legs form an acyclic graph for each unit with custody continuity, and no unit has two conflicting active legs. Issued labels and historical manifests are never rewritten. `shipment.state` is stored; `progress` is derived from unit-level facts and may hold several values. Dangerous goods, sanctions, customs, temperature and handling, and licensing constraints are qualified external facts that Logistics never certifies; an unknown mandatory constraint blocks release. Temperature and condition observations are evidence, not sensor management or quality certification.

**Despatch.** `createDespatch` groups legs, each in at most one active wave. `checkReadiness` collects the source-owned facts that apply: physical work, stock decision, measurement, reservation, legal clearance, policy and route feasibility. A missing, stale or conflicting required fact holds the leg. Approval binds the exact wave, route, units and revision; approval does not release. Release rechecks authority, preconditions, assignment, manifest revision and restrictions, releases exactly the named subset atomically and publishes immutable instructions. A consequential change invalidates readiness and approval. Release is not collection. Revocation applies only to work not handed over, with confirmed withdrawal of instructions; after handover use an intercept or return leg. A protective hold is never refused for lack of evidence and never erases actual carriage.

**Custody and tracking.** A receiving leg cannot start until custody continuity is established. Observations are immutable and unique by source event. Out-of-order and contradictory facts are kept and flagged, and never regress a confirmed state. An unknown occurrence time is accepted only for protective reporting. A custody change states `from`, `to` and the unit quantity. A handover never infers receipt by anyone else.

**Proof.** Required method and verification follow the proof profile, service, contents, jurisdiction and risk. Manual mode records an attributable receiver acknowledgement or witness. A submitted proof is `pending`; a signature or photograph alone is not identity proof. Verification is an explicit decision, independent of the submitter where policy requires. A shipment closes only when every required unit has a qualified terminal outcome and no custody conflict is open. Closing completes nothing for another owner.

**Attachments.** `stageProofAttachment` returns a short-lived, single-purpose Storage placement bound to the leg, units, evidence kind and size limit. The bytes are uploaded through Storage and pass digest and scan eligibility before `submitProof` accepts them or anyone previews them. Staging records no proof or custody. Unused bytes are disposed of.

**Cancellation and returns.** Only unexecuted scope can be cancelled; accepted carrier bookings and reservations are reconciled first, and an unknown cancellation stays pending. A return is a new linked shipment or leg; original facts remain.

**Routing.** Single and multiple vehicle sequencing are native. Inputs cover unit actions, load and capacity, availability, driver eligibility and rest limits, depot or open route, mode, access restrictions, service times, windows, priority, cost, pickup before delivery and legal constraints. Travel values come only from a supplied or provider matrix; straight-line distance is never substituted. Without a matrix, manual sequencing works with travel values unknown and claims no window feasibility. Optimisation first maximises feasible mandatory stops, then priority, then the objective, with a deterministic ID tie-break. Hard constraints are never relaxed. A missing cost rate refuses the `cost` objective only. The candidate lists order, load after each action, estimates, constraint results, unassigned stops with reasons, source revisions, solver revision and `quality`; no global optimum is claimed. Publishing makes instructions current when the driver acknowledges; until then previous instructions remain and unknown receipt holds conflicting movements. Replanning freezes completed visits and custody and changes only future actions. Optimisation reserves and books nothing.

**Carriers.** A quote is not a contract or customer price. The tender intent is stored before submission with a stable `providerKey`. After a timeout that may have been accepted, read back by that key or remote ID; if the provider cannot say, the operator supplies independent evidence. No duplicate booking or cancellation is ever sent blindly. A leg has at most one accepted booking, and the carrier cannot be replaced until the prior one is confirmed cancelled or an authorised resolution prevents duplicate carriage. A carrier "delivered" report is not proof.

**Freight.** Estimates apply the current rate, its bands and surcharges once each, state assumptions, expiry and tax inclusion, and reserve nothing. `estimateFreight` with `proposed` legs serves delivery-option consumers before a shipment exists. Estimated, quoted, incurred, invoiced, disputed and adjusted amounts stay separate records; corrections supersede. Logistics records no payment, settlement or journal.

**Exceptions.** One open issue per subject and type. Claims record what was submitted and the source outcome, with no settlement authority.

**Documents and exchange.** Manifests, labels (human readable plus barcode), collection instructions and consignment-note data are revision marked; reprinting creates no allocation and superseded copies say so. A manifest is not a negotiable title document. Multimodal and customs documents are available only for a qualified mode and jurisdiction profile. Import format `logistics-import/1` carries `NewShipment` rows with a `sourceRef`, or observation rows; a dry run validates each row and finds duplicates, and commit is all-or-nothing within a shipment with a receipt per row. CSV columns use the field names, with dotted names for nested fields. Export is UTF-8 CSV, versioned JSON or EPCIS 2.0 with CBV 2.0 event data; identifiers, business step, event and record time are preserved, unsupported meaning rejects `logistics.export-incompatible`, cells are formula-safe, there is no public URL and access is rechecked at download. `pdf` documents and `xlsx` and `ods` exports need `exporter`; a `degraded` result is delivered only with its recorded losses, and any other unsuccessful result fails the job.

**Source evidence.** `ingestSourceEvidence` and `acceptProviderCallback` accept only authenticated, verified envelopes. They may invalidate readiness, place a protective hold, open an exception, add qualified observations or start reconciliation. They never complete another owner's work or bypass approval. Duplicates return the first result; conflicting duplicates are quarantined.

**Recipient mode.** Off by default. It needs a trusted IAM recipient assertion and an entitlement for that shipment. There is no anonymous lookup by tracking number. A recipient response is a reported fact until verified.

**Driver offline.** Off by default. The device holds only assigned minimum data, encrypted and expiring, and queues captures with device-generated idempotency keys. The server revalidates authority, assignment and revision at sync. A queued capture is not an acknowledgement; a rejected one stays visible with a recovery path. Where safe device custody is unavailable, work is online only.

### Atomicity and concurrency

Revision, history, command receipt, required audit intent and outbox entry commit together or not at all. Conditional revisions and scoped unique keys prevent conflicting concurrent changes. Work across owners is never one transaction: requested, confirmed, rejected and unknown are recorded separately, revisions are rechecked before release, and only reversible reservations are compensated, through their owner. If a commit outcome is unknown, read the receipt before retrying. There is no local fallback store.

### Jobs, retry and timeouts

Optimisation, matrix acquisition, imports, exports, provider reconciliation, disposition and maintenance are durable jobs with fenced, scoped leases. Cancellation stops only uncommitted work. Safe retries use the same key with exponential back-off from `retry-base-seconds`, capped at 15 minutes, up to `retry-limit`, then a visible exception. Unknown outcomes are reconciled, never retried blindly. An optimisation job ends within 120 seconds with a candidate or an explicit `timed-out` result, using at most 512 MiB. Automatic work never releases a despatch or verifies proof.

### Scheduled work

| Task | `every` | Does |
|---|---|---|
| `logistics.reconcile` | `*/5 * * * *` | Unknown carrier outcomes, stale readiness and matrices; follows `reconciliation-interval-seconds` |
| `logistics.overdue` | `* * * * *` | Raises overdue exceptions and reminders |
| `logistics.recover` | `* * * * *` | Retries safe jobs, recovers leases |
| `logistics.relay` | `* * * * *` | Delivers outbox events and audit evidence; also runs after commit |
| `logistics.retention` | `17 2 * * *` | Applies due retention, respecting holds |

Run `tasks` with the host's one scheduler. Missed runs are coalesced; overlapping runs are skipped. Deadlines raise exceptions, never a legal judgement or a physical movement. If trusted time is unavailable, time-sensitive changes are held.

### Errors

Codes are `logistics.<suffix>`; message keys are `logistics.error.<suffix>`; `logisticsErrorCatalogue` follows Error Normalisation schema 1 with source `logistics`. A pre-commit refusal has no effect; when a commit or external effect may have happened the result is `unknown-reconcile`. Concealed records read as `not-found`. Errors carry no identifiers, addresses, raw provider text, credentials or stack traces; only a safe field, reason code, row number and correlation.

```ts
type ErrorCategory = 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|'throttled'|'unavailable'|'internal'
```

| Suffix | Category; retry | HTTP |
|---|---|---|
| `invalid-input`, `invalid-window`, `invalid-quantity`, `invalid-address`, `invalid-format`, `currency-mismatch`, `export-incompatible`, `import-rejected` | `invalid`; no, correct the input | 400, or 422 when well-formed but inadmissible |
| `size-limit` | `invalid`; no | 413 |
| `unauthenticated`, `assurance-required` | `unauthenticated`; no, establish authority | 401 |
| `access-denied`, `scope-invalid`, `entitlement-denied` | `forbidden`; no | 403 |
| `not-found` | `not_found`; no | 404 |
| `revision-conflict`, `idempotency-conflict`, `allocation-conflict`, `custody-conflict`, `invalid-state`, `job-conflict` | `conflict`; conditional, reread first | 409; 412 for a failed `If-Match` |
| `readiness-held`, `evidence-missing`, `evidence-disputed`, `procedure-required`, `clearance-required`, `route-infeasible`, `assignment-unavailable`, `tender-rejected`, `tender-expired`, `proof-insufficient`, `proof-revoked`, `attachment-ineligible`, `retention-held`, `job-cancelled` | `conflict`; conditional on new evidence or facts, no for terminal refusals | 409 |
| `rate-limit`, `capacity-limit` | `throttled`; conditional | 429 |
| `policy-unknown`, `matrix-stale`, `matrix-unavailable`, `optimisation-timeout`, `provider-unavailable`, `rate-unavailable`, `dependency-unavailable`, `audit-unavailable`, `time-unavailable`, `configuration-invalid`, `persistence-unavailable`, `incompatible-contract` | `unavailable`; conditional | 503 |
| `provider-unknown`, `cancellation-unknown` | `unavailable`; unknown, reconcile | 202 with the receipt |
| `provider-invalid`, `integrity-failure`, `unexpected` | `internal`; no for integrity, otherwise unknown | 500 |
| `commit-unknown` | `internal`; unknown, read the receipt | 202 with the receipt, or 500 when none exists |

Retry advice never authorises execution.

### HTTP

JSON under `/api/logistics/v1`, present only with `http: true`. The server derives the context from `resolveCaller`; browsers never send scope or actor. The body is the method input including `command`, with no unknown fields; an `Idempotency-Key` header, if sent, must equal `command.idempotencyKey`, and `If-Match`, if sent, must agree with `expectedRevision`. Responses are `QueryResult` or `CommandResult`, with `Cache-Control: no-store`; refusals are RFC 9457 problem details carrying `code`, `correlation` and retry guidance. Success is 200, or 201 for a committed creation; `accepted`, `pending-*` and `unknown-reconcile` are 202 with `Location: /api/logistics/v1/operations/{receiptId}`. Downloads stream through current authorisation. Carriers never call Logistics: Integrations receives and verifies provider callbacks and delivers evidence to `acceptProviderCallback`, so `POST /provider-callbacks/:connection` accepts only that authenticated service identity.

### Events

```ts
interface LogisticsEvent {
  eventId: ID; type: LogisticsEventType; version: 1; source: 'logistics'; scope: Scope
  aggregate: { type: ResourceType; id: ID; revision: number; sequence: number }
  actor: ExternalReference; service?: ExternalReference; effectiveAt: Instant; recordedAt: Instant
  correlationId: ID; causationId?: ID; sourceRevisions: readonly ExternalReference[]
  outcome: CommandResult['certainty']
  data: { refs: readonly { type: ResourceType; id: ID }[]; external?: readonly ExternalReference[]
    state?: string; quantities?: readonly { unitId: ID; quantity: Decimal; unit: string }[] }
}
```

`LogisticsEventType` is `logistics.` followed by: `shipment-planned`, `shipment-revised`, `shipment-split`, `shipment-consolidated`, `shipment-cancelled`, `shipment-closed`, `return-requested`, `unit-changed`, `leg-changed`, `tender-submitted`, `tender-accepted`, `tender-rejected`, `tender-cancelled`, `tender-unknown`, `assignment-changed`, `despatch-prepared`, `readiness-checked`, `despatch-held`, `despatch-approved`, `despatch-released`, `release-revoked`, `route-plan-proposed`, `route-plan-approved`, `route-plan-published`, `route-plan-revised`, `route-acknowledged`, `route-cancelled`, `handoff-recorded`, `checkpoint-recorded`, `delivery-attempted`, `delivery-evidence-received`, `delivery-verified`, `return-verified`, `proof-disputed`, `shipment-exception-raised`, `exception-resolved`, `claim-changed`, `freight-evidence-recorded`, `document-changed`, `shipment-corrected`, `disposition-changed`, `shipment-archived`, `service-changed`, `rate-changed`, `operation-completed`, `operation-failed` or `usage-corrected`.

Each names a committed fact. Delivery is at least once and ordered per aggregate. Consumers deduplicate by `eventId` and revision, never regress, fill gaps by reading Logistics and quarantine conflicting duplicates. Events carry no contact, proof, location trail, secret or unrestricted commercial detail. Replay never repeats a domain effect.

### Accountable evidence

```ts
interface LogisticsAuditFact {
  sourceEventId: ID; type: string; version: 1; scope: Scope; actor: ExternalReference; delegation?: ExternalReference
  target: { type: ResourceType; id: ID; revision?: number }; action: LogisticsOperation | string
  outcome: 'attempted'|'denied'|'authorised'|'pending'|'committed'|'failed'|'unconfirmed'
  occurredAt: Instant; correlationId: ID; references: readonly ExternalReference[]; evidenceClass?: string
  facts?: Readonly<Record<string, string>>     // no personal data
}
```

`type` is `logistics.audit.<name>`, where `<name>` is the kebab-case form of each changing method, or `sensitive-read`, `proof-disclosure`, `recipient-disclosure`, `export-delivery`, `denied-access`, `source-reconciliation`, `recovery`, `disposition` or `policy-decision`. The intent for a significant effect is captured in the same transaction; without it the effect refuses. Where policy requires confirmed independent evidence before release or disclosure, the operation is held until Audit accepts it. Ordinary evidence relays durably and shows as pending. An Audit outage cannot undo a physical fact.

`contributions.audit` names are registered as Audit event definitions. The host supplies policy, classification, purpose and retention values, and may raise a tier but not lower it.

| Names (`logistics.audit.` prefix) | Family | Capture tier |
|---|---|---|
| `denied-access` | 2 | `standard` |
| `sensitive-read`, `recipient-disclosure` | 7 | `controlled` |
| `proof-disclosure` | 7 | `critical` |
| `export-delivery` | 7, 8 | `critical` |
| `release-despatch`, `revoke-release`, `approve-despatch`, `approve-route`, `publish-route`, `verify-proof`, `correct-fact` | 5 | `critical` |
| `apply-disposition`, `archive-shipment`, `disposition` | 8 | `critical` |
| `request-settings-change`, `save-service`, `save-rate` | 4 | `controlled` |
| `request-tender`, `cancel-tender`, `reconcile-tender`, `accept-provider-callback`, `ingest-source-evidence`, `source-reconciliation` | 12 | `controlled` |
| `import-data`, `export-data` | 5, 8 | `controlled` |
| `policy-decision` | 5 | `controlled` |
| `cancel-operation`, `retry-operation`, `run-maintenance`, `recovery` | 13 | `controlled` |
| Every other changing method | 5 | `standard` |

### Diagnostics

Codes `logistics.log.<name>`: `startup`, `shutdown`, `readiness-change`, `recovery-completed` (info); `validation-failed`, `access-denied`, `conflict`, `route-infeasible`, `optimisation-timeout`, `stale-source`, `provider-timeout`, `retry`, `capacity-limited` (warning); `dependency-unavailable`, `configuration-invalid`, `provider-invalid`, `commit-unknown`, `reconciliation-failed`, `job-failed`, `outbox-backlog`, `audit-pending`, `storage-failure`, `unexpected-error` (error); `integrity-failure`, `isolation-failure`, `recovery-failed` (critical). Never addresses, signatures, positions, label contents, tokens, query payloads or secrets. Metric labels carry no personal identifiers.

```ts
interface LogisticsDiagnostic { eventId: ID; code: string; severity: 'info'|'warning'|'error'|'critical'; occurredAt: Instant; correlationId?: ID
  operation: LogisticsOperation | 'lifecycle'; scopeRef?: string; durationMs?: number; count?: number; result?: string; dependency?: string }
```

### Contributions

```ts
interface LogisticsContributions {
  permissions: readonly { name: LogisticsPermission; risk: 'low'|'medium'|'high'|'critical'; effect: 'view'|'change'; description: string }[]
  settings: readonly ConfigurationSettingDeclaration[]   // Configuration's published type
  errors: unknown                     // Error Normalisation catalogue, schema 1
  events: readonly LogisticsEventType[]; audit: readonly string[]
  tasks: LogisticsRuntime['tasks']; migrations: readonly { id: string }[]
  help: string; messages: string      // package resource directories
  policy: readonly unknown[]          // Policy definition contributions, in Policy's published type
  sources: { reporting?: ReportSource; search?: SearchSourceProvider; privacy?: SourceOwnerPort }   // Reporting, Search, Privacy
}
```

### Limits and performance

Reference workload per installation: 100 concurrent users, 100,000 shipments and 1,000,000 observations per tenant, and 20 ordinary reads or writes a second. Targets: filtered page or detail p95 at most 500 ms; local command at most 1 s excluding external services; a 100-stop, 10-vehicle case returns a candidate or `timed-out` within the 30 s budget; a 1,000-row import shows progress within 2 s and finishes within 120 s; committed facts are queryable immediately and relayed p95 within 60 s when providers are healthy.

## Permissions

Declared to Authorisation as `resource:action`. The resource type is the part before the colon and control is the record's. No role is hard-coded; a barcode, tracking reference, device, carrier relationship or platform operation grants nothing.

| Permission | Risk | Effect | Allows |
|---|---|---|---|
| `logistics.shipment:read` | low | view | view shipments and progress |
| `logistics.shipment:manage` | medium | change | plan and amend |
| `logistics.shipment:cancel` | high | change | cancel and return |
| `logistics.despatch:read` | low | view | view waves |
| `logistics.despatch:manage` | medium | change | prepare and check |
| `logistics.despatch:hold` | medium | change | protective hold; no release authority |
| `logistics.despatch:approve` | high | change | approve the exact revision |
| `logistics.despatch:release` | critical | change | release and revoke |
| `logistics.route:read` | medium | view | view assignments and routes |
| `logistics.route:manage` | medium | change | allocate and optimise |
| `logistics.route:approve` | high | change | approve a candidate |
| `logistics.route:publish` | high | change | publish instructions |
| `logistics.driver:act` | medium | change | assigned work only |
| `logistics.custody:record` | high | change | record handover |
| `logistics.tracking:record` | medium | change | record observations |
| `logistics.proof:submit` | medium | change | submit and stage assigned proof |
| `logistics.proof:read` | high | view | view restricted evidence |
| `logistics.proof:verify` | high | change | decide proof |
| `logistics.recipient:track` | low | view | own shipment, minimal status |
| `logistics.recipient:acknowledge` | medium | change | own shipment response |
| `logistics.carrier:read` | medium | view | view tenders |
| `logistics.carrier:manage` | high | change | tender, cancel; no contracting authority |
| `logistics.service:read` | low | view | view services |
| `logistics.service:manage` | high | change | change services and rates |
| `logistics.exception:read` | medium | view | view exceptions |
| `logistics.exception:manage` | medium | change | investigate and claim |
| `logistics.exception:resolve` | high | change | resolve |
| `logistics:reconcile` | high | change | correct facts and reconcile |
| `logistics.cost:read` | high | view | view cost evidence |
| `logistics.cost:manage` | high | change | record cost evidence; no journals |
| `logistics.document:read` | medium | view | read documents |
| `logistics.document:manage` | medium | change | generate and attach |
| `logistics.exchange:manage` | high | change | import |
| `logistics.exchange:export` | critical | change | bulk export |
| `logistics.operation:read` | low | view | own or delegated receipts and jobs |
| `logistics.operation:control` | high | change | cancel, retry and maintenance |
| `logistics.operations:read_health` | medium | view | redacted health, no business data |
| `logistics.retention:manage` | critical | change | archive, rights, holds and disposal |
| `logistics.report:read` | medium | view | summaries |
| `logistics.discovery:read` | medium | view | search projection |
| `logistics.settings:read` | low | view | view settings |
| `logistics.settings:manage` | high | change | propose setting changes |
| `logistics.integration:ingest` | high | change | verified source evidence; workload identities only |

```ts
type LogisticsPermission = 'logistics.shipment:read'|'logistics.shipment:manage'|'logistics.shipment:cancel'|'logistics.despatch:read'|'logistics.despatch:manage'|'logistics.despatch:hold'|'logistics.despatch:approve'|'logistics.despatch:release'|'logistics.route:read'|'logistics.route:manage'|'logistics.route:approve'|'logistics.route:publish'|'logistics.driver:act'|'logistics.custody:record'|'logistics.tracking:record'|'logistics.proof:submit'|'logistics.proof:read'|'logistics.proof:verify'|'logistics.recipient:track'|'logistics.recipient:acknowledge'|'logistics.carrier:read'|'logistics.carrier:manage'|'logistics.service:read'|'logistics.service:manage'|'logistics.exception:read'|'logistics.exception:manage'|'logistics.exception:resolve'|'logistics:reconcile'|'logistics.cost:read'|'logistics.cost:manage'|'logistics.document:read'|'logistics.document:manage'|'logistics.exchange:manage'|'logistics.exchange:export'|'logistics.operation:read'|'logistics.operation:control'|'logistics.operations:read_health'|'logistics.retention:manage'|'logistics.report:read'|'logistics.discovery:read'|'logistics.settings:read'|'logistics.settings:manage'|'logistics.integration:ingest'
```

Every command, query, download, job unit, callback and offline replay checks current access, and workflow status or a claimed emergency bypasses nothing. Cross-tenant cooperation uses separate records, qualified exchange and each side's approval; there are no mixed waves or shared queries.

### Assurance and procedures

Despatch approval, release and revocation, route approval and publication, material custody or proof correction, bulk sensitive export, retention and disposition, and consequential setting changes require recent phishing-resistant authentication, within the window IAM's current assurance rule sets, else `logistics.assurance-required`. For governed release, route approval and publication, carrier substitution, proof verification, consequential correction, disposition and setting changes, Logistics asks `policy` with facts bound to the operation and its digest. `unknown` or `conflict` holds the operation. A required procedure must be completed for the same operation, scope, participants, digest and revisions. When policy says none applies, none is created.

### Privacy and security

Rows are isolated by tenant and control with transaction-local context and a runtime role that cannot bypass row security. Addresses, contacts, positions, signatures, photographs and access instructions are restricted; data is encrypted in transit and at rest, including backups. Provider callbacks, files, barcodes, CSV and URLs are untrusted input. Positions are recorded only as attributable observations: there is no background driver tracking. Retention runs from closure or last dispute resolution under the retention profile; live transport and open claims are never deleted; holds take precedence and restored backups reapply erasures and restrictions before reopening.

## Screens

Optional, enabled with `presentation: true`. Each screen uses only the methods above, so a host may replace any of them. The base path defaults to `/logistics`; set a path to `false` in `logistics.presentation.paths` to omit it, or override wording by message key. The host owns top-level navigation, branding and account context.

| Path | Purpose and behaviour | Methods | Help context |
|---|---|---|---|
| `/logistics` | Holds, late shipments, unresolved custody and unknown carrier outcomes first; compact measures; prioritised work queue | `getSummary`, `listShipments`, `listDespatches`, `listExceptions` | `logistics.dashboard` |
| `/logistics/shipments` | Search and worklist; guided intent, goods, units and legs, window, review; split, consolidate, cancel, return | shipment methods, `manageUnit`, `manageLeg` | `logistics.shipments` |
| `/logistics/shipments/:id` | Status, revision and next action; timeline separating planning, release, custody and verified outcome; reported and verified shown apart | `getShipment`, `getTimeline`, `getTracking`, proof and document reads, `reconcileShipment`, `correctFact` | `logistics.shipment-detail` |
| `/logistics/despatch` | Queue by held, ready, approved and released; wave builder; actionable check failures; manifest preview; release confirmation naming exact units | despatch methods, `generateDocument` | `logistics.despatch` |
| `/logistics/routes` | Ordered list beside map, vehicles, load and constraints, candidate comparison, unassigned reasons, matrix age; manual sequencing without a map | assignment and route methods | `logistics.routes` |
| `/logistics/live` | Active routes, next stops, delays, stale estimates; replan with completed visits frozen | `getTracking`, `listRoutes`, `listShipments`, `listExceptions`, `replanRoute`, `holdDespatch` | `logistics.live` |
| `/logistics/driver` | Mobile: current route revision, next stop, minimum instructions, unit checklist, one primary action, scan or manual entry, offline state | `getAssignedWork`, `acknowledgeRoute`, `recordHandover`, `recordCheckpoint`, `recordAttempt`, `stageProofAttachment`, `submitProof`, `getOperation` | `logistics.driver` |
| `/logistics/recipient/:id` | Minimal timeline, arrival window and freshness, acknowledge or refuse; no driver position, other stops, costs or manifest | `getRecipientTracking`, `acknowledgeRecipient` | `logistics.recipient` |
| `/logistics/evidence` | Proof queue, restricted preview, verify or reject with reason, label and manifest reprint | proof and document methods, `correctFact` | `logistics.evidence` |
| `/logistics/exceptions` | Case detail, assignment, claim and evidence, failed, partial, lost, damaged and return outcomes | exception methods, `saveClaim`, `createReturn`, `reconcileShipment` | `logistics.exceptions` |
| `/logistics/services` | Services, rates, provider readiness, tender state and reconciliation; no secret fields | service, rate and tender methods, `estimateFreight` | `logistics.services` |
| `/logistics/freight` | Estimate, quote, incurred, invoiced and disputed columns with variance; corrections; no journal actions | freight methods, `estimateFreight`, `correctFact` | `logistics.freight` |
| `/logistics/reports` | Measures with denominator and freshness, table and chart, import preview, export progress and expiry | `getSummary`, `getReportSource`, `importData`, `exportData`, `getOperation` | `logistics.reports` |
| `/logistics/settings` | Effective value, source, permitted range, impact before proposal, provider readiness | `getSettings`, `requestSettingsChange`, `getHealth` | `logistics.settings` |
| `/logistics/operations` | Receipts and jobs, attempts, cancel, retry, reconcile, readiness, archive and disposition | operation methods, `runMaintenance`, `getHealth`, `archiveShipment`, `applyDisposition`, `getDisposition` | `logistics.operations` |

Help topics cover manual delivery end to end, carrier booking and unknown results, splitting, route objectives and constraints, holds, release against custody, scan and offline sync, proof and disputes, returns and claims, cost kinds, reports and export, access and privacy, configuration, provider recovery, corrections and retention. Action contexts are `logistics.action.<kebab-operation>` and error contexts `logistics.error.<suffix>`. Messages use the `logistics` namespace with a complete en-GB catalogue: `logistics.screen.*`, `logistics.field.<model>.<field>.<label|hint|validation>`, `logistics.state.<enum>.<value>`, `logistics.action.<operation>.<label|confirm|success|pending|failure>`, `logistics.error.*`, `logistics.metric.*` and `logistics.a11y.*`. BCP 47 selection falls back to en-GB; addresses, labels and evidence keep their original language. No screen string is hard-coded and a missing translation never shows a key or provider text. Recipient help contains no operator data.

### Interaction and accessibility requirements

Screens use UI components and Theme Manager's semantic tokens in light, dark and high-contrast themes, follow the Presentation Standard and meet WCAG 2.2 AA with no serious or critical finding. They adapt to their container from 320 to 1920 CSS pixels without removing information, controls or errors; only genuinely two-dimensional tables scroll. They work by keyboard, touch and screen reader, support 200% text, right-to-left and reduced motion, and give a non-map alternative: route order changes by buttons or commands, and dragging is optional. Driver targets are at least 44 × 44 CSS pixels and no task needs a map gesture. Status is shown by text and icon, never colour alone. Loading, empty, no match, denied, unavailable, stale, conflict, queued offline, pending, unknown and committed are distinct. Consequential actions show the affected units, revision, scope and consequences before confirmation, block duplicate submission and keep valid input after a recoverable failure. Success names what happened: plan saved, instructions published, handover recorded or proof verified. No sensitive data appears in URLs, titles, notifications or client bundles; protected views are not framed, cached or leaked by referrer.

## Headless surface

Any screen or client must:

- show units, currency, source, freshness and revision with values;
- keep planned, released, handed over, reported and verified distinct, and never treat release or a carrier report as delivery;
- show `pending` and `unknown` as such, offer read-back with the same key and block repeat activation;
- send `expectedRevision` from what the person saw and handle `revision-conflict`;
- offer reconcile, not a second booking, when a carrier outcome is unknown;
- distinguish cached, queued and server-confirmed offline work;
- disclose only what the method returned, and meet step-up and procedure requirements rather than hide them.

Do not reimplement readiness, routing constraints, proof or reconciliation rules in a client.

## You will hit this

- A `Context` you build yourself is refused; use `contextFor`.
- Release needs `proof-profile-ref`, `applicable-policy-profile-ref` and every required readiness fact; a hold names what is missing.
- Approval binds a revision. Any consequential change means approving again.
- Releasing is not collecting; record the handover.
- A carrier "delivered" event leaves the shipment `reported-delivered` until proof is verified.
- A staged attachment is unusable until Storage and Content Security report it eligible.
- A route without a travel matrix has unknown times; no window is claimed feasible.
- Cancellation after handover is refused; create an intercept or return leg.
- `unknown-reconcile` is not failure. A new key can book or release twice.
- Permissions on the recipient and driver views do not open shipment queries.

## Inter-artefact relationships

Direction is who calls whom. "Data" means information exchange with no package or runtime dependency.

| Artefact | Relationship | Exchanged | When unavailable |
|---|---|---|---|
| IAM artefacts, Clock, UUID Generator, Cryptographic, Error Normalisation, Configuration, Audit, Logging, Message Queue, Policy, Workflow, Privacy, Legal Compliance, Order, Party, Warehouse, Inventory, Location, Facility, Asset, Booking, Employment, Workforce Scheduling, Verification, Integrations, Storage, Content Security, Notifications, Task, Subscription, Caching, Observability | Logistics consumes | As the ports above | As the Host passes table |
| Scheduler or host worker | Triggers Logistics | `tasks` | Alerts, reconciliation and relay wait |
| Checkout, Pricing, Shopping Basket, Marketplace | Consumer calls Logistics | Proposed legs, eligible services, qualified estimates, restrictions, expiry | No delivery option is offered as confirmed |
| Order, Manufacturing, returns sources | Call Logistics or consume events | Shipment intent with source revision and lines; tracking and verified outcomes | The source obligation stays open |
| Warehouse | Data: readiness and physical handover read by Logistics; Warehouse consumes release events | Legs, units, releases | Release is held |
| Inventory | Data: Logistics supplies custody and transport facts as `SourceEvidence`; consumes stock facts | Scoped, versioned facts | Neither owner claims completion |
| Asset | Asset verifies Logistics facts | `ownerEvidence` | Asset keeps the handover incomplete |
| Billing, Invoice, Accounting, Subscription | Consume usage and cost evidence | Quantities, amounts, provenance; no charge or posting | Logistics continues |
| Reporting, Search, Privacy | Consume source contributions | Measures, projection, rights outcomes | Native queries unaffected |
| UI, Theme Manager, Help, Localisation, Export | Presentation and delivery | Components, theme, resources, expanded formats | Headless use and native JSON and CSV unaffected |

Order of composition: database and migrations; identity, access, time, identifiers, cryptography, configuration, audit, diagnostics and transport; policy and selected source owners; Logistics; then optional contributions and consumers. There is no dependency cycle: no provider calls Logistics through a port Logistics depends on.

## Provider and consumer reconciliation

Reconciled against the providers' and consumers' root `CONTRACT.md` files where they publish the interface, and against their conceptual designs where they do not (see [RESOURCES.md](RESOURCES.md)). Published contracts are targets too: an adapter is accepted only against the provider's implemented contract. Every mapping fails closed. A refusal stays a refusal, and a pending, partial, stale or unrecognised answer is never positive. `/adapters` types every provider import; where a provider's reference names its origin `source`, the adapter maps it to `owner`.

### Providers

| Port | Published operations | Mapping and rules |
|---|---|---|
| `resolveCaller`, `decide` | IAM Integration `resolveCaller`, `decide` | `Caller` is the subset Logistics reads. IAM Integration's published contract is not yet reconciled to these target ports: until it is, the host binds Authentication, Identity and Authorisation to the same shapes and refuses when a field cannot be established |
| Permission declarations | Authorisation `registerPermissions` | `owner: 'logistics'`; name, risk, effect and description as under *Permissions*; tenant scope, plus installation scope for `logistics.operations:read_health` and `logistics.operation:control`; `critical` permissions are not delegable |
| `clock` | Clock `ClockPort.now`, `resolveLocal` | Clock publishes no assurance operation: the host supplies `assurance` from Infrastructure's time evidence, and absent evidence is `unknown` |
| `uuid` | UUID Generator `generateUuid` | See *UUID Generator dependency binding* |
| `cryptography` | Cryptographic `generateDigest`, `encrypt`, `decrypt` | Keys come from the key provider the host gives Cryptographic; a failed authentication is `integrity-failure`, never partial data |
| Errors | Error Normalisation `normaliseError` | Catalogue `source: 'logistics'`, schema 1; used directly |
| `configuration` | Configuration setting declarations, `resolveScopeEffective`, `getConfigurationChanges().request` | `effective` uses `atomicRequired: true`; `change` runs as the initiating person with `operationKey` as the request identity; anything not yet applied is `pending` |
| `audit` | Audit `submit`, `reconcileReceipt` | `source: 'logistics'`, registered definitions, `version: 1`; `pending`, `uncertain` and `unavailable` are never custody |
| `diagnostics` | Logging `submit` | One registered definition per `logistics.log.*` code |
| `events` | Message Queue `handoff` | Producer `logistics`, tenant scope, outbox sequence as checkpoint; the adapter supplies commit verification over the outbox |
| Schedules | Scheduler `registerSchedule` | One registration and handler per task, `contractVersion: 1`, payload `{}`; Logistics' own receipts decide replay safety |
| `policy` | Policy `registerDefinitions`, `evaluatePolicy` | Logistics contributes definitions with outcomes `allow` and `refuse` over `PolicyFacts`; unresolved or unknown applicability is `unknown`; `no_applicable_policy` is `not-applicable` |
| `workflow` | Workflow `requestApproval`, `getOutcome` | Only a current approved outcome bound to the same digest and participants is `completed` |
| `constraints` | Privacy `disclosure-constraint`, `retention-coordination`; Legal Compliance `qualified-constraint`, `hold-instruction` | Any current hold refuses disposal; `restricted` or unknown refuses |
| `files` | Storage `signUpload`, `claim`, `head`, `get` and disposal; Content Security `requestAssessment`, `getEligibility` | Eligible only when integrity matches and Content Security says eligible; an unclaimed stage is disposed of |
| `sites.place` | Location `getPlace` | Source revision retained; a redirect is followed only when qualified |
| `resources.reservation` | Booking `getReservation` | Verification only; Logistics makes no booking |
| `resources.eligibility` | Asset `checkAvailability` | Unknown suitability or availability holds the assignment |
| `readiness.stock` | Inventory `getReservation`, `getMovement`, `getTransfer`, `getAction` | `CargoLine.stock` names one of these records. Satisfied only when a committed issue movement or dispatched transfer covers the line's quantity and unit; a reservation alone is `not-satisfied` |
| `obligations.party` | Party `getParty`, published for Subscription only | `unknown` until Party admits Logistics; then a verified, usable party is `satisfied`. `label` stays absent |
| `obligations.read` | Order `getOrder` (published facet) | Revision and line quantities are checked; see *Outstanding reconciliation* |
| `carriers` | Integrations `getOperationCapabilities`, `submitProviderOperation`, `getAttempt`, `reconcileAttempt`, `acknowledgeEvidence` | See *Carrier and routing operations* |
| `exporter` | Export `generateFile` | A `document` input with profile `pdf-ua-2` for `pdf`; a `workbook` input for `xlsx` and `ods`; `featurePolicy: 'strict'` unless the format cannot carry a field |
| Presentation theme | Theme Manager host contract | Screens use its semantic tokens; Logistics defines and validates none |
| `entitlement` | Subscription `evaluateEntitlement` | Indeterminate refuses new admission only |
| `notices` | Notifications `submitNotice` | Accepted custody is not delivery |
| `cache` | Caching `CacheHandle` | Namespace `logistics.derived`; derived summaries only, at most `cache-ttl-seconds` |
| `signals` | Observability source recorder `record` | Low-cardinality measures |
| Help resources | Help resource contribution envelope | `package.json` `resources` entry for `help/`; protected topics are never public |

Where a provider publishes an operation only within a facet written for another consumer, Logistics uses the same names and shapes and needs no change to it; the provider must admit Logistics as a registered caller when its full contract is published.

### Carrier and routing operations

Logistics registers as the domain consumer of these Integrations operations, version 1. A connector declares the ones it supports; `carriers.capabilities` reports them.

| Operation | Payload | Result |
|---|---|---|
| `logistics.quote` | `CarrierPayload` | `quote`, `expiry`, `remoteId?` |
| `logistics.book` | `CarrierPayload` | `remoteId`, disposition |
| `logistics.cancel` | `CarrierPayload` with `remoteId` | disposition |
| `logistics.matrix` | The `roadNetwork.matrix` input | `TravelMatrix` |

`target` is the tender and its revision, and `operationKey` its `providerKey`. `remote-confirmed` is `accepted` (`cancelled` for `logistics.cancel`), `remote-rejected` and `not-submitted` are `rejected`, `queued`, `dispatching` and `submitted` are `pending`, and `outcome-unknown` is `unknown`. A booking needs a write operation that is idempotent or has read-back; otherwise it is refused. If a submission reply is lost, repeat the same `operationKey`, then `reconcileAttempt`.

For callbacks and synchronisation, `/adapters` exports `carrierEvidence(runtime)`, which satisfies Integrations' `EvidenceDeliveryV1.Destination`: it maps each delivered evidence item to `CarrierEvent`, calls `acceptProviderCallback`, and returns `accepted`, `rejected` or `conflict`. It refuses unknown operation schemas and evidence past its freshness.

### Consumers

**Asset.** `/adapters` exports `assetOwnerEvidence(runtime)`, satisfying Asset's `ownerEvidence.verify`. `receipt` is a Logistics receipt ID, read with `getOperation` without calling Asset. It is `verified` only for a committed fact whose subject, scope and action match: `release` or `accept` with a handover, `complete` with a verified delivery, `cancel` with a confirmed cancellation and `compensate` with a verified return. `reserve` is never verified.

**Inventory.** A host-free intake turns handover, delivery and return events into Inventory `SourceEvidence` for `acceptSourceEvidence`: `eventId`, `source` naming the Logistics record and revision, `type`, `schemaVersion: 1`, times, subjects, unit quantities, provenance and digest. Inventory decides stock effects.

**Billing, Invoice, Accounting.** Logistics calls none of them. Usage and freight evidence map to Billing `receiveEvidence` (the arrangement, item and policy references come from Billing's configuration), Invoice `receiveSourceEvidence` and Accounting `handleSourceFact` with `ownerRef` naming the Logistics record and revision.

**Checkout.** `/adapters` exports `checkoutFulfilment(runtime)`, which satisfies Checkout's `FulfilmentPort.options`. It reads under Logistics' registered service identity holding `logistics.service:read`, never the buyer's.

| Checkout | Logistics |
|---|---|
| `context: 'delivery'` | Active services whose coverage includes the destination, from the default origin |
| `default-origin` | Unset: `delivery` returns `unavailable` with `logistics.configuration-invalid`, never an empty list. Set but unresolved through `sites.place`: `unknown` |
| `context: 'collection'` or `'appointment'` | An empty list: those options come from the service owner |
| `destination` | A Location place read through `sites.place`. An absent destination is `refused`; one Logistics cannot resolve is `unknown` |
| `option` | `{ owner: 'logistics', type: 'service' }` with the service ID and revision; `label` is its name |
| `feeQuote` | Absent. Logistics sets no customer price; the quote owner prices the `option` passed as `delivery` |
| `restrictions` | The service's restriction codes, plus `load-unverified` when item weights and dimensions are unknown |
| `validUntil` | Now plus `eta-max-age-seconds`, or earlier if the service validity ends |

An option is not a booking or a despatch promise. **Shopping Basket** keeps the same `option` reference as its `fulfilment.option`.

**Pricing and other quote owners** that need carrier cost use `listServices` and `estimateFreight` under a service identity holding `logistics.service:read` and `logistics.cost:read`. An estimate is identified by `serviceId`, `rateRevision` and `expiry` and is not a commitment.

**Reporting, Search, Privacy.** `contributions.sources` implements `ReportSource` (the measures under `getSummary`, never mixing currencies), `SearchSourceProvider` (reference, permitted description, status, service and location label; no contact, proof or trail) and `SourceOwnerPort`.

**Order, Manufacturing, Warehouse, Marketplace and Pricing** publish no transport-facing port, so there is nothing further to map. They use the shipment methods, estimates and events, and their contracts must conform to this one. Manufacturing's `transport-tracking` need is met by `getTracking` and events.

### Outstanding reconciliation

These owners publish no contract, or an incomplete operation, for a port Logistics consumes. The port shape above is the requirement on them; until each publishes a conforming operation, its mode holds or refuses.

| Owner | Needed | Until then |
|---|---|---|
| Order | Unit codes on obligation lines, and a read admitting Logistics | Source-driven shipments cannot release; manual intent works |
| Party | A `getParty` read admitting Logistics | Party facts are `unknown`; source-driven shipments that depend on them are held |
| Warehouse | Physical readiness and handover reads | Warehouse-controlled legs stay held |
| Facility | Passage eligibility | Referenced gates stay held |
| Employment, Workforce Scheduling, Verification | Engagement, shift and qualified findings | Managed drivers cannot be assigned |
| Task | Task assignment | Exception queues carry the work |
| IAM Integration | The reconciled caller and decision ports | As the Providers table |

## Lifecycle, shutdown and recovery

`initialise` verifies schema version, runtime role, settings declarations, required providers and time, registers contributions once and recovers pending work; a mode is unavailable until it passes. `shutdown` stops admission, checkpoints jobs, releases leases and closes resources Logistics owns; the host closes its pool. An operator recovers through `listOperations`, `retryOperation`, `cancelOperation` and reconciliation, never by editing rows. Recovery point is at most 24 hours and recovery time at most 4 hours, or the installation's stricter targets. Restore into an isolated target, reapply erasures, restrictions and holds, compare carrier facts and outbox watermarks, then resume without repeating external requests. Incompatible migrations refuse startup.

## Compatibility, versioning and deprecation

Types, methods, routes, error codes and event schemas are versioned together. Compatible changes add optional fields, methods, events, codes or reasons; consumers must tolerate these and treat an unrecognised state as not complete. Removing, renaming, narrowing or changing meaning needs a new major contract version, a migration note and an overlap period in which earlier events remain replayable. Migrations preserve history, identifiers and deduplication, and are rehearsed with a restore plan. Deprecations are announced in [CHANGELOG.md](CHANGELOG.md).

## Contract-conformant substitutes

```ts
function createLogisticsSubstitute(seed: {
  shipments?: readonly Shipment[]; units?: readonly HandlingUnit[]; legs?: readonly Leg[]; services?: readonly Service[]
  now?: () => Instant; decide?: LogisticsBindings['decide']
  facts?: Partial<Record<'physical'|'stock'|'clearance'|'policy'|'resource', Fact['outcome']>>
  faults?: Partial<Record<LogisticsOperation, 'rejected'|'pending'|'unknown'|'unavailable'>>
}): Pick<LogisticsRuntime, 'service'|'contextFor'>
```

It refuses to start outside test configuration. A substitute, supplied or written from this document, must show: exact decimals and unit-level quantities; partial release, handover and delivery; holds for missing or disputed facts; release distinct from collection and reported distinct from verified; same-key replay and changed-input conflict; stale revision; scope, tenant and permission refusal without disclosure; recipient and driver minimum views; `pending`, `unknown-reconcile` and read-back; duplicate and out-of-order carrier events; and no success while a required provider is absent. It is not evidence of acceptance.

## Consumer obligations

Resolve callers on the server; use only public imports; keep one stable key per intent; reconcile before retrying; supply truthful, attributed source evidence and obligation revisions; deduplicate events; store references and receipts, not a second shipment ledger; treat estimates and arrival times as advisory; and never turn a transport fact into stock, fulfilment, payment or legal completion without the owner's own decision.

## Acceptance and verification

Acceptance requires, with real PostgreSQL and conforming providers:

- every method, HTTP mapping, record, transition, setting, permission, error, event, task and contribution above;
- a one-person manual delivery with no carrier, Order or Warehouse, from planned through release and attributable handover to verified delivery;
- inbound, transfer, subcontractor, multi-leg and return journeys preserving owner and unit quantities, with split, partial, failed, refused, lost and damaged outcomes never falsely complete;
- missing readiness, stock refusal, legal hold, stale reservation and missing procedure blocking typed and HTTP release, and concurrent approval and revision never releasing a stale wave;
- single-vehicle and 100-stop, 10-vehicle routing with every hard constraint, explicit infeasibility, urgent replanning with visits frozen and manual sequencing through provider outage;
- accepted-but-unknown booking and cancellation, duplicate and out-of-order callbacks and stale identity recovering without a duplicate external effect;
- estimate, supplier claim and customer charge kept distinct with exact currency, bands, allocation and corrections;
- proof disputes, revocation, attachment quarantine, partial return and loss preserving original facts;
- cross-tenant identifiers, revoked roles, direct API bypass, lost-device replay and stale approval refused without leakage;
- crash around commit, outbox retry, unavailable Audit, Clock and Configuration, capacity limits and isolated restore, with workload and recovery targets measured;
- a headless consumer and a Nuxt host using only this document within the 50-line ceiling;
- when presentation is selected, accessibility, responsive and mobile driver journeys reviewed by the owner.
