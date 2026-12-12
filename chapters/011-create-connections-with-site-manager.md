# Chapter 011: Create Connections with Site Manager

## Why save a site profile?

Site Manager stores connection settings in one named profile. It is easier to reuse than retyping host details, and it gives you explicit controls for protocol, encryption, authentication, and transfer behavior. A saved profile does not grant permission by itself; the server still checks the account.

Create a new site and give it a clear name such as `Training SFTP` or `Production Upload`. Enter the host and port supplied by the administrator. Select the exact protocol and encryption mode. Then choose the correct login type and provide only the requested username, password, key, or other credential. Labels and available fields can differ across releases.

## Good profile habits

Use names that distinguish environments: `Test`, `Staging`, and `Production`. Avoid storing a password in a profile on a shared or unmanaged computer. If a password is saved, protect the operating-system account and follow your organization’s credential policy. Review settings before connecting to production.

Example profile: `Lab SFTP`; protocol SFTP; host `lab.example.test`; port supplied by admin; user `learner`; authentication by the assigned SSH key. Another profile might use explicit FTPS on a different host. The protocol choice must match the server.

## Test before saving permanently

Connect once, validate the host identity, inspect the remote path, and perform a harmless test transfer if allowed. If login succeeds but listing fails, investigate networking and permissions rather than creating multiple profiles with random settings.

## Exercises with answers

1. **Why name a profile `Production` instead of `Site 1`?**  
   **Answer:** The environment is obvious, reducing the chance of sending files to the wrong server.

2. **An SFTP server requires a key. Which protocol should the profile select?**  
   **Answer:** SFTP, with the assigned key authentication configured.

3. **Does a saved profile mean the user is authorized?**  
   **Answer:** No. The server validates credentials and permissions each time.

## Challenge: build two safe profiles

Create a plan for a test server and a production server with different hostnames. What naming and review rules reduce mistakes?

**Solution:** Name the entries clearly, for example `Test - SFTP` and `Production - SFTP`. Keep their hostnames distinct, verify each host key/certificate, and check the selected profile and remote folder before every production upload. Store credentials only according to policy.

## References

- [FileZilla Site Manager](https://wiki.filezilla-project.org/Site_Manager)
