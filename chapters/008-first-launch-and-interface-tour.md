# Chapter 008: First Launch and Interface Tour

## Find the main work areas

When FileZilla Client opens, locate the local pane, remote pane, message log, and transfer queue. The local pane represents your computer. The remote pane represents the server after a connection is established. The log reports connection steps and server replies. The queue lists transfers waiting, running, successful, or failed.

The toolbar and menu provide connection, transfer, and configuration commands. Some layouts allow panes to be resized or shown and hidden. If a panel seems missing, inspect the View menu and restore the normal layout rather than reinstalling the program.

## Read the screen before acting

Before a transfer, identify both current folders. Look at the path shown above each file list. Highlighting a file is not the same as selecting a destination folder. A status line may show a successful connection while the queue still contains unfinished work. Use all of the screen areas together.

Example: the message log says “logged in,” but the remote listing is empty. Check whether the server returned an empty folder, whether a listing failed, or whether you opened the wrong remote path. The log and queue provide different clues.

## A first safe tour

1. Open the Client without connecting.
2. Find a harmless local practice folder on the left.
3. Observe the path and file names.
4. Connect only to a server you are authorized to use.
5. Confirm the remote path before transferring anything.
6. Watch the queue until the task has a final result.

Do not paste passwords into screenshots or share logs without checking them for private hostnames, usernames, and paths.

## Exercises with answers

1. **Where do you usually see your own computer’s files?**  
   **Answer:** In the local site pane.

2. **Where do connection replies appear?**  
   **Answer:** In the message log.

3. **A file is still transferring. Which area shows its progress?**  
   **Answer:** The transfer queue.

## Challenge: diagnose a confusing screen

You see a successful login message, a remote folder path you do not recognize, and no failed queue items. What should you do before uploading?

**Solution:** Stop and confirm the intended remote directory with the server owner. Navigate to the correct folder and verify the displayed path. A successful login does not prove that the currently open folder is the right destination.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
