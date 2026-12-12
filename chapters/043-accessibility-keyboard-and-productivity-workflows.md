# Chapter 043: Accessibility, Keyboard, and Productivity Workflows

## Make FileZilla comfortable to use

A predictable layout reduces errors. Keep local and remote paths readable, show the message log and queue when diagnosing a task, and use clear site names. If color indicators are difficult to distinguish, rely on labels, paths, text status, and queue results as well. Adjust display scaling or panel sizes so filenames do not get truncated.

Keyboard shortcuts and menus can speed routine work, but shortcut assignments may differ by version and operating system. Use the application’s menus or shortcut reference rather than memorizing a shortcut from another version. Test keyboard navigation on a harmless practice site.

## Reduce repetitive mistakes

Create clearly named Site Manager profiles and bookmarks. Use a checklist for production uploads: selected site, protocol, remote path, source folder, expected files, and overwrite decisions. Save only safe preferences. Separate staging and production profiles visually and avoid similar names.

Example checklist: `Profile: Staging`, `Remote path: /preview/releases`, `Source: release-candidate`, `Expected: 12 files`, `Queue: all successful`. A checklist helps users who are new to the tool and teams performing infrequent transfers.

## Exercises with answers

1. **Why should a production and test profile have distinct names?**  
   **Answer:** To make the environment clear and reduce wrong-server transfers.

2. **What if a color-coded status is hard to perceive?**  
   **Answer:** Use the text status, filename, path, and queue outcome; adjust interface scaling/layout as useful.

3. **Should you assume a keyboard shortcut from an old version is unchanged?**  
   **Answer:** No. Check the current menu or shortcut reference.

## Challenge: create a repeatable checklist

Write a short pre-transfer checklist for a teammate.

**Solution:** Confirm the named profile and secure protocol; verify server identity; open the approved remote folder; select the correct local source; check filters and hidden files; review overwrite prompts; start transfer; wait for final queue status; verify destination and report issues without sharing secrets.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
