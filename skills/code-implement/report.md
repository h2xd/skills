# Report

The first line says if the PR can merge. Then one line per item, most urgent
first:

```
<merge state>: <x> blocking, <y> non-blocking
🔴 <criterion>: <not built, and why>
🔴 <n> blocking threads still open: <why each one is open>
🔴 <check>: failed, so the chain stopped: <the error>
🟡 <item>: <a check left open that only the user can close>
🟡 #<n>: not assigned to the user, because <why the Assign operation failed>
🟡 docs/agents/subagents/<role>.md: missing, run /h2xd:setup
🟡 <n> non-blocking threads still open: <why each one is open>
🟡 <worktree path>: kept, because its commits did not land
🟤 <item>: out of scope, <too big for the run or outside the ticket, and why>
🟪 #<n>: not started, blocked by <#m, #m>
🟢 #<n>: open issues that mention the ticket: <numbers, or none>
🟢 split: <n> build workers, criteria <numbers per worker>
🟢 #<n>: <criteria> criteria built, <commits> commits, <PR URL>, <last review verdict>
⚪ <step>: skipped, because <the skip condition that held>
```

## The merge state

Read the PR with the **PR status** operation in `docs/agents/issue-tracker.md`,
after the last push. Write the first state in this table that applies:

| Merge state | When |
|---|---|
| `no PR` | The tracker has no PRs, or the PR did not open |
| `unknown` | The tracker page has no **PR status** row, or the state is still unknown after the second read |
| `draft` | The PR is a draft |
| `cannot merge` | The report has a 🔴 line, such as a criterion that is not built or a blocking thread that is open |
| `checks pending` | A check still runs, and nothing else stops the merge |
| `can merge` | The tracker says the PR can merge. On GitHub, `mergeStateStatus` is `CLEAN` or `HAS_HOOKS`. On GitLab, `detailed_merge_status` is `mergeable` |
| `cannot merge` | Every other value from the tracker |

Some states add a line to the report:

- **No PR status row:** add
  `🟡 docs/agents/issue-tracker.md: no PR status row, run /h2xd:setup`.
- **`draft`:** add a 🟡 line with the reason for the draft.
- **`cannot merge` from the tracker:** add a 🔴 line with the value you read
  and its cause, such as a failing check, a conflict or a missing review.
  `../next/SKILL.md` explains the values and names the skill that comes next.

A tracker can report one value for a pending check and for a failing check.
When the tracker's CLI lists the checks, such as `gh pr checks`, use it to
tell them apart. A failing check is `cannot merge`.

When you wait for the checks, cap the wait at about 15 minutes. A watch such
as `gh pr checks --watch` can hang after the run passed, while the tracker
still shows a job as running. Give it a time limit, such as the timeout of
the shell tool, or `timeout 900` where that command exists. When the limit
ends it, read the state once more:

```sh
gh pr view <n> --json mergeStateStatus
gh pr checks <n> --json name,bucket
```

`CLEAN` with no check in the `fail` or `cancel` bucket is `can merge`. Any
other value keeps its row in the table above.

## The counts

🔴 blocks the merge and 🟡 does not. `<x>` is the number of 🔴 lines in the
report, and `<y>` is the number of 🟡 lines. Count after you add the lines
above. When the PR is open and not a draft, a 🔴 line makes the state
`cannot merge`, also when the tracker says that the PR can merge.

A report starts like this:

```
checks pending: 0 blocking, 0 non-blocking
🟤 docs/undo.md: out of scope, the page is stale and the ticket does not own it
🟢 #42: 3 criteria built, 4 commits, <PR URL>, approve
```
