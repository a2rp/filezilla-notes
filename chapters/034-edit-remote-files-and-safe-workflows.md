# Chapter 034: Edit Remote Files and Safe Workflows

## How remote editing works

When you use a file-edit action, the Client may download a temporary copy, open it in a configured editor, and send the changed file back after editing. The exact behavior depends on preferences, file type, and protocol. A successful save in the editor does not always mean the upload back to the server has completed.

For important files, prefer a controlled workflow: download a copy, preserve the original, edit locally, test the result, then upload to a staging location or use a reviewed deployment process. If editing directly, confirm every prompt about uploading changes and watch the transfer queue.

Example: open `config.txt` remotely. The editor modifies a temporary local copy. On save, FileZilla may prompt to upload the changed version. Check the destination path and overwrite warning before approving.

## Avoid conflicting edits

Another user may change the remote file while you are editing. If you upload your older copy, you can overwrite their newer work. Coordinate ownership or use version control for source code and configuration. Do not edit binary formats with a text editor.

## Exercises with answers

1. **Does pressing Save in an external editor prove the remote file changed?**  
   **Answer:** No. The upload-back step must also finish successfully.

2. **Why use staging for a production configuration edit?**  
   **Answer:** It allows review and testing before affecting live service.

3. **What risk exists if a colleague edits the same remote file?**  
   **Answer:** Your upload may overwrite their newer changes.

## Challenge: safe edit a live page

You need to correct a typo in a production HTML page. Give a cautious procedure.

**Solution:** Confirm authorization, download and back up the page, edit and preview locally, coordinate with other editors, upload to the exact intended path, review the overwrite prompt, wait for a successful queue result, then verify the live file/content and retain a rollback copy.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
