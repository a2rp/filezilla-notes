# Chapter 014: Trusting Host Keys and TLS Certificates

## Server identity matters

Encryption protects a connection only when you know who you are connecting to. SFTP uses SSH host keys to identify the server. FTPS uses TLS certificates. On a first connection, the Client may ask whether to trust an identity. Compare the fingerprint or certificate details with information obtained from the server administrator through a trusted channel.

A changed identity warning is important. A server may have been legitimately rebuilt or its certificate renewed, but an attacker or misconfiguration can also cause a change. Do not blindly accept a new key just to make the warning disappear. Ask the administrator to confirm the new fingerprint or certificate and why it changed.

## Host key versus user key

An SSH host key identifies the server to the client. A user’s SSH key authenticates that user to the server. They are different keys with different owners and purposes. For FTPS, the server certificate identifies the TLS endpoint and should match the expected hostname and trust chain.

Example: your SFTP login works on one day, then the Client warns that the host key changed. Stop. Verify the new host-key fingerprint with the admin using a known phone number or established internal channel. If it matches and the change is explained, update the trusted record according to policy.

## Exercises with answers

1. **What does an SSH host key identify?**  
   **Answer:** The server endpoint, so the client can detect identity changes.

2. **What does the user’s private key do?**  
   **Answer:** It can authenticate the user; it is not the server’s identity key.

3. **A certificate warning says the hostname does not match. Should you continue?**  
   **Answer:** Stop and verify the host and certificate with the administrator.

## Challenge: verify a changed key

A hosting provider announces a maintenance window and a new SFTP host-key fingerprint. Your Client shows the same new fingerprint afterward. What should you check?

**Solution:** Confirm that the announcement came from the real provider through a trusted channel, compare the complete fingerprint exactly, verify the maintenance explanation and hostname, then accept/update the identity only according to policy. If any detail differs, do not connect.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
