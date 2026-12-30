# Agent environment

What a coding agent finds when it works on this project: the machine, the harness, its tools, MCP
servers, skills, plugins and the apps around it.

Recorded on 30 December 2026 by Claude Opus 5.6 running in T3 Code. It is a snapshot of one session on
one machine. Versions and tool lists change often, so check anything you depend on.

The same folder is in the `t3code` and `t3os` forks. Edit both copies together.

| Page                                          | What it covers                                                 |
| --------------------------------------------- | -------------------------------------------------------------- |
| [Machine](./machine.md)                       | Hardware, system, command line tools, what is missing          |
| [Development environment](./ade.md)           | T3 Code, agent providers, other agent apps, where config lives |
| [Harness tools](./harness-tools.md)           | Claude Code's own tools and subagents                          |
| [T3 Code tools](./t3-code-tools.md)           | The `t3-code` MCP server                                       |
| [Connectors](./connectors.md)                 | The other MCP servers                                          |
| [Skills and plugins](./skills-and-plugins.md) | Every skill, the plugin, the marketplace                       |

## What to know first

- **The agent has no root.** Its processes run with "no new privileges", so `sudo` fails even with the
  right password. Docker and Podman fail too. Anything that needs them is a job for the user's own
  terminal.
- **T3 Code cannot be built or checked here yet.** Vite+ (`vp`) is not installed, the dependencies are not
  installed, and Node is 26.13.1 while the repo pins 26.15.1.
- **t3os can be checked here.** Python, PyYAML and ShellCheck are present, and its unit tests pass.
- **No phone testing.** iOS Simulators need a Mac, and the Android SDK is not installed.
- **Most tools load late.** Many are listed by name only. The agent must fetch the description with
  `ToolSearch` before the first call.
- **The agent works without permission prompts.** This session ran with full access, so the rules in
  `AGENTS.md` are the main guard.

## How this was checked

- **Used in this session:** the shell, `ToolSearch`, MCP resource listing, and the read-only T3 Code calls
  for providers, projects, devices, linked machines, MCP servers, scheduled tasks and browser state.
- **Read from disk:** versions, config file names, skill folders, plugin files, T3 Code's source.
- **Listed but not called:** everything else, including Notion, Whimsical, Claude Docs and artifacts.
  Those pages describe what the tools say they do.

## Left out on purpose

Both repositories are public. These pages contain no account names, email addresses, machine names, network
addresses, open ports, IDs, workspace names or secrets. Keep it that way when you update them.
