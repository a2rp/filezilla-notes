# Chapter 055: Server IP Access Controls and Connection Limits

## Limit who can reach the service

Network access controls can restrict which source addresses connect. They are useful as one layer of defense, but they do not replace authentication, TLS, or per-user permissions. IP addresses can change, and broad allowlists may lock out legitimate users if they work remotely.

Connection limits control how many sessions or operations are accepted. Limits can protect a small server from overload and enforce fair use. Set them based on expected users, file sizes, and service capacity, then monitor whether valid transfers are rejected.

## Avoid accidental lockout

Before enabling an allowlist or deny rule, verify the administrator’s current source IP and a recovery path. Apply changes in a maintenance window, test from a second authorized connection, and retain console access in case the remote admin session is blocked.

Example: allow a static office egress address for an internal-only service. Remote employees connect through the company VPN, whose egress address is also approved. Do not allow a single temporary home IP as the only admin path.

## Exercises with answers

1. **Does an IP allowlist replace passwords or keys?**  
   **Answer:** No. It is an additional network control.

2. **What is a risk of a narrow allowlist?**  
   **Answer:** Legitimate users can be locked out when their source address changes.

3. **Why set connection limits?**  
   **Answer:** To protect capacity and control load, while avoiding rejection of valid users.

## Challenge: deploy an allowlist

An admin wants to restrict access to office and VPN addresses. What steps reduce lockout risk?

**Solution:** Confirm stable office/VPN egress addresses, keep an approved recovery route, schedule the change, apply the list, test from office and VPN accounts, review logs, and document how addresses are updated. Continue to require secure authentication and least privilege.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
