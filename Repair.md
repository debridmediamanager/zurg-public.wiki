## Repair Functionality in zurg's Torrent Management

The repair functionality in zurg's torrent management tool ensures the availability of all selected files within a torrent. If any files are unavailable, the system attempts to repair the torrent, ensuring that users can access all the files they expect. The following is a breakdown of the logic:

### Repair Triggers:

1. **Unrestricting a Link Failure:** If the system fails to unrestrict a link, zurg marks the file as unavailable and attempts to repair the torrent.

2. **File Link Mismatch:** If the number of selected files is greater than the number of links, and the torrent progress is 100%, the system will either:
   - Organize the files if the torrent is "chaotic". A chaotic torrent is one where the lone link isn't even selected to be downloaded. This could be due to reasons such as the file being a rar archive. If it's chaotic, it is ignored.
   - Mark the torrent for repair if more than one streamable file is available.
   - Ignore the torrent if only one streamable link is available. This can no longer be repaired.

3. **After All Other Operations:** After fetching all torrents and the required information, zurg checks every torrent to see if it needs repair. Torrents marked for repair are addressed, and torrents with 100% progress but no links are deleted.

### Repair Process:

1. **Preliminary Checks:**
   - If the torrent is already being repaired (in progress downloads), the function will skip the current repair attempt.
   - If the torrent has already been repaired, i.e., all missing or unavailable files have been found with different links, the function returns without making further repair attempts.

2. **Repair Strategies:**
   - **Reinsertion:** The primary strategy to repair a torrent is to try reinserting it, hoping that reinserting can fix the missing links. If this succeeds, the repair is considered successful.
   - **Redownload with Additional File:** If all selected files or just one is missing but there are other streamable files available, one extra streamable file is downloaded. This action forces a redownload of the missing files or prevents a rename if there's only one missing file.
   - **Redownload in Batches:** If reinsertion with an extra file doesn't work, and there's more than one selected file, the missing files are divided into two batches, and each batch is reinserted separately.

3. **Inability to Repair:** If neither reinsertion strategy works, and only one file is selected, the system logs that the torrent cannot be repaired.
