# T3 Code tools

T3 Code gives every agent that it runs an MCP server called `t3-code`. In Claude Code the full tool name is
`mcp__t3-code__<name>`. The source is `apps/server/src/mcp/toolkits` in the `t3code` repo. An agent that runs
outside T3 Code gets only a part of these tools.

## Threads

| Tools                                                                              | Use                                                                         |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `t3_thread_list`, `t3_thread_search`, `t3_thread_read`                             | Find and read threads                                                       |
| `t3_thread_launch`, `create_threads`                                               | Start new top-level threads. Only when the user asks                        |
| `t3_thread_send`, `t3_thread_send_attachments`, `t3_queue`                         | Send messages and files, manage queued messages                             |
| `t3_thread_wait`, `t3_thread_interrupt`                                            | Wait for a run or stop it                                                   |
| `t3_thread_update`, `t3_thread_configure`, `t3_thread_organize`, `t3_thread_group` | Rename, change settings, pin, snooze, settle, archive, group                |
| `t3_thread_handoff`                                                                | Move this thread, with its code, to another machine                         |
| `t3_thread_transfer`                                                               | Copy the context into a new thread, or merge it back                        |
| `t3_pending_request`                                                               | Read and answer questions that wait in a thread. Cannot approve permissions |
| `t3_attachment_prepare_upload`, `t3_attachment_discard`                            | Prepare or drop an upload                                                   |

## Delegation

| Tools                        | Use                                                                    |
| ---------------------------- | ---------------------------------------------------------------------- |
| `orchestrator_capabilities`  | List providers and models. Call it once before the first delegation    |
| `delegate_task`              | Start a child agent, also with another provider or in its own worktree |
| `task_status`, `task_cancel` | Read or stop a child task                                              |
| `t3_submit_output`           | Hand in a structured result                                            |
| `t3_workflow_stop`           | Stop a running Claude workflow                                         |
| `t3_background_wait`         | Keep the thread marked as working while a background command runs      |

## Projects, worktrees and machines

| Tools                                                                                                                   | Use                                                   |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| `t3_project_list`, `t3_project_read`, `t3_project_create`, `t3_project_clone`, `t3_project_update`, `t3_project_delete` | Manage projects                                       |
| `t3_worktree_status`, `t3_worktree_list`, `t3_worktree_handoff`                                                         | Look at worktrees, or move this thread into a new one |
| `t3_environment_read`, `t3_environment_preferences_update`                                                              | This server's settings and load                       |
| `t3_environment_links`, `t3_environment_link`, `t3_environment_unlink`                                                  | The user's other machines                             |
| `t3_mcp_servers_read`, `t3_mcp_server_update`                                                                           | MCP servers that T3 Code gives to its agents          |

## Pull requests, checks and issues

| Tools                                                                                                                 | Use                                                    |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `pull_request_list`, `pull_request_read`, `pull_request_create`, `pull_request_update`                                | Find, open and edit pull requests                      |
| `pull_request_review`, `pull_request_respond`, `pull_request_merge`                                                   | Review, answer and merge                               |
| `watch_pull_request`, `unwatch_pull_request`                                                                          | Be woken up when something changes, instead of polling |
| `link_pull_request`, `link_pull_requests`, `unlink_pull_request`, `unlink_pull_requests`, `list_thread_pull_requests` | Show pull requests next to the thread                  |
| `write_pull_request_guides`, `read_pull_request_guide`                                                                | Guided tours of a pull request                         |
| `ci_logs`, `ci_rerun`                                                                                                 | Read failing checks and run them again                 |
| `list_issues`, `read_issue`, `create_issue`, `comment_on_issue`, `set_issue_state`                                    | Work with issues                                       |
| `link_issue`, `unlink_issue`, `list_thread_issues`                                                                    | Show issues next to the thread                         |

Open a pull request only when the user asks for one.

## Browser

The browser is shared with the user, who sees what the agent does. Use it only when the user asks for browser
work.

| Tools                                                                                       | Use                                         |
| ------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `preview_status`, `preview_open`, `preview_navigate`, `t3_preview_list`, `t3_preview_close` | Open, move and close tabs                   |
| `preview_snapshot`, `preview_wait_for`                                                      | Read the page and wait for something        |
| `preview_act`, `preview_dialog`, `preview_evaluate`                                         | Click, type, answer dialogs, run JavaScript |
| `preview_resize`, `preview_set_appearance`                                                  | Change the size, switch light and dark      |
| `preview_recording_start`, `preview_recording_stop`                                         | Record a video                              |

## Devices

`device_list`, `device_open`, `device_screenshot` and `device_close` control iOS Simulators and Android
Emulators. This machine has neither.

## Talking to the user

| Tools                           | Use                                                              |
| ------------------------------- | ---------------------------------------------------------------- |
| `send_to_user`                  | Show a message in full before the turn ends                      |
| `html_preview`, `html_render`   | Check an HTML page or chart, then show it in the thread          |
| `request_secret`                | Ask for a password or token in a private card, never in the chat |
| `t3_theme_read`, `t3_theme_set` | Read and change the look of T3 Code                              |
| `t3_feedback`                   | Send feedback to the T3 Code team. Only when the user asks       |

## Schedules

`schedule_task`, `list_scheduled_tasks`, `run_scheduled_task_now` and `delete_scheduled_task` run prompts at set
times or from a webhook. None is set up.
