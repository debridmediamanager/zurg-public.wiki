# Welcome to the zurg wiki!

This wiki is for a tool called `zurg`, a self-hosted [Real-Debrid](http://real-debrid.com/?id=20476198) webdav server written from scratch, alternative to rclone_rd

As of August 2026, `zurg` has had its first public stable release: **[v1.0.0](https://github.com/debridmediamanager/zurg-public/releases/tag/v1.0.0)**. See the [release cycle](./Release-cycle) for how stable and nightly builds differ, and the [version history](./History) for what came before it.

## What does zurg do?

- It exposes all your [Real-Debrid](http://real-debrid.com/?id=20476266) torrent files in a WebDAV and HTTP endpoint; [Infuse](https://firecore.com/infuse) and [Kodi](https://kodi.tv/) can already connect to either, and you can then use [rclone](https://rclone.org/) to create a FUSE mount so [Plex](https://www.plex.tv/), [Emby](https://emby.media/) or [Jellyfin](https://jellyfin.org/) can read it.
- It allows you to define your preferred directory structure i.e. besides the usual "Movies" and "Shows", maybe you want folders like "Dolby Vision", "4K", "For Kids"?
- It repairs all your unplayable movies and shows
- It solves the Plex scanner being stuck issue

## Nightly builds are for sponsors

Work that has not landed in a stable release yet ships as a nightly build — including the backends beyond Real-Debrid: AllDebrid, TorBox and Usenet.

Nightlies require an active sponsorship on [GitHub Sponsors](https://github.com/sponsors/debridmediamanager) or [Patreon](https://www.patreon.com/debridmediamanager), **and** linking that sponsorship to a GitHub account at [gatekeeper.debridmediamanager.com](https://gatekeeper.debridmediamanager.com/) — a pledge on its own cannot say which GitHub account should be let in. Full steps: [Release cycle → Getting nightly access](./Release-cycle#getting-nightly-access).
