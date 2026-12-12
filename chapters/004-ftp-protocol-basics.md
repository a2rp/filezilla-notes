# Chapter 004: FTP Protocol Basics

## What FTP does

FTP means File Transfer Protocol. It is an older client/server protocol designed for operations such as logging in, listing directories, and transferring files. FTP separates a **control connection** (commands and replies) from **data connections** (directory listings or file contents). This split explains why a login can succeed while a directory listing or transfer fails.

FTP commands are exchanged between client and server. A simplified session might look like this:

```text
Client: connect to server
Server: ready
Client: authenticate
Server: authenticated
Client: list this directory
Server: send directory data
```

You normally do not type these protocol commands in FileZilla; the Client sends them and displays readable status messages.

## Why FTP needs network configuration

The control channel and data channel may use different connections. In **active mode**, the server initiates a data connection back toward the client. In **passive mode**, the client initiates the data connection to a server-selected port. Firewalls, NAT routers, and port rules can interfere with either direction. Passive mode is commonly easier for clients behind home routers, but the server must advertise and allow its passive ports.

FTP by itself does not encrypt credentials or file contents. Anyone able to observe an unprotected connection may be able to read them. Use plain FTP only in a controlled environment where the risk is explicitly accepted; prefer a secure protocol for real credentials and private data.

## Example: login works, listing fails

If the log says authentication succeeded but the remote pane stays blank, the control connection may work while the data connection is blocked or misconfigured. Check the transfer mode, server passive-port configuration, router/firewall rules, and the exact server message.

## Exercises with answers

1. **What does the control connection carry?**  
   **Answer:** Commands and server replies, such as login and directory-change requests.

2. **Can login success prove that file transfer will work?**  
   **Answer:** No. The separate data connection can still fail.

3. **Is plain FTP encrypted?**  
   **Answer:** No. Its credentials and data are not protected by FTP itself.

## Challenge: diagnose by symptom

A client connects and logs in, but directory listings time out. Give two likely areas to inspect.

**Solution:** Inspect active/passive mode and the server’s data-port/firewall/NAT configuration. Also read the log to determine whether the server refused the data connection or the network timed out.

## References

- [RFC 959: File Transfer Protocol](https://datatracker.ietf.org/doc/html/rfc959)
