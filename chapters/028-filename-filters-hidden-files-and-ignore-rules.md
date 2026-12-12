# Chapter 028: Filename Filters, Hidden Files, and Ignore Rules

## What filters do

Filters control which files are shown or included in a selection. They can hide temporary files, backups, or names matching a pattern. A filter changes visibility; it does not necessarily delete files. A hidden file may still exist remotely even when it is absent from the listing.

Common examples of files learners may intentionally exclude are editor backups such as `notes.txt~`, temporary build output, or a local dependency folder. But excluding by pattern can also omit a file the application needs. Check active filter indicators before a bulk transfer.

On Unix-like systems, names beginning with a dot, such as `.htaccess` or `.env`, are often hidden by convention. These may be crucial configuration files. Never upload or expose a secret file like `.env` to a public website unless the application specifically requires safe handling and it cannot reveal credentials.

## Compare filtered and unfiltered results

If expected files are missing, inspect the filter rules and hidden-file display options. For a critical deployment, compare the expected file list with the remote list after transfer. Avoid broad filters like `*.*` or `.*` unless you understand exactly what they match.

## Exercises with answers

1. **Does a hidden file necessarily not exist?**  
   **Answer:** No. It may be hidden by display settings or filters.

2. **A required file did not transfer. What should you inspect?**  
   **Answer:** Active filename filters, hidden-file settings, and the queue results.

3. **Should `.env` with production secrets be uploaded to a public web root?**  
   **Answer:** No. It may expose credentials.

## Challenge: safe website upload

You are uploading a site folder and notice `.htaccess` is hidden. What do you do?

**Solution:** Confirm whether the site requires it, review filters and hidden-file settings, then transfer only if authorized. Keep secret configuration files such as `.env` out of public directories. Verify the expected file list afterward.

## References

- [FileZilla filename filters](https://wiki.filezilla-project.org/Filename_filters)
