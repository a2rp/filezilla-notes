# Chapter 042: Client Security and Credential Safety

## Protect the account and the computer

Use a secure protocol and verify the server identity. Protect the operating-system account that stores FileZilla settings, keys, and downloaded files. Use a screen lock, supported security updates, and a separate account for work when policy requires it. Never share a private key, password, or saved-credential export in a public issue.

Use least privilege: connect with an account that can perform only the tasks you need. A read-only account is safer for downloads; an upload account should be limited to the intended destination. Avoid using an administrator account for routine file transfers.

## Avoid accidental exposure

Before uploading, inspect the source and destination. Do not send secrets, private keys, environment files, database dumps, or personal data to a public web folder unless explicitly authorized and designed for that purpose. Check overwrite prompts and hidden-file filters. Redact logs before sharing because they may reveal hosts, usernames, paths, or IP addresses.

Example: a project folder contains `.env` with a database password. A filter or drag-select could include it. Exclude it from the upload and store production secrets through the application’s approved secret-management method.

## If something goes wrong

If credentials may have leaked, tell the service owner immediately. Rotate passwords or revoke keys; deleting a local copy does not undo exposure. If you accidentally upload a secret, ask the administrator to remove it and treat it as compromised.

## Exercises with answers

1. **Why use a separate low-privilege upload account?**  
   **Answer:** It limits the damage if credentials are misused or a mistake occurs.

2. **A `.env` file contains credentials. Should it go in a public web directory?**  
   **Answer:** No.

3. **What if a private key appears in a public support post?**  
   **Answer:** Treat it as compromised and have its authorization revoked; create and authorize a replacement.

## Challenge: pre-upload safety check

Before sending a folder to a public site, list five things to verify.

**Solution:** Confirm authorization; exact local source; exact remote destination; no secrets/private data; correct filters and hidden files; overwrite policy; secure protocol and verified server identity. Then monitor the queue and inspect the result.

## References

- [FileZilla security documentation](https://wiki.filezilla-project.org/Documentation)
