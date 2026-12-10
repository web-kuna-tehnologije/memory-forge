# Memory Forge

Engineering challenge: content-addressed artifacts, dependency invalidation and concurrent writes.

## Required scenario

two builds modify overlapping dependency graphs while a cache worker crashes

## Acceptance criteria

Demonstrate cache correctness, race resistance and reproducible rebuilds with reproducible evidence.

## Scope

Build a local tool using fictional or synthetic fixtures. Use the fixed scenario to compare a baseline and an improved handling policy, explain differences in the recorded metrics, and document model limits.

Estimated AI-assisted engineering effort: **48 hours**. This is a work estimate. Implementation, execution and validation are pending.

- [Core implementation and scenario](docs/core.md)
- [Operator workflow and failure recovery](docs/workflow.md)
- [Verification and handoff](docs/verification.md)
