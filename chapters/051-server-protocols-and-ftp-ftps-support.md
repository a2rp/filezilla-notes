# Chapter 051: Server Protocols and FTP/FTPS Support

## Match protocol on both ends

The client and server must speak the same protocol. FileZilla Server is intended for FTP-based file transfer, including secure FTP over TLS options supported by the installed version. SFTP is a separate SSH protocol; do not assume FileZilla Server implements it. If users need SFTP, provide an SSH/SFTP server or a different approved service.

The Server’s supported TLS modes, settings, and defaults can change with releases. Before deployment, check the current version’s official documentation and release notes. Configure encryption deliberately and test with a matching Client profile.

## FTP and FTPS

Plain FTP does not protect credentials or file data. FTPS adds TLS protection to the FTP connection. Explicit TLS negotiation is commonly used; select the mode supported and configured by the server. Certificate identity and FTP data-channel behavior still need attention. FTPS does not remove firewall/passive-port requirements.

Example: a Client profile set to SFTP will not connect to a FileZilla Server FTP listener, even if both use the same hostname. Use the supported FTPS option or configure a separate SFTP service.

## Exercises with answers

1. **Can changing a Server port to 22 make its FTP service SFTP?**  
   **Answer:** No. SFTP requires an SSH-based protocol implementation.

2. **What risk does plain FTP create?**  
   **Answer:** Credentials and data may be readable on the network.

3. **Does FTPS remove the need to configure passive ports?**  
   **Answer:** No. FTP’s data connection still needs reachable network configuration.

## Challenge: select a compatible client profile

Your server is configured for FTP with explicit TLS, while the learner selects SFTP. What should they change?

**Solution:** Create or edit the profile to use the server’s configured explicit FTPS mode, host, port, and account. Verify the TLS certificate. Do not weaken the server to plain FTP just to match the mistaken profile.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
