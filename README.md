# Memory Forge

Engineering challenge: content-addressed artifacts, dependency invalidation and concurrent writes.

## Required scenario

two builds modify overlapping dependency graphs while a cache worker crashes

## Acceptance criteria

Demonstrate cache correctness, race resistance and reproducible rebuilds with reproducible evidence.

## Scope

Build a local tool using fictional or synthetic fixtures. Use the fixed scenario to compare a baseline and an improved handling policy, explain differences in the recorded metrics, and document model limits.

RCS V2 status: **concept only**. Build a functional baseline as unpaid preparation and obtain Meridian approval before tasking. The [RCS V2 backlog](docs/rcs-v2.md) estimates **48 active hours after approval**, excluding baseline preparation. The earlier design notes describe engineering considerations. Use the RCS V2 backlog for task boundaries and estimates.

- [Core implementation and scenario](docs/core.md)
- [Operator workflow and failure recovery](docs/workflow.md)
- [Verification and handoff](docs/verification.md)
