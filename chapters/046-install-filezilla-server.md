# Chapter 046: Install FileZilla Server

## Prepare the host

Before installing, choose a supported Windows computer that can be maintained and patched. Decide whether this is a disposable learning lab or an always-on service. For a lab, use a private test network and sample files. For production, get the organization’s approval and define administrators, backup, monitoring, and recovery before installation.

Download the current Server installer from the official FileZilla project distribution channel. Confirm the platform and architecture shown for that release. Avoid unknown repackaged installers. On a managed device, follow IT change controls. Read each installer prompt and protect administrative credentials.

## Install and verify locally

Follow the installer for the selected release and record the version and installation choices. The Server may include an administrative interface used to configure and monitor the service; keep that interface restricted to authorized administrators. Do not open internet-facing firewall ports just to make the first local test work.

After installation, verify that the service starts as expected, that an administrator can open the management interface, and that logs do not show startup errors. Configure a test user and a harmless test folder only after reviewing the security settings. Exact screens and service options can change between versions.

## Exercises with answers

1. **Should you install on an unsupported or unpatched public machine?**  
   **Answer:** No. Use a supported, maintained host and obtain approval for production use.

2. **What should you verify before exposing the server to the internet?**  
   **Answer:** Secure protocol, accounts, permissions, TLS, network ports, logging, updates, and recovery.

3. **Where should the installer come from?**  
   **Answer:** The official project distribution channel or an approved managed software source.

## Challenge: safe lab installation plan

Plan a first installation for learning only.

**Solution:** Use a supported Windows test computer or isolated VM; download the current official installer; use a private lab network; install and record the version; keep external firewall access closed; create a limited test account and folder; configure secure access before any broader network test; remove lab credentials and data afterward.

## References

- [FileZilla Server download](https://filezilla-project.org/download.php?type=server)
