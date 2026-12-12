# Chapter 007: Installation, Platforms, and Product Editions

## Prepare before installing

Choose the FileZilla product you actually need. FileZilla Client connects outward to a server; FileZilla Server accepts connections. They are separate downloads and solve different problems. FileZilla Pro is a separate paid edition that adds cloud-storage integrations; standard FTP, FTPS, and SFTP work belongs to the Client’s core use cases. Check the current product page for supported operating systems and exact features because those details can change between releases.

Download an installer from the official project distribution channel for your operating system and processor type. Avoid repackaged installers from unknown download sites. On managed work computers, follow the organization’s software approval process. Close the installer if an unexpected offer or permission request appears and confirm it with your IT administrator.

## Install and first launch

Run the installer, review each prompt, and choose the intended installation scope. A personal computer may offer a per-user installation; shared or managed machines may require an administrator. Keep default settings unless you know why you need to change them. Start the Client and confirm that the main window opens before adding any saved credentials.

Example: a Windows learner who only needs to download a file should install Client, not Server. A Linux workstation may use its distribution’s package manager, but should still check that the package is current and comes from a trusted repository.

## Update safely

Updates can fix bugs and security issues. Use the application’s normal update path or trusted operating-system package management. Before a major change on a work machine, check compatibility with your team’s required configuration. Do not delete configuration folders as a casual troubleshooting step; they can contain saved sites and preferences.

## Exercises with answers

1. **You want to upload files to a hosting provider. Which product role do you need?**  
   **Answer:** FileZilla Client.

2. **You want coworkers to connect to a machine you administer. Which product role might be needed?**  
   **Answer:** FileZilla Server, with deliberate account, security, and network configuration.

3. **Why avoid an unknown repackaged installer?**  
   **Answer:** It may be outdated, modified, or bundled with unwanted software.

## Challenge: pick the correct install

For each goal choose Client or Server: (a) connect to an existing SFTP host; (b) let a controlled lab accept connections.

**Solution:** (a) Client; (b) Server. In (b), installation alone is not enough: configure the server and restrict access before exposing it to a network.

## References

- [Download FileZilla Client](https://filezilla-project.org/download.php?type=client)
