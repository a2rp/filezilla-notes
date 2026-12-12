# Chapter 012: Organize, Export, and Import Sites

## Keep profiles understandable

A Site Manager entry should tell you what it connects to and why it exists. Use names such as `Training - SFTP`, `Staging - FTPS`, or `Vendor Drop - Test`. Avoid ambiguous names like `New Site` or `Server 2`. If several people share a workstation, do not put private account names or customer details in profile labels.

## Exporting connection settings

Some FileZilla versions let you export settings or selected site entries. Export can help move a profile to another computer, but it can also expose sensitive host details or credentials depending on the chosen options and version. Before exporting, inspect the dialog and exported file, omit passwords unless policy explicitly permits them, store the file securely, and delete temporary copies after migration. Never attach a credential-bearing export to public tickets or chat.

Example: to move a non-secret test profile, export only that site’s host and protocol settings, then configure authentication again on the new computer. For a production profile, follow the organization’s credential-transfer process instead of copying secrets casually.

## Importing safely

Import only a file from a trusted source. Review every imported host, protocol, port, and login type before connecting. A malicious or mistaken profile could point to an unintended host. Check whether importing will replace existing sites or preferences, and back up the current configuration first.

## Exercises with answers

1. **What is a clearer profile name: `Site 1` or `Staging - SFTP`?**  
   **Answer:** `Staging - SFTP`, because it identifies environment and protocol.

2. **Should a settings export be posted publicly if it might contain saved credentials?**  
   **Answer:** No. Treat it as sensitive and inspect/remove secrets before sharing.

3. **What should you do before importing a colleague’s site file?**  
   **Answer:** Confirm its source, back up current settings, and review host and security settings before connecting.

## Challenge: migrate a safe test profile

You are moving a test connection to a new laptop. Describe a cautious migration.

**Solution:** Export only the needed test profile if the application supports that choice. Protect the export, inspect it for credentials, transfer it through an approved channel, import it, verify the hostname/protocol/port, and configure authentication securely on the new laptop. Test against the lab before using production.

## References

- [FileZilla Site Manager](https://wiki.filezilla-project.org/Site_Manager)
