# Chapter 021: Upload, Download, and Transfer Folders

## Transfer one file

To upload, open the source folder in the local pane and the destination folder in the remote pane. Select the file and start the upload, often by dragging it to the remote listing or using a transfer command. To download, reverse the roles: select a remote source and send it to a local destination. Watch the queue until the result is final.

Example upload: local `C:\Practice\hello.txt` → remote `/incoming/hello.txt`. Example download: remote `/exports/data.csv` → local `D:\Practice\data.csv`. The source file remains in its original location when copying; a transfer is not automatically a deletion from the source.

## Transfer folders and multiple items

You can select more than one file or a folder, but large recursive transfers need planning. Check whether hidden files are included, whether the destination has enough storage, and whether overwrites may occur. For a website upload, preserve the folder structure when the application expects it. A folder uploaded into the wrong parent can create a nested path such as `/site/site/`.

A safe first transfer uses a uniquely named sample file. Confirm the remote destination and file afterward. For downloads, choose a local folder with enough disk space and avoid overwriting a newer local file.

## Exercises with answers

1. **What direction is an upload?**  
   **Answer:** From local computer to remote server.

2. **Before uploading a whole folder, what should you check?**  
   **Answer:** Destination path, folder structure, hidden-file/filter behavior, storage space, and overwrite policy.

3. **Does copying a file normally delete the source?**  
   **Answer:** No. A normal upload or download copies data; it does not itself remove the source.

## Challenge: publish a test page

Local `/Practice/site/index.html` must be copied to remote `/staging/site`. Describe the setup and verification.

**Solution:** Open the local `site` folder and remote `/staging/site` folder, confirm both paths, upload `index.html`, wait for a successful queue result, and verify the remote filename and size. Do not upload to production until the test is approved.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
