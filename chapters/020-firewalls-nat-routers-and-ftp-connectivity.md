# Chapter 020: Firewalls, NAT, Routers, and FTP Connectivity

## Understand the path

A network connection can pass through the client computer’s firewall, a router, an internet service provider, a server firewall, and the server itself. NAT lets multiple private devices share a public address, but can complicate FTP data connections because FTP negotiates additional connection details.

For SFTP, the network path usually centers on the SSH service port chosen by the administrator. FTP and FTPS may require a control port plus a data-port strategy. Do not open broad inbound ranges without understanding what service needs them.

## Client-side and server-side checks

As a client user, check whether you are on the expected network, whether a VPN or proxy is required, and whether your local security software reports a block. Do not disable the firewall entirely as a shortcut. Ask the server/network administrator to verify server listening ports, passive ranges, public-address advertisement, and router forwarding.

Example: a server accepts logins from the office LAN but not from outside. It may be listening only on a private interface or lack router/firewall rules. Another example: SFTP works but FTPS listing fails; the SSH port is reachable, while FTP’s data ports may not be.

## Exercises with answers

1. **Should you turn off your firewall permanently to fix a failed transfer?**  
   **Answer:** No. Identify the required connection and create only an approved narrow rule if needed.

2. **Why can an FTP connection need more than one reachable port?**  
   **Answer:** It uses a control connection and separate data connections.

3. **SFTP works but FTPS listing fails. What might differ?**  
   **Answer:** FTPS may require additional data ports and passive-mode configuration.

## Challenge: write an admin report

A user can log in with FTPS but directory listings time out from home. What useful facts should they send the administrator?

**Solution:** Provide timestamp and timezone, hostname/profile name (without password), exact protocol/mode, network location (home/VPN), whether login succeeds, the precise listing error and relevant redacted log lines, and whether a permitted passive-mode test changes the symptom. Ask the admin to check advertised address, passive range, and firewall/NAT rules.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
