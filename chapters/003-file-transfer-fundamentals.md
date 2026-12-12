# Chapter 003: File-Transfer Fundamentals

## Source, destination, and direction

A file transfer copies data from a **source** to a **destination**. Upload usually means local computer to remote server; download means remote server to local computer. A transfer can copy one file or many files and folders. Moving is different: a move removes the original after placing data elsewhere, so treat it as a higher-risk operation.

Example A: local `C:\Practice\photo.jpg` → remote `/incoming/photo.jpg` is an upload. Example B: remote `/reports/june.csv` → local `C:\Reports\june.csv` is a download. The arrows matter: a reversed drag can send a file in the wrong direction.

## Paths and names

A path tells a program where an item lives. Windows often displays paths such as `C:\Users\Sam\Documents`; Unix-like systems often use `/home/sam/docs`. A remote server may use a different operating system and a different path style. FileZilla shows the current folder and lets you navigate directories. Do not assume that a local folder name maps to an identical remote path.

Names may be case-sensitive on some servers: `Photo.jpg` and `photo.jpg` can be different. Spaces are valid in names, but unusual characters can cause compatibility problems. Preserve extensions when renaming, such as `.html` or `.jpg`.

## Copies, overwrites, and verification

If a destination already contains the same name, the software may ask whether to overwrite, rename, skip, or resume. Read the prompt. An overwrite can replace useful data. A successful queue result tells you the client completed its transfer, but critical workflows should also verify the destination’s name, size, timestamp, and, when available, a checksum.

## Exercises with answers

1. **You need to place local `index.html` on the remote website. What direction?**  
   **Answer:** Upload, from local source to remote destination.

2. **The server has `backup.zip`; you want a local copy. What direction?**  
   **Answer:** Download, from remote source to local destination.

3. **Why inspect an overwrite prompt?**  
   **Answer:** It may replace an existing destination file, possibly destroying the only good copy.

## Challenge: plan a safe transfer

You have local `C:\Practice\draft.txt` and remote `/shared/draft.txt`. You want a copy of the local file on the server but must preserve the remote file if it exists.

**Solution:** First inspect the remote folder. If the name exists, choose a deliberate new name such as `draft-local-copy.txt`; otherwise upload as `draft.txt`. Confirm the queue result and inspect the remote listing. Never blindly accept overwrite.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
