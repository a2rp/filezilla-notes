# Chapter 069: Practice Exercises and Solutions

Try each question first. The answer follows immediately so you can check your reasoning.

## Client basics

1. **A remote file must be copied to your PC. Upload or download?**  
   **Answer:** Download.

2. **You need to connect to a service that requires SSH keys and SFTP. Which protocol do you choose?**  
   **Answer:** SFTP, then select the approved private key and verify the server’s host key.

3. **The remote listing is blank after a successful login. What do you inspect?**  
   **Answer:** The remote path, listing result in the log, directory permissions, and—if FTP/FTPS—the data connection and passive configuration.

4. **A transfer queue shows one failed and nine successful files. What should you do?**  
   **Answer:** Verify the nine successful files, diagnose the failed item, fix its cause, and retry only that item when safe.

5. **A remote `config.txt` exists and you are not sure whether your local copy is newer. Which collision choice preserves both?**  
   **Answer:** Rename one copy to a distinct filename. Do not overwrite until verified.

## Protocol and network

6. **Explain FTP versus FTPS versus SFTP in one sentence each.**  
   **Answer:** FTP is the original unencrypted protocol; FTPS adds TLS to FTP; SFTP is a separate SSH-based transfer protocol.

7. **Why can FTP login succeed while a file transfer times out?**  
   **Answer:** FTP uses a separate data connection that can be blocked or misconfigured.

8. **A client behind a home router cannot list files. What mode is often a reasonable test?**  
   **Answer:** Passive mode, provided the server has a reachable address and configured/allowed passive ports.

9. **A certificate hostname does not match the server name. What is the safe action?**  
   **Answer:** Stop and ask the administrator to verify the hostname and certificate.

10. **Does changing FTP’s port to 22 make it SFTP?**  
    **Answer:** No. The server protocol implementation determines the protocol.

## Server administration

11. **An uploader should not see other users’ folders. What should an admin configure?**  
    **Answer:** Separate accounts/shares and least-privilege permissions, then test cross-folder denial.

12. **Why not solve “permission denied” by setting everything to `777`?**  
    **Answer:** It grants overly broad access and can expose or damage files. Find the minimum required permission.

13. **What is needed besides the FTP control port for passive FTP?**  
    **Answer:** A configured passive-port range allowed through host firewall and router/NAT, plus a reachable advertised address.

14. **A server backup exists but has never been restored. Is recovery proven?**  
    **Answer:** No. Perform a restore test and verify configuration and data.

## Applied challenge

15. **You must publish an approved file to production. Give the safe sequence.**  
    **Answer:** Verify approval and source; use the production profile and secure identity; confirm the exact remote path; inspect existing files and overwrite policy; upload; wait for queue success; verify name, size, and checksum if available; record completion and retain rollback data.

16. **A private key was accidentally uploaded to a public folder. What now?**  
    **Answer:** Treat it as compromised, ask the server owner to remove it and revoke its authorization, generate a replacement, review access logs, and check for misuse. Deleting the file alone is insufficient.

17. **A team wants nightly uploads from a script. What should be designed?**  
    **Answer:** An approved automation tool, service account with least privilege, protected secret storage, exact file pattern and destination, overwrite/retry policy, logs and alerts, integrity check, and staging test.

18. **A user can connect from the office but not remotely. What evidence helps?**  
    **Answer:** Timestamp/timezone, network/VPN state, host/port/protocol, precise redacted error/log, and whether failure occurs at DNS, connect, authentication, listing, or transfer. Compare server logs and network policy.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
