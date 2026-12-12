# Chapter 056: Server Logs, Events, and Monitoring

## Why logs matter

Server logs help answer who connected, when, from where, which account was used, and whether an operation succeeded or failed. The exact fields depend on configuration and release. Logs support troubleshooting and audit, but they may contain personal data, hostnames, usernames, IP addresses, and file paths.

Set a retention period and access policy. Protect logs from unauthorized reading or modification. Avoid logging secrets; if a credential appears unexpectedly, treat it as exposed and correct the configuration. Coordinate server timestamps and time zones so client and server events can be correlated.

## Monitor health

Useful operational signals include service availability, failed logins, repeated permission errors, disk space, transfer failures, and certificate expiry. A spike in failures may indicate a network change or abuse. Monitoring should alert the right operator without sending sensitive log content to public channels.

Example: a user reports a timeout at 10:15. Search the server log around that time, accounting for timezone differences. Compare the user’s redacted Client log and check whether the server received a data connection.

## Exercises with answers

1. **Should every staff member have unrestricted access to server logs?**  
   **Answer:** No. Restrict logs to people with an operational or audit need.

2. **Why include timezone in a support report?**  
   **Answer:** It helps match client and server events accurately.

3. **What can repeated failed logins indicate?**  
   **Answer:** Mistyped credentials, stale clients, or possible unauthorized attempts; investigate rather than assuming.

## Challenge: create a monitoring checklist

List five signals for a small file-transfer server.

**Solution:** Service availability; authentication failures; transfer success/failure counts; disk space; TLS certificate expiry; abnormal connection volume; backup status are useful signals. Define alert thresholds and who responds.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
