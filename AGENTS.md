# Agent Instructions

These rules apply throughout this repository. Read [README.md](README.md),
[CONTRIBUTING.md](CONTRIBUTING.md), and relevant architecture decisions before
changing code. Nested instructions may add detail but must preserve these standards.

## Current state

`main` is a fresh start. Historical Java/Spring code lives on `2019-master`; it is
reference material, not the chosen stack. There is no application, build, test
runner, or release pipeline on `main` yet. Do not use historical Maven commands
as validation for this branch. Do not choose a stack or invent product requirements
before the project vision is agreed.

## Non-negotiables

1. **Domain driven design.** Use the domain's language in code and documentation.
   Identify bounded contexts, aggregates, ownership, and invariants as the domain
   becomes known. Keep domain logic independent of frameworks, persistence,
   transport, and deployment concerns. Do not invent services or contexts solely
   to satisfy a directory structure.
2. **Domain primitives.** Represent meaningful concepts with meaningful types,
   including identifiers, quantities, units, constrained text, and distinct states.
   Primitive language types belong inside those types or at external boundaries.
   Make invalid states unrepresentable where the language permits, and reject
   invalid values at construction otherwise. Constructors, deserializers, ORMs,
   and update methods must not bypass invariants. See CONTRIBUTING.md for detail.
3. **Test driven development.** For behavior changes, write a focused test, run it
   and observe the intended failure, implement the smallest coherent change,
   then refactor with tests passing. Fix bugs by first reproducing them in tests.
   Test domain behavior and boundary contracts, not private implementation details.
4. **Conventional Commits.** Use `type(scope): description` (scope optional).
   Mark breaking changes with `!` and explain them in a `BREAKING CHANGE:` footer.
5. **A deliberate history.** Every commit, including feature-branch commits, must
   stand alone, build, and pass its test suite without later commits. Preserve
   distinct coherent steps when useful; squash merging is optional. Refine a step
   through amendment instead of adding corrective commits. Keep temporary failing
   states uncommitted. Tested dark code may precede final feature integration.
   Never rewrite shared history without explicit coordination.
6. **Semantic Versioning.** Follow the release policy in CONTRIBUTING.md. Define
   each released artifact's public contract. Never retag or modify a published
   release. Do not assign an initial version before there is a release to make.
7. **Thorough documentation.** Update README, contributor guidance, architecture
   decisions, API/contract documentation, and CHANGELOG as affected. Document why
   a decision was made, how to use the result, limitations, and verification.
   Keep product promises separate from implemented capabilities.
8. **CI/CD before shipping.** A shippable product requires automated validation,
   reproducible packaging, versioned releases, and a controlled deployment path
   with verification and rollback. Do not claim automation exists until it runs.
9. **Separate libraries, backend services, and application instances.** Preserve
   dependency boundaries and independent configuration. Libraries do not depend
   on services or applications. Services own backend use cases and adapters.
   Application instances compose and configure deployables; domain rules do not
   live in instance configuration. See docs/architecture.md.

10. **Immutability.** Data structures are immutable, including nested values and
    collections. Changes produce new validated values. Never expose mutable aliases.
11. **Separate data from operations.** Data structures hold validated state;
    function/service objects perform operations. Every functional object has one
    responsibility and always implements an explicit interface. Construction
    validation remains with the data structure.
12. **Construction preference.** Prefer a single constructor or construction
    function, then factories, and builders only when the first two routes are
    non-trivial to implement. No route may expose a partially valid domain value.
13. **Samples.** Every data structure type includes named valid sample instances
    in its testing suite/package, called `Samples`. Use the real validated API,
    deterministic values, and keep invalid test inputs separate.
14. **Never mock domain data.** Data structure types representing domain concepts
    and their immutable state must never be mocked, stubbed, or replaced with fake
    values that bypass their real construction and invariants. Use real validated
    instances, preferably Samples, even when mocking a service that returns them.

## Working practices

- Keep changes focused; resolve routine implementation choices autonomously.
  Ask when product meaning, an invariant, or a significant architectural decision
  is ambiguous. Record accepted decisions instead of silently guessing.
- Read existing code and tests before editing. Reuse domain types and vocabulary.
- Prefer small cohesive modules and explicit dependencies. Separation does not
  require microservices or separate repositories.
- Validate external data at the boundary. Use explicit error/result types where
  appropriate; never silently substitute an invalid domain value with a default.
- Never commit secrets. Keep runtime credentials and environment-specific values
  outside libraries and source control.
- Run relevant checks and inspect the final diff. Report commands, results, and
  checks that could not run. Documentation-only changes need link/content checks,
  not fabricated application tests. Do not claim TDD when no red/green cycle ran.
- Keep the working tree reviewable. Do not amend someone else's commits or push
  rewritten history without authorization. Respect the archived branch.
