# Chapter 068: FileZilla and File-Transfer Glossary

- **Active mode:** FTP data mode where the server initiates a connection back to the client.
- **Authentication:** Proving an account’s identity, for example with a password or SSH key.
- **Bookmark:** A saved local or remote path that helps return to a folder.
- **Certificate:** A signed identity document used by TLS to identify a server.
- **Checksum:** A value calculated from file contents to help verify data integrity.
- **Client:** A program that initiates a connection to a service; FileZilla Client is the transfer app.
- **Control connection:** FTP connection used for commands and replies.
- **Data connection:** FTP connection used for directory listings or file contents.
- **Destination:** The location where transferred data is written.
- **FTP:** File Transfer Protocol; unencrypted unless protected by another mechanism such as TLS.
- **FTPS:** FTP protected with TLS; it retains FTP’s control/data connection model.
- **Host key:** An SSH identity key used to recognize an SFTP server.
- **Local site:** The computer and folders on which FileZilla Client is running.
- **NAT:** Network Address Translation, commonly used by routers to share a public address.
- **Passive mode:** FTP data mode where the client initiates a connection to a server-provided port.
- **Port:** A numbered endpoint used by a network service.
- **Private key:** Secret half of an SSH key pair; protect it and never share it.
- **Protocol:** Rules that define how software communicates, such as FTP, FTPS, or SFTP.
- **Proxy:** An intermediary that forwards network requests according to its configuration.
- **Queue:** The list of pending, active, successful, or failed transfers.
- **Remote site:** The server and folders displayed after connecting.
- **Resume:** Continue a partial transfer when the protocol/server supports it and the partial data is compatible.
- **Server:** A service that accepts client connections and provides configured resources; FileZilla Server accepts FTP-based connections.
- **SFTP:** SSH File Transfer Protocol; separate from FTP and carried over SSH.
- **Site Manager:** The Client feature for saving named connection profiles.
- **Source:** The file or folder from which a copy is made.
- **TLS:** Transport Layer Security, used to encrypt and authenticate network connections.
- **Upload:** Copy from the local computer to a remote server.
- **Download:** Copy from the remote server to the local computer.
- **Overwrite:** Replace the existing destination file with transferred content.
- **Least privilege:** Give an account only the access needed for its task.
- **Staging:** A test or review environment kept separate from production.
- **Virtual directory:** A remote folder view mapped by the server to an underlying path.

## Quick check

1. **Which is a separate SSH-based protocol: FTPS or SFTP?**  
   **Answer:** SFTP.

2. **Which FTP mode typically has the client open the data connection?**  
   **Answer:** Passive mode.

3. **What should never be posted publicly: public key or private key?**  
   **Answer:** Private key.

## References

- [RFC 959: File Transfer Protocol](https://datatracker.ietf.org/doc/html/rfc959)
