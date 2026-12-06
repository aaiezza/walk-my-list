# Contributing

Walk My List is being rebuilt from a fresh root. The product vision and technology
stack are still to be agreed. Start with the [README](README.md) and
[architecture guidance](docs/architecture.md).

## Model the domain first

Use a shared vocabulary drawn from actual product discussions. Record terms,
rules, examples, and unresolved questions as the domain is discovered. Bounded
contexts define where a model and its language apply; aggregates define consistency
boundaries. These are design decisions, not synonyms for folders or tables.

Business rules belong in the domain. Application use cases coordinate domain
operations. Persistence, HTTP, queues, and other integrations are adapters. Define
interfaces at the boundary that needs them so infrastructure depends on the model,
not the reverse.

## Make impossible concepts impossible to construct

Use distinct types for distinct domain concepts, even when both contain strings
or numbers. Two different identifier types must not be interchangeable. Quantities
must carry units when units have meaning. Constrained text must be validated.
Use immutable value objects, opaque/branded types with controlled construction,
or equivalent language features; a type alias alone is insufficient if it neither
distinguishes concepts nor enforces their rules.

If a domain quantity must be positive, its type must reject zero, negative,
non-finite, and out-of-range values as relevant to its representation. This is an
example of a modeling rule, not a Walk My List requirement. Discover actual
constraints before encoding them.

Enforce local invariants through controlled construction and preserve them through
every operation. Model mutually exclusive states as explicit variants rather than
independent flags and nullable fields. Expose valid transitions instead of general
setters. Separate functional objects implement transitions and return new validated
values. Enforce relationships between values at their aggregate boundary.

Some invariants depend on external state, such as uniqueness or concurrent changes.
Enforce them through domain policies and atomic persistence constraints or
transactions as appropriate; a constructor cannot guarantee them alone. Document
the boundary and test races and conflicts where relevant.

Parse untrusted inputs into validated domain types at ingress. Serialization and
rehydration must preserve the same rules. Return meaningful failures instead of
creating invalid objects. Test valid examples, boundary values, rejected values,
and allowed and forbidden transitions. Property-based tests are useful when they
express a general invariant.

## Immutability, construction, and functional objects

Data structures describe state and enforce validity at construction. They are
immutable, including nested collections and values. Use immutable collections or
defensive copies to prevent mutation through aliases. A read-only reference to
mutable data is insufficient. Changes return new validated values and leave the
original unchanged.

Keep operations in separate function/service objects. Each functional object has
one responsibility and always implements an explicit interface, even with only
one implementation. Interfaces describe domain operations or application
capabilities rather than framework details. Prefer pure operations. Put necessary
effects and external mutable state behind explicit interfaces and inject their
dependencies through construction. Data structures retain construction validation
and value semantics; they do not orchestrate services, perform I/O, or carry
operation dependencies. Preserve domain rules in domain-specific types and
operations rather than generic CRUD services.

Use this construction preference, in order:

1. A single constructor or construction function accepting the required inputs
   and producing a complete validated value or explicit failure.
2. Named factories when a single construction function is non-trivial to implement
   clearly, or distinct valid creation paths need domain-specific names.
3. Builders only when both preceding routes are non-trivial. Explain the need;
   builder state must remain separate from the immutable data structure, and
   `build` must validate the complete result.

All creation paths enforce the same invariants, including parsing, copying,
deserialization, and persistence rehydration. A partially populated builder must
never be usable as a valid domain value.

## Samples

Every data structure type comes with sample instances in its testing suite/package,
called **Samples**. Use a discoverable name such as `<Type>Samples`, adapted to the
chosen language. Provide deterministic named examples for typical valid values
and meaningful valid boundaries or states.

Construct Samples through the production validated API. Reuse them in tests while
keeping scenario-specific intent visible: tests of particular inputs should make
those inputs explicit. Invalid raw inputs used to test rejection are not Samples
of the domain type. Samples remain test support, outside production artifacts.
Do not share mutable fixtures or external resources between tests.

## Develop with tests

For each behavior change:

1. Describe the behavior and write a focused test expressing it.
2. Run the test and confirm it fails for the intended missing behavior.
3. Implement enough behavior to pass it.
4. Refactor while keeping relevant tests green.
5. Run the affected suite and update documentation and changelog entries.

Prefer fast domain tests. Add integration tests for persistence and adapter
contracts and a small set of end-to-end tests for critical user journeys. Mock
external boundaries when useful; do not mock away the domain behavior being tested.
Data structure types representing domain concepts and their immutable state must
never be mocked. Use real validated instances, preferably Samples. Do not substitute
stubs, fake records, or unchecked casts that bypass their construction rules. A
mocked service must still accept and return real domain data instances. Functional
interfaces at external boundaries may be mocked; domain data must remain real.
Bug fixes begin with a failing regression test. Documentation-only changes are
checked for accuracy and working links rather than code tests.

