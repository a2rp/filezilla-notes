# Chapter 058: Test Server Connections with a Client

## Test from the user’s point of view

After configuring a server, use FileZilla Client with a limited test account. Verify the hostname, protocol, port, TLS mode, and certificate identity. Log in, inspect the starting directory, and test only the operations the account should have. A successful admin-console status does not prove that an external client can connect.

Test both allowed and denied actions. For example, an upload-only user should be able to upload a harmless test file into its assigned folder but should not read a restricted folder or delete protected data. Keep test names unique and remove them after verification if permitted.

## Test the real network path

A test from the same computer or LAN may use a different route from a remote partner. Test from an authorized external system or VPN location. For FTP/FTPS, test directory listing and data transfer as well as login, because the data channel can fail separately.

Example test matrix: (1) valid user connects securely; (2) invalid user is rejected; (3) allowed folder is visible; (4) forbidden folder is denied; (5) small upload/download succeeds; (6) logs record the result.

## Exercises with answers

1. **What does a successful local-only test fail to prove?**  
   **Answer:** That public DNS, router forwarding, external firewall, and remote data connections work.

2. **Why test a forbidden action?**  
   **Answer:** To verify that permissions deny access as intended.

3. **Should test files contain real customer data?**  
   **Answer:** No. Use harmless sample content.

## Challenge: create a validation matrix

A read-only report account and an uploader account are ready. What should each be tested for?

**Solution:** Read-only account: secure login, expected listing and download, denied upload/delete, denied unrelated folder. Uploader: secure login, allowed create/upload in incoming folder, denied read of unrelated data and denied administrative access. Record expected and actual results and inspect logs.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
