# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

Logistics is the domain capability that plans, despatches, moves, tracks and reconciles goods. It owns shipments, transport handling units, legs, despatch, route planning, carrier evidence, custody observations, delivery and return proof, transport exceptions, claims and freight cost evidence. It does not own commercial commitments, warehouse or production work, stock, places, fleet or driver master records, bookings, party records, identity, access, policy, procedures, provider credentials or financial records. The design (entry *Logistics conceptual design* in [RESOURCES.md](RESOURCES.md)) and [CONTRACT.md](CONTRACT.md) are the records from which code is built.

### Contract obligations

- Change [CONTRACT.md](CONTRACT.md) with any public change, and keep [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json) in agreement with it.
- Do not assume a provider export beyond its published contract; keep the mappings and *Outstanding reconciliation* under *Provider and consumer reconciliation* current.
- Keep the UUID Generator dependency binding.

### Implementation rules

- Keep the core framework-independent; Nuxt HTTP and presentation are optional parts using the same service.
- Keep release, custody, reported and verified outcomes distinct; never invent travel data, confirmations or time.
- Exact decimal money and quantities; no in-memory or file substitute for PostgreSQL.
- Commit change, history, receipt, evidence intent and outbox atomically; report uncertain outcomes as `unknown-reconcile`.
- Test substitutes stay under `testing` and refuse operational configuration.

### Conventions and verification

Versions are in [toolchain.json](toolchain.json). Use `server/`, `shared/` and `app/`; no `src/`. British English. Verification is defined under *Acceptance and verification* in [CONTRACT.md](CONTRACT.md).
