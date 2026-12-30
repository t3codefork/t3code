# Machine

## System

| Part     | Value                                                     |
| -------- | --------------------------------------------------------- |
| OS       | Omarchy 4.6.3 (Arch Linux), kernel 7.3.10, x86_64         |
| Desktop  | Hyprland on Wayland                                       |
| Shell    | Bash                                                      |
| CPU      | AMD Ryzen 9 7900X3D, 24 threads                           |
| Memory   | 48 GB (46 GiB usable)                                     |
| Graphics | AMD Navi 31 (Radeon RX 7900 series), ROCm tools installed |
| Disk     | 930 GB, encrypted, about 6% used                          |

## Command line tools

| Purpose         | Installed                                                   |
| --------------- | ----------------------------------------------------------- |
| JavaScript      | Node 26.13.1, npm 12.2.3, pnpm 12.26.0                      |
| Python          | Python 3.14.10, uv 0.13.12                                  |
| Other languages | Ruby 3.4.13, .NET 10 runtime (no SDK)                       |
| C and C++       | GCC 16.2.1, Clang 23.1.5, CMake 4.5.1, Make 4.4.1           |
| Git             | Git 2.56.1, GitHub CLI 2.106.0 (signed in), lazygit         |
| Databases       | SQLite 3.54.1, `psql` 18.7                                  |
| Search and text | ripgrep, fd, fzf, jq, bat, eza                              |
| Media           | FFmpeg 9.1, ImageMagick 7.1.2                               |
| Shell scripts   | ShellCheck 0.11.0, gum                                      |
| Terminal        | tmux 3.8, Neovim 0.12.6, btop, starship, zoxide             |
| Version manager | mise (manages no tools yet)                                 |
| Browser control | `playwright-cli` 0.1.27 (no Playwright browsers downloaded) |
| Local models    | llama.cpp                                                   |
| Network         | Tailscale, SSH                                              |
| Desktop         | `omarchy` and `hyprctl`                                     |

`omarchy` is the system's own command center: `omarchy commands` lists everything. Useful for agents are
`omarchy agent look page <file or url>` and `omarchy agent look app -- <command>`, which take a screenshot
of something the agent built.

## Not available

| Missing                             | Effect                                                               |
| ----------------------------------- | -------------------------------------------------------------------- |
| Root through `sudo`                 | No system packages or services from an agent session                 |
| Docker                              | Installed, but the user is not in the `docker` group                 |
| Podman                              | Installed, but cannot create its user namespace without privileges   |
| `vp` (Vite+)                        | T3 Code's install, dev server, tests and checks do not run           |
| Bun, Deno, Go, Rust, Java           | Install them, for example with `mise`, before a task that needs them |
| Android SDK, Xcode                  | No emulator or simulator                                             |
| `yq`, GitLab and Azure CLIs         | Use `jq`, or Python with PyYAML                                      |
| AWS, Google Cloud, Vercel, Wrangler | No cloud deployments from here                                       |

## Get T3 Code running

1. Install [Vite+](https://viteplus.dev/guide/). It provides the Node version that the repo pins.
2. Run `vp i` in the repo.
3. Follow `docs/operations/00_development.md` in the `t3code` repo.
