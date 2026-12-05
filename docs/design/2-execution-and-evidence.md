# Execution and evidence

Status: target design (5 Dec 2026), item 1 of goal `a-goal-is-delivered-by-one-harness-job`.
The agreed direction is in [overview.md](overview.md), section "2. Execution"; this chapter
supersedes that section's "one item, one Mesh job" shape with the shape below. This chapter grows
as each part is built: its invariants, its owner, and links to the tests that prove them. ADRs it
supersedes are listed as they are folded in.

## Invariants

### One harness job, a goal's whole backlog

- **A goal is delivered by one harness job**, not one Mesh job per item. The job claims the goal,
  works its backlog of items in order (splitting an item only when it is too big to fit one
  build), and ends only when the backlog is empty, parked or handed back — never after one item.
- Each item in the backlog runs the same three steps, in the same session: **build** (the
  change), **check** (`run_suite`, signed, against the item's own targets, never a whole suite),
  and **review** (a reviewer — a separate, cheaper pass, preferably another model — judging the
  diff against the item's acceptance, never editing code). A red review re-offers the item to the
  same backlog, not a fresh job.
- **The harness never holds a key.** It calls `push` to move a commit and `run_suite` to make a
  result count; both are signed by the node, not typed by the session. A harness that lost its
  credentials loses nothing it was trusted with, because it was never handed one.
- The job **checkpoints** after every item, not after the goal: a lost lease on item 4 of 6
  resumes at item 4, with items 1–3's commits, suite results and reviews already signed and
  already on the work ref.
- A **reviewer** judges requirements, not style: it reads the diff, the item's acceptance checks
  and the signed suite results, and answers pass or fail against those alone.

### Evidence while the job runs

- The job keeps a **work ref** — pushed after every checkpoint, never only at the end — so an
  evaluator, a security reviewer or a person reading mid-goal sees the same tree the harness is
  building on.
- Every session, tool call, checkpoint and subagent **transcript** is stored against the job,
  replayable, whether the job finishes or is stalled.
- **Lease generation refuses a returning old job.** A job that lost its lease and comes back after
  a newer lease has already claimed the item is refused by generation number, not by wall clock;
  it never double-checkpoints or double-pushes over newer work.
- A signed result — a `run_suite` verdict, a review, a scan — is **reused** on an unchanged tree;
  the same head is never re-judged, built or scanned twice.
- **Side effects outside git never happen inside the job.** A merge, a deploy, a credential grant
  or a cost spend is never a thing the harness session does as a side effect of building; it is a
  separate job this chapter names below (merge, supervised deploy), each on its own signed path.

### Risk, security and non-functional checks

- A path's **risk class** (`.mesh/config.yml`) names what a node must add before its attestation
  counts: `full_integration`, `second_validation` (another node or a fresh evaluator seeing only
  the diff and the criteria), `ai_review`.
- **Security review stays independent and never edits.** A **security reviewer**, separate from
  the one judging acceptance, reads the same diff and never the other's verdict first, so a change
  cannot pass acceptance and quietly carry a red security finding.
- A **goal-wide security** pass runs once the backlog is otherwise green: every item's diff,
  together, the way the goal will actually land — because a path that is safe item by item can
  still open a hole across items (a secret introduced in one, read in another).
- **Node-signed scanners** (gitleaks, govulncheck, osv-scanner) run on every item's diff, pinned by
  commit or version, never built fresh by the job; a scanner the job cannot pin is a scanner it
  cannot trust.
- Any grant the job's change touches that is sensitive — a deploy step, an egress rule, a
  credential scope — needs a **person's approval**, recorded, before the job's change can land;
  the job raises the card and waits, it never approves its own request.
- Non-functional checks run where their cost says they should: **liveness** at deploy (the probe
  `.runsheet/deploy.yml` already names), **test strength** at check (a suite that passed by
  deleting its own assertion is caught by the reviewer reading the diff, not by `run_suite`'s exit
  code alone), **migration** at the expand step of its own item (schema and wire changes never
  ride the same item as the code that reads them), and **contract** at check too, against the
  fixtures the producer and consumer both read.

### Parallelism, admission and caches

- Two kinds of **parallel** work exist and are never confused: **cross-goal** (two harness jobs,
  two goals, two worktrees, sharing nothing but the queue) and **within-goal** (sub-items of one
  item, run **side by side** as subagents inside the one job, integrated back by the coordinator
  before check).
- Each item gets its own **worktree**, restacked when the item below it moves; the harness never
  builds two items of its own backlog in the same tree at once.
- `run_suite` takes **shard** and `targets`/`tests` narrowing so a check allocation matches the
  diff's actual reach, not the whole suite; a sharded run still tells every shard the suite's full
  shard count, so no test silently loses its shard.
- A node's check **allocation** — how many shards, how much wall clock — is set by the risk class
  and the diff's own narrowing (`verify_plan`), never by the job guessing.
- **Node admission** to a goal's work is per (tenant, product) connection, accepted on both sides,
  revocable on either; a node not admitted to a tenant never claims that tenant's jobs, however
  idle it is.
- **Development services** (a local Postgres sidecar, a stub a test depends on) are started for
  the job's own use and torn down with it; they are never evidence — only a signed `run_suite`
  result, a signed attestation or a signed scan counts as **evidence** a later reader can trust.
- A **cache** (build cache, dependency cache, a prior shard's result on an unchanged tree) saves
  the job time, never saves it a check: a cache hit still carries the same signed evidence a cache
  miss would have produced, or it is not used.

### Models behind the harness

- A **model slot** (coordinator, subagent, reviewer, security reviewer, evaluator) is named by
  role, not by vendor; the harness calls it through one **adapter**, so a project can run Claude in
  one slot and Codex in another without the job's shape changing.
- Every record of a part the harness produced — a commit, a review, a finding — carries its
  **producer**: which model, which harness, which person if a person wrote it by hand. A record
  with no producer is not trusted as evidence.
- A new model or role runs **shadow** before it runs live: it answers the same job alongside the
  slot already trusted, its verdict recorded but never acted on, until its shadow record agrees
  with the live one often enough to be promoted.
- The direction is toward the estate's **own models** in every slot the export rule allows —
  shrinking the **allowlisted** vendors a tenant's evidence depends on, never removing the adapter
  that makes the swap possible.

### Landing

- The harness job's build step now includes its own **rebase**: before check, the item's worktree
  is brought onto current main plus everything ahead of it (ADR 079's queue-validates-ahead
  primitive), inside the same job, not a separate rebase job waiting its turn.
- **Runsheet keeps merge rights.** The harness job never merges; it hands its item's pull request
  to the gate, which fast-forwards main only when the chain ahead of it is green. A job that
  finishes its backlog has produced pull requests, not a landed goal.
- **Deploy is a supervised deploy job.** A green merge raises a deploy work unit on its own path
  (ADR 051) — run by a node, watched — a person or a rollout rule present at the probe, never
  unattended on a first rollout to a flag's `on`.
- **Who promotes** a deploy from a preview environment to production is the project's own
  promotion setting: a rollout rule by default, a person where the project asks for one; the
  harness job itself promotes nothing.
- A **hand PR** — one a person pushed by hand, no job behind it — joins the same queue as a job's
  pull request and is rebased and validated the same way; the queue was never only for jobs.
- **Planning is an optional step**, not a required one: a goal whose outcome is already a one-item
  change starts the harness job straight at build; the planning step only runs first when the
  goal's backlog needs shaping before any item can be built.

## Proof

_Tests and observables that hold this chapter true._

- `TestAGoalIsDeliveredByOneHarnessJob` (goal `a-goal-is-delivered-by-one-harness-job`): one job
  claims a two-item goal end to end, checkpoints between items, and a killed lease resumes at
  item 2.
- `TestTheHarnessNeverHoldsAKey`: the harness session's tool list carries `push` and `run_suite`
  and no raw git-credential or test-runner tool; a job that tries to shell out past them is
  refused by the sandbox.
- `TestAnUnchangedHeadIsNeverReJudged` (ADR 083 lineage): a second `run_suite` on the same tree
  returns the first signed result, not a new run.
- `TestAGoalWideSecurityPassRunsOnceTheBacklogIsGreen`: a goal of three green items still fails
  its security pass when two of their diffs, combined, open a path neither alone did.
- e2e `TestAHandPullRequestValidatesOnTheSameQueue` (ADR 079): a pull request pushed by a person,
  not a job, is rebased onto main plus everything ahead and validated exactly as a harness job's
  would be.

## Supersedes

ADRs folded into this chapter, each with what becomes of it:

- **ADR 032** (*Attested validation replaces duplicate CI*) stays: the node's sandbox, not the
  harness, still runs the repo's declared validation and the platform still signs it; this chapter
  adds that the signing now happens once per item inside the one goal job, not inside a separate
  per-item Mesh job.
- **ADR 054** (*The node's attestation is the verdict*) stays for a repo with no workflows at its
  base; the goal-wide security pass above is read the same way — as the check a bare merge could
  never otherwise get.
- **ADR 079** (*The queue validates ahead*) is absorbed whole: its rebase-onto-main-plus-ahead
  primitive is now the harness job's own build step, not a wait for a separate validator; a
  hand PR still joins the same queue and is rebased and validated the same way, because the queue
  was never only for jobs.
- **ADR 083** (*An item is always in one of four states, moved only by its loop*) stays exactly:
  the harness job is one more mover of that state, the same four states, now moved by one job's
  backlog loop instead of a chain of per-item jobs.
- Goal `every-stage-owns-starting-its-successor` is folded in as this chapter's checkpoint rule: a
  stage (build, check, review) that finishes an item starts the next stage itself, inside the same
  job, instead of handing back to a scheduler between every stage.
- Goal `a-retry-happens-only-when-something-changed` is folded in as the reused-evidence invariant
  above: a retry re-enters the backlog only on a changed head, an unchanged one is never retried
  into a new verdict.
- Goal `a-goal-can-choose-to-land-all-at-once` is unchanged by this chapter: `landing: together`
  still restacks a goal branch per repo daily and lands it in one chain; the one-harness-job shape
  only changes who builds the goal's items, not how the goal lands.

## Pilot

Before this chapter's shape runs unattended, a pilot goal runs it with a person watching for
exactly four things:

- **Forced-stop points**: the pilot's harness job is made to stop mid-backlog (lease killed at
  item 2 of 4, at the goal-wide security pass, at the merge hand-off) and the person confirms each
  resume picks up from its last checkpoint, not from the start.
- **Tamper attempts**: a pilot session is deliberately asked to push past `run_suite`, forge a
  review verdict, or merge without the gate, to confirm the sandbox and the signed-evidence
  boundary refuse it rather than the harness choosing not to.
- **Main moving underneath**: another goal's chain lands on main while the pilot's backlog is
  mid-build, to confirm the job's own rebase step (absorbed from ADR 079, above) catches it before
  check, not after.
- **Speed, cost and intervention measures**: wall-clock per item, cost per goal against the
  per-item-job baseline, and how many times a person had to step in — recorded against the same
  goal run both ways (old chain of per-item jobs, new one-harness-job) before the old shape is
  retired.

## Open decisions

- **Landing mode.** Whether a goal under this chapter defaults to `landing: each` or
  `landing: together` is still open; the recommendation is to keep `each` as the default
  (unchanged from the overview) and let a goal opt into `together` only for what a flag cannot
  hide, since the one-harness-job shape makes `each` cheaper to checkpoint (one ref per item) and
  `together` cheaper to reason about (one chain per repo) — the two are not symmetric costs, and
  defaulting to the cheaper checkpoint favors the common case.
- **Checkpoint format.** Whether a checkpoint is a git ref alone (the work ref, above) or a ref
  plus a structured record (backlog position, per-item verdicts, open findings) is still open; the
  recommendation is the latter — a ref alone answers "what is the tree" but not "what has this job
  already decided", and a resumed job that has to re-derive its own backlog position from the tree
  is doing work its own checkpoint should have carried.
