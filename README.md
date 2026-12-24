# Logistics

*Developed with AI assistance under the Nuxt Layers development protocol (the *Development protocol* entry in [RESOURCES.md](RESOURCES.md)).*

Logistics gives organisations one accountable way to move goods: plan a shipment, despatch it, follow it, prove what happened and deal with what went wrong. It serves a single person making a delivery as well as a fleet or carrier operation.

This repository contains the target contract and declarations only, without implementation or release.

## Capabilities

- Outbound, inbound, transfer and return shipments with packages, multiple legs and partial outcomes.
- Despatch readiness, holds, approval, release, manifests and labels.
- Manual, own-fleet and carrier transport, with single and multiple vehicle route planning.
- Custody tracking, estimated arrival, delivery and return proof, exceptions and claims.
- Freight cost evidence, reports, import and export.
- Optional HTTP interface, operational workspaces, a mobile driver view and recipient tracking over the same operations.

It does not take orders, run warehouses, keep stock, hold vehicle or driver records, or raise charges.

## Requirements and integration

The host supplies PostgreSQL, identity and access, time, identifiers, cryptography, configuration, audit, diagnostics and event transport, and further providers for the modes it selects. Manual delivery needs no order, warehouse, stock, carrier or map provider. The host composes Logistics once through `composeLogistics` and, for Nuxt, extends the optional layer. [CONTRACT.md](CONTRACT.md) gives the exports, bindings, settings, operations, permissions and screens, and says how to build against test substitutes. Declared dependencies are in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json); toolchain versions are in [toolchain.json](toolchain.json).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [RESOURCES.md](RESOURCES.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE)
