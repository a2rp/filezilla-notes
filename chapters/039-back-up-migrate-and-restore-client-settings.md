# Chapter 039: Back Up, Migrate, and Restore Client Settings

## Why configuration is sensitive

Client settings may include site names, hostnames, paths, preferences, and—depending on product version and storage choice—saved authentication details. Treat configuration exports and profile folders as potentially sensitive. Protect them like other account data.

Before migration, identify which settings you actually need. Use the application’s documented export/import features when available. Check what the export contains and whether it includes passwords. Transfer it only through an approved private channel. On the new computer, review all profiles before connecting, especially production hosts.

## A safe migration plan

1. Record the Client version and operating system.
2. Back up current configuration without exposing credentials.
3. Export only necessary entries if the application supports it.
4. Protect the export and remove temporary copies afterward.
5. Import on the new computer and review each host, protocol, port, and login type.
6. Re-authenticate securely and verify server identities.

Example: move a staging SFTP profile but do not copy the saved production password. Reconfigure the key path for the new computer, verify the SFTP host key, and test a small harmless transfer.

## Exercises with answers

1. **Should configuration exports be assumed to contain no secrets?**  
   **Answer:** No. Inspect them and protect them as sensitive.

2. **Why review imported production entries?**  
   **Answer:** The host, authentication, or security options may be stale or changed.

3. **What should you do with temporary export files after migration?**  
   **Answer:** Securely remove them according to your organization’s retention policy.

## Challenge: restore after a computer replacement

A new workstation needs your old test and production sites. Describe a cautious restore.

**Solution:** Use an approved backup/export, inspect for credentials, import the required profiles, verify each hostname/protocol/port and host identity, reconfigure credentials or keys securely, test staging first, and confirm production access with the admin. Delete temporary copies after verifying the migration.

## References

- [FileZilla FAQ](https://wiki.filezilla-project.org/FAQ)
