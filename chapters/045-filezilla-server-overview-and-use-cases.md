# Chapter 045: FileZilla Server Overview and Use Cases

## What Server does

FileZilla Server accepts file-transfer connections from clients and provides access to configured directories. It is separate from FileZilla Client. The Server product is currently distributed for Windows in the project’s official download listing; verify the current supported platform and release before planning a deployment.

A server administrator configures the listening service, user accounts, shared folders, permissions, encryption, network reachability, and logs. A client can connect only if the service is reachable and the account is authorized. Server setup is more than installing a program: it exposes a network service and therefore requires careful security decisions.

## Suitable learning use cases

A local lab can teach client/server concepts using harmless files and limited network exposure. A small private exchange may be reasonable when an administrator can maintain accounts and security. For a public production service or sensitive data, compare managed alternatives and obtain security review; a desktop server is not automatically appropriate for every environment.

FileZilla Server supports FTP and FTP over TLS configurations; do not assume it is an SFTP server. SFTP is based on SSH and requires a server that implements SSH file transfer. Confirm supported protocol details for the installed Server version.

## Exercises with answers

1. **Does installing FileZilla Client create a server other people can connect to?**  
   **Answer:** No. Client and Server are separate products.

2. **Is FileZilla Server automatically an SFTP server?**  
   **Answer:** No. Confirm supported protocols; SFTP requires SSH-based server support.

3. **Name three responsibilities of a server administrator.**  
   **Answer:** User access, folder permissions, encryption, network/firewall setup, updates, or logging.

## Challenge: decide whether to self-host

A team wants to exchange confidential customer files over the internet. What must be considered before choosing FileZilla Server?

**Solution:** Assess current platform/version support, secure FTPS configuration, user and folder isolation, certificate management, firewall/NAT, monitoring, backups, updates, incident response, and compliance. Get security approval and compare managed services; do not expose a default or unreviewed server.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/Documentation)
