# Chapter 026: Transfer Settings, Timeouts, and Retries

## What a timeout means

A timeout is the period a program waits for a response before treating a connection or operation as unresponsive. A too-short timeout can interrupt slow but healthy networks. A very long timeout can make failures appear to hang. Use the server or network administrator’s recommendation where available.

Retries can recover from temporary interruptions, but repeated retries do not fix a wrong password, blocked port, missing permission, or incorrect host. Identify the failure stage before changing settings. Avoid unlimited retry loops against a server that may be rate-limiting the account.

Example: a long upload fails once when Wi-Fi briefly drops. A retry after connectivity returns may work. If every attempt immediately reports “permission denied,” retrying is pointless; the destination permissions or account must be corrected.

## Timeouts and keep-alive

Some settings send periodic signals or keep a connection from being considered idle. These options cannot guarantee that a router or server will keep a session open. Configure them only when the network requires it and the server permits it. A keep-alive does not prove that data is still being transferred.

## Exercises with answers

1. **A timeout happens on every connection attempt because the host is misspelled. Will increasing timeout solve it?**  
   **Answer:** No. Correct the hostname.

2. **When is retry reasonable?**  
   **Answer:** After a temporary interruption has ended and the transfer can safely resume or restart.

3. **What does “permission denied” usually call for?**  
   **Answer:** Verify account and directory permissions, not more retries.

## Challenge: choose a response

A transfer stops once during a network outage, then the network returns. Another transfer fails instantly with “access denied.” What is the next step for each?

**Solution:** For the interrupted transfer, inspect the partial file and retry/resume if safe and supported. For “access denied,” stop retrying and ask the server administrator to confirm the account’s rights and destination folder.

## References

- [FileZilla Site Manager](https://wiki.filezilla-project.org/Site_Manager)
