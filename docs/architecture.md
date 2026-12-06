# Architecture Guidance

This document records agreed design constraints, not an implemented architecture.
The product model, language, framework, persistence technology, and deployment
topology remain open.

See [Product Vision and Domain Discovery](domain.md) for established requirements,
working vocabulary, and candidate responsibility boundaries. Those candidates are
not yet accepted bounded contexts or deployment decisions.

## Data and operations

Model state as immutable, validated data structures without mutable aliases.
Prefer a single construction function, then factories, and only then builders
when simpler routes are non-trivial. Each data structure type includes Samples
in its testing suite/package, constructed through the validated API.
Domain data structures representing concepts and immutable state must never be
mocked. Tests use real validated instances, including across mocked service
boundaries.

Keep function/service objects separate from data structures. Every functional
object has one responsibility and an explicit interface. Domain operations belong
in the domain layer; application services coordinate use cases and adapters handle
external effects. Operations and transitions return new validated values rather
than mutate inputs. Construction validation remains with the data structure so
this separation never permits invalid values to exist.

## Responsibilities and dependencies

| Area | Responsibility | Dependency rule |
| --- | --- | --- |
| Domain libraries | Domain primitives, entities, aggregates, policies, and contracts within a bounded context | No dependency on infrastructure, service implementations, or application instances |
| Other reusable libraries | Cohesive reusable capabilities with explicit public interfaces | Depend only on permitted library contracts; avoid a miscellaneous shared-code bucket |
| Backend services | Application use cases, backend capabilities, and infrastructure adapters | Use domain libraries; adapters implement inward-facing contracts |
| Application instances | Compose executable deployments and select configuration and adapters | Depend on service/library interfaces; do not become a home for domain rules |

Within a backend service, application use cases depend on the domain. Infrastructure
adapters depend on the contracts they implement. Domain code does not import an
HTTP framework, database client, or deployment SDK. Keep dependency graphs acyclic.
Do not share a domain model across bounded contexts merely because data looks alike;
translate at the boundary when meanings differ.

An application instance means a configured runnable composition here, pending
confirmation of the product's needs. Runtime replicas of the same application use
the same artifact; environment differences belong in configuration rather than
duplicated code. Libraries, services, and instances need explicit module/package
boundaries but do not require separate repositories, processes, or microservices.

Do not create empty module trees before real capabilities justify them. Choose a
layout with the first implementation and enforce dependency rules using the chosen
toolchain. Keep credentials outside source control and inject runtime configuration
at the composition boundary.

## Decisions to make as the vision develops

- Domain vocabulary, core use cases, bounded contexts, and invariants.
- Meaning and number of application instances and their backend responsibilities.
- Implementation stack, module layout, and automated dependency-boundary checks.
- Public contracts, persistence and migration strategy, and release/version scope.
- Definition revision storage and lookup, and player backup and restore across
  frontend choices. Google Drive is a candidate backup destination.
- Deployment targets and the point at which the product becomes shippable.

Record significant decisions under `docs/decisions/` with a numbered filename,
status, context, considered alternatives, decision, and consequences. Supersede an
accepted decision explicitly when direction changes. Product assumptions need
confirmation; routine implementation details do not each require an architecture
decision record.
