# Chapter 010: Connect with Quickconnect

## What Quickconnect is for

Quickconnect is a convenient way to try a connection without first building a saved site profile. You enter the host and the account details supplied by the server administrator. Depending on the server and Client version, the protocol and connection options may need to be set elsewhere; do not guess from a port number alone.

A host may be written as a domain name such as `files.example.test` or as an IP address. The username and password must be the account created for that server. A port is optional only when the server uses the expected default. If the administrator specifies SFTP, FTPS, a custom port, or a key, configure those details explicitly.

## Safe connection routine

1. Confirm the host, protocol, port, username, and authentication method.
2. Enter only credentials issued for this service.
3. Connect and read any certificate or host-key prompt carefully.
4. Check the log for the protocol and authentication result.
5. Confirm the remote directory before transferring.

Do not use Quickconnect as a reason to ignore identity warnings. Do not paste credentials into public chat or screenshots. For a connection you use repeatedly, Site Manager provides a clearer place to save connection settings and choose security options.

## Example

Your administrator says: “Host `transfer.example.test`, SFTP, port 22, user `training1`, SSH key authentication.” Enter the host/account details and configure the connection as SFTP with the specified key. Do not switch to FTP merely because a Quickconnect field rejects the settings.

## Exercises with answers

1. **What information should you request if the connection fails?**  
   **Answer:** Exact protocol, host, port, username, authentication method, and the server’s error text.

2. **A certificate warning appears. Should you click through automatically?**  
   **Answer:** No. Verify the certificate or host identity with the administrator.

3. **You connect to the same server each week. What is a better long-term setup?**  
   **Answer:** Create a Site Manager entry with the correct protocol and security options.

## Challenge: fill a connection plan

An admin gives host `sftp.example.test`, port `2222`, username `learner`, and a private key already installed on your computer. What protocol and authentication method should you use?

**Solution:** Select SFTP, use port `2222`, username `learner`, and configure the specified SSH private key. Verify the host key on first connection before sending files.

## References

- [Using Quickconnect](https://wiki.filezilla-project.org/Using)
