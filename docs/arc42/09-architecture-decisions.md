# 09 — Architecture decisions

The decision record collection lives in [`adr/`](adr/README.md). It is grouped
by the question a reviewer needs to answer, rather than by component name:

- [Product architecture](adr/product-architecture/) records the product
  boundary and component responsibilities.
- [Interoperability and data](adr/interoperability-and-data/) records shared
  authority and portability principles.
- [Engineering practices](adr/engineering-practices/) records collaboration,
  compatibility and release coordination rules.

The current API boundary has established product-level responsibility records for
[authentication](adr/product-architecture/authenticate-api-principals-at-service-boundary.md)
and
[authorization](adr/product-architecture/authorize-operations-and-resource-access-at-service-boundary.md).
They allocate responsibility between clients, tools and the service; detailed
[Use DiveJSON for structured logbook portability](adr/interoperability-and-data/use-divejson-for-structured-logbook-portability.md)
records established structured portability behavior. It complements, rather
than replaces, UDDF and CSV exports, retained original files, complete archives,
and operator backup/restore.

[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md)
is proposed. It asks future cross-client work to begin with demonstrated shared
journeys and boundaries rather than a technology choice; framework, Android
implementation, migration and common offline-model choices remain open.
The proposed [cross-client code-reuse evaluation](adr/engineering-practices/evaluate-cross-client-code-reuse.md)
defines the evidence needed to assess candidate approaches without selecting one.
Existing `DECISIONS.md` documents are the current source for detailed
component-local decisions. A future, separately planned migration should move
them into repository-local ADR collections; this product-level ADR collection
does not rewrite that history.

### When a decision belongs here

Create or update a product ADR when it changes at least one of these:

- the boundary between API, clients, deployment and durable data;
- a contract relied on by more than one component or an external integrator;
- a self-hosting, backup, migration, compatibility or release guarantee;
- a shared engineering rule needed to make cross-repository work reviewable.

Otherwise record it in the affected repository, following its contribution and
decision-record guidance. As component repositories establish local ADR
collections, use those ADRs for new local decisions.
