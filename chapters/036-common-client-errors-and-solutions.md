# Chapter 036: Common Client Errors and Solutions

## Diagnose by stage

Errors are easier to solve when grouped by connection stage:

- **Name resolution or connection timeout:** check hostname, network, VPN, proxy, port, and server availability.
- **Connection refused:** verify the host and port and ask whether the service is listening.
- **TLS or host-key warning:** stop and validate server identity; confirm the expected protocol mode.
- **Authentication failure:** verify username, login type, key, passphrase, or password with the administrator.
- **Directory listing failure:** check FTP data mode, firewall, server path, and permissions.
- **Upload denied:** check write access, destination, quota, and whether the filesystem is full.
- **Transfer interruption:** check network stability, partial file, retry safety, and server limits.

These are possibilities, not one-to-one diagnoses. Read the exact message and surrounding log lines. Do not change several settings at once; that makes the cause harder to identify.

## A systematic routine

1. Capture the exact error and time.
2. Identify the stage that failed.
3. Confirm protocol, host, port, and path.
4. Check one likely cause with the administrator or approved test.
5. Retry only when the correction is in place.

## Exercises with answers

1. **“Authentication failed” means the firewall is definitely wrong. True or false?**  
   **Answer:** False. Check the account and authentication method first, though network issues can have other symptoms.

2. **“Permission denied” on upload: what should be checked?**  
   **Answer:** Account write rights, destination directory, quota, and server storage state.

3. **A changed SFTP host key appears. Is deleting the known-host record the first fix?**  
   **Answer:** No. Verify the new identity with the administrator first.

## Challenge: sort the failures

Classify: (a) “Could not connect to server”; (b) “Login successful, cannot list directory”; (c) “Upload failed: permission denied.”

**Solution:** (a) network/host/port/service stage; (b) data connection, path, or read permission; (c) destination write permission, quota, or storage. Use the exact log and admin-side evidence to confirm.

## References

- [FileZilla network configuration](https://wiki.filezilla-project.org/Network_Configuration)
