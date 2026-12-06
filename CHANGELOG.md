# Changelog

Meaningful user and consumer changes are recorded here. Releases will follow the
Semantic Versioning policy in [CONTRIBUTING.md](CONTRIBUTING.md). There are no
releases from the fresh `main` branch yet.

## Unreleased

### Added

- Initial product vision and domain discovery covering game definitions, save
  progress, finite and repeatable content, possible next tasks, and prospective
  guidance, with reference games, a working glossary, and open questions about
  revision migration, completion targets, undo, and story-driven item changes.
- LIMBO as the proposed first discovery case, with story and hidden-egg completion
  targets and scenarios for revisits, goal switching, and progress corrections.
- Longevity requirements for a game definition archive, a lower-priority progress
  migration tool, and player backups with Google Drive as a candidate destination.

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
