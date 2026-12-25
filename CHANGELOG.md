# Changelog

## 2026-12-25 - Correct two contract faults

- Party's published `getParty` serves Subscription only: `obligations.party` answers `unknown` until Party admits Logistics, and Party is listed as outstanding.
- Checkout delivery options report `unavailable` when `default-origin` is unset.

## 2026-12-24 - Complete the target public contract

- Replace the UUID Generator dependency facet in [CONTRACT.md](CONTRACT.md) with the whole Logistics contract. The UUID Generator binding is unchanged.
- Add capability, infrastructure and toolchain declarations, resource index, instructions and shared repository files.
- Document the target only; this is not an implementation or a release.
