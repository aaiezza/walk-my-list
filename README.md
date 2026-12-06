# Walk My List

Walk My List is a planned gameplay companion for tracking tasks, collections, and
narrative milestones within a particular save. It aims to help players update
their progress during play and understand which tasks are possible next, across
collectathons, linear games, and games with finite and repeatable content.

The project separates a full game definition from the progress a player manually
records for a save. The project plans to archive definition revisions, support
progress migrations, and give players a way to back up and restore their saves.
Players can override default completion targets. Future guidance may recommend
tasks or optimized paths. The project is in domain discovery.

Read [Product Vision and Domain Discovery](docs/domain.md) for the problem
statement, working vocabulary, confirmed requirements, proposals, and questions.

## Project foundations

- **Domain driven design:** model the product in its own language and keep domain
  rules independent of infrastructure.
- **Domain primitives:** give meaningful concepts distinct, validated types;
  prevent invalid construction and invalid state transitions.
- **Test driven development:** establish behavior with a failing test, implement
  it, then refactor with tests passing.
- **Immutability and construction:** immutable data structures validate at
  construction; prefer a single construction function, then factories, then
  builders when simpler routes are non-trivial.
- **Data and operations:** separate data structures from single-responsibility
  function/service objects, each with an explicit interface.
- **Samples:** every data structure type includes named valid sample instances in
  its testing suite/package. Domain data structures must never be mocked; tests
  use real validated instances.
- **Deliberate history:** use Conventional Commits, refine local drafts with
  amendment, and keep every commit independently buildable and tested. Features
  may retain multiple coherent commits, including tested dark code before final
  integration; squash merging is optional.
- **Semantic Versioning:** define public contracts, release immutable versions,
  and document compatibility and migration needs.
- **Thorough documentation:** maintain usage instructions, architecture decisions,
  contributor guidance, and a changelog alongside the implementation.
- **CI/CD before shipping:** automate validation, packaging, releases, and
  controlled deployments before the product is ready to ship.
- **Clear boundaries:** separate reusable libraries, backend services, and
  configured application instances.

## Working on the project

Read [CONTRIBUTING.md](CONTRIBUTING.md) for development, testing, commit, and release
policies; [AGENTS.md](AGENTS.md) applies those policies to coding agents.
[Architecture guidance](docs/architecture.md) describes dependency boundaries and
open decisions. [Domain discovery](docs/domain.md) records the emerging product
model. [CHANGELOG.md](CHANGELOG.md) records meaningful changes.

Build, test, and run instructions will be added with the first implementation.
There is no selected toolchain or CI/CD pipeline yet.

## Repository history

`main` has an independent root and is the active development branch. `2019-master`
preserves the original implementation and its history as an archive.
