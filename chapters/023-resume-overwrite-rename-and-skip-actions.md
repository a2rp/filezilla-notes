# Chapter 023: Resume, Overwrite, Rename, and Skip

## Handle a name collision deliberately

When a destination already contains the same filename, the Client may offer actions such as overwrite, resume, rename, or skip. The exact choices depend on protocol and file state. These actions have different consequences:

- **Overwrite** replaces the destination contents.
- **Resume** continues a partial transfer when the server supports it and the partial file is compatible.
- **Rename** preserves both versions under different names.
- **Skip** leaves the destination untouched and does not transfer that item.

Do not choose “always overwrite” for a batch unless you have confirmed that every collision should be replaced. A resume is not always safe: if the existing partial file is stale or unrelated, the resulting file may be corrupt.

Example: remote `report.pdf` is an older approved version and local `report.pdf` is a new draft. If you need both, rename the upload to `report-draft.pdf`; if the new version is approved and should replace the old one, verify backups and choose overwrite intentionally.

## Recovering a partial transfer

If a network interruption leaves a partial file, inspect its name, size, and timestamp. Confirm the source is still the same file. Resume only when supported and appropriate. Otherwise delete or rename the partial destination only if you have permission, then start again.

## Exercises with answers

1. **Which action preserves both old and new files?**  
   **Answer:** Rename, using a distinct destination name.

2. **Should you automatically resume every partial transfer?**  
   **Answer:** No. Verify that the partial file corresponds to the same source and that resume is supported.

3. **What does Skip do?**  
   **Answer:** It leaves the destination as it is and does not send that item.

## Challenge: choose a collision action

The server has `invoice.csv`; your local file has the same name but is an unapproved draft. What should you do?

**Solution:** Do not overwrite the approved remote file. Skip the transfer or rename the local draft to a clearly marked name in an authorized test folder. Get approval before replacing production data.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