There are no runnable application checks yet. The first implementation must supply
documented setup, build, and test commands with its toolchain. Record the red/green
evidence in the PR description; keep temporary failing states uncommitted.

## Commits and pull requests

Use Conventional Commits:

```text
feat(scope): add a complete capability
fix(scope): preserve an invariant
docs: clarify setup instructions
refactor(scope): simplify a model without changing behavior
test(scope): strengthen contract coverage
build: configure packaging
ci: automate validation
chore: maintain repository configuration
```

Use an imperative, specific description. Scope names should reflect actual modules
or domain contexts. Breaking changes use `type(scope)!: description` and a
`BREAKING CHANGE:` footer explaining impact and migration.

Every commit must stand alone, including each commit on a feature branch. It must
build and pass its test suite when checked out by itself, without a later commit
to repair or complete it. Use amendment to refine a coherent step. Keep temporary
failing tests and experiments uncommitted during the red/green cycle. Do not append
“fix lint” or “try again” commits to compensate for an incomplete step.

A feature may consist of several useful, distinct commits. Early commits may
introduce tested dark code that is not yet wired into the application; the final
integration commit can enable the feature. Those earlier commits must still define
coherent capabilities, preserve existing behavior, and test their own contracts.
Explain the sequence in the PR. Before publishing a series, run the suite at each
commit, not just its tip. Once CI exists, validate each proposed commit as well as
the integrated result.

Preserve meaningful commits through merge commits or rebase merges as appropriate.
Squash merging remains an option when one commit best represents the change. Use a
Conventional Commit PR title and Conventional Commits for all retained commits.
When squashing, review the final message for the delivered result, migration notes,
and relevant issue links. Keep PR descriptions current. Do not amend another
contributor's work or force-push shared branches; coordinate any necessary shared
history rewrite explicitly. Keep `2019-master` as the historical archive.

Current GitHub settings allow merge commits, rebase merges, and squash merges;
PR title/body supply the default squash message when that option is chosen.
Merged topic branches are deleted automatically. `main` blocks force pushes and
deletion, including for administrators, and does not require linear history.
Direct pushes are currently permitted; required PR reviews and CI checks are not
configured. Add required checks when CI exists and revisit review requirements
when the collaboration model is established. Conventional Commit titles and
messages are not automatically validated yet; reviewers must check them.

## Versioning and changelog

Use Semantic Versioning (`MAJOR.MINOR.PATCH`) for released artifacts with a declared
public contract. Public contracts include APIs, library interfaces, configuration,
events, and persisted formats that consumers rely on, as applicable.

- After 1.0.0, incompatible public contract changes increment MAJOR; compatible
  features increment MINOR; compatible fixes increment PATCH.
- During 0.x development, document breaking changes explicitly and increment MINOR
  for them. Reserve PATCH for compatible fixes. This is the project's pre-1.0
  convention; consumers must not assume all 0.x versions are compatible.
- Use prerelease identifiers such as `0.1.0-alpha.1` when appropriate. Declare a
  stable public contract before 1.0.0.
- `feat` normally signals MINOR and `fix` PATCH; a breaking change takes precedence.
  Other commit types can also affect a public contract. Release decisions must
  inspect actual compatibility, not just commit prefixes.
- Never modify an existing release or move its tag. Publish a new version for a
  correction. Provide migration guidance for breaking changes.

No version or release is assigned yet. When multiple artifacts exist, record
whether they release together or independently in an architecture decision before
publishing. Use `vX.Y.Z` for a single release stream; choose and document an
artifact-qualified tag convention if independent streams become necessary.

Maintain [CHANGELOG.md](CHANGELOG.md) with an Unreleased section. Record meaningful
user and consumer changes, compatibility impact, and migrations, rather than a
dump of commits. Use Added, Changed, Deprecated, Removed, Fixed, and Security
categories when needed. At release time, move entries under a version and actual
release date, link the release or comparison, and start a new Unreleased section.

## Documentation and release readiness

Keep setup instructions reproducible. Explain prerequisites, configuration,
examples, error behavior, and limitations for delivered features. Record significant
architecture decisions with context, alternatives, consequences, and status under
`docs/decisions/`; create that directory with the first actual decision. Update
existing guidance when it becomes inaccurate.

Before the first shippable release, establish CI on PRs and the default branch for
tests, formatting/static checks, dependency/security checks, and reproducible
packaging appropriate to the chosen stack. Add version/tag validation and release
automation. Deployment must use controlled credentials, explicit environment
configuration, verification, and a documented rollback path. Promote the same
versioned artifact across environments where applicable. Protect release branches
and require real CI checks once those checks exist. Deployment to production should
have an explicit approval policy. CI/CD is deferred today, not optional for shipping.
