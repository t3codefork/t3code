# 01 · Product

What T3 Code does, grouped so you can decide what a fork keeps. Each section links to upstream's guide.

## The basic model

- A **host** (also called an environment) is a machine running the T3 server. Agents, terminals, Git
  and all state live there.
- A **client** (web, desktop, phone) only displays and controls. The desktop app includes a server, so
  it can be both.
- One client can connect to many hosts, and hosts can link to each other so agents delegate work
  across machines.
- A **thread** is one conversation with an agent, optionally in its own Git worktree.

A project is not a sandbox. The server runs agents as the user who started it, and a fully paired
client can do anything that user can ([SECURITY.md](../../SECURITY.md)).

## Agents it can drive

Codex, Claude, Grok Build (internal ID `cursor`), OpenCode, GitHub Copilot, Antigravity, Kiro, Pi, Muse
Code, fx, and any agent in the ACP Registry. Users can add several accounts per provider. A free fake
provider, Replay (dev), exists for development. See [install](../user/install.md#providers).

T3 Code says it does not support local models directly, though custom endpoints work through provider
settings ([FAQ](../user/faq.md)).

## Features by area

| Area                 | What is there                                                                                                                                            | Guide                                                                                                    |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Threads              | Worktrees, groups, settle, snooze, pin, side chats, background start, one prompt to several models                                                         | [Threads](../user/thread-sidebar.md)                                                                     |
| Permissions          | Four modes from asking every time to full access. A subagent can never exceed its parent                                                                   | [Modes](../user/permission-modes.md)                                                                     |
| Code review          | Diffs, file editor, checkpoints to roll back a turn, pull request and issue views, PR watching                                                             | [Diffs](../user/diffs.md), [Source control](../user/source-control.md)                                   |
| Code hosts           | GitHub, GitLab, Bitbucket (Cloud and Data Center), Azure DevOps, Forgejo, GitCafe, Cursor Origin, TanStack Source (behind a flag). Issues also from Jira and Linear | [Source control](../user/source-control.md)                                                      |
| Tools for agents     | Built-in browser, iOS and Android device control, terminal, HTML replies, private secret cards                                                             | [Browser](../user/browser.md), [Devices](../user/devices.md)                                             |
| Delegation           | Subagents on any provider, worktree or linked machine                                                                                                      | [Subagents](../user/subagents.md)                                                                        |
| Automation           | Scheduled tasks, webhooks, and durable TypeScript workflows (a Labs feature, stored in `~/.t3/workflows`)                                                  | [Workflows](../user/workflows.md)                                                                        |
| Outside control      | Other agents can drive T3 Code over MCP. Scripts can use `t3 thread` and `t3 workflow`                                                                     | [Outside agents](../user/outside-agents.md), [CLI](../user/cli.md)                                       |
| Remote access        | T3 Connect, local network, Tailscale, SSH, guest links to share one thread                                                                                 | [Remote access](../user/remote-access.md)                                                                |
| Customising          | Themes, keybindings, per-project settings, `t3.json`, custom web frontends in the desktop app                                                              | [Appearance](../user/appearance.md), [`t3.json`](../user/t3-json.md)                                     |
| Company use          | Managed policy from files, macOS profiles or Windows registry, with locks and limits                                                                       | [Managed policy](../user/managed-policy.md)                                                              |
| Voice                | Speech input and output, on device or on the host                                                                                                         | [Voice](../user/voice-input.md)                                                                          |

## Ways to customise without changing the core

Cheapest first. Work done at the top of this list survives upstream merges best.

1. **Settings, themes and `t3.json`.** No code.
2. **Managed policy.** Sets and locks settings on a machine, including turning updates and telemetry
   off. Useful as a stopgap while the hardcoded values are still in place.
3. **Workflows, MCP servers and skills.** Add behaviour from outside the app.
4. **A custom frontend.** Our own web interface against an unmodified server.
5. **A new provider or code host.** Both have a defined place to plug in
   ([code map](./02-code-map.md#where-to-add-things)).
6. **Editing the core.** Orchestration, chat view and composer change upstream every few hours, so
   edits there cost the most.

## Candidates to drop

Judgement calls based on size and upkeep, not on usage data, which we don't have.

- **One of the two phone apps.** `apps/mobile` (Expo) and `apps/mobile-nitro` (a newer native trial)
  together are about 500,000 lines, and upstream rules require each feature in both.
- **T3 Connect.** Needs six outside services to host. Off by default in a fresh clone.
- **The marketing site, docs site and status page.** All carry upstream's brand.
- **Translations.** English plus ten languages, and the most conflict-prone files in the repo. Staying English
  only is much cheaper, but removing the machinery touches every UI file. Leaving the files alone and
  not translating our own additions is the middle path, though upstream's `i18n:check` would then fail.

Deleting a folder has its own price: each upstream change inside it becomes a conflict on every merge.
Not building or shipping it is usually better than deleting it.
