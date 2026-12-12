# Chapter 054: Server Firewall, Router, and NAT Configuration

## Allow the intended service only

A firewall rule should allow the required file-transfer listener and, for FTP/FTPS passive mode, the configured passive range. A router behind NAT may need to forward those ports to the server’s private address. The server address should remain stable on the local network, or forwarding can point to the wrong computer.

Restrict rules to intended source addresses when practical. Keep the Server administration interface reachable only from approved management devices or networks. Do not disable the firewall or create a broad “allow everything” rule to solve a connection problem.

## Test from the right location

A test from inside the same LAN may not prove that external access works. Some routers do not support hairpin NAT, where an internal client tries to reach the server’s public address. Test from an authorized external network, such as a managed remote client or VPN, and follow the organization’s security rules.

Example: local clients can connect using `192.168.x.x`, while internet clients need the public DNS name and router forwarding. If external data transfers fail but local login works, check the public address, forwarded ports, and passive settings.

## Exercises with answers

1. **Why assign a stable local address to a forwarded server?**  
   **Answer:** So router rules continue to point to the correct computer.

2. **Does a successful LAN test prove internet reachability?**  
   **Answer:** No. The public route, NAT, and external firewall still need verification.

3. **Should the admin interface be forwarded to the public internet?**  
   **Answer:** Generally no; restrict it to an approved management path.

## Challenge: write the narrow rule set

A Server uses one FTPS listener and a configured passive range. What firewall scope should be requested?

**Solution:** Allow the exact listener and passive range, forward them only to the stable Server address where required, and restrict source networks if policy allows. Keep admin access on a separate restricted route, then validate from an approved external client.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
