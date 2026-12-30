# Harness tools

Tools that Claude Code itself provides. "Late" means that the agent loads the tool with `ToolSearch` first.

## Files and shell

| Tool            | Use                                                                         | Late |
| --------------- | --------------------------------------------------------------------------- | ---- |
| `Bash`          | Run commands, also in the background. Ten minutes at most in the foreground |      |
| `Read`          | Read text, images, PDFs and notebooks                                       |      |
| `Edit`, `Write` | Change or create files                                                      |      |
| `NotebookEdit`  | Change Jupyter notebooks                                                    | yes  |
| `Monitor`       | Get a message for each line that a long-running command prints              | yes  |
| `TaskStop`      | Stop a background task                                                      | yes  |

There are no separate search tools. Agents use `rg`, `grep` and `fd` in the shell.

## Agents and planning

| Tool                            | Use                                                                | Late          |
| ------------------------------- | ------------------------------------------------------------------ | ------------- |
| `Agent`                         | Start a subagent                                                   |               |
| `ListAgents`, `SendMessage`     | Find running agents and write to them                              | `SendMessage` |
| `Workflow`                      | Run a script that coordinates many agents. Only when the user asks |               |
| `Skill`                         | Load a skill                                                       |               |
| `ToolSearch`                    | Load late tools                                                    |               |
| `AskUserQuestion`               | Ask the user to choose                                             |               |
| `EnterPlanMode`, `ExitPlanMode` | Plan before changing anything                                      | yes           |
| `EnterWorktree`, `ExitWorktree` | Work in a separate Git worktree                                    | yes           |
| `ReportFindings`                | Return code review findings as a list                              |               |

## Time, web and cloud

| Tool                                                                    | Use                                                          | Late |
| ----------------------------------------------------------------------- | ------------------------------------------------------------ | ---- |
| `CronCreate`, `CronList`, `CronDelete`                                  | Scheduled prompts in this session                            | yes  |
| `ScheduleWakeup`                                                        | Continue a `/loop` later                                     |      |
| `PushNotification`                                                      | Notify the user on the desktop or phone                      | yes  |
| `RemoteTrigger`                                                         | Scheduled tasks in the Claude cloud                          | yes  |
| `WebSearch`                                                             | Search the web                                               | yes  |
| `SendToProject`, `SendToProjectContext`                                 | Send work to a Claude Project. Only after `/send-to-project` | yes  |
| `SavePlugin`                                                            | Save a plugin to the user's Claude account                   | yes  |
| `ListMcpResourcesTool`, `ReadMcpResourceTool`, `ReadMcpResourceDirTool` | Read documents that MCP servers offer                        | yes  |

The main agent has no tool to open a web page. It uses the `web-fetch` subagent, or `curl`.

## Subagent types

| Type                        | Use                                                           |
| --------------------------- | ------------------------------------------------------------- |
| `fork`                      | A copy of the current agent with the whole conversation       |
| `general-purpose`, `claude` | Any task, all tools                                           |
| `Explore`                   | Search a codebase. Cannot edit                                |
| `Plan`                      | Design an implementation. Cannot edit                         |
| `web-fetch`                 | Read public web pages                                         |
| `claude-code-guide`         | Questions about Claude Code, the Agent SDK and the Claude API |
| `statusline-setup`          | Set up the Claude Code status line                            |

## Memory

Claude Code keeps notes for each project in `~/.claude/projects/<project>/memory/`, with `MEMORY.md` as the
index. They stay on this machine and are not part of the repo.
