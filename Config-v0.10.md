be assigned to this directory.
- `any_file_inside_size_lte`: Accepts a number in bytes (e.g. `1073741824` for `1GB`) and all torrents less than or equal to this value will be assigned to this directory.

## Advanced Filtering

For more complex conditions, use the `and` & `or` filters:

- `and`: All conditions inside must be true.
- `or`: At least one condition inside must be true.

```yaml
filters:
  - id: torrentID
  - regex: /example/i
  - not_regex: /notexample/i
  - and:
    - contains: keyword1
    - not_contains: keyword2
  - or:
    - contains_strict: Keyword3
    - any_file_inside_regex: /pattern/i
    - any_file_inside_not_regex: /notpattern/i
```

### Important Considerations

1. **Unexpected Results with `any_file_inside_*` Filters:** Such filters can occasionally lead to unexpected outcomes. For instance, imagine two torrents named `The Simpsons`. One might contain files labeled `*s17*` episodes, while the other has `*s19*`. If one torrent aligns with the criteria of an `any_file_inside_*` filter and the other does not, the directory will display the torrent and incorporate files from both torrents - `*s17*` and `*s19*`.

2. **Interactions of `not_contains` or `not_contains_strict` in `or` Context:** When `not_contains` or `not_contains_strict` are used within an `or` context in combination with `regex`, `contains`, or `contains_strict`, it can lead to unanticipated results. For example:

 ```yaml
 filters:
    - not_contains: keyword1
    - regex: /pattern/i
    - contains: keyword2
    - contains_strict: Keyword3
 ```

In this scenario, a torrent might match if it doesn't contain `keyword1` or if it matches the regex pattern, or if it contains `keyword2`, or if it strictly contains `Keyword3`. This can lead to torrents being included that you might not have anticipated.

It's essential to test your filters thoroughly to ensure they behave as intended and make necessary adjustments.

## Regex

In zurg, you can use regular expressions (often referred to as "regex") to define patterns for filtering. A regex pattern is wrapped between slashes `/`. For example, `/season[\s\.]?\d/i` is a regex pattern. The main part of this pattern is `season[\s\.]?\d`, which matches strings like "season 1", "season.2", or "season 3". The trailing `i` after the last slash is a flag that makes the pattern case-insensitive. This means "SEASON 1", "SeAsOn 2", and "season 3" would all match this pattern.

You can append flags after the pattern to change how the pattern behaves:

- `i`: Case-Insensitive. It allows the pattern to match strings regardless of their case. For example, `/abc/i` matches "abc", "ABC", "aBc", etc.
- `x`: Extended mode. It allows you to add whitespace and comments within your regex for better readability.

For example, the pattern `/abc/i` would match the string "ABC" because of the `i` flag, which makes the matching case-insensitive. The extended mode flag `x`, if used, would allow for adding whitespace and comments within the regex for better readability.

## Library Update Trigger

Using the `on_library_update` directive, you can configure a trigger to refresh your Plex library whenever changes are detected:

```yaml
on_library_update: |
  token="Your X-Plex-Token Here"
  plex_url="http://plex.ip"
  email="your-email@example.com"

  # Log the updated directories and send refresh request
  for arg in "$@"
  do
      echo "Detected update on: $arg"
      # URL encode the directory path
      encoded_arg=$(python -c "import urllib.parse; print(urllib.parse.quote_plus('$arg'))")
      curl -s -X GET "$plex_url/library/sections/all/refresh?path=$encoded_arg" -H "X-Plex-Token: $token"
  done

  echo "All updated sections refreshed."

  # Send an email notification
  echo "Plex library has been updated with these content: $@" | mail -s "zurg: Library Update" $email
```

Ensure you replace the placeholders (`Your X-Plex-Token Here` and `http://plex.ip`) with the appropriate values for your setup.

This is just an example usage but you can also use it for notifications, etc.

## Happy organizing!