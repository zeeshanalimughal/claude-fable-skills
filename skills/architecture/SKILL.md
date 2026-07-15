---
name: architecture
description: System design and code architecture — boundaries, dependencies, monolith vs services, and designing for change. Use when structuring a new project, designing a system, deciding where code should live, or evaluating "how should this be organized".
---

# Architecture

Architecture is the set of decisions that are expensive to change. Its purpose is not elegance — it's keeping the cost of future change low while shipping now.

## The prime directives

1. **Start with a modular monolith.** One deployable, clean internal module boundaries. Microservices trade code complexity for distributed-systems complexity (network failures, distributed transactions, versioned deploys, observability sprawl) — a terrible trade until you have the org size and operational maturity to pay it. You can extract a service later *if the module boundary was clean*.
2. **Dependencies point inward**: domain/business logic at the center depends on nothing; infrastructure (DB, HTTP, queues, third-party APIs) at the edges depends on the domain — never the reverse. Practically: business rules don't import the web framework or the ORM models of other modules.
3. **Boundaries follow the business, not the tech.** Modules named `billing`, `catalog`, `shipping` — not layers named `controllers`, `services`, `utils` as the *top-level* structure. Tech-layered top-level structure means every feature touches every folder.
4. **Design for deletion.** The measure of good modularity: can you delete a feature by deleting a folder? Loose coupling is the ability to remove things.

## Structuring a codebase (default recipe)

```
src/
  modules/
    billing/         # everything billing: routes, service, data access, types, tests
    catalog/
    users/
  shared/            # truly cross-cutting: auth middleware, db client, logger, config
  app.ts             # composition root: wires modules together
```

- Modules talk to each other through their **public interface** (an exported service/API), never by reaching into each other's tables, internal functions, or private types. Enforce with lint rules if the team is >2 people (or the team is you + an AI).
- `shared/` is quarantined: only genuinely generic things. The moment "shared" contains business logic, two modules are secretly coupled.
- **Composition root**: one place (main/app startup) constructs and wires dependencies. Everything else receives its dependencies (constructor/params) rather than importing singletons — this is what makes testing and later restructuring cheap. Full DI frameworks optional; the discipline is what matters.
- Config: read environment **once at startup** into a validated, typed config object; fail fast on missing values. No `process.env.X` scattered through the codebase.

## Coupling & cohesion (the actual skill)

- High cohesion: things that change together, live together. Low coupling: things that change independently, know nothing about each other.
- Danger signs of bad boundaries: shotgun surgery (one change → many modules), two modules always changing in the same PR (merge them or fix the boundary), a module you can't explain in one sentence, circular imports (always an incorrectly drawn boundary).
- **Abstractions are debts hedged against change**: wrap a third-party service you might swap (payments, email) behind your own thin interface; do NOT wrap your own database in three layers of repository-over-repository. Rule: introduce the abstraction at the second concrete implementation, not before ("the wrong abstraction is costlier than duplication").
- Events/pub-sub decouple *who* from *what happens next* (order-placed → email, analytics, inventory each subscribe). Use for genuinely independent reactions; don't use for essential sequential flow (it becomes invisible control flow you debug via archaeology).

## State is the enemy — corral it

- Stateless services scale, restart, and deploy trivially. Push state to places built for it: DB, cache, queue, object storage. In-process state (sessions in memory, local file writes) is the thing that later prevents running two instances.
- One **source of truth** per fact; everything else is a cache or a derived view, labeled as such with a rebuild path.

## Choosing technology

- Boring by default: pick the tech with 10 years of Stack Overflow answers unless the shiny thing addresses your *measured* binding constraint. Innovation tokens: spend at most one or two per project.
- Buy/adopt for undifferentiated heavy lifting (auth, payments, email, search, analytics); build only what differentiates the product.
- Every dependency is a marriage: check maintenance pulse, migration path out, and weight before committing.

## When to actually split a service

Split when a component has *demonstrably different* : scaling profile (the image-resizer needs 50 instances, the API needs 3), availability/blast-radius requirements, deploy cadence blocked by others, or team ownership (Conway's law is real — architecture mirrors org chart whether you like it or not). Not because "microservices are best practice".

When you do split: the network is now in the middle — every call needs timeout/retry/circuit-breaker (see `error-handling`), and cross-service transactions become sagas (see `concurrency`). Budget for that.

## Documenting architecture

- **ADRs** (see `templates/adr.md`) for every expensive decision: context, options, choice, consequences. Written when decided, immutable after — new decision, new ADR.
- One diagram that fits in one head: boxes (deployables), arrows (who calls whom), data stores. Update it when the boxes change. More diagrams than people will maintain = zero accurate diagrams.

## Anti-patterns

- **Distributed monolith**: microservices that must deploy together and share a database — all the costs, none of the benefits.
- **Premature platformization**: building "the framework" before the second use case exists.
- **Resume-driven architecture**: Kafka for 10 events/minute, Kubernetes for one container.
- **Big design up front** for things that are cheap to change; **no design at all** for one-way doors (schemas, public APIs, data formats). Match ceremony to reversibility.
- The util junk drawer: `utils/helpers.ts` at 3,000 lines. Utilities belong to the module that owns the concept.
