# Chapter 016: Configure Explicit FTPS

## What explicit FTPS means

Explicit FTPS starts with an FTP connection and then requests TLS protection. It is still FTP with separate control and data connections, but those connections are protected according to the server’s configuration. The server administrator should specify that explicit TLS is required, along with host, port, and authentication details.

In Site Manager, select FTP as the protocol and choose the explicit FTP-over-TLS encryption mode offered by the installed Client. Then enter the host, port, username, and login type supplied by the admin. Do not select SFTP: it is a different protocol. The usual FTP control port is often 21, but an administrator may configure another port.

## Certificate verification

When prompted, inspect the TLS certificate. It should be valid for the expected host and issued or configured as the administrator describes. A self-signed certificate can be legitimate in a private lab, but its fingerprint must be verified through a trusted channel. Do not permanently trust an unexplained certificate warning.

Example: an admin says “explicit FTPS, hostname `uploads.example.test`, port 21.” Configure explicit FTPS, connect, verify the certificate, and check the log confirms TLS protection before entering sensitive data. If the log says TLS negotiation failed, verify the selected mode and server certificate rather than switching to unencrypted FTP.

## Exercises with answers

1. **Is explicit FTPS the same as SFTP?**  
   **Answer:** No. Explicit FTPS is FTP upgraded to TLS; SFTP uses SSH.

2. **What should happen if the certificate hostname is wrong?**  
   **Answer:** Stop and verify the host/certificate with the administrator.

3. **Does FTPS eliminate FTP data-port configuration?**  
   **Answer:** No. FTP’s control/data model remains, so firewall and passive-mode settings still matter.

## Challenge: diagnose a failed TLS handshake

The server owner confirms explicit FTPS, but the Client log reports a TLS negotiation failure. Name three checks.

**Solution:** Confirm the Client is set to explicit TLS rather than implicit TLS or SFTP; verify the host and port; inspect certificate validity and server TLS configuration. Ask the admin whether the server requires a particular TLS policy. Do not fall back to plain FTP with real credentials.

## References

- [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)
