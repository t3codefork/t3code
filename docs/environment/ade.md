# Development environment

T3 Code is the agentic development environment (ADE) here. It starts the agent, shows its work, and gives it
extra tools. Claude Code is the harness inside it.

```text
T3 Code (desktop app and server)
└── Claude Code (through the Claude Agent SDK)
    ├── its own tools and subagents
    ├── skills and plugins
    └── MCP servers: t3-code, claude-artifacts, claude-code-remote, connectors
```

## This session

| Setting     | Value                              |
| ----------- | ---------------------------------- |
| T3 Code     | 0.1.19 nightly, desktop app        |
| Harness     | Claude Code 2.1.358                |
| Model       | Claude Opus 5.6                    |
| Permissions | Full access, no prompts            |
| Projects    | `t3code` and `t3os`                |
| Schedules   | None, in T3 Code or in Claude Code |

## Agent providers in T3 Code

| Provider                                                      | State                                                                               |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Claude                                                        | Ready. Opus 5.6 and 5.5, Sonnet 5.6 and 5.5, Fable 5.2, Haiku 5.5, and older models |
| Codex                                                         | Ready. `gpt-6-luna` and one more model                                              |
| Antigravity                                                   | Ready, but lists no models                                                          |
| Grok Build, OpenCode, GitHub Copilot, fx, Kiro, Muse Code, Pi | Turned off in T3 Code                                                               |

"Ready" means T3 Code reports that it can start a child task there. No child task was started to test it.

## Command line agents

| Command  | Agent       | Version        |
| -------- | ----------- | -------------- |
| `claude` | Claude Code | 2.1.358        |
| `codex`  | Codex       | 0.180.0        |
| `agy`    | Antigravity | 1.6.6          |
| `pi`     | Pi          | 1.11.0         |
| `t3`     | T3 Code     | 0.1.19 nightly |
| `herdr`  | Herdr       | 0.9.5          |

`t3 --help` shows how to drive the running app from a shell, for example `t3 thread start` and
`t3 thread list`.

## Other apps for agent work

Installed next to T3 Code. None was opened for these notes.

- **Capy** and **Herdr**: other places to run coding agents.
- **Paper**: a design app.
- **Superwhisper**: dictation. It also installs a skill.
- **Zen**: the installed web browser.

## Where configuration lives

| Path                                                               | Content                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `~/.agents/AGENTS.md`                                              | Personal instructions for every agent. Holds only a comment so far |
| `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.config/AGENTS.md` | Links to the file above                                            |
| `~/.agents/skills/`                                                | Shared skills, linked from Omarchy and Superwhisper                |
| `~/.claude/settings.json`                                          | Claude Code settings. Sets only the theme                          |
| `~/.claude/projects/`                                              | Session history and per-project memory                             |
| `~/.codex/config.toml`                                             | Codex settings                                                     |
| `~/.t3/userdata/`                                                  | T3 Code's live data. **Read only for agents**                      |
| `AGENTS.md` in each repo                                           | Project rules. `CLAUDE.md` imports it                              |
| `.agents/skills/` in `t3code`                                      | Project skills                                                     |
| `t3.json` in `t3code`                                              | The Dev and Setup Worktree buttons in T3 Code                      |

No MCP servers are configured in Claude Code's own config or in T3 Code's settings. The ones an agent sees come
from T3 Code itself and from the Claude account.
