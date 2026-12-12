# Chapter 002: What FileZilla Is and Its Components

## FileZilla in plain language

FileZilla Client is a graphical file-transfer program. It displays folders on your computer and folders on a remote system, then helps transfer files between them. FileZilla Server is a separate program that can accept file-transfer connections and give approved users access to selected folders. Installing the Client does not automatically install a Server.

A transfer needs four pieces: a client, a server, a protocol both sides support, and permission to use the requested folder. For example, a web developer may use the Client to upload a changed image to a hosting server. An office may run Server software for a controlled file exchange.

## Parts of the Client window

The exact layout can vary by version and operating system, but the common areas are:

- **Toolbar and menus:** commands and settings.
- **Quickconnect bar:** short-lived connection fields for host, user, password, and port.
- **Message log:** connection and protocol messages.
- **Local site pane:** folders and files on your own computer.
- **Remote site pane:** folders and files on the connected server.
- **Transfer queue:** pending, successful, and failed transfers.

Example: if `report.pdf` appears in the local pane and you drag it to the remote pane, the queue shows the transfer while the log shows connection details.

## Client, Server, and FileZilla Pro

The free Client is commonly used for standard file-transfer protocols such as FTP, FTPS, and SFTP. FileZilla Pro is a separate product edition with additional cloud-storage integrations. Check the product edition and current feature list before planning a workflow; an icon or menu may differ between editions.

The Server product is for hosting connections, not merely browsing files. Its administrator configures users, directories, access rights, network behavior, and security. Only expose a server to a network when you understand those settings.

## Exercises with answers

1. **You installed FileZilla Client. Can a colleague now connect to your computer?**  
   **Answer:** Not just because the Client is installed. Hosting requires a server program and deliberate server/network configuration.

2. **Which pane normally shows your PC’s files?**  
   **Answer:** The local site pane. The remote pane shows files on the connected server.

3. **A transfer is queued but not finished. Where do you look?**  
   **Answer:** Check the transfer queue for pending or failed status and the message log for connection details.

## Challenge: label a transfer

A team member sends `logo.png` from a laptop to a remote shared folder. Identify the client, server, source, and destination.

**Solution:** The laptop running Client is the client; the remote machine is the server; `logo.png` in the laptop’s local folder is the source; the chosen remote folder is the destination. Verify the destination before starting.

## References

- [FileZilla Client features](https://filezilla-project.org/client_features.php)
