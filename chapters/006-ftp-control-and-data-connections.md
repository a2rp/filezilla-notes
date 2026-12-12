# Chapter 006: FTP Control and Data Connections

## Two kinds of connection

FTP-based connections use a control connection for commands and a data connection for directory listings and file contents. Think of the control channel as the conversation (“show this folder”) and the data channel as the delivery (“here are the names” or “here is the file”). Encryption with FTPS protects FTP traffic, but does not remove the need to configure the data path.

A practical symptom follows: the login can succeed and the server can even accept a directory-change command, yet a listing or upload may stall. That does not necessarily mean the password is wrong. Read the log to identify which step failed.

## Active and passive at a high level

With active mode, the server connects back to a client-side address/port for data. NAT and client firewalls can make that difficult. With passive mode, the server tells the client which server-side port to connect to. The client starts that connection, which often works better behind a typical client router. The server still needs an appropriate passive range and firewall rules.

A mode setting alone cannot repair a blocked network. For example, choosing passive mode in the client will not help if the server advertises a private LAN address to an internet client or if its passive ports are blocked.

## Example troubleshooting sequence

1. Confirm the hostname, protocol, and authentication.
2. Check whether the control connection and login succeeded.
3. Note whether the error occurs at directory listing or file transfer.
4. Confirm the agreed active/passive mode.
5. Have the server/network administrator check advertised addresses, port ranges, and firewall/NAT rules.

## Exercises with answers

1. **Which channel normally carries the file bytes?**  
   **Answer:** The data connection.

2. **A remote directory cannot list, but the login succeeded. What broad category may be failing?**  
   **Answer:** The FTP data connection or its network configuration.

3. **Does passive mode remove the need for server firewall rules?**  
   **Answer:** No. The server’s passive data ports must be reachable.

## Challenge: classify the log sequence

A log shows “connected,” “user logged in,” then “directory listing timed out.” Is it most likely an authentication failure or a data-path failure? What should you inspect?

**Solution:** It is more likely a data-path failure. Check passive/active mode, the server’s advertised address, and firewall/router rules for the relevant data ports; use the precise log text to narrow the cause.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
