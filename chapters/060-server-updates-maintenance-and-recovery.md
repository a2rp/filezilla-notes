# Chapter 060: Server Updates, Maintenance, and Recovery

## Keep the service maintained

Updates may fix security issues and bugs or change supported settings. Track the installed version and review release notes before upgrading. Test upgrades on a non-production system when possible. Schedule downtime, inform users, back up data and configuration, and verify a rollback plan.

Routine maintenance includes checking service status, disk space, certificate expiry, logs, backup results, account access, and firewall/router configuration. Remove stale accounts and unused shares. Record changes so future administrators can understand why a port or permission exists.

## Respond to an outage

First determine whether the service is stopped, unreachable, rejecting authentication, or accepting logins but failing data transfers. Check server logs, recent updates, network changes, disk space, and certificates. Avoid repeatedly restarting a service without capturing relevant errors; that can hide evidence.

Example: after an update, clients can connect but TLS fails. Compare the Server’s certificate and TLS configuration with the previous known-good state, review upgrade notes, and use the tested rollback if the service cannot be safely restored in the maintenance window.

## Exercises with answers

1. **What should happen before a production upgrade?**  
   **Answer:** Backup, compatibility review, test, maintenance plan, user notification, and rollback preparation.

2. **Why record configuration changes?**  
   **Answer:** To support troubleshooting, auditing, and recovery.

3. **What if a certificate expires?**  
   **Answer:** Renew/install the correct certificate and verify identity; do not disable validation as a workaround.

## Challenge: plan an update window

List the key stages of a safe update.

**Solution:** Announce window; review release and compatibility; test in staging; back up; stop/upgrade using documented steps; verify service, TLS, users, folders, and transfers; monitor logs; communicate completion; use rollback if critical checks fail.

## References

- [FileZilla Server download](https://filezilla-project.org/download.php?type=server)
