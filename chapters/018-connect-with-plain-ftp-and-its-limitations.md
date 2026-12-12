# Chapter 018: Plain FTP and Its Limitations

## What plain FTP exposes

Plain FTP does not encrypt the connection. Account credentials, commands, directory names, and file contents may be observable on the network. A password sent over plain FTP should be treated as exposed to anyone able to monitor that traffic. It is not suitable for private data across an untrusted network.

Some old systems support only plain FTP. If you must use one, first ask whether it can be upgraded to FTPS or SFTP. If there is a temporary, approved lab use, isolate it from untrusted networks, use a dedicated low-privilege test account, send only non-sensitive sample files, and stop when the test is complete. Never reuse a real password.

## Plain FTP is not the same as secure FTP

The phrase “secure FTP” is ambiguous. Ask whether the service means FTPS (FTP with TLS) or SFTP (SSH File Transfer Protocol). Confirm the exact protocol before connecting. Changing the port does not add encryption by itself.

Example: a vendor says “FTP access available.” Before uploading invoices, ask for FTPS or SFTP details and confirm the hostname, port, and certificate/key expectations. If the vendor cannot provide protection, escalate through your organization’s security process.

## Exercises with answers

1. **Does a custom port make plain FTP encrypted?**  
   **Answer:** No. Encryption is provided by a secure protocol configuration, not merely by choosing a different port.

2. **Is it safe to use your normal password over an unencrypted FTP connection?**  
   **Answer:** No. Do not reuse or expose real credentials that way.

3. **What should you ask when someone says “secure FTP”?**  
   **Answer:** Whether they mean FTPS or SFTP, plus exact connection and identity-verification details.

## Challenge: choose a safe response

A client asks you to upload a confidential contract to a plain FTP host. What do you do?

**Solution:** Do not upload it. Request a supported secure method and verified connection details, or use an organization-approved secure file-sharing process. Explain that plain FTP does not protect the credentials or file contents.

## References

- [RFC 959: File Transfer Protocol](https://datatracker.ietf.org/doc/html/rfc959)
