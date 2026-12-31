# mytop-updates

Shared code for droidtop, Pythia, Enginehost and droidtop-agent: release lanes, `release-info.json`, and update checks for apps, plugins, cores and games (#792).

One of the shared libraries of mytop-project/tracker#867, in the split the owner approved on 2026-11-21
(mytop-project/tracker#960, step 1.0). Where its code comes from: new.

**Specification-only shared source.** This repository does not yet provide a standalone implementation. Channel releases are immutable documentation/source snapshots, validated for tracked content and local references. They do not represent an installable library or a runtime compatibility claim. Develop is integration only.

- **Platform-neutral:** no Android-only code; an Android adapter, where one is needed, is a separate, marked module.
  The programs also target mobile Linux.
- **Replace in place:** code moves here in the change that deletes the copy it replaces in a program.
- Licence: GPL-3.0 (see `LICENSE`).
