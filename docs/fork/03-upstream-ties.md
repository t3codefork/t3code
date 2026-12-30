# 03 · Ties to upstream

Everything found that points at T3 Tools' services or shares the official app's identity. Counts exclude
tests, docs and translations.

| Text                     | Files | Lines |
| ------------------------ | ----: | ----: |
| `pingdotgg`              |    69 |   120 |
| `t3.codes`               |    80 |   164 |
| `com.t3tools`            |    94 |   166 |
| `t3.tools`               |     7 |    13 |

The name "T3 Code" is in 984 files. `@t3tools/` package names are in 5,880.

**Don't rename the `@t3tools/*` packages or the `T3CODE_*` variables.** Users rarely see them, and
renaming would make nearly every upstream merge conflict. A technical identifier isn't necessarily exempt
from the trademark policy, so ask upstream if that matters to you.

## Updates

The most urgent item. There is one constant, `CLI_RELEASE_REPOSITORY = "pingdotgg/t3code"`
(`packages/shared/src/cliRelease.ts:6`), and these all follow it:

| What                                                                 | Where                                           | Effect on an unmodified fork                                            |
| -------------------------------------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------- |
| Background service checks for a newer release every hour             | `apps/server/src/cloud/selfUpdate.ts`           | Downloads upstream's build and offers it. Installing needs a click      |
| `t3 update`                                                          | `apps/server/src/cli/update.ts`                 | Replaces the fork with upstream                                         |
| `t3 service install` fetches a build matching its own version        | `apps/server/src/cloud/pinnedRuntime.ts`        | Same version as upstream: installs upstream's build. Otherwise fails **(inferred)** |
| Desktop app installs a server on an SSH machine                      | `packages/ssh/src/tunnel.ts`                    | Same as above **(inferred)**                                            |

The hourly download only happens when the server runs under the service launcher, is marked always on, is
not a dev or preview build, and policy allows updates.

More hardcoded copies: `scripts/install.sh:20`, `scripts/install.ps1:19`, `scripts/npm-launcher/t3.mjs`,
`apps/server/src/cli/install.ts:64`, `apps/server/src/cloud/npmRelease.ts:67` (the npm package `t3`),
`apps/web/src/components/InstallT3Commands.tsx`, `apps/web/src/components/desktopUpdate.logic.ts:15` and
`apps/desktop/src/app/DesktopStartupRecovery.ts:25`.

Desktop builds are safer. Without `T3CODE_DESKTOP_UPDATE_REPOSITORY` or `GITHUB_REPOSITORY` set at build
time, they contain no update address at all (`scripts/build-desktop-artifact.ts:2913`). GitHub Actions sets the
second one itself, so desktop builds made in our own Actions look for updates in our repo.

**Until it is fixed:** use [managed policy](../user/managed-policy.md) to set
`limits.updates.mode` to `off`, or point `limits.updates.feedUrl` at
our own mirror. `T3CODE_RELEASE_BASE_URL` changes the download address only, not the check for the newest
version, so it isn't enough alone.

## Data sent to upstream

| What                | Goes to                                                | Default                                        | How to stop it                                                     |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------ |
| Usage data          | `https://ingest.t3.codes` (`AnalyticsService.ts:118`)  | On at "minimal" in production, off in dev and CI | Change `DEFAULT_TELEMETRY_TIER` (`packages/contracts/src/settings.ts:438`) and the address |
| Agent feedback      | The same server                                        | When someone sends it                          | Remove or redirect `apps/server/src/feedback`                      |
| `t3 triage`         | Tells an agent to file issues in upstream's repo       | When someone runs it                           | Edit `apps/server/src/triage` and `.github/triage/PLAYBOOK.md`     |

On one machine, `DO_NOT_TRACK=1`, `T3CODE_TELEMETRY_ENABLED=false` or policy `telemetry: false` turn usage
data off. `T3CODE_TELEMETRY_HOST` redirects it. Our users would also be reported to a company they never
agreed to share data with, so change the default before giving a build to anyone else.
[What is collected](../user/telemetry.md).

## Content fetched from upstream

- **Model list.** The server refetches `model-manifest.json` from upstream's `main` branch hourly
  (`apps/server/src/provider/ModelManifest.ts:27`). Upstream can therefore change which models our users
  see. That is handy while we follow upstream, but it should be a choice. The bundled copy wins only if its
  `updatedAt` is newer.
- **Speech engine.** Downloaded from `pingdotgg/audio.cpp` releases (`packages/audio-cpp/src/runtime.ts:28`,
  `apps/server/src/speech/LocalSpeechSynthesis.ts`).
- **Forked libraries.** Upstream's own versions of a few packages ship as archives in `apps/mobile/deps` and
  `apps/web/deps`. They are in the repo, so builds don't depend on upstream for them.

## T3 Connect and the hosted app

A fresh clone has T3 Connect off, because it needs a relay address and Clerk sign-in keys. `.env.example`
contains **upstream's production values**. Copying it to `.env` connects our build to their service. Leave it
alone unless that is what you want.

Addresses to change: `packages/shared/src/connectAuth.ts:10` (or set `T3CODE_HOSTED_APP_URL`),
`apps/server/src/cloud/publicConfig.ts:105`, `packages/shared/src/providerAuthReturnUrl.ts:10`,
`apps/mobile-nitro/src/cloud/config.ts:4` (hardcoded, no setting), `apps/mobile/app.config.ts:80`.

