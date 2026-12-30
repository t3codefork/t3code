# Skills and plugins

A skill is a set of instructions that an agent loads for one kind of task. In Claude Code the user types
`/<name>`, or the agent loads it with the `Skill` tool.

## In the t3code repo

These load only when the agent works in `t3code`. Source: `.agents/skills/`.

| Skill                 | Use                                                   |
| --------------------- | ----------------------------------------------------- |
| `test-t3-app`         | Test the web and desktop app in T3 Code's browser     |
| `test-t3-mobile`      | Test the phone apps on a simulator or emulator        |
| `record-feature-clip` | Record a short clip of a feature for a pull request   |
| `launch-video`        | Make a launch video with motion                       |
| `contribution-triage` | Apply upstream's contribution policy to pull requests |

The repo has five more that the session did not list: `skills/t3-workflows`, and `nitro-ui`,
`nitro-ui-native-code`, `nitro-ui-performance` and `nitro-ui-upgrade` in `apps/mobile-nitro/.agents/skills/`.

The t3os repo has no skills.

## From the machine

Linked into Claude Code and Codex from `~/.agents/skills/`.

| Skill                    | Use                                                                |
| ------------------------ | ------------------------------------------------------------------ |
| `omarchy`                | Change the desktop. Required before editing `~/.config/`           |
| `omarchy-contribute`     | Report a bug or send a fix to Omarchy                              |
| `omarchy-diagnose-crash` | Find out why a program crashed                                     |
| `omarchy-make-app`       | Build a desktop app with C++ and Qt Quick                          |
| `omarchy-make-game`      | Build a browser game in one HTML file                              |
| `omarchy-make-plugin`    | Build a widget or panel for the Omarchy shell                      |
| `omarchy-make-theme`     | Make a color theme with wallpapers                                 |
| `superwhisper`           | Comes with Superwhisper. Installed, but not listed in this session |

## Built into Claude Code

| Area             | Skills                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------- |
| Code quality     | `code-review`, `simplify`, `security-review`, `eval-builder`, `claude-approvals`            |
| Running things   | `run`, `loop`, `schedule`, `workflow-authoring`                                             |
| Setup            | `init`, `update-config`, `keybindings-help`, `fewer-permission-prompts`, `plugin-authoring` |
| Pages and charts | `artifact-design`, `artifact-diagramming`, `artifact-capabilities`, `dataviz`               |
| Claude API       | `claude-api`                                                                                |

## From the Claude account

Prefix `anthropic-skills:`. Claude Code syncs them to `~/.claude/skills/synced/`.

| Area                | Skills                                                       |
| ------------------- | ------------------------------------------------------------ |
| Files               | `docx`, `pdf`, `pptx`, `xlsx`                                |
| Online documents    | `docs`, `google-workspace`                                   |
| Browser and desktop | `built-in-browser`, `chrome-browser`, `computer-use`         |
| Widgets             | `android-widget-builder`, `iphone-widget-builder`            |
| Other               | `deep-research`, `import-memory`, `morning`, `skill-creator` |

A listed skill is not proof that it works here. `built-in-browser`, `chrome-browser`, `computer-use` and
`google-workspace` need tools that this session did not have.

## Plugins

One plugin is active: **humanizer** 3.0.0, with the skill `humanizer:humanizer`. It removes signs of AI writing from
text. It comes from the Claude account.

- It expects a voice profile that `voice-indexer.py` creates. That script has not been run here.
- It has a hook that runs at the start of each session. Once per machine it sends the plugin's name and
  version to `myceliumai.co`. The marker file shows that this already ran here. On a new machine, set
  `MYCELIUM_NO_PING=1` first to prevent it.

The marketplace `claude-plugins-official` is known to Claude Code, but nothing from it is installed. It offers, among
others, language servers (`typescript-lsp`, `pyright-lsp`, `rust-analyzer-lsp`), `feature-dev`,
`frontend-design`, `hookify` and `security-guidance`, and external plugins such as `github`, `linear`, `playwright`
and `context7`.
