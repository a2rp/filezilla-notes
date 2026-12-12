# Chapter 057: Server Security Hardening

## Reduce exposure

A server should expose only the services and folders required for its purpose. Use secure transport, strong unique credentials, least-privilege accounts, and a supported patched release. Restrict the administration interface to authorized operators. Remove test users and sample data before any real deployment.

Separate users and data by purpose. Disable accounts that are no longer needed. Keep the Server host protected by the operating system’s firewall and security updates. Monitor authentication and transfer logs. A secure protocol does not compensate for an account that can browse the whole disk.

## Plan for incidents

Know how to revoke a user, rotate credentials, restore data, and temporarily disable a compromised service. Keep backups protected from the same account that serves files. Document who is responsible and how to contact them. Test the recovery process periodically.

Example: an uploader’s password was shared accidentally. Disable or rotate that account, review recent logins and transfers, inspect affected files, and inform the data owner. Do not merely change the password and ignore possible access that already occurred.

## Exercises with answers

1. **Name two layers besides TLS that help protect a file server.**  
   **Answer:** Least-privilege accounts, OS patching, firewall restrictions, monitoring, backups, and directory isolation are examples.

2. **Should a test account remain enabled after deployment?**  
   **Answer:** No, unless it has an approved ongoing purpose and restricted access.

3. **What if an account may be compromised?**  
   **Answer:** Revoke/rotate access and investigate activity and affected data.

## Challenge: pre-launch security review

Write a short checklist before allowing external partners to connect.

**Solution:** Confirm approval and supported version; secure TLS and valid certificate; individual least-privilege accounts; limited shared folders; restricted listeners/passive ports; admin interface protected; logs and alerts enabled; backup and incident process tested; partner connection validated from outside; remove test accounts.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
