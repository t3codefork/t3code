# Fork notes

Notes for building our own product from T3 Code. Upstream's docs explain how T3 Code works. These
explain what a fork has to know, change or avoid.

Written 30 December 2026 from commit `9384ab0a21` (packages at 0.1.18). Everything comes from reading
the source and docs. Nothing was installed, built or run, so points marked **(inferred)** still need a
test. Upstream merges hundreds of commits a day, so expect line numbers to drift. Search for the quoted
name when one is off.

This folder is separate so upstream merges never touch it. The public docs site only builds
`docs/user`, so these pages are not published.

| Page                                                       | Read it when                                                            |
| ---------------------------------------------------------- | ----------------------------------------------------------------------- |
| [01 · Product](./01-product.md)                            | You are deciding what to keep, cut or build on                          |
| [02 · Code map](./02-code-map.md)                          | You need to find where something lives or where to add it                |
| [03 · Ties to upstream](./03-upstream-ties.md)             | You are renaming, or shipping a build to anyone                         |
| [04 · Build, CI and release](./04-build-ci-release.md)     | You are setting up a machine, turning on Actions or publishing a build  |
| [05 · Staying in sync](./05-staying-in-sync.md)            | You are merging upstream or adding a database migration                 |

## What T3 Code is

A server that runs coding agents (Claude Code, Codex, OpenCode and others) on your own machine, plus
web, desktop and phone apps that control it. It has no model of its own: users bring their own
subscriptions. The code is MIT licensed. The name, logos and icons are not.

## The five things that matter most

1. **An unmodified fork offers to replace itself with upstream.** The release repository is hardcoded. A
   background service built from this repo downloads upstream's newer release and offers to install
   it. Fix this before anyone runs a fork build as a service.
   [Details](./03-upstream-ties.md#updates).
2. **A production build sends usage data to T3 Tools by default.** Turn it off or point it at your
   own server. [Details](./03-upstream-ties.md#data-sent-to-upstream).
3. **It shares its identity with the official app.** Same data folder, port, service name, app ID and
   link scheme. Running both on one machine will clash.
   [Details](./03-upstream-ties.md#identity-shared-with-the-official-app).
4. **Adding a database migration the normal way breaks the next upstream merge.** Upstream numbers
   migrations in one sequence and refuses to open a database whose history it does not recognise.
   [Details](./05-staying-in-sync.md#database-migrations).
5. **Upstream moves very fast.** 9,611 commits in the 30 days before these notes. Every file we edit
   is a likely merge conflict, so small, isolated changes are worth far more here than usual.
   [Details](./05-staying-in-sync.md).

## Suggested order of work

1. Decide the open questions below. The name comes first because most of the rest depends on it.
2. Add the `upstream` remote and agree how often to merge.
3. Put our identity in one small module (name, app ID, data folder, port, link scheme, release
   repository, URLs) and make the hardcoded places read from it. Do it in one go, early.
4. Cut the automatic ties: updates, telemetry, model list, feedback and triage.
5. Replace the name, logos and icons.
6. Get one local desktop build and one server build working under the new identity, next to an
   installed official app, before adding features.
7. Set up our own CI and release path. Leave mobile and T3 Connect until someone needs them.

To try UI ideas before any of this, the official desktop app can load a different web interface
through **View → Use Custom Frontend…** ([docs](../user/custom-frontends.md)).

## Open questions

- **What is it called?** It needs a new name, icon and domain. The trademark policy says a fork may not
  adopt "T3 Code" as its name or domain, so the `t3codefork` organisation and the `t3os` name deserve
  a second look before anything goes public.
- **Do we keep following upstream, or split off for good?** This decides how freely we can edit.
- **Should it run beside the official app?** If yes, step 3 is required before the first run.
- **Which apps do we ship?** Desktop and web are cheapest. Each phone app needs store accounts,
  signing and push setup, and there are two of them.
- **Do we need our own T3 Connect?** Local network, Tailscale and SSH access work without it.
- **Do we want any usage data?** If not, removing it is simpler than hosting it.