Hosting our own needs Cloudflare (Workers, queues, tunnels and two DNS zones), PlanetScale Postgres, Clerk,
Axiom, AWS KMS, and Apple and Google push credentials. See [setup](../operations/02_connect-setup.md).
`infra/state-key/alchemy.run.ts:11` names upstream's repo, and the emails in
`infra/relay/src/accounts/AccountEmails.ts` carry their brand.

## Identity shared with the official app

An unmodified fork and the official app use the same values for all of these:

| Thing                        | Value                                                                              | Defined in                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Data folder                  | `~/.t3`, database `userdata/statev2.sqlite`                                        | Many places, including `DesktopStatePaths.ts`, `packages/ssh/src/tunnel.ts`, `dev-runner.ts`   |
| Port                         | 3773                                                                               | `apps/server/src/config.ts:30`, `DesktopApp.ts:54`, `packages/ssh/src/tunnel.ts:65`            |
| Service                      | `t3code.service`, `com.t3tools.t3code.service`                                     | `apps/server/src/cloud/bootService.ts:70`                                                      |
| Desktop app ID               | `com.t3tools.t3code`                                                               | `scripts/build-desktop-artifact.ts:71`, `DesktopEnvironment.ts`, `electron-launcher.mjs`       |
| Desktop profile folder       | `t3code-v2`                                                                        | `apps/desktop/src/app/DesktopUserData.ts:48`                                                   |
| Link schemes                 | `t3code`, `t3code-dev`, `t3code-preview`, `t3nitro`, `t3-thread`                   | `ElectronProtocol.ts:19`, `apps/server/src/httpCors.ts`, `apps/mobile/app.config.ts`           |
| Command and npm package      | `t3`                                                                               | `apps/server/package.json`                                                                    |
| Policy locations             | `/etc/t3code`, a macOS profile, the Windows registry                               | `packages/shared/src/managedPolicyFile.ts:270`                                                 |
| Phone app IDs                | `com.t3tools.t3code` (plus `.dev`, `.preview`), `com.t3tools.nitrotrial`           | `apps/mobile/app.config.ts`, the Nitro Xcode and Gradle projects                              |
| Apple team                   | `ARK85ZXQ4Z`                                                                       | `apps/web/public/.well-known/apple-app-site-association.json`                                  |

Changing the link scheme also means updating the server's allowed origins in `httpCors.ts`, or the desktop
window can't reach its own server **(inferred)**.

Opening the official app's database with a fork build is risky even without schema changes. A newer fork
build migrates it, and an older official app then refuses to start. **Give the fork its own data folder
before its first run**, and copy data across if you want the history. Until the default is changed,
`T3CODE_HOME` or `--base-dir` moves the server's folder. Neither one separates the app ID, service name or
link scheme.

## Name, logos and legal text

- **App name:** `apps/web/src/branding.ts:22`, `apps/web/vite.config.ts:398`,
  `apps/desktop/src/app/DesktopEnvironment.ts:92`, `resolveDesktopProductName` in
  `scripts/build-desktop-artifact.ts`, `productName` in `apps/desktop/package.json`, and
  `apps/mobile/app.config.ts`. Most other text spells out "T3 Code" instead of using these.
- **Text in the interface:** roughly 210 lines in web, 100 in desktop, 160 across the phone apps and 385 in
  the server. Changing an English sentence changes its translation key, so all languages need regenerating.
- **Icons:** `assets/dev`, `assets/nightly` and `assets/prod`, listed in `scripts/lib/brand-assets.ts`.
  `vp run icons:export` generates the images from the `app-icon.icon` projects and needs Apple's Icon Composer,
  so on Linux replace the exported images directly under the same names. The dmg backgrounds in
  `apps/desktop/resources/dmg` also contain the wordmark.
- **Wordmark:** `T3Wordmark.tsx` in `apps/web/src/components` and `apps/mobile/src/components`, plus
  `HybridNavigationBarItems.swift` in the Nitro app's `T3UIKit` module.
- **Links to terms, privacy, support and docs:** `apps/web/src/legalLinks.ts`, `apps/web/src/lib/bootError.ts`,
  `legal-document-url.ts` in mobile, `AboutScreens.tsx` in Nitro, `packages/contracts/src/environmentHttp.ts`,
  `packages/contracts/src/t3ProjectFile.ts:10`, `packages/client-runtime/src/githubStarPrompt.ts`,
  `packages/client-runtime/src/appStore.ts:10`.
- **Security contact:** `SECURITY.md` and `.github/SECURITY.md` send reports to T3 Tools. Reports about our
  build should come to us.

## Licence and trademark

This summarises [TRADEMARK.md](../../TRADEMARK.md). It isn't legal advice.

- The code is MIT. Keep the `LICENSE` file and its copyright line. Our own changes may carry our own notice.
- A published fork must replace the T3 Code name, wordmark, logos and icons, must not use "T3 Code" as its name
  or domain, and must say prominently that it is unofficial and not affiliated with T3 Tools, Inc.
- A plain sentence such as "An unofficial fork based on the T3 Code source code" is explicitly allowed.
- The policy says it is enforced, including by takedowns. Permission requests go to the address in that file.
- Bundled third-party software has its own licences. Keep the in-app licences page working.
