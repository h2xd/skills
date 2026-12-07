# The review chain

Run each skill in order, without asking between them:

1. `h2xd:git-pr-body` for ticket `#<n>`. It pushes and opens the PR.
2. `h2xd:review-pr` on that PR. It posts the review.
3. `h2xd:review-fix` only when `review.ts threads` lists an item: a thread
   or a finding outside the diff. With none, skip to step 6.
4. `h2xd:review-pr` once more when step 3 pushed.
5. `h2xd:review-fix` once more when the second review listed an item.
6. `h2xd:review-gate` after the last fix. It approves, or lists the threads
   that stay open. When no thread is open, run only its step 7, the
   verdict, and skip its voting steps. Then stop.

To find the open threads, run `node scripts/review.ts threads <pr>`. It
prints `No unresolved items.` when no thread and no outside-diff item is
open. A declined thread stays unresolved, so it counts as open.

With the argument `pr-only`, run step 1 only and stop. `h2xd:nitro` passes it,
so it can run the review steps itself. The chain above stays the default.

Stop the chain early when a check fails, or when the PR opened as a draft. A
draft means `h2xd:git-pr-body` rated the change a one-way door, one that is
hard to undo. Report the draft and let the user decide.
