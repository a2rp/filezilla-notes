# Chapter 062: Troubleshoot Server Connectivity and Transfers

## Find the failing layer

Troubleshooting is a sequence, not a guessing game. Check whether the Server process is running, the client can resolve and reach the host, the correct listener is open, secure negotiation succeeds, authentication works, the requested directory is available, and the data transfer completes. Record which step fails.

- Cannot resolve name: verify DNS/hostname.
- Connection refused: verify listener, host, port, firewall, and service state.
- Timeout: inspect routing, firewall, NAT, and passive ports.
- TLS error: check mode, certificate name/expiry, trust, and server policy.
- Login denied: verify account status and authentication configuration.
- Listing or transfer fails after login: check data path, directory permissions, quota, and disk space.

## Compare client and server evidence

Use the timestamp and timezone to correlate redacted Client logs with Server logs. Do not send passwords, private keys, or unredacted personal data. Change one setting at a time and repeat a small controlled test. Avoid opening all ports or disabling protection.

Example: external users can log in but cannot list files; LAN users work. Check the external passive address, configured port range, host firewall, router forwarding, and any ISP restrictions.

## Exercises with answers

1. **The server is running, but users get “connection refused.” Name likely checks.**  
   **Answer:** Correct host/port, listener binding, host firewall, and whether the service is actually listening.

2. **Login works, listing times out. What category is likely?**  
   **Answer:** Data connection/network path or directory access.

3. **Why correlate timestamps?**  
   **Answer:** To match client reports with the correct server events.

## Challenge: make a triage report

External FTPS clients authenticate but uploads fail. What evidence and checks belong in the report?

**Solution:** Include timestamp/timezone, protocol and TLS mode, source network, exact error and redacted client log, account role, destination path, and whether downloads/listings work. Check server logs, passive address/ports, firewall/NAT forwarding, write permission, quota, and disk space. Test a small non-sensitive file after correcting one cause.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
