## Repair in zurg

### Context

- **Configuration-Dependent Invocation**: The repair process is contingent upon a configuration setting (`enable_repair`). If repair is enabled in the configuration, `RepairAll()` is invoked by the periodic refresh job to initiate the repair process. If repair is disabled, the process is skipped.

### Triggers

- **Initial Repair**: Upon the initialization of the `TorrentManager`, as seen in `internal/torrent/manager.go`, there's an immediate check to determine if repair functionality is enabled. If so, `RepairAll()` is called for an initial repair check.
- **Periodic Refresh and Repair**: In `internal/torrent/refresh.go`, the `startRefreshJob()` function outlines a periodic process that refreshes the torrents' state. After each refresh, if repair functionality is enabled, `RepairAll()` is invoked. This ensures that any changes or updates in the torrent state can trigger a repair process.
- **When Downloading Particular Files**: When zurg opens a file, and it encounters error(s), it will set the file's link to empty and triggers the periodic refresh to immediately invoke.

### Process

1. **Initiating Repair**:
   - Executed through `RepairAll()`, either after a periodic refresh or during initialization, if enabled in the configuration.

2. **Identifying Torrents to Repair**

3. **Repairing Individual Torrents**