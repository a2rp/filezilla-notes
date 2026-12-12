# Chapter 038: Interface Preferences and Layout

## Make the workspace easier to use

FileZilla Client provides preferences for appearance, panels, transfers, connections, and file handling. The names and locations of options can vary by release. Change settings to solve a clear problem, then test them. Avoid changing several unrelated preferences at once.

A useful layout keeps the local pane, remote pane, log, and queue visible. Resize panels so that paths and filenames are readable. If the queue is hidden, restore it from the View menu. Sort by name or size only when it helps; sorting does not change the underlying files.

## Preferences that affect behavior

Transfer type, overwrite actions, connection limits, timeout, and default directories can change what happens when you connect or transfer. Document non-default settings that matter to a team. If a transfer behaves unexpectedly, review recent preference changes and compare against a known-good profile.

Example: setting the default local folder to `C:\Practice` reduces navigation during a lesson. A shared production computer should use an approved path and avoid storing files in a personal downloads folder.

## Exercises with answers

1. **Does sorting the remote list rename files?**  
   **Answer:** No. Sorting changes the display order only.

2. **Why document a non-default overwrite rule?**  
   **Answer:** It can affect whether existing destination files are replaced.

3. **A panel disappeared. What should you try before reinstalling?**  
   **Answer:** Restore it through the View/layout options.

## Challenge: create a learner-friendly layout

You need a layout for routine practice. Which areas should remain visible and why?

**Solution:** Keep local and remote panes visible to confirm source and destination, the message log for connection stages, and the transfer queue for per-file results. Adjust widths to read full paths and names, then save or retain the preference as appropriate.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
