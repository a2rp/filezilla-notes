# Chapter 017: Implicit FTPS and Compatibility

## Explicit and implicit FTPS

Both modes protect FTP with TLS, but they begin the secure session differently. Explicit FTPS starts with an FTP connection and negotiates TLS; implicit FTPS expects TLS immediately when the connection opens. The server must be configured for the same mode as the Client. A mismatch often causes a handshake or connection failure.

Implicit FTPS is less commonly offered by modern services than explicit FTPS. Do not choose it just because explicit TLS failed. Use the exact mode and port supplied by the administrator. Historical deployments may use a dedicated port such as 990, but ports are configurable; confirm rather than assume.

## Compatibility checklist

- Confirm the host and the required explicit or implicit mode.
- Confirm the port and username.
- Check that the Client version supports the server’s TLS requirements.
- Verify the certificate identity.
- Inspect the log to find whether failure occurred before or during TLS negotiation.
- Ask the server owner about deprecated TLS settings; do not weaken security blindly.

Example: a legacy appliance says “implicit FTP over TLS, custom port 990.” Configure the implicit mode only for that profile. Another provider says “explicit FTPS on port 21”; use explicit mode instead. These are not interchangeable toggles.

## Exercises with answers

1. **What differs between explicit and implicit FTPS?**  
   **Answer:** When TLS negotiation begins: after an initial FTP connection for explicit, immediately for implicit.

2. **May you assume every implicit FTPS server uses port 990?**  
   **Answer:** No. Use the administrator’s configured port.

3. **An explicit profile fails. Should you randomly try implicit mode?**  
   **Answer:** No. Confirm the server’s required mode first.

## Challenge: match server requirements

Service A requires explicit FTPS; Service B requires implicit FTPS. How should you prevent mixing them up?

**Solution:** Create separate clearly named profiles, such as `Service A - Explicit FTPS` and `Service B - Implicit FTPS`, each with its exact host, mode, and port. Verify the certificate and selected profile before transferring.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
