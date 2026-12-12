# Chapter 033: Search for Files and Directories

## Search instead of browsing forever

The Client’s search tools can help locate a file in a large local or remote tree. Search options may include a starting directory, filename pattern, size or date conditions, and whether to recurse into subdirectories. Exact options depend on protocol and version; remote search may require the server to list many directories and can take time.

Begin from the narrowest useful folder. Searching an entire server can be slow and may expose names you are not authorized to access. Use exact spelling and capitalization when possible. A pattern such as `*.csv` can match many results; inspect the full path before opening or transferring one.

Example: you need `june.csv` but do not know its subfolder. Search within `/reports/2026`, then confirm whether the result is `/reports/2026/approved/june.csv` or a similarly named draft elsewhere.

## Search results need context

A result name alone is not enough. Check its path, size, timestamp, and account permissions. Avoid editing or overwriting a result until you confirm it is the intended file. Some servers may not support every search condition.

## Exercises with answers

1. **Why search inside a specific folder instead of the server root?**  
   **Answer:** It is faster and limits irrelevant or unauthorized results.

2. **Two results are named `report.csv`. What should distinguish the correct one?**  
   **Answer:** Their complete paths and relevant metadata, confirmed against the task.

3. **Can every remote server support every search filter?**  
   **Answer:** No. Capabilities vary by protocol and server.

## Challenge: locate the approved copy

Search returns `/draft/report.csv` and `/approved/report.csv`. The task asks for the approved report. What do you transfer?

**Solution:** Verify the full path `/approved/report.csv`, check metadata or approval context, then download that exact result. Do not choose by filename alone.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
