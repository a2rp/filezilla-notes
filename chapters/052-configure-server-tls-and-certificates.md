# Chapter 052: Configure Server TLS and Certificates

## TLS protects the FTP session

TLS can encrypt an FTP connection and help the client verify the server identity. The server needs a certificate and a private key, and the client must connect using the matching FTPS mode. Certificate renewal and private-key protection are ongoing administrator responsibilities.

Use a certificate valid for the hostname clients use. A certificate for `server.internal` may not match `files.example.com`. Protect the private key with operating-system permissions and never send it to clients; clients receive or validate the certificate, not the server’s private key.

## Configuration and testing

Use the current FileZilla Server version’s documentation for certificate fields and TLS policy. Prefer modern supported TLS settings and disable obsolete protocols according to the organization’s policy. Test from a Client using the correct FTPS mode, verify the certificate name and trust, and inspect the log to confirm TLS was negotiated before authentication or transfer.

Example: if a client connects by IP address but the certificate is issued for a DNS name, validation can fail. Use the approved DNS hostname or issue a certificate that matches the intended name.

## Exercises with answers

1. **Which item must remain secret on the server?**  
   **Answer:** The TLS private key.

2. **A client connects to an IP but the certificate is for a hostname. Why might it warn?**  
   **Answer:** The identity in the certificate may not match the address used by the client.

3. **Should the server administrator disable certificate checks to remove warnings?**  
   **Answer:** No. Fix the certificate/hostname/trust issue.

## Challenge: plan a certificate renewal

A certificate expires next month. What should an admin plan?

**Solution:** Obtain a replacement certificate for the exact client hostname, protect the private key, install it using the current version’s documented procedure, test FTPS from a staging client, communicate the change if trust details change, monitor logs, and retain a rollback plan that does not restore an expired or compromised key.

## References

- [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)
