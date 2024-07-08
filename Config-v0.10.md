Here's the updated documentation incorporating the sample configuration you provided:

# zurg Configuration Documentation

Welcome to the zurg Configuration guide. This document will help you set up and understand the `config.yaml` file for configuring your media library directory structure.

## Table of Contents

1. [Basic Configuration](#basic-configuration)
2. [Directory Definitions and Filters](#directory-definitions-and-filters)
3. [Advanced Filtering](#advanced-filtering)
4. [Regex](#regex)
5. [Library Update Trigger](#library-update-trigger)
6. [Sample Config](#sample-config)

## Basic Configuration

Here's a sample version of a zurg configuration:

```yaml
# Zurg configuration version
zurg: v1

# Provide your Real-Debrid API token
token: YOUR_RD_API_TOKEN # https://real-debrid.com/apitoken

# Proxy settings (if needed)
# proxy: http://user:pass@your-http-proxy.com:8080
# proxy: https://user:pass@your-https-proxy.com:8080
# proxy: socks5://user:pass@your-socks5-proxy.com:1080

# Secure your zurg deployment (optional)
# username:
# password:

# Enable automatic torrent repair (default is false)
enable_repair: true

# Action to take when encountering RAR files (extract, delete, or none)
rar_action: extract

# Add file extensions that you want to be considered playable and extracted from rar's (not moved to the unplayable directory)
addl_playable_extensions:
- mp3
- flac

cache_network_test_results: true

# (Optional) Script to run when the library is updated
# For Windows
# on_library_update: '& powershell -ExecutionPolicy Bypass -File .\plex_update.ps1 --% "$args"'
# For Linux/Mac
# on_library_update: sh plex_update.sh "$@"
```

In this configuration:

- `zurg`: This represents the configuration version, currently set to `v1`.
- `token`: Replace `YOUR_RD_API_TOKEN` with your actual Real-Debrid API token.
- `proxy`: (Optional) Configure a proxy for zurg's network traffic if needed.
- `username` and `password`: (Optional) Set credentials to protect your zurg endpoints.
- `enable_repair`: If set to `true`, zurg will attempt to repair torrents.
- `rar_action`: Specify what to do with RAR archives ('extract', 'delete', or 'none'). If set to 'extract', `enable_repair` must also be true.
- `addl_playable_extensions`: List additional file extensions to extract from rar archives and consider as playable media.
- `cache_network_test_results`: Saves the network test results in a file so that it doesn't run every time zurg starts.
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

## Sample Config

Here's a more detailed sample configuration:

```yaml
# Zurg configuration version
zurg: v1
token: YOUR_RD_API_TOKEN # https://real-debrid.com/apitoken

# Each token in RD allows some amount of bandwidth daily
# If you need to go over past this limit (e.g. Plex extensive analysis)
# you can buy a new RD account and specify the token here
# download_tokens:
# - ANOTHER_RD_API_TOKEN
# - ANOTHER_RD_API_TOKEN_2

# Do not change this if you are running it inside a docker container
# host: "[::]"
# port: 9999

# You can protect your zurg server with username+password auth
# username: yowmamasita
# password: 1234

# You can proxy all zurg requests like this:
# proxy: "http://[username:password@]host:port"
# proxy: "https://[username:password@]host:port"
# proxy: "socks5://[username:password@]host:port"

# BEWARE! THERE CAN ONLY BE 1 INSTANCE OF ZURG THAT SHOULD REPAIR YOUR TORRENTS
enable_repair: true
# Action to take when encountering RAR files (extract, delete, or none)
rar_action: extract
# Add file extensions that you want to be considered playable and extracted from rar's (not moved to the unplayable directory)
addl_playable_extensions:
- mp3
- flac

# How often should zurg look for broken torrents and repair them?
# repair_every_mins: 60

# How often should zurg remount all your downloads?
# downloads_every_mins: 720

# How often should zurg dump your zurgtorrent files to the dump folder?
# dump_torrents_every_mins: 1440

# RD API timeout setting
# api_timeout_secs: 60

# RD download timeout setting
# download_timeout_secs: 10

# API response failures until considered failed
# retries_until_failed: 2

# Every time zurg runs, it will do tests checking RD download servers reachability
# this setting saves the results in a file so it doesn't run every startup
cache_network_test_results: true

# This is useful for ensuring Plex adds your new content immediately
# Uncomment the next line for triggering a partial scan
# on_library_update: sh plex_update.sh "$@"
# on_library_update: '& C:\zurg\plex_udpdate.ps1 $args'
on_library_update: |
  for arg in "$@"
  do
      echo "detected update on: $arg"
  done

# In order to use media_info_* filters, your torrents need to be analyzed first
auto_analyze_new_torrents: true

# List of directory definitions and their filtering rules
directories:
  # Configuration for anime shows
  anime:
    group: media # directories on different groups have duplicates of the same torrent
    group_order: 10 # group order = priority, it defines who eats first on a group
    filters:
      - and: # you can use nested 'and' & 'or' conditions
        - has_episodes: true # intelligent detection of episode files inside a torrent
        - any_file_inside_regex: /^\[/ # usually anime starts with [ e.g. [SubsPlease]
        - any_file_inside_not_regex: /s\d\de\d\d/i # and usually anime doesn't use SxxExx

  shows:
    group: media
    group_order: 20
    filters:
      - has_episodes: true  # intelligent detection of episode files inside a torrent

  movies:
    group: media  # because anime, shows and movies are in the same group,
    group_order: 30 # and anime and shows has a lower group_order number than movies, all torrents that doesn't fall into the previous 2 will fall into movies
    only_show_the_biggest_file: true # let's not show the other files besides the movie itself
    filters:
      - regex: /.*/ # you cannot leave a directory without filters because it will not have any torrents in it

  # media info directories

  # when you use media_info filters group_order doesn't matter anymore
  # just make sure they are on unique groups
  # in future versions (0.10rc3+), you can opt to omit group completely

  "4k english shows":
    filters:
      - and:
        - media_info_with_audio_language: eng
        - media_info_resolution: 4k
        - has_episodes: true

  "4k foreign shows":
    filters:
      - and:
        - media_info_without_audio_language: eng
        - media_info_with_subtitle_language: eng
        - media_info_resolution: 4k
        - has_episodes: true

  "4k english movies":
    filters:
      - and:
        - media_info_with_audio_language: eng
        - media_info_resolution: 4k
        - media_info_duration_gte: 3600 # 60 mins

  "4k foreign movies":
    filters:
      - and:
        - media_info_without_audio_language: eng
        - media_info_with_subtitle_language: eng
        - media_info_resolution: 4k
        - media_info_duration_gte: 3600 # 60 mins

  "1080p movies":
    filters:
      - and:
        - media_info_resolution: 1080p

  "low resolution":
    filters:
      - media_info_resolution: 720p
      - media_info_resolution: 480p
      - media_info_resolution: 360p
      - media_info_resolution: 240p
      - media_info_resolution: 144p

  "audiobooks":
    filters:
      - and:
        - any_file_inside_regex: /\.(mp3|m4b)$/
        - media_info_duration_gte: 600 # 10 mins
```

## Happy organizing!