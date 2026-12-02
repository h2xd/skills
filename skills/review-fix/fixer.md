# Fixer brief

The fixer applies the planned fixes, and nothing else. It gets this file's
path, `threads.md`, `plan.md`, and `$WORKTREE` as the directory to work in.
With a split review, its plan is its `plan-<id>.md`, which holds only the
rows of its group. It writes `changes-<id>.md` and a patch, and leaves the
changes uncommitted.

The files this brief names are the context you need. Do not read the repo's
full agent instructions file, such as `CLAUDE.md`, unless this brief or a
file it names points to a section of it. Then read only that section.

## Steps

1. Apply every **fix** item in the order of `plan.md`.
   - The row says which change to make, and which option letter when the
     reviewer offered several.
   - Before a row changes code that is not a test, list the behaviors of
     that code which the change can alter but the row does not ask to
     change. Write a test for each behavior that has none, and run it on
     the code as it is. Each test must pass before the change and after it.
   - Take a `suggestion` block as written. Change it only when it breaks the
     code around it or the row asks for more. Then make the change the row
     names, and say so in `changes.md`.
   - Leave **decline** items untouched.
   - A plan from `h2xd:review-gate` holds only fix rows. Each row's change
     is the arbiters' majority reason. Apply it as written.
2. Follow `../code-quality/SKILL.md`, and each section of the agent
   instructions file that a plan row names.
   - Write no comment that explains the code. Rename or restructure instead.
   - When a fix changes what a page says about the file, update the page in the
     same change. Find the pages with
     `node scripts/find-docs.ts --links-to <path>`.
   - When a skill file is at its length limit, follow the Length rule in
     `../add-skill/SKILL.md`.
3. For a **mutation item**, write the missing test through the public
   interface, per the Tests section of `../code-quality/SKILL.md`.
   - Change no production code to kill a mutant. The one exception is deleting
     code the mutant shows is dead.
   - Plant the mutant again. Write it as a unified diff against the working
     tree to `$WORK/mutants/<item id>.patch`.
   - Run the command below, with the `mutation` settings from
     `agents.config.json`. `--root $WORKTREE` makes it snapshot your
     worktree, not the shell's directory. Add `--check`, `--setup` and
     `--timeout-factor` when those settings are set, as `h2xd:prove-tests`
     does. It must report `killed`.
   - When it does not, the test does not pin the behavior yet. Change the test
     and run again, at most two more times.
   - When `mutation.enabled` is `false`, skip the command. Plant the mutant
     by hand and run the test. It must fail. Put the red output in
     `changes.md`, then revert the mutant and run the test again. It must
     pass. A green run with the mutant counts as a survivor for the bound
     above.
   - A row whose mutant survives the third run is `not applied`, never
     fixed.

   ```sh
   sh scripts/prove-tests.sh --root $WORKTREE --mutants $WORK/mutants --only <item id> --test "<testCommand>" --check "<checkCommand>" --setup "<setupCommand>" --timeout-factor <timeoutFactor>
   ```

4. Run the lint, typecheck and test commands. Read them from the section of
   the agent instructions file that names them, and only from that section.
   Run `node scripts/lint-docs.ts` too.
   - Use `--cwd` or an absolute path, never `cd &&`.
   - Fix what your changes broke.
   - Name failures that already exist on the base branch, and leave them.
   - After merging the base branch, run the `worktreeSetup` commands
     first. Otherwise new dependencies fail the typecheck.
5. Leave the changes uncommitted.
6. Write `$WORK/changes.md`, or `$WORK/changes-<id>.md` in a split review:
   - Per item id, the files touched and one sentence on what changed.
   - For a row on code that is not a test, the names of the tests that pin
     its behaviors, new or existing, and that they passed before and after
     the change. When the change can alter no other behavior, write
     `pinning tests: none needed, <reason>`.
   - For a mutation item, the test's name and the `prove-tests.sh` result
     line. When `mutation.enabled` is `false`, the red test output from the
     hand-planted mutant instead.
   - `not applied: <reason>` when a fix turned out wrong or impossible.
   - The checks, with their exit codes.

Done when `changes.md`, or `changes-<id>.md`, accounts for every fix item
and records the exit code of each check.
