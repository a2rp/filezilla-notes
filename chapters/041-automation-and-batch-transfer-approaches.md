# Chapter 041: Automation and Batch Transfer Approaches

## Understand the tool’s limits

FileZilla Client is primarily a graphical client. Its documented command-line options can launch the application, open Site Manager, connect to a saved profile, or set a local path, but that is not the same as a general-purpose unattended job runner. Do not assume a desktop shortcut can safely schedule transfers without interaction.

For routine unattended transfers, ask the system owner which supported tool and protocol are approved. Depending on the environment, a dedicated SFTP/FTPS command-line client, managed file-transfer service, or application-specific SDK may be more appropriate. Evaluate authentication, secret storage, logging, retries, checksums, and failure alerts before automating.

## Design a reliable job

A safe automation design should define source and destination, allowed file patterns, overwrite policy, authentication method, schedule, retry behavior, integrity checks, logs, and who receives failures. Test against a staging server using harmless files. Ensure secrets are not stored in plain-text scripts or command history.

Example: a nightly report upload can use a dedicated low-privilege account, send only files matching an approved naming pattern, write an audit log, verify file size/checksum, and alert an operator on failure. A script that silently overwrites every remote file without logging is unsafe.

## Exercises with answers

1. **Does `filezilla --site ...` by itself prove an unattended batch transfer is supported?**  
   **Answer:** No. It can launch/connect to a saved site; batch job capabilities must be verified separately.

2. **Name three safeguards for an automated upload.**  
   **Answer:** Least-privilege credentials, explicit overwrite rules, logs/alerts, integrity verification, and safe secret storage are examples.

3. **Where should automation be tested first?**  
   **Answer:** In a staging or test environment with harmless sample files.

## Challenge: design a nightly upload

A report must be sent nightly. Propose a safe design without placing a password in the script.

**Solution:** Use an organization-approved transfer tool with a dedicated low-privilege service account and a supported key/secret store. Restrict file pattern and destination, define collision and retry policies, log each file and outcome, verify integrity, alert on failure, and test the complete schedule in staging before production.

## References

- [FileZilla documentation](https://wiki.filezilla-project.org/Documentation)
