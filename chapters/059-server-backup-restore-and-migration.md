# Chapter 059: Server Backup, Restore, and Migration

## Back up data and configuration

A recovery plan may need both transferred files and server configuration: accounts, group membership, shared-folder mappings, TLS certificate/key material, listeners, network rules, and logs according to retention policy. Exact configuration locations and backup methods vary by release and operating system. Use the installed version’s documented process rather than copying random files while the service is running.

Protect backups with encryption and access controls. Keep at least one copy separate from the server so ransomware or account compromise cannot erase both. Treat private keys and user data as sensitive. Verify that backups complete and can be restored.

## Restore and migrate carefully

Before migration, record Server version, host settings, network requirements, and dependencies. Restore to a test machine first. Verify users, folder permissions, TLS identity, passive ports, and data integrity. Plan DNS and firewall changes for cutover. Keep a rollback path until the new server is validated.

Example: move a test server to a new Windows host. Restore its configuration using the official method, update certificate paths and firewall mapping, test from a Client over the new hostname, and compare sample file checksums before retiring the old host.

## Exercises with answers

1. **Is copying only the shared files enough for a complete recovery?**  
   **Answer:** Not necessarily; configuration, identities, permissions, and certificates may also be required.

2. **Why restore-test backups?**  
   **Answer:** A backup that cannot be restored does not provide reliable recovery.

3. **Where should a backup copy be kept?**  
   **Answer:** In a protected location separate from the primary server, following policy.

## Challenge: migration checklist

Prepare a small Server migration plan.

**Solution:** Inventory version/configuration/data; create and verify protected backups; restore to a test host; check accounts, permissions, TLS, listeners, passive networking, and logs; test with clients; schedule DNS/firewall cutover; monitor; retain rollback; retire the old host only after approval.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
