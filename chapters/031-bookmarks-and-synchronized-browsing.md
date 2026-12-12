# Chapter 031: Bookmarks and Synchronized Browsing

## Bookmarks save useful paths

A bookmark records a useful local path, remote path, or both, depending on how the site is configured. It saves navigation time and reduces repeated browsing. Name bookmarks clearly, such as `Staging uploads` or `Monthly reports`. A bookmark does not grant access; the server still applies account permissions.

## Synchronized browsing

Synchronized browsing attempts to keep local and remote navigation aligned as you move between directories. It works best when the folder structures correspond. If local `/project/assets` maps to remote `/site/assets`, moving to a matching child folder can move both panes together. If their structures differ, the panes may no longer represent corresponding locations.

Before a synchronized transfer, compare the path shown on both sides. Turn the feature off if the directory trees do not match or if you need independent navigation. Never assume matching pane movement proves that the destination is correct.

## Examples

- Bookmark local `C:\Work\site` with remote `/staging/site` for repeat staging uploads.
- Do not bookmark a production directory under a vague name such as `root`; use an explicit production label.
- If local and remote folders use different structures, use independent browsing rather than synchronized mode.

## Exercises with answers

1. **Does a bookmark bypass server permissions?**  
   **Answer:** No. It only helps you navigate to a path.

2. **When is synchronized browsing helpful?**  
   **Answer:** When local and remote directory structures correspond.

3. **What should you check before uploading after pane synchronization?**  
   **Answer:** Confirm the actual local and remote path bars.

## Challenge: avoid a wrong production upload

A bookmark named `site` points to staging, but you also have a production account. How should you reduce mistakes?

**Solution:** Rename bookmarks and profiles explicitly (`Staging - ...`, `Production - ...`), verify the selected profile and remote path before each upload, and use a harmless test file in staging. Do not rely only on pane alignment.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
