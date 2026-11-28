# Architecture decision records

These are **MADR-style** records: short Markdown files that make a decision
reviewable in a pull request. They cover product-level decisions. Existing
component decision registers remain the current local record until each
component establishes its own ADR collection.

## Placement rule

| Put the decision in | When it affects |
| --- | --- |
| This `docs/arc42/adr/` collection | Product boundaries, several repositories, instance operators, public compatibility or a product-level quality goal. |
| A component repository's local decision records | Implementation details, local architecture or a decision whose consequences stay within that component. Today these are `DECISIONS.md`; each component should move to repository-local ADRs in a separately planned migration. |

## Groups

- [`product-architecture/`](product-architecture/) — product boundary and
  responsibility allocation.
- [`interoperability-and-data/`](interoperability-and-data/) — authority and
  portability concerns.
- [`engineering-practices/`](engineering-practices/) — API compatibility,
  release coordination and contribution-facing practices.
- [`template.md`](template.md) — copy this for a new shared decision.

## ADR workflow

1. **Decide where it belongs.** Use this collection for a product-wide
   decision; keep a component-local decision in the repository that owns it.
2. **Discuss, then propose.** Start a GitHub Discussion when the question or
   options are still open. When there is a concrete direction, add a short ADR
   with status `proposed`. Link relevant discussion, issues or evidence when
   they exist.
3. **Establish or accept deliberately.** Use `established` only to record
   behavior demonstrably implemented and documented already. Maintainers change
   a newly agreed direction to `accepted` after review; cross-cutting
   implementation PRs link the accepted ADR.
4. **Replace rather than rewrite.** When a later decision changes an accepted
   or established ADR, create a new ADR and mark the old one `superseded`.

## Current component decision registers

The following `DECISIONS.md` files are the current local records. They are not
duplicated or migrated by this product ADR collection. In the future, each
component repository should establish and maintain its own local ADR collection
and migrate its decisions with repository-specific review and history strategy.

| Repository | Main local concerns |
| --- | --- |
| [Product](../../../DECISIONS.md) | Install bundle, operator experience and product release mechanics. |
| [API](https://github.com/opendiving/opendiving-api/blob/main/DECISIONS.md) | Data model, API, authentication, persistence and backend operations. |
| [Web](https://github.com/opendiving/opendiving-web/blob/main/DECISIONS.md) | Web UI, browser behaviour and frontend implementation. |
| [iOS](https://github.com/opendiving/opendiving-ios/blob/main/DECISIONS.md) | SwiftUI, OpenDivingKit, device integration and iOS offline behaviour. |

When a local decision becomes cross-cutting, add a short ADR here that states
the product-level consequence and link to the owning repository's record.
