# Chapter 032: Compare Local and Remote Directories

## What comparison can show

Directory comparison helps you spot differences between local and remote folders. Depending on the selected comparison mode and available metadata, the Client may compare file names, sizes, or modification times and use colors or indicators to highlight differences. It is a visual aid, not a guarantee that two files have identical contents.

A file with the same name and size can still contain different data. Timestamps can vary because of time zones, server clocks, or upload behavior. For important releases, use a checksum or a separate verification process when available.

## Use matching folders

Before comparing, open the intended local and remote directories. Compare like with like: local `site/assets` against remote `/staging/assets`, not a project root against a subfolder. Apply filters consistently, or the comparison may omit expected files. Do not immediately synchronize or delete items based only on a color.

Example: the local folder contains `home.html` and `logo.png`; the remote folder has `home.html` and an older `logo.png`. A size/time comparison may flag `logo.png`. Inspect the paths and decide whether the local version should replace it.

## Exercises with answers

1. **Does matching file size prove identical contents?**  
   **Answer:** No. Different data can have the same size.

2. **Why compare corresponding directories?**  
   **Answer:** Comparing unrelated folder levels creates misleading differences.

3. **What is stronger than a timestamp for exact-content verification?**  
   **Answer:** A cryptographic checksum comparison, when available.

## Challenge: review before sync

A comparison marks three remote-only files. Should you delete them automatically?

**Solution:** No. Confirm they are not needed, understand whether filters hide local counterparts, check the correct paths, and obtain authorization before deleting remote-only files. Comparison highlights differences; it does not decide which copy is correct.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
