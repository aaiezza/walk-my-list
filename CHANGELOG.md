# Changelog

Meaningful user and consumer changes are recorded here. Releases will follow the
Semantic Versioning policy in [CONTRIBUTING.md](CONTRIBUTING.md). There are no
releases from the fresh `main` branch yet.

## Unreleased

### Added

- Project foundations covering domain driven design, domain primitives, test
  driven development, commit history, versioning, documentation, release readiness,
  and separation of libraries, services, and application instances.
- Immutability, separation of data from functional objects, construction
  preferences, mandatory functional interfaces, and test Samples for every data
  structure type.
- Domain data structures representing concepts and immutable state must never be
  mocked; tests use real validated instances, including at mocked service boundaries.
- Contributor and agent instructions, architecture guidance, and a pull request
  template.

### Changed

- Features may retain multiple independently buildable and tested commits,
  including tested dark code before final integration. Squash merging is optional;
  GitHub permits merge commits, rebase merges, and squash merges.
