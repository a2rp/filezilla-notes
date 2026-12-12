# Chapter 070: Final Review Quiz and Answers

Answer without looking first, then check the key.

## Quiz

1. What does FileZilla Client do?
2. What does FileZilla Server do?
3. How does an upload direction differ from a download?
4. Which protocol is FTP protected with TLS?
5. Is SFTP the same protocol as FTPS?
6. What is the FTP control connection used for?
7. What is the FTP data connection used for?
8. In passive mode, which side initiates the data connection?
9. What should you do when an SFTP host key unexpectedly changes?
10. Which SSH key must stay private?
11. What should you verify before accepting an overwrite prompt?
12. Does a successful login guarantee that a directory listing will work?
13. Why can a filter cause a required file to be missing from a transfer?
14. What is a checksum useful for?
15. Why should a server user receive least privilege?
16. Does FileZilla Server become an SFTP server if you change its port?
17. What is a safe response to an expired TLS certificate?
18. Why test a restore from backup?
19. Name two checks after a batch transfer.
20. What should be included in a secure production publishing workflow?

## Answer key

1. It connects to a remote file service and helps transfer files.
2. It accepts configured file-transfer connections and exposes approved folders to authorized accounts.
3. Upload copies local to remote; download copies remote to local.
4. FTPS.
5. No. SFTP is SSH-based; FTPS is FTP protected with TLS.
6. FTP commands and replies.
7. File contents and directory listings.
8. The client opens an outbound connection to a server-provided port.
9. Stop and verify the new fingerprint with the administrator through a trusted channel.
10. The private key.
11. That the source is intended, destination path is correct, and replacing the existing file is approved and recoverable.
12. No. Data connection, path, and permissions can still fail.
13. A filter can hide or exclude it from the selected set.
14. To compare file contents and detect transfer changes when computed with the same trusted algorithm.
15. To limit accidental and malicious damage.
16. No. A port number does not change the protocol implementation.
17. Renew/install the correct certificate and verify identity; do not disable validation.
18. To prove the backup can actually recover data and configuration.
19. Check queue outcomes and compare expected filenames/paths/sizes; use checksums for important files.
20. Approval, secure protocol and identity, exact source/destination, least privilege, overwrite review, successful queue, integrity verification, and recorded completion/rollback.

## Final practical challenge

Plan a transfer of a harmless local test file to a staging server. Your plan must mention profile selection, identity verification, source and destination paths, queue monitoring, and verification.

**Solution:** Select the clearly named staging profile with the assigned secure protocol. Verify the TLS certificate or SSH host key. Confirm the local test-file path and intended remote staging folder. Upload without overwriting unrelated files, watch the queue until success, then confirm the remote name and size (and checksum if available). Record the result and remove the sample file if the lab policy requires it.

## Course completion

You have covered FileZilla Client workflows, FTP/FTPS/SFTP distinctions, transfer safety, common network issues, Server administration concepts, security, verification, and applied projects. For real deployments, always confirm details against the installed product version and the service administrator’s requirements.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
