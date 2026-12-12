# Chapter 009: Local and Remote File Navigation

## Two sides, two file systems

The local pane browses the computer running FileZilla. The remote pane browses the server. Each side has its own path bar and folder list. Double-click a directory to open it; use the parent-folder entry or path field to move upward or enter a known path. Exact controls can differ slightly by version.

Local and remote paths may look different. For example, a local Windows path can be `D:\Practice\site`, while the corresponding server folder may be `/srv/www/site`. They do not need matching names. Server permissions can also hide folders or prevent entry.

## Select carefully

A single click usually selects an item; double-clicking a folder opens it. Use multi-select only after confirming which side has focus. To transfer, drag from source to destination or use the transfer command. Always verify the source and destination path before acting. If you cannot enter a remote directory, do not assume it is missing; your account may lack permission.

Example: open local `D:\Practice\site` on the left and remote `/public_html` on the right. Uploading `home.html` then copies it between those two current folders. If you open `/backup` instead, the same action sends the file to the wrong place.

## Hidden files and path spelling

Some servers contain hidden configuration files. They may be hidden by default or excluded by filters. A leading dot is commonly used for hidden names on Unix-like systems. Case sensitivity also varies: use the exact capitalization supplied by the administrator.

## Exercises with answers

1. **Which pane should contain the upload source?**  
   **Answer:** The local pane; the destination is selected in the remote pane.

2. **Local path is `C:\Work`; remote path is `/home/lee/work`. Is that necessarily a problem?**  
   **Answer:** No. The two machines may use unrelated path conventions.

3. **A remote folder refuses to open. Name two sensible checks.**  
   **Answer:** Confirm the path spelling and ask whether the account has permission. Also review the server message.

## Challenge: map the paths

You need to download remote `/reports/annual.csv` into local `C:\Users\Asha\Downloads`. What must be open on each side?

**Solution:** On the remote side, open `/reports` and select `annual.csv`. On the local side, open the Downloads folder. Start a download and verify that the local file appears there.

## References

- [Using FileZilla](https://wiki.filezilla-project.org/Using)
