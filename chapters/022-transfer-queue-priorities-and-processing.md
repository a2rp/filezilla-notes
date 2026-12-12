# Chapter 022: Transfer Queue, Priorities, and Processing

## What the queue tells you

The transfer queue tracks files waiting to be transferred, currently transferring, successfully completed, or failed. It is a work list, not merely a progress decoration. Use it to see whether a multi-file job is still running and which items need attention. Tabs and labels may vary by version.

You can queue several files or directories and let the Client process them. Large queues are useful, but they increase the cost of a wrong destination. Before queuing a folder, confirm the local and remote paths and inspect filters. Pause or clear a queue only when you understand which tasks will be affected.

Example: queue five images for `/staging/gallery`. If four succeed and one fails, do not repeat the entire operation blindly. Inspect the failed item and retry only after correcting its cause. The successful transfers can be verified separately.

## Priorities and order

Some workflows let you control the order in which tasks are processed. Prioritize a small urgent file only if doing so does not disrupt a critical batch. FileZilla’s queue controls are not a substitute for a business scheduler or a guaranteed delivery system.

## Exercises with answers

1. **What does a failed queue item mean?**  
   **Answer:** That particular transfer did not complete successfully; inspect its error before retrying.

2. **Four of five queued files succeeded. Should you upload all five again?**  
   **Answer:** Not automatically. Identify and retry the failed file, then verify all expected destinations.

3. **What should you verify before queuing a whole directory?**  
   **Answer:** Destination path, folder structure, filters, overwrite behavior, and authorization.

## Challenge: reconcile a batch

You queued 20 reports. The queue shows 18 successful and 2 failed. What is your follow-up checklist?

**Solution:** Record the two filenames and exact errors; confirm the 18 successful files exist at the right destination; diagnose the two failures (permissions, connectivity, name, or storage); retry only after fixing the cause; then compare the expected list with the final remote contents.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
