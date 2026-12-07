---
name: verify
description: Before finishing a build job, plan and run the diff's local verification in the repository's own cheapest-first order and round limit, then record the round. Use before calling changeset_submit, or whenever you are about to decide which suites a diff needs.
---

# Verify before you finish

A session that guesses which suites to run either skips one that would
have caught the bug or burns the round limit running everything. The
narrowing is not yours to re-derive: ask the planner for it, run what it
answers, and record the round.

1. **Plan, don't guess.** Call `verify_plan` with the diff's changed
   paths (and the module's own packages and import graph, when you have
   them). It reads the repository's own `validate.yml` and answers the
   ordered local steps — each a suite name, that suite's own command
   unchanged, and the `targets`/`tests` that narrow it to the diff. A
   suite the diff does not touch is left out entirely; it never invents
   a command `validate.yml` does not declare.
2. **Run the suites in the order given — cheapest first.** The four
   suites a diff can touch run in this fixed order: **e2ebuild, lint,
   unit, integration**. A build and a lint catch most mistakes for a
   fraction of an end-to-end run's cost; never reorder them to run the
   expensive suite first because it feels more important.
3. **Run each step with `run_suite`, its `targets`/`tests` passed
   through unchanged.** `unit` narrows to the diff's affected packages;
   `integration` narrows to the e2e tests the newest coverage map says
   the diff exercises. No `targets`/`tests` on a step means it runs
   unnarrowed — that is the plan's own fallback, not a license to widen
   it yourself.
4. **Read each step's one-line `why`** before you run it — the rule
   that decided how it runs — so you can tell a reviewer why a step ran
   the way it did without re-deriving it.
5. **Stop at the round limit.** Planning and running again against a red
   result is one more round; the limit is **3** rounds total. Past the
   limit, stop and say exactly what still fails — do not keep re-running
   the same suite hoping it turns green.
6. **Record the round with `verify_record`**: the round number, each
   suite the plan named and whether it passed. This is evidence beside
   the item, not the gate itself — a separate attestation judges the
   item, so recording a green round is not the same as the item passing.
7. **Never run a whole suite** (`go test ./...`, a bare `npm test`, an
   unsharded e2e run) in place of the plan's narrowed steps. That is
   validation's job, run once more, attested, after you finish — not a
   substitute for it and not something to duplicate by hand.

An evaluator fails a finish that skips a suite the plan named, widens a
narrowed step back to the whole package or module, or claims a round
passed with no `verify_record` for it.

Why this exists: the principle behind local verification is "don't
trust the agent's judgement, trust the build/test process the agent
executed" — a session's own claim that it checked something is worth
nothing next to the narrowed suites it actually ran, in the order and
within the round limit the repository itself declares.
