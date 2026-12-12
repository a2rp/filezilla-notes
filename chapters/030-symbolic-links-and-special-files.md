# Chapter 030: Symbolic Links and Special Files

## What a symbolic link is

A symbolic link is a filesystem entry that points to another path. It is like a shortcut, but the server interprets it according to its operating system and account permissions. Some protocols or servers show links differently, and a client may not be able to follow or create them.

A link can point inside an allowed folder or outside it. For security, a server may restrict access through links that escape an assigned root. This is expected protection, not necessarily a bug. Be cautious when downloading a directory tree containing links: what appears to be one folder could refer to data elsewhere.

Other special entries may represent devices, sockets, or platform-specific metadata rather than ordinary files. Do not try to transfer them as if they were normal documents unless you know the purpose.

Example: `/site/current` may link to `/releases/2026-12`. If the server account is restricted to `/site`, the link may be visible but inaccessible. Ask the administrator before changing it.

## Exercises with answers

1. **Does a symbolic link always contain a copy of the target file?**  
   **Answer:** No. It points to another path.

2. **A link is visible but cannot be opened. What might explain it?**  
   **Answer:** The target may be outside the account’s allowed root or inaccessible due to permissions/server policy.

3. **Should special filesystem entries be deleted when unfamiliar?**  
   **Answer:** No. Ask the administrator first.

## Challenge: a link to a release folder

A remote `current` entry points to a release directory, but FileZilla reports permission denied. What is the safe next step?

**Solution:** Do not delete or replace the link. Ask the server owner to confirm the target path and account access. The server may intentionally prevent following links outside the assigned directory.

## References

- [RFC 959: File Transfer Protocol](https://datatracker.ietf.org/doc/html/rfc959)
