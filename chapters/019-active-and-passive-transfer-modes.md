# Chapter 019: Active and Passive Transfer Modes

## Why there are two modes

FTP uses a control connection plus data connections. Active and passive modes describe which side initiates the data connection. In active mode, the server connects back toward the client. In passive mode, the server provides an address/port and the client connects outward to it.

Clients behind NAT or strict firewalls commonly find passive mode easier because outbound connections are usually allowed. However, the server must advertise a reachable public address when needed and permit its passive port range. Active mode can work in controlled networks where the client can accept the server’s inbound data connection.

## Choose based on the network

Use the mode recommended by the server administrator. If listings or transfers fail, test the other mode only when permitted and record the result. Randomly switching modes can hide a server-side configuration problem. SFTP does not use FTP active/passive modes.

Example: a home user can log in to an FTP server but cannot list directories. Passive mode may help if the server is configured with a reachable passive range. If the server returns a private address such as a LAN-only address to an internet client, the administrator needs to correct the server’s external-address configuration.

## Exercises with answers

1. **In passive mode, who initiates the data connection?**  
   **Answer:** The client initiates an outbound connection to the server’s selected passive port.

2. **Does changing the Client to passive mode configure the server’s firewall?**  
   **Answer:** No. Server-side passive ports and address advertisement must also be correct.

3. **Does SFTP have FTP active and passive modes?**  
   **Answer:** No. Those are FTP data-connection modes.

## Challenge: pick a likely first test

A laptop is behind a home router; FTP login works but listing times out. Which mode is a reasonable test, and what must the server have configured?

**Solution:** Passive mode is a reasonable test. The server needs a reachable advertised address and an allowed passive-port range. The exact log and admin configuration still determine the fix.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
