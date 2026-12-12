# Chapter 050: Shared Folders and Access Permissions

## Map remote folders to controlled data

A shared folder is a directory made available to an account or group. Configure only the paths users need. The remote path shown to a user may be a virtual view rather than the host computer’s full filesystem path. Avoid granting broad access to system folders, home directories, or unrelated customer data.

Permissions can include listing, reading, writing, creating directories, renaming, or deleting. The exact controls depend on Server version and underlying filesystem permissions. Both the server’s account policy and operating-system permissions can affect the result; allowing an action in one layer may not override a denial in another.

Example: an `Incoming` share may allow listing and upload but deny deletion. A `Reports` share may allow read/download but deny upload. Test each account with a client and confirm it cannot access a neighboring folder.

## Safe permission design

Start with no access, then add only required actions. Separate upload and download areas when roles differ. Use a test account to verify permissions. Avoid “full control” as a shortcut. Keep a record of who owns each shared path and what data it contains.

## Exercises with answers

1. **What is least privilege for a report downloader?**  
   **Answer:** Read/list and download access to only the report directory.

2. **Why might an allowed server permission still fail at the OS level?**  
   **Answer:** The underlying operating-system account or filesystem may deny access.

3. **How can you verify a user cannot access a neighboring directory?**  
   **Answer:** Test with that user’s account and confirm the restricted path is denied.

## Challenge: design shares for an exchange

External partners upload files; internal staff download and review them. Propose separate areas.

**Solution:** Provide a partner-specific incoming folder limited to create/upload and necessary listing; provide internal reviewers read/write access only to their review area; keep sensitive archives separate; disable broad delete/overwrite unless required; test with representative accounts and log access.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
