---
name: contract-after-it-ships
description: A migration that drops, renames or narrows a column, table or other schema object only ships after the release that stopped needing it is live in production, marked `-- runsheet: contract-after r<N>`. Use when writing or reviewing any migration that removes something a prior release's code could still read.
---

# Contract after it ships

A contract step removes something the expand step added room around. Drop
it before the release that stopped reading it is live, and a revision still
running the old code breaks mid-deploy — not because the drop was wrong,
but because it ran too soon.

1. **Expand, then migrate, then contract.** Add the new column, table or
   shape (expand); write code that reads and writes both the old and new
   shape; backfill; switch reads and writes to the new shape; only then
   remove the old one (contract). Code that still reads the old shape and
   the migration that removes it never ride the same item.

2. **Mark a contract step with the release it waits for.** A migration
   that drops, renames or narrows something carries a comment naming the
   release it may not run before:

   ```sql
   -- runsheet: contract-after r482
   ALTER TABLE orders DROP COLUMN legacy_status;
   ```

   `r<N>` is a release number, not a date or a flag name: releases are
   ordered and each either is live in production or is not, so the
   marker names something a gate can check without guessing.

3. **The marker requires two things, both checked before the migration
   runs, not assumed from the pull request:**
   - **The named release is live in production** — not merged, not sitting
     in a preview environment, serving production traffic.
   - **The object the migration removes is absent from that release's own
     tree outside the migrations directory.** No code at that release
     still selects the dropped column, queries the dropped table, or
     depends on the narrowed shape. A reference left in a fixture, a
     report query, or a feature still behind a flag is a reason to hold
     the contract, not to skip the check.

4. **A person may approve an exception, with a reason, recorded.** When a
   contract step must run ahead of its marker — a security fix, a vendor
   deadline — a person approves it and says why; the exception and its
   reason travel with the migration itself, not as a side conversation.
   No session approves its own exception.

An evaluator reading a migration that drops, renames or narrows anything
checks for the `-- runsheet: contract-after r<N>` marker first; a
destructive migration with none is a missing expand step, not a finished
one, unless a person's recorded exception says otherwise.

Why this exists: a contract step and the code it depends on are easy to
write in the same pull request, because by the time anyone writes the
drop, the new shape already looks like the only one left to read. The
marker makes the dependency on the release, not the pull request, explicit
— so the gate can hold a drop that is correct but early, instead of a
person having to notice it by reading the diff.
