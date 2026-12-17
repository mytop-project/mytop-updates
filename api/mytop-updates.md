# mytop-updates API (draft 0.1.0)

Language-neutral contract for release lanes and update checks. The repo is a skeleton; code arrives with the first
"replace in place" change. Written 2026-12-17 from OniiDroid `develop` (`app/.../update/`: `UpdateChecks`, `UpdateNow`,
`AppSelfUpdate`, `UpdateDownload`), read not compiled.

## 1. Rules

1. **Verify before install.** An update is installed only after its digest (SHA-256) matches the feed's `release-info.json`
   and, where a platform has signatures, the signature chain checks (today the digest travels with the download job).
2. **The person decides how.** Every kind has a policy: `ask` or `auto`, plus frequency (`off`, daily, weekly, monthly)
   and `unmetered_only`. Defaults are `ask`.
3. **Channels are lanes.** `stable`, `testing`, `unstable` (every build). Promotion between lanes is a release action, not
   a client action; clients only follow a lane.
4. **One pass at a time.** A second "update now" while one runs joins it and does not start another (today
   `UpdateNow.begin`).
5. **Never a silent no-op.** A check returns `current`, `available(version)`, `failed(reason)` with a plain sentence, and
   remembers the last failure for display.
6. **Downloads are jobs.** The file is fetched through the shared download jobs (mytop-downloads over aniki-dl); this
   library never opens its own socket.
7. **Plugin and compartment honesty.** An update for a plugin or environment is checked and offered in the scope that owns
   it. Installing into a compartment is that compartment's step, not the host's.

## 2. Types

- `Kind`: `app`, `plugin`, `core` (Enginehost engine), `runner`, `game`, `package` (OS packages), `firmware`.
- `Channel`: `stable`, `testing`, `unstable`.
- `Policy {mode: ask|auto, frequency, unmetered_only}` per kind.
- `ReleaseInfo` (the feed's `release-info.json`): `{version, build, channel, artifact, sha256, size, changelog?, minimumVersion?}`.
- `Verdict`: `already_current` or `install` (a pure function of installed and published build; today `UpdateNow.verdict`).
- `CheckResult {kind, verdict, info?, failure?}`.

## 3. Operations

- `check(kind?) -> CheckResult[]` (job, reports progress; all kinds when none named); `lastCheck() -> time?`.
- `policy(kind) -> Policy`, `setPolicy(kind, Policy)`.
- `channel() -> Channel`, `setChannel(Channel)` (per kind where the platform allows).
- `updateNow(kind, id?) -> Job` (download then hand off to the platform installer).
- `pending() -> CheckResult[]`; event `available`.
- `select(feed, channel, installedBuild) -> ReleaseInfo?` (pure; today `ReleaseSelection`).

## 4. Backends (how an install happens)

| Kind and platform | Installer |
| --- | --- |
| Android app | Android package installer session (today `ApkInstaller`, `AppSelfUpdate.install`) |
| Plugins, cores, runners, games | Droidtop's own installers, fed by the same `ReleaseInfo` |
| Linux Lavender, OS packages | The Onii Rainbow feed (`fedora-unstable.yml` publishes Unstable) through the system package manager. Bazzite is image-based, so rpm-ostree or bootc applies. |
| Linux apps | Flatpak where used |
| Firmware | fwupd |

The Linux side must report the pending reboot and rollback honestly (`needs(restart)`), the same rule as mytop-system.

## 5. What moves first

`ReleaseSelection`, `Verdict`, `Policy` and `Frequency`, `ReleaseInfo` parsing and the digest check: platform-free, with
tests. The app-specific feed endpoints in `AppSelfUpdate` (OniiDroid repo URLs and tag prefixes) are configuration
passed in, not constants here. Notifications and the Updates settings page stay in the program.

## 6. Plugin API alignment

Plugin update checks reach plugins as the existing repo-update surface in the plugin API (`PluginRepoUpdates`); a plugin
can report its own version through its source, never install itself. Any new Host API follows the plugin spec's naming rule
and is added to that catalogue, not defined here.

## 7. Not verified

From OniiDroid `develop` on 2026-12-17, not compiled. Package-manager and image-update behaviour on Bazzite is
unconfirmed. `release-info.json`'s exact field names are the ones above by design and must be checked against the
workflows that publish it before a first implementation.
