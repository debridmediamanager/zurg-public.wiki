zurg ships on two channels: **nightly** for sponsors and **stable** for everyone.

## Where each channel lives

| Channel | Who | GitHub | Docker |
|---|---|---|---|
| Nightly | Sponsors | [debridmediamanager/zurg](https://github.com/debridmediamanager/zurg) | `ghcr.io/debridmediamanager/zurg` |
| Stable | Everyone | [debridmediamanager/zurg-public](https://github.com/debridmediamanager/zurg-public) | `ghcr.io/debridmediamanager/zurg-testing` |

Two names on that table are historical rather than descriptive. The public repo was called `zurg-testing` before it was renamed to `zurg-public` — old links still redirect. Its Docker image kept the original name, so `ghcr.io/debridmediamanager/zurg-testing` remains the correct pull for the public build.

## Nightly

A nightly is cut automatically at midnight UTC, and only if something was committed since the previous run. A quiet day produces no build at all, which is why the list has gaps instead of one entry per calendar day.

Each nightly uses `YYYY.MM.DD.HHMM-nightly` and is a GitHub pre-release. It includes the Linux macOS and Windows builds. Its Docker image uses the same version.

A nightly's release notes are the changelog for the work that went into it, so they are the place to read what actually changed.

Nightlies also include the AllDebrid TorBox and Usenet backends. Stable v1.0.0 is Real-Debrid only.

## Getting nightly access

Access goes to a **GitHub account**. Start at [gatekeeper](https://gatekeeper.debridmediamanager.com/) and link the sponsorship to the account that needs access:

1. Press **Connect GitHub** for the account that needs access.
2. Pay by card there or choose GitHub Sponsors or Patreon. If you choose Patreon press **Connect Patreon** too.
3. Press **Register**.

Patreon alone grants no access because it cannot identify your GitHub account. Until the accounts are linked the private repo shows **404**. That is normal for an account without access.

Access follows the live sponsorship and ends when it lapses. Gatekeeper can also link a Discord account to grant the Sponsor role.

Nightly binaries are on the private repo's Releases page. The Docker image is private too and needs a GitHub token. Follow [the Docker guide](https://www.patreon.com/posts/guide-to-pulling-105779285).

## Stable

A stable release is cut from a `vX.Y.Z` tag. It publishes to the public repo and to `ghcr.io/debridmediamanager/zurg-testing:vX.Y.Z` and `:latest`. The public `latest` is always stable. Nightlies use the sponsor image.

The current stable is **[v1.0.0](https://github.com/debridmediamanager/zurg-public/releases/tag/v1.0.0)**. It is mirrored on the sponsor repo too.

## Release candidates

`v*-rc.N` tags are still supported and land on the sponsors' repo alongside the nightlies, but they have not been used since `v0.10.0-rc.4-1` in July 2024. The `v0.10.0` line an earlier version of this page described never shipped as a stable release: everything in it, plus two more years of work, went out in v1.0.0 instead.

Day-to-day development now runs on the nightlies, and a stable is cut from that line when it is ready.

## Versioning

Still [semantic versioning](https://semver.org/), adopted in response to [this issue](https://github.com/debridmediamanager/zurg-testing/issues/73) — the `v0.9.3-hotfix.11` style is gone for good. Nightlies are the one exception: they are dated builds rather than semver, ordered by the date they were cut.
