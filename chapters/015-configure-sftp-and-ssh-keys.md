# Chapter 015: Configure SFTP and SSH Keys

## Create an SFTP site

SFTP runs over SSH. In Site Manager, create a named entry, select SFTP as the protocol, and enter the host and port supplied by the administrator. The commonly used SSH port is 22, but servers may use another port; use the assigned value rather than guessing. Choose the username and authentication method the server expects.

If using an SSH key, select the approved private-key file through the Client’s authentication settings. Keep that file in a protected location. If the key has a passphrase, enter it only in the local prompt or approved key manager. The server should have the matching public key authorized for the account.

## First connection

On the first connection, verify the host key fingerprint with the administrator. After identity verification, connect and check that the server grants access to the expected starting folder. A successful connection does not guarantee that every directory is readable or writable.

Example: `training.example.test`, port `2222`, username `student`, private key `student-key` are supplied by an admin. Configure SFTP, use port 2222, select the key, verify the host key, then try a harmless download from the assigned test folder.

## Troubleshoot common failures

- “Connection refused” may mean wrong host/port or no SSH service listening.
- “Authentication failed” may mean wrong username, unapproved public key, incorrect key, or account restrictions.
- Host-key warnings require identity verification, not a password reset.
- Login works but a folder is denied: ask about remote path and permissions.

## Exercises with answers

1. **The server specifies port 2222. Should you leave port 22?**  
   **Answer:** No. Use the server’s assigned port.

2. **Which key does the server normally authorize?**  
   **Answer:** The public key corresponding to the user’s private key.

3. **The fingerprint is unexpected. What is the safe response?**  
   **Answer:** Stop and verify it with the administrator through a trusted channel.

## Challenge: create a test plan

Write a four-step plan to test a new SFTP profile without changing important files.

**Solution:** Confirm host/port/user/key; verify the host fingerprint; connect and inspect the assigned remote directory; download one harmless test file or upload a uniquely named test file only if authorized; confirm the result and remove the test copy if appropriate.

## References

- [Key-based authentication with SFTP](https://wiki.filezilla-project.org/Howto)
