# 02 · Code map

How the system fits together, where things are, and where to add your own. For the reasoning behind the
design read upstream's [architecture](../internals/01_architecture.md) page and
[glossary](../internals/00_glossary.md) first.

## How a message travels

1. A client sends a command over an authenticated WebSocket.
2. The orchestrator turns it into events. It has no side effects.
3. One SQLite transaction stores the events, the updated read tables (projections), a receipt and any
   follow-up work (the outbox).
4. After the commit, a worker does the follow-up: start the agent, run Git, and so on.
5. The provider adapter translates the agent's own protocol into T3 events, which go back through the
   same path and out to every connected client.

Projections are the source of truth. The event log is trimmed, so don't rely on replaying it.
Checkpoints are hidden Git refs. Clients check what a provider can do (capabilities) and never its name.

## Layout

Line counts include tests and are rounded.

| Path                                                                       |   Lines | What it is                                                         |
| -------------------------------------------------------------------------- | ------: | ------------------------------------------------------------------ |
| `apps/server`                                                              | 894,000 | The server and the `t3` command                                    |
| `apps/web`                                                                 | 583,000 | React app, also what the desktop app shows                         |
| `apps/mobile`                                                              | 299,000 | Expo phone app                                                     |
| `packages/client-runtime`                                                  | 236,000 | Connection and state shared by all clients, no React               |
| `apps/mobile-nitro`                                                        | 204,000 | Newer native phone app                                             |
| `apps/desktop`                                                             |  93,000 | Electron shell                                                     |
| `packages/shared`                                                          |  82,000 | Helpers used by server and clients                                 |
| `packages/contracts`                                                       |  43,000 | Schemas for everything sent between server and clients             |
| `infra/relay`                                                              |  33,000 | T3 Connect's cloud side                                            |
| `packages/provider-*`, `packages/effect-*`                                 |         | Agent integrations and protocol clients                            |
| `packages/source-control-*`, `issue-tracker-*`, `secret-provider-*`        |         | Code hosts, issue trackers and secret stores                       |
| `native/`                                                                  |         | Rust and Swift helpers                                             |
| `apps/marketing`, `apps/docs`, `infra/status`                              |         | Upstream's public sites                                            |
| `.repos/`                                                                  |         | 29,504 vendored reference files. Never edit or import them         |

## Files to know

| File                                                | Why                                                            |
| --------------------------------------------------- | -------------------------------------------------------------- |
| `apps/server/src/bin.ts`                            | Server entry, then `binMain.ts` and `binCli.ts`                |
| `apps/server/src/server.ts`                         | Wires all services together                                    |
| `apps/server/src/ws.ts`                             | Every RPC handler (5,400 lines)                                |
| `apps/server/src/http.ts`                           | HTTP routes                                                    |
| `apps/server/src/config.ts`                         | Port, folders and environment                                  |
| `apps/server/src/orchestration-v2/Orchestrator.ts`  | The core, and the busiest source file in the repo              |
| `apps/server/src/orchestration-v2/ProjectionStore.ts` | Read tables                                                  |
| `apps/server/src/persistence/Migrations.ts`         | Database migrations                                            |
| `apps/server/src/auth/RpcAuthorization.ts`          | Which permission each RPC needs                                |
| `packages/contracts/src/rpc.ts`                     | The RPC list                                                   |
| `packages/contracts/src/orchestrationV2.ts`         | Thread, run and event schemas                                  |
| `packages/contracts/src/settings.ts`                | Every setting and its default                                  |
| `apps/web/src/components/ChatView.tsx`              | Main chat screen                                               |

The server is written with Effect 4. Someone new to it should start with
[Effect services](../internals/02_effect-services.md) and the vendored `.repos/effect/LLMS.md`.

## Where to add things

**A provider.** Follow [adding a provider](../internals/adding-a-provider.md) and copy
`packages/provider-pi`. Export a driver from its `server` entry and a client definition (label, icon,
settings) from `client.ts`. Register the driver in `apps/server/src/provider/builtInDrivers.ts` and the
client in `packages/client-runtime/src/providerClients.ts`. A provider also touches managed policy, saved
secrets and usage, so search for `provider-pi` to find every place. If the agent already speaks ACP, no
code may be needed: users can add it through the ACP Registry.

**A code host.** Make a `packages/source-control-*` package. Register its definition in
`packages/source-control-definitions/src` and its driver under `apps/server/src/sourceControl`. Order
matters there, because several hosts accept the same URL shapes.

**A tool agents can call.** Add it under `apps/server/src/mcp/toolkits` and declare its access level in
`McpToolAccess.ts`. Tool descriptions are prompts, so run the matching evals after changing one.

**An RPC.** Schema in `packages/contracts`, handler in `ws.ts`, permission in `RpcAuthorization.ts`,
client call through `createEnvironmentRpcCommand`.

**A setting.** `packages/contracts/src/settings.ts`, then a page under
`apps/web/src/routes/_chat.settings.*` and the matching screens in both phone apps.

**A screen.** `apps/web/src/routes`. Put logic that isn't rendering in `packages/client-runtime`.

## Rules that come with the code

[AGENTS.md](../../AGENTS.md) sets these and CI enforces many of them. Decide which we keep, because agents
working in this repo will follow them until the file says otherwise.

- User-visible changes ship on web, desktop and both phone apps together.
- UI text is translated into every supported language.
- About 40 custom lint rules live in `oxlint-plugin-t3code/rules`.
- Tests are kept only for realistic, serious regressions.
- Unused code and dependencies fail CI (knip).

`AGENTS.md` is the most effective single file to edit for the fork, since it steers every agent we use.
