# Coordinate contract changes and product releases across components

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product + API + clients

## Context and problem statement

The API is consumed by the web app, iOS app and external tools. API, web and
product releases are already coordinated. A change can be locally correct but
still break a client, installer or operator workflow if its cross-component
impact is invisible.

## Decision drivers

- Contributors need a focused way to discuss a shared change.
- API compatibility must be considered before client work is merged.
- Product releases must represent compatible deployable components.

## Decision outcome

Start changes that require an API contract change in the API repository and
link the affected client work. Treat public contract, configuration and
operator-facing changes as cross-component concerns. Keep the existing
product-level release coordination as the place that publishes a matched API
and web product release; record new shared compatibility rules here when they
are adopted.

## Consequences

### Positive

- PR review has a clear place to identify affected clients and operators.
- Existing component checks and release machinery remain the detailed source of
  truth.

### Negative / trade-offs

- Cross-repository work may require linked PRs or staged delivery rather than a
  single isolated merge.
- The iOS client can evolve and release independently of the coordinated API,
  web and product release cadence.

### Follow-up

- Make compatibility expectations explicit for every feature that spans more
  than one client, including iOS rollout and release timing where relevant.

## Links

- [arc42 architecture decisions](../../09-architecture-decisions.md)
- [Product contributing guide](../../../../CONTRIBUTING.md)
- [API contributing guide](https://github.com/opendiving/opendiving-api/blob/main/CONTRIBUTING.md)
