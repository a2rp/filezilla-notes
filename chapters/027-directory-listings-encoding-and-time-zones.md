# Chapter 027: Directory Listings, Encoding, and Time Zones

## Reading a remote listing

A directory listing is the server’s description of names and metadata such as size, date, and permissions. FileZilla requests this information and displays it in the remote pane. Different servers may format dates, owners, and permissions differently. A listing can also be incomplete if the account lacks access or the server is still returning results.

Filenames may contain characters outside basic English. The client and server need compatible character encoding to display them correctly. If names appear as strange symbols, do not rename or overwrite files based on a misread name. Ask the administrator which encoding the server expects and use the appropriate setting if available.

## Dates are not always comparable

The server and local computer may use different time zones or clock settings. A timestamp that appears several hours different does not automatically mean the transfer is wrong. Compare file size, known update time, and, when possible, checksum. Ask which time zone the server uses.

Example: a file uploaded at 09:00 local time appears as 16:00 remotely. If the server uses UTC+7 and your computer uses UTC, that may be the same moment. Verify before uploading again.

## Exercises with answers

1. **Odd-looking filename characters appear. Should you immediately rename the file?**  
   **Answer:** No. First confirm the correct encoding and actual filename.

2. **Remote timestamps differ by a fixed number of hours. What could explain it?**  
   **Answer:** Different time zones or clock settings.

3. **What can help verify two copies beyond timestamps?**  
   **Answer:** File size and, when available, a checksum.

## Challenge: resolve a display mismatch

A remote file appears to have a newer date but the size matches an old local copy. What should you verify?

**Solution:** Confirm server and local time zones, check the exact filename and size, inspect the transfer result, and compare checksums or file contents if possible. Do not rely on a timestamp alone.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
