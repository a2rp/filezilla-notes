# Chapter 063: Verify Transfer Integrity and Completeness

## A completed transfer is one check

The queue can report that a transfer completed, but important deliveries deserve a second verification. Confirm the expected filename, destination path, size, and number of files. For a directory, compare the expected list with the received list. Do not judge solely by a timestamp; server clocks and time zones can differ.

A checksum is a value calculated from file contents. If both source and destination checksums match using the same algorithm, that is strong evidence that their bytes are identical. Use a trusted checksum tool or server-provided feature; not every protocol/server exposes remote checksums through FileZilla.

Example: `archive.zip` is 500 MB. Compare the source and downloaded file sizes, then calculate SHA-256 on each side using approved tools. Matching values indicate the files have matching contents with very high confidence.

## Detect omissions and duplicates

For a batch, maintain a manifest with filenames and expected sizes. Check for skipped files, failed queue items, filters, hidden files, and accidental nested directories. Avoid re-uploading the entire batch without reviewing collisions.

## Exercises with answers

1. **Does a matching filename prove the transfer is complete?**  
   **Answer:** No. Check size, queue status, and ideally a checksum for important files.

2. **What does a matching cryptographic checksum indicate?**  
   **Answer:** The source and destination contents are almost certainly identical, assuming the same trusted algorithm and calculation.

3. **What can cause a missing file in a batch?**  
   **Answer:** Failed queue item, filter, hidden-file setting, skipped collision, or wrong destination.

## Challenge: verify a release upload

A release contains 30 files; queue shows 29 successful and one skipped. What do you do?

**Solution:** Identify the skipped file and its collision reason; compare the expected manifest to remote contents; decide whether the destination version is already correct or needs a deliberate rename/overwrite; verify size/checksum for critical files; then record the final state. Do not mark the release complete until all expected files are accounted for.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
