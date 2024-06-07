# zurg Configuration Documentation

Welcome to the zurg Configuration guide. This document will help you set up and understand the `config.yaml` file for configuring your media library directory structure.

## Table of Contents

1. [Basic Configuration](#basic-configuration)
2. [Directory Definitions and Filters](#directory-definitions-and-filters)
3. [Advanced Filtering](#advanced-filtering)
4. [Regex](#regex)
5. [Library Update Trigger](#library-update-trigger)

## Basic Configuration

Here's a sample version of a zurg configuration:

```yaml
# Zurg configuration version
zurg: v1

# Provide your Real-Debrid API token
token: YOUR_RD_API_TOKEN 

# Proxy settings (if needed)
# proxy: http://user:pass@your-http-proxy.com:8080
# proxy: https://user:pass@your-https-proxy.com:8080
# proxy: socks5://user:pass@your-socks5-proxy.com:1080

# secure your zurg deployment (optional)
# username:
# password:

# Enable automatic torrent repair (default is false)
enable_repair: true

# Action to take when encountering RAR files (extract, delete, or none)
rar_action: extract

# Add file extensions that you want to be considered playable (not moved to the unplayable directory)
addl_playable_extensions:
- mp3
- flac

# (Optional) Script to run when the library is updated
# for windows
# on_library_update: '& powershell -ExecutionPolicy Bypass -File .\plex_update.ps1 --% "$args"'
# for linux/mac
# on_library_update: sh plex_update.sh "$@"
```

In this configuration:

- `zurg`: This represents the configuration version, currently set to `v1`.
- `token`: Replace `YOUR_RD_API_TOKEN` with your actual Real-Debrid API token.
- `proxy`: (Optional) Configure a proxy for zurg's network traffic if needed.
- `username` and `password`: (Optional) Set credentials to protect your zurg endpoints.
- `enable_repair`: If set to `true`, zurg will attempt to repair torrents.
- `rar_action`: Specify what to do with RAR archives ('extract', 'delete', or 'none'). If set to 'extract', `enable_repair` must also be true.
- `addl_playable_extensions`: List additional file extensions to consider as playable media.
- `on_library_update`: (Optional) Provide a script to execute when zurg detects a library update.

## Directory Definitions and Filters

Define directories and their filtering rules under the `directories` key:

```yaml
directories:

 audiobooks:
  group_order: 5
  group: media
  filters:
   - and:
    - is_music: true
    - media_info_duration_gte: 600

 music:
  group_order: 10
  group: media
  filters:
   - is_music: true

 anime:
  group_order: 15
  group: media
  filters:
   - regex: /\b[a-fA-F0-9]{8}\b/
   - any_file_inside_regex: /\b[a-fA-F0-9]{8}\b/

 shows:
  group_order: 20
  group: media
  filters:
   - has_episodes: true

 movies:
  group_order: 25
  group: media
  only_show_the_biggest_file: true
  filters:
   - regex: /.*/
```

Each directory can have:

- `group`: Categorizes directories, useful when multiple directories might contain the same torrent.
- `group_order`: Prioritizes directories within the same group (lower numbers have higher priority).
- `filters`: A list of conditions to determine which torrents belong in this directory.
- `only_show_the_biggest_file`: If `true`, only the largest file in the torrent will be shown.
- `only_show_files_with_size_lte`: Only show files with a size less than or equal to the given value (in bytes).
- `only_show_files_with_size_gte`: Only show files with a size greater than or equal to the given value (in bytes).

### Filter Types

- `id`: Filter by torrent ID.
- `regex`: Filter by torrent name using a regular expression.
- `contains`, `contains_strict`: Filter by whether the torrent name contains a specific substring (case-insensitive or case-sensitive).
- `not_regex`, `not_contains`, `not_contains_strict`: Filter by excluding torrents matching a regex or containing specific substrings.
- `size_gte`, `size_lte`: Filter by torrent size (greater than or equal to, less than or equal to) in bytes.
- `any_file_inside_regex`, `any_file_inside_contains`, `any_file_inside_contains_strict`, `any_file_inside_not_regex`, `any_file_inside_not_contains`, `any_file_inside_not_contains_strict`: Apply filtering to the names of files within the torrent.
- `any_file_inside_size_gte`, `any_file_inside_size_lte`: Filter by the size of files within the torrent.
- `has_episodes`: Detect torrents containing a sequence of episodes (e.g., TV shows).
- `is_music`: Detect whether a torrent is music.
- `media_info_resolution`: Filter by media resolution (e.g., "8k", "4k", "1080p").
- `media_info_bit_rate_gte`, `media_info_bit_rate_lte`, `media_info_video_bit_rate_gte`, `media_info_video_bit_rate_lte`, `media_info_audio_bit_rate_gte`, `media_info_audio_bit_rate_lte`: Filter by bit rate of the entire media, video, or audio.
- `media_info_duration_gte`, `media_info_duration_lte`: Filter by media duration (greater than or equal to, less than or equal to) in seconds.
- `media_info_with_audio_language`, `media_info_without_audio_language`: Filter by the presence or absence of specific audio languages (use 3-character language codes).
- `media_info_with_subtitle_language`, `media_info_without_subtitle_language`: Filter by the presence or absence of specific subtitle languages (use 3-character language codes).
- `and`, `or`: Combine multiple filter conditions.

## Advanced Filtering

Use nested `and` and `or` to create complex filter logic:

```yaml
filters:
 - and:
  - contains: keyword1
  - not_contains: keyword2
 - or:
  - contains_strict: Keyword3
  - any_file_inside_regex: /pattern/i
```

## Regex

Regular expressions (regex) define patterns for filtering. Use flags like `i` (case-insensitive) for flexibility.

## Library Update Trigger

The `on_library_update` directive allows you to trigger actions (like refreshing your Plex library) when changes are detected. Replace placeholders with your actual values.

## Happy organizing!