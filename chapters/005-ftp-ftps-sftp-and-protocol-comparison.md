# Chapter 005: FTP, FTPS, SFTP, and Protocol Comparison

## Three names, three meanings

- **FTP** is the original File Transfer Protocol. It does not encrypt traffic by itself.
- **FTPS** is FTP protected with TLS. It still uses FTP’s control/data connection model, so network configuration can involve multiple ports.
- **SFTP** is SSH File Transfer Protocol. It runs through SSH and is not a secure version of FTP; it is a different protocol.

The names are easy to confuse. Ask the server administrator which protocol and port are supported. A server address alone does not tell you whether it expects FTP, FTPS, or SFTP.

## Choosing a protocol

Prefer the secure protocol provided by the server. For a normal FTP host, choose the exact FTPS mode the administrator specifies. For an SSH file-transfer host, choose SFTP and use the supplied SSH username and authentication method. Do not silently switch to plain FTP when a secure connection fails; find the cause instead.

Example: if an admin gives you “SFTP, host `files.example.test`, port 22, SSH key required,” create an SFTP site and configure the key. Do not select FTP and merely type port 22. Another example: “FTP over explicit TLS” means choose FTP with explicit TLS in the encryption setting, not SFTP.

## Security checks

For SFTP, verify the server host key the first time and investigate unexpected key changes. For FTPS, validate the TLS certificate and hostname. Accepting an unknown or changed identity without checking can connect you to an impostor. Secure transport also does not replace good account permissions or careful destination checks.

## Exercises with answers

1. **Which protocol is FTP protected by TLS?**  
   **Answer:** FTPS.

2. **Is SFTP FTP with encryption added?**  
   **Answer:** No. SFTP is a separate protocol carried over SSH.

3. **The server says “SFTP on port 22.” What should you select?**  
   **Answer:** SFTP, then use the assigned authentication method and verify the host key.

## Challenge: match the instructions

Match each admin note: (a) “SSH key, SFTP”; (b) “FTP with explicit TLS”; (c) “FTP only on isolated test network.”

**Solution:** (a) SFTP; (b) FTPS with explicit TLS; (c) plain FTP only for that controlled test case. Do not reuse an exposed password on the unencrypted test connection.

## References

- [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)
