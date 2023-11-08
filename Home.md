# Welcome to the zurg wiki!

This wiki is for a tool called `zurg`, a self-hosted Real-Debrid webdav server written from scratch, alternative to rclone_rd

As of November 2023, `zurg` is [still in beta](./History.md)!

## What does zurg do?

- It exposes all your [Real-Debrid](http://real-debrid.com/?id=440161) torrent files in a WebDAV and HTTP endpoint; [Infuse](https://firecore.com/infuse) and [Kodi](https://kodi.tv/) can already connect to either, and you can then use [rclone](https://rclone.org/) to create a FUSE mount so [Plex](https://www.plex.tv/), [Emby](https://emby.media/) or [Jellyfin](https://jellyfin.org/) can read it.
- It allows you to define your preferred directory structure i.e. besides the usual "Movies" and "Shows", maybe you want folders like "Dolby Vision", "4K", "For Kids"?
- It repairs all your unplayable movies and shows
- It solves the Plex scanner being stuck issue
