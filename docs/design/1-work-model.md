# Work model

Status: chapter skeleton (28 Nov 2026). The agreed direction is in [overview.md](overview.md), section "1. Work model". This chapter grows as each part is built: its invariants, its owner, and links to the tests that prove them. ADRs it supersedes are listed here as they are folded in.

## Invariants

- **A goal, not an item, is the unit delivered by one job.** One Mesh job
  builds, validates and evaluates everything in the goal; an item no longer
  has a job of its own.
- The Initiative/Goal/Item/Sub-item/Pitch definitions (overview.md, section
  "1. Work model") are unchanged by this: a goal is still one outcome in one
  project, and an item is still one change that can land by itself, about a
  day of work. An item still lands as its own PR-sized change — only its own
  Mesh job is gone; the goal's job carries it.

## Proof

_Tests and observables that hold this chapter true._

## Supersedes

- **ADR 083** (an item is always in one of four states, moved only by its
  loop) is folded in here only for the Initiative/Goal/Item/Sub-item/Pitch
  definitions this chapter restates unchanged. The job, loop and state
  machinery ADR 083 actually describes moves with the job itself, from the
  item to the goal, in [2-execution-and-evidence.md](2-execution-and-evidence.md).
