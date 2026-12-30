# 04 · Build, CI and release

## Set up a machine

Needs Node 26.15.1 and Vite+ (`vp`), which manages pnpm. The full version is upstream's
[development runbook](../operations/00_development.md).

```sh
curl -fsSL https://vite.plus | bash
vp i
vp run dev
```

Open the pairing link it prints and choose the **Replay (dev)** provider to test without spending anything.
Development uses base port 13773 and doesn't send usage data.

In a plain clone, read the runbook's section on data folders first. Never point a dev server at
`~/.t3/userdata` if you also use the official app.

| Task                     | Command                                                                     |
| ------------------------ | --------------------------------------------------------------------------- |
| Test some files          | `vp test run <files>`                                                       |
| Check some paths         | `vp run check <paths>` (with no paths it needs about 12 GB of memory)       |
| Check before pushing     | `vp run check:changed`                                                      |
| Desktop app in dev       | `vp run dev:desktop`                                                        |
| Build server and desktop | `vp run build:desktop`, then `node apps/server/dist/bin.mjs`                |
| Linux AppImage           | `vp run dist:desktop:linux`                                                 |
| macOS or Windows package | `vp run dist:desktop:dmg`, `vp run dist:desktop:win`                        |

Packaging also needs Rust, and on Linux libsecret and ImageMagick.

The checkout is heavy: 41,825 tracked files, 29,504 of them vendored references in `.repos/`, and 1.3 GB of
Git history. A sparse checkout that skips `.repos/` helps, and upstream's docs allow for it.

## GitHub Actions

GitHub lists no workflows and no runs for our repository (checked 30 December 2026). Forks normally need
someone to enable workflows on the Actions tab. Don't switch on all 32. As they are:

- **Most release and deploy workflows do nothing in a fork.** They check for `pingdotgg/t3code`. This covers
  `release.yml`, both deploy workflows, the production phone builds, AUR publishing and speech signing.
- **Most others would run.** Many of them, including `ci.yml`, ask for `blacksmith-*` runners. Those belong to a
  third-party service, so without an account the jobs wait and never start **(inferred)**.
- **Some are upstream's community rules.** `pr-vouch`, `issue-vouch`, `pr-limits`, `pr-size` and
  `stale-needs-more-info` would label, limit or close contributions to our repo by upstream's policy.
  `pr-limits` and `stale-needs-more-info` also run daily.
- **`relay-preview-cleanup` runs daily** and expects Cloudflare, PlanetScale, Axiom and Clerk secrets.

**Suggestion:** disable every workflow, then add one small workflow of our own in a new file. Run
`vp run check:changed` and the affected tests on standard GitHub runners. A new file never conflicts with
upstream.

Upstream's shared task cache is also limited to its own repo name (`.github/actions/setup-ci-deps/action.yml:173`),
so our CI runs without it.

## How upstream releases

The [release runbook](../operations/03_release.md) has the full process. In short, a scheduled job looks every 30
minutes and publishes a nightly if at least six hours have passed. A stable release promotes the newest nightly.
Desktop and command-line builds go to GitHub Releases, then `t3` to npm, then the web app to Vercel.

The complete pipeline uses about 45 secrets and 27 variables. A first release needs far fewer:

| To ship                                | Needed                                                                              |
| -------------------------------------- | ----------------------------------------------------------------------------------- |
| Linux AppImage and command-line builds | A GitHub release                                                                    |
| macOS app                              | Apple Developer account, signing certificate and notarisation key                   |
| Windows app without warnings           | Code signing (upstream uses Azure Trusted Signing)                                  |
| Desktop auto-update                    | A build made in our own Actions, or `T3CODE_DESKTOP_UPDATE_REPOSITORY` set to our repo |
| Server auto-update                     | Our own release repository in `cliRelease.ts`, with matching archive names and `SHA256SUMS` |
| Hosted web app                         | A domain and hosting. The server also serves the web app itself, so this is optional |
| Phone apps                             | Apple and Google store accounts, Expo, our own app IDs and push keys                |

There is no command-line build for Intel Macs, even upstream.

**Version numbers matter.** The code reads the update channel from the version: `x.y.z` is stable and
`x.y.z-nightly.YYYYMMDD.N` is nightly. Any other suffix counts as stable. Never publish our build under a
version number upstream has also used, because runtime folders and downloads are named by version alone.
