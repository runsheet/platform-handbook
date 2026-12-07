---
name: pick-test-level
description: Decide which level a change needs proof at — unit, integration or end-to-end — and which named tests or packages at that level, instead of running the acceptance check's tests alone or a whole suite. Use whenever you are about to run tests for a change, or review what a change's tests cover.
---

# Pick the test's level, not just its name

An item's acceptance names the tests it already knows about. It cannot
name the ones it doesn't: the start-up step, the reaction, or the test
setup that every other test's run quietly depends on. Those are yours
to find before you finish, not validation's to find after.

1. **Start from what the acceptance names**, then ask what else the
   change reaches. A changed struct, function or config key is read by
   more than its own test: find its callers (`grep`, the language's own
   "find references"), and the packages that import the one you
   changed — not just the ones the acceptance happened to mention.
2. **Pick the cheapest level that actually exercises the change.** A
   pure function or a struct's shape is a unit test's job; a change that
   crosses a process boundary, a queue, a schema or another service's
   contract needs an integration or end-to-end test to prove it, because
   a unit test's fake agrees with itself, not with the other side.
3. **Name the tests or packages, never the whole level.** Run the
   change's own package and the reverse-dependency closure that imports
   it (not the whole module), and the specific end-to-end tests the
   change's path is known to exercise — by name, through the
   repository's own affected-tests tool when it has one. A whole-suite
   run (`go test ./...`, `pytest`, an unsharded e2e run) proves nothing
   a narrower, named run would not, at many times the cost, and it is
   validation's job to run once more anyway.
4. **Run at least one test that goes through the change end to end**,
   beyond the unit level, when the change is reached by something
   that runs on every startup, every reaction to an event, or every
   other test's own setup. That kind of code is exercised by tests the
   item's acceptance never named, and a level pick that stops at "the
   function I touched" misses exactly the thing most likely to break
   everyone else.
5. **A failure you find this way is yours to fix**, not a reason to
   loosen the test, skip it, or narrow the pick until it goes quiet. A
   reaction that now errors, a start-up step that now waits, or a
   setup that now fails is the level pick doing its job.
6. **Say which level and which names you ran**, and why that level was
   enough, in the finish note. "Tests pass" with no level or name named
   is not a level pick; it is a guess that happened not to be
   contradicted.

An evaluator asks what a change reaches that its own test does not
cover. "The acceptance's tests pass" fails the clause when the change
sits on a path every start-up or every reaction walks and nothing at
that level ran.

Why this exists: a build session's own obligation is to run only the
tests its change touches and still know what the change reaches —
"code that every start-up, every reaction of a kind or every test's
setup runs is exercised by tests the item never names." Those two
pull in opposite directions until you pick the level and the names
instead of picking one test or the whole suite.
