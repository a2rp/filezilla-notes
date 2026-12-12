# Chapter 029: File Permissions, Ownership, and chmod

## Permissions in simple terms

A server may control who can read, write, or execute a file. On Unix-like systems, permissions are often described for the owner, group, and everyone else. FileZilla can display permissions and, when supported and authorized, request a change. The server ultimately decides whether the account is allowed to make that change.

`chmod` is a common Unix command for changing permission bits. A numeric value such as `644` is often used for a regular web file and `755` for a directory or executable script, but these are examples, not universal rules. Directories need execute/search permission to be entered. Granting write permission to everyone can create a security risk.

## Change only what is needed

Before changing permissions, check the application’s documented requirement and record the current setting. Avoid recursive permission changes unless you understand their scope. A wrong recursive change can break a site or expose private data. File ownership may be separate from permission bits and may require an administrator.

Example: a page returns “permission denied.” Do not immediately set everything to `777`. Confirm the account, file owner, directory traversal permissions, and expected access policy with the server administrator.

## Exercises with answers

1. **Does `777` grant broad access?**  
   **Answer:** Yes. It generally grants read/write/execute permissions to owner, group, and others and is unsafe as a casual fix.

2. **Can FileZilla change ownership just because it can display permissions?**  
   **Answer:** No. Ownership changes require server support and sufficient privileges.

3. **Why record original permissions before editing?**  
   **Answer:** So you can restore the prior state if the change causes a problem.

## Challenge: fix a denied page safely

A website file cannot be read by the web service. Describe a safe investigation.

**Solution:** Check the server error, file owner, parent-directory traversal permissions, and the application’s required permissions. Ask the admin for the minimum allowed change, record current values, change only the necessary file or folder, and test. Do not apply broad recursive `777` permissions.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
