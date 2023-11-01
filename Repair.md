## Repair Functionality in Zurg's Torrent Management

The repair functionality in Zurg's torrent management tool seems to be designed to ensure that all selected files within a torrent are available. If they aren't, the system will attempt to repair the torrent, ensuring that users can access all the files they expect. Here's a breakdown of the logic:

### Repair Triggers:

1. **Unrestricting a Link Failure:** If the system fails to unrestrict a link, and the file isn't already marked as unavailable, Zurg will mark the file as unavailable and attempt to repair the torrent.

2. **After All Other Operations:** After all other concurrent operations (wait group based), Zurg checks every torrent to see if it needs repair. Torrents marked for repair are addressed, and torrents with 100% progress but no links are deleted.

3. **File Link Mismatch:** If the number of selected files is greater than the number of links, and the torrent progress is 100%, the system will either:
   - Organize the files if the torrent is "chaotic".
   - Mark the torrent for repair if more than one streamable file is available.
   - Ignore the torrent if only one streamable link is expired.

### Repair Process:

1. **Preliminary Checks:**
   - If the torrent is already being repaired, the function will skip the current repair attempt.
   - If the torrent has already been repaired, i.e., all missing or unavailable files have been found with different links, the function returns without making further repair attempts.

2. **Repair Strategies:**
   - **Reinsertion:** The primary strategy to repair a torrent is to try reinserting it, hoping that reinserting can fix the missing links. If this succeeds, the repair is considered successful.
   - **Redownload with Additional File:** If all selected files or just one is missing but there are other streamable files available, one extra streamable file is downloaded. This action forces a redownload of the missing files or prevents a rename if there's only one missing file.
   - **Redownload in Batches:** If reinsertion with an extra file doesn't work, and there's more than one selected file, the missing files are divided into two batches, and each batch is reinserted separately.

3. **Inability to Repair:** If neither reinsertion strategy works, and only one file is selected, the system logs that the torrent cannot be repaired.

### Functions Used:

- **unrestrictFn:** This function attempts to unrestrict a link using the `realdebrid.UnrestrictLink` method.

- **HideTheFile:** If a file is unavailable, this method marks it as such and triggers a repair for the torrent.

- **repairAll:** After all other concurrent operations, this method iterates through torrents and repairs the ones marked for repair or deletes torrents that are 100% done but have no links.

- **repair:** This is the main function that handles the repair logic for a given torrent. It checks whether a torrent is already being repaired or has been repaired and then attempts various strategies to repair it if needed.

This system seems to prioritize user experience by ensuring that all selected files are accessible. If the system can't ensure that, it takes steps to make them available, either by reinserting the torrent or by forcing redownloads.
