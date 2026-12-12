# Chapter 037: Proxies and Network Profiles

## What a proxy does

A proxy is an intermediary between your Client and the server. An organization may require one for internet access, monitoring, or routing. A proxy is not the same as a VPN, and choosing a proxy does not automatically encrypt an otherwise unencrypted file-transfer protocol.

If your organization requires a proxy, ask for its type, address, port, and authentication requirements. Configure only the approved proxy settings. A wrong proxy can prevent host resolution, change the network path, or expose metadata. Do not enter a proxy password into an untrusted computer.

## Network profiles

A laptop may connect from an office, home, or VPN, each with different network rules. Keep the server’s protocol and security identity constant while changing only the approved network-dependent setting. If SFTP works on office Wi-Fi but not at home, determine whether a VPN or outbound-port policy is required instead of switching to insecure FTP.

Example: the company network requires an HTTP proxy for outbound browsing but provides a separate approved route for SFTP. Use the documented route for the SFTP connection; do not assume every proxy supports every protocol.

## Exercises with answers

1. **Does a proxy automatically encrypt plain FTP?**  
   **Answer:** No. The protocol itself must provide appropriate encryption.

2. **Who should provide proxy details?**  
   **Answer:** The organization’s network administrator or approved setup guide.

3. **The connection works only on VPN. What should you investigate?**  
   **Answer:** Network access policy, route, DNS, firewall, and required VPN state.

## Challenge: diagnose an office/home difference

A saved SFTP site works from the office but times out at home. What should you report and check?

**Solution:** Report the timestamp, network used, VPN state, host/port, and redacted log. Confirm whether remote access requires VPN, whether DNS differs, and whether the home network blocks the required outbound port. Keep the secure protocol and validate the host key.

## References

- [FileZilla Site Manager](https://wiki.filezilla-project.org/Site_Manager)
