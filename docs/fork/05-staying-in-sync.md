# 05 · Staying in sync

## How fast upstream moves

As of 30 December 2026: 24,878 commits since 7 February 2026, 9,611 of them in the last 30 days and 1,881 in the
last 7. Nightlies come out about four times a day. Our fork had no commits of its own and was 13 behind.

Some of the files changed most often in the last 30 days:

| Commits      | File                                                                                                                    |
| -----------: | ----------------------------------------------------------------------------------------------------------------------- |
| ~350 each    | `apps/web/src/i18n/translations/*.json`                                                                                 |
| ~240 each    | `apps/mobile/src/i18n/translations/*.json`                                                                              |
| 228          | `apps/server/src/orchestration-v2/Orchestrator.ts`                                                                      |
| 197          | `apps/server/src/orchestration-v2/ProjectionStore.ts`                                                                   |
| 171          | `apps/server/src/vcs/GitVcsDriverCore.ts`                                                                               |
| 164          | `pnpm-lock.yaml`                                                                                                        |
| 125          | `ClaudeAdapter.ts`                                                                                                      |
| 113          | `ChatView.tsx`                                                                                                          |
| 105          | `ChatComposer.tsx`, `packages/contracts/src/orchestrationV2.ts`                                                          |

Avoid editing these where another way exists.

## Three ways to run the fork

| Approach                              | Good                                                      | Bad                                                                  |
| ------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------- |
| **Thin fork.** Merge often, change little | We keep getting fixes, new models and provider updates | Big changes to core screens hurt on every merge                      |
| **Periodic.** Merge each stable release   | Fewer, planned merges                                  | Each merge brings thousands of commits, and security fixes arrive late |
| **Hard fork.** Stop merging               | Complete freedom                                       | We maintain over 2.5 million lines (tests included) and every provider's changes alone |

**Recommendation: start thin, merging at least weekly from a stable or nightly tag.** Provider tools change
constantly, and keeping up with them is most of what upstream's pace buys us. We can go to a hard fork later, but
coming back from one is very hard.

Upstream won't carry our features for us. [CONTRIBUTING.md](../../CONTRIBUTING.md) turns down new providers,
interface overhauls and most outside features, with an exception for vouched contributors. Small bug fixes are
worth sending, since each one accepted is a conflict we no longer carry.

## Setting it up

```sh
git remote add upstream https://github.com/pingdotgg/t3code.git
git fetch upstream
git switch -c sync/<date> main
git merge upstream/main
```

Test the merged branch, then merge it into `main`. Merge instead of rebasing, so that shared history stays intact
and conflicts are solved once. `git config rerere.enabled true` makes Git remember repeated conflict fixes.

## Keeping conflicts small

- Put new work in new files and packages. Change an upstream file by one import and one call where possible.
- Keep all identity values in one module, as described in the [overview](./README.md#suggested-order-of-work).
- Don't reformat, rename or move upstream files.
- Don't resolve conflicts by hand in lockfiles or generated catalogs. Take upstream's version and regenerate.
- Keep a list of the upstream files we changed and why. It is the checklist for every merge.
- Search for new ties after each merge, since upstream adds them without thinking of us:

  ```sh
  git diff ORIG_HEAD HEAD -G 'pingdotgg|t3\.codes|t3\.tools|com\.t3tools' --stat
  ```

## Database migrations

This is the trap most likely to lose someone's data or lock them out.

Migrations sit in one numbered list in `apps/server/src/persistence/Migrations.ts`. The newest is 191,
`SubagentThreadIndex`. On start the server compares the database's history with that list
(`checkMigrationHistory`) and refuses to open the database when, for IDs from 55 up:

- the database has a number this build doesn't know, or
- a number has a different name than this build expects.

If we add `192_OurTable` and upstream later ships `192_TheirChange`, then after the merge our users' databases
have the wrong name for 192 and the server won't start. Giving ours a high number such as 9000 doesn't work
either. The migrator only runs numbers above the highest recorded, so later upstream migrations would be skipped,
and the check refuses to start for that reason.

Options, best first:

1. **Don't change the schema.** Use settings or files where they are enough.
2. **Use a separate database file** for our own data, with its own migrations. No contact with upstream's.
3. **Use a second migration table in the same database.** Effect's migrator accepts a `table` option, so our list
   can have its own numbering. Only add our own tables, never columns on upstream's. **(untested here)**
4. **Renumber on every merge.** Needs repair code for each existing database. Avoid it.

Whichever we pick, back up `statev2.sqlite` before the first start after a merge. Migrations don't run backwards.

## After every merge

1. Resolve conflicts using the changed-files list.
2. `vp i`, then `vp run check:changed` and the affected tests.
3. Run the search above for new ties to upstream.
4. Check that telemetry and update addresses are still ours. A test that asserts both is worth having.
5. Start it on a copy of a real database.
6. Read upstream's changes to `Migrations.ts`, `settings.ts` and `AGENTS.md`.
