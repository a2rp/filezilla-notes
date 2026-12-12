# Chapter 047: Server Components and Administration Interface

## Separate service from administration

A file-transfer server has a network-facing service that accepts client connections and an administration interface used to configure or monitor it. These are different access paths. A normal user should use a file-transfer client; only an authorized administrator should use the management interface.

Depending on release and installation choices, FileZilla Server may run as a background service while an administration program connects to it. The exact architecture, menu labels, and service-management options can change between versions. Use documentation for the installed version and record the release number when asking for help.

## Admin responsibilities

An administrator configures listeners, users, groups, shared directories, permissions, TLS, passive mode, IP rules, logs, and maintenance. Changes can affect every user. Make one reviewed change at a time, test with a limited account, and keep a recovery plan.

Example: changing the listening port can disconnect clients until they are given the new port and firewall rules are updated. Changing a shared-folder mapping can expose or hide files. Plan and communicate such changes.

## Protect the management path

Restrict the admin interface to trusted local administrators or an approved management network. Use strong administrator authentication where provided. Do not publish management credentials or expose the control interface broadly to the internet.

## Exercises with answers

1. **Should ordinary file-transfer users have server-admin access?**  
   **Answer:** No. Give administrative access only to people who need to manage the service.

2. **Why record the Server version in a support ticket?**  
   **Answer:** Menus, capabilities, and configuration behavior can change between releases.

3. **A listener setting changes. What else may need updating?**  
   **Answer:** Client connection settings, firewall rules, router forwarding, and operational documentation.

## Challenge: separate roles

A small team has one server admin and five people who only upload files. How should access be divided?

**Solution:** Keep admin controls limited to the administrator. Give each uploader a least-privilege file-transfer account with access only to the required shared folder. Review access regularly and test using a non-admin account.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
