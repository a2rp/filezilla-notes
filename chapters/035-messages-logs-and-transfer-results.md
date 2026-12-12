# Chapter 035: Messages, Logs, and Transfer Results

## Read the connection log in order

The message log shows a sequence of client and server events: resolving the hostname, connecting, negotiating encryption, authenticating, changing directories, listing files, and transferring data. Read from the first relevant line to the error. The final error may be a consequence of an earlier failure.

The transfer queue answers a different question: which files completed, failed, or remain pending? Use the log to diagnose the connection stage and the queue to reconcile individual files. Do not assume a green connection indicator means every queued transfer succeeded.

Example: the log shows a successful login followed by “permission denied” on upload. Authentication worked; the account may lack write permission to that directory. Another example: TLS negotiation fails before login; investigate protocol mode and certificate configuration.

## Share logs safely

Logs can include hostnames, usernames, remote paths, IP addresses, and sometimes sensitive server responses. Remove credentials and private data before sharing. Include a timestamp and timezone so an administrator can find the matching server event. Share only through an approved support channel.

## Exercises with answers

1. **Where do you see a per-file transfer outcome?**  
   **Answer:** In the transfer queue.

2. **Log says login succeeded but upload is denied. What likely needs review?**  
   **Answer:** Destination permissions or account write access.

3. **What should you redact before posting a log?**  
   **Answer:** Passwords, tokens, private host/user/path details, and any sensitive server data.

## Challenge: prepare a useful support report

A remote listing fails. What information helps an admin without exposing secrets?

**Solution:** Give approximate timestamp/timezone, host or service identifier through the approved private channel, protocol and mode, network location, exact error text, and a short redacted log excerpt showing the sequence. Never include passwords or private keys.

## References

- [FileZilla logging](https://wiki.filezilla-project.org/Logging)
