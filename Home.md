# Welcome to the zurg wiki!

zurg is a self-hosted [Real-Debrid](http://real-debrid.com/?id=20476198) WebDAV server. It puts your library in one folder for Plex and Jellyfin and Emby. [Infuse](https://firecore.com/infuse) and [Kodi](https://kodi.tv/) can read it directly.

As of August 2026, `zurg` has had its first public stable release: **[v1.0.0](https://github.com/debridmediamanager/zurg-public/releases/tag/v1.0.0)**. See the [release cycle](./Release-cycle) for how stable and nightly builds differ, and the [version history](./History) for what came before it.

<a id="what-does-zurg-do"></a>

## What zurg does

- It exposes Real-Debrid files through WebDAV and HTTP. Use [rclone](https://rclone.org/) to mount it for [Plex](https://www.plex.tv/), [Emby](https://emby.media/) or [Jellyfin](https://jellyfin.org/).
- It lets you group files into folders such as **Movies**, **Shows**, **4K** or **For Kids**.
- It repairs broken links when possible.
- It keeps a stuck Plex scan from blocking the library.

## Nightly builds are for sponsors

Work that has not landed in a stable release ships as a nightly. Nightlies add backends beyond Real-Debrid including AllDebrid, TorBox and Usenet.

Start at [gatekeeper](https://gatekeeper.debridmediamanager.com/) and connect the GitHub account that needs access. Gatekeeper links it to your GitHub Sponsors or Patreon sponsorship. A pledge alone cannot identify that account. Follow [Release cycle → Getting nightly access](./Release-cycle#getting-nightly-access).
