# Chapter 061: Deploy a Small-Team File-Transfer Server

## Start with requirements

Before installing, define who sends files, what data is exchanged, how long it is retained, where users connect from, and who administers the system. Confirm organizational approval, privacy/security requirements, expected file size, uptime needs, and whether a managed service is more suitable.

Design roles before accounts: uploader, downloader, reviewer, and administrator. Map each role to a limited folder and minimum actions. Choose secure transport supported by the deployed version, manage certificates, plan passive network ports, and restrict administration.

## A deployment sequence

1. Build a patched supported host and restrict network access.
2. Install the approved Server release and configure secure transport.
3. Create dedicated accounts/groups and isolated shares.
4. Configure firewall, router/NAT, DNS, and passive ports as required.
5. Set log access, retention, monitoring, backups, and owner contacts.
6. Test with Client profiles from allowed and denied roles.
7. Invite users with secure setup instructions and review access periodically.

Example: partners upload to separate incoming folders; internal reviewers download or move approved files; no partner can browse another partner’s folder. Expiring accounts and an automatic retention review reduce unnecessary exposure.

## Exercises with answers

1. **Why define user roles before creating accounts?**  
   **Answer:** It makes permissions intentional and prevents broad access by default.

2. **Should partners share one account?**  
   **Answer:** Prefer individual accounts for accountability and revocation.

3. **What must be tested besides a successful login?**  
   **Answer:** Allowed and denied folders/actions, data transfers, secure identity, logs, and external reachability.

## Challenge: propose a minimal design

Three partners each upload monthly files; only two employees review them. Provide a safe folder/account plan.

**Solution:** Create a separate incoming share and unique account for each partner, limited to its own folder and necessary upload actions. Employees receive read/review rights to all incoming folders; only designated admins manage Server configuration. Enable secure transport, logs, retention, backups, and quarterly account review. Test isolation with each account.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
