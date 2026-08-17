Zurg ships from one codebase on two active channels: **nightly** for sponsors, and **stable** for everyone.

## Where each channel lives

| Channel | Who | GitHub | Docker |
|---|---|---|---|
| Nightly | Sponsors | [debridmediamanager/zurg](https://github.com/debridmediamanager/zurg) | `ghcr.io/debridmediamanager/zurg` |
| Stable | Everyone | [debridmediamanager/zurg-public](https://github.com/debridmediamanager/zurg-public) | `ghcr.io/debridmediamanager/zurg-testing` |

Sponsorship is through [GitHub Sponsors](https://github.com/sponsors/debridmediamanager) or [Patreon](https://www.patreon.com/debridmediamanager), and access to the private repo is granted from there.

Two names on that table are historical rather than descriptive. The public repo was called `zurg-testing` before it was renamed to `zurg-public` — old links still redirect. Its Docker image kept the original name, so `ghcr.io/debridmediamanager/zurg-testing` remains the correct pull for the public build.

## Nightly

A nightly is cut automatically at midnight UTC, and only if something was committed since the previous run. A quiet day produces no build at all, which is why the list has gaps instead of one entry per calendar day.

Each one is versioned `YYYY.MM.DD.HHMM-nightly`, is marked as a pre-release on GitHub, and carries the full set of binaries: Linux (386, amd64, arm v5/v6/v7, arm64, mips, mipsle, mips64, mips64le, ppc64le, s390x), macOS (Intel and Apple Silicon), Windows (386, amd64), and one extra Linux amd64 build compiled with a virtual-memory-limit-patched Go toolchain for hosts that cap how much address space a process may reserve. The Docker image is tagged with the same version.

A nightly's release notes are the changelog for the work that went into it, so they are the place to read what actually changed.

## Stable

A stable release is cut by pushing a `vX.Y.Z` tag. It publishes to the public repo and pushes `ghcr.io/debridmediamanager/zurg-testing:vX.Y.Z` together with `:latest`, so `latest` on the public image always points at the newest stable and never at a nightly — nightly images go only to the sponsors' image.

The current stable is **[v1.0.0](https://github.com/debridmediamanager/zurg-public/releases/tag/v1.0.0)**, released 9 August 2026, and it is mirrored on the sponsors' repo as well so that a sponsor running nightlies does not have to go elsewhere for it. The stable before it was `v0.9.3-final` from July 2024.

## Release candidates

`v*-rc.N` tags are still supported and land on the sponsors' repo alongside the nightlies, but they have not been used since `v0.10.0-rc.4-1` in July 2024. The `v0.10.0` line an earlier version of this page described never shipped as a stable release: everything in it, plus two more years of work, went out in v1.0.0 instead.

Day-to-day development now runs on the nightlies, and a stable is cut from that line when it is ready.

## Versioning

Still [semantic versioning](https://semver.org/), adopted in response to [this issue](https://github.com/debridmediamanager/zurg-testing/issues/73) — the `v0.9.3-hotfix.11` style is gone for good. Nightlies are the one exception: they are dated builds rather than semver, ordered by the date they were cut.
