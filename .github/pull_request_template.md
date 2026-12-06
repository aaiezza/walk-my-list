<!-- Use a Conventional Commit PR title and Conventional Commits for retained commits.
     Choose merge, rebase, or squash to preserve the appropriate feature narrative. -->

## Result

<!-- Describe the problem and resulting behavior. Link relevant issues. -->

## Domain and boundaries

<!-- Explain vocabulary/invariants, immutable validated data, Samples,
     functional interfaces, and boundary changes.
     Say "Not applicable" for changes that do not affect them. -->

## Validation

<!-- For behavior changes: record the intended failing test, then passing checks.
     Include commands/results and any checks that could not run.
     For a series: give evidence that each commit builds and passes its suite;
     explain any dark code and the commit that integrates it.
     For documentation changes: describe accuracy and link checks. -->

## Compatibility and documentation

<!-- State public-contract impact, version implications, and migrations.
     Link documentation/changelog updates or explain why none are needed. -->

## Review checklist

- [ ] Domain invariants and dependency boundaries are preserved where applicable.
- [ ] Behavior changes followed a red/green/refactor cycle; relevant checks pass.
- [ ] Documentation and Unreleased changelog entries reflect the delivered result.
- [ ] Every commit stands alone and passes its test suite before integration.
- [ ] Data structures are immutable, validated at construction, and include Samples.
- [ ] Domain data structures are real validated instances in tests, never mocks.
- [ ] Functional objects have one responsibility and explicit interfaces.
- [ ] PR title and retained commits follow Conventional Commits; merge strategy preserves the intended narrative.
- [ ] Breaking changes and migration needs are explicit, or none apply.
