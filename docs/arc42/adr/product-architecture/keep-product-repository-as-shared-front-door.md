# Keep the product repository as the shared front door

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product

## Context and problem statement

OpenDiving is delivered by separate API, web and iOS repositories. Install
instructions, operator documentation, release coordination and architectural
discussion need one discoverable product-level home.

## Decision drivers

- A self-hoster needs a single place to start.
- Cross-component decisions must be visible without assigning them to an
  implementation component that does not own them.
- Component repositories should remain focused on their own implementation.

## Decision outcome

Keep `opendiving/opendiving` as the product repository. It owns the install
bundle, operator documentation, release coordination and shared arc42/ADR
documentation. API, web and iOS retain their implementation documentation and
local decision registers.

## Consequences

### Positive

- Operators and contributors have one front door for product-level material.
- Cross-repository concerns can be reviewed without duplicating component docs.

### Negative / trade-offs

- Product documentation must link to, rather than reproduce, component detail.
- Detailed component `DECISIONS.md` records can remain difficult to discover
  when a contributor starts from a product-level question.

### Follow-up

- Maintain the ADRs and add short product ADRs only for decisions that
  genuinely affect shared product boundaries.

## Links

- [arc42 building blocks](../../05-building-block-view.md)
- [Existing product decision](../../../../DECISIONS.md#why-a-product-repository-at-all)
