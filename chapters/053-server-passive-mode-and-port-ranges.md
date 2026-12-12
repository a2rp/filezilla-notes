# Chapter 053: Server Passive Mode and Port Ranges

## Why passive ports are needed

In passive FTP, the server tells the client where to open a data connection for a listing or file transfer. The server must have a configured range of passive ports, and those ports must be allowed through the host firewall and any router/NAT device. The server also needs to advertise an address reachable by external clients when it is behind NAT.

The control port alone is not enough. A client may log in successfully and then fail to list folders if the passive data path is blocked. FTPS encrypts FTP traffic but does not remove these networking requirements.

## Choose a controlled range

Use the Server version’s documented passive-mode setting. Choose a range approved by the network administrator, open only that range, and forward it to the correct server when using NAT. A range that is too small can limit simultaneous data connections; a huge unneeded range increases exposure. Document the chosen range and test it externally.

Example: a server advertises a passive port but the router forwards a different range. The control connection works, but data connections time out. Align server configuration, firewall allowance, and router forwarding.

## Exercises with answers

1. **Does opening only the FTP control port guarantee directory listings?**  
   **Answer:** No. Passive data ports may also need to be reachable.

2. **What if the server advertises a private LAN address to an internet client?**  
   **Answer:** The administrator must configure the correct reachable external address or supported mechanism.

3. **Should you open all ports as a permanent fix?**  
   **Answer:** No. Configure and allow only the required listener and data-port range.

## Challenge: troubleshoot a timeout

Clients can authenticate from outside but listings time out. The server is behind a router. What should the admin compare?

**Solution:** Compare the configured passive port range with host firewall rules and router forwarding; verify the server advertises a reachable external address; test from outside the LAN; inspect server and client logs. Keep the management interface separate and restricted.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
