# Chapter 013: Authentication, Passwords, and Keys

## Authentication proves who you are

A server authenticates an account before granting access. Common methods include a password, an SSH key, or a combination required by the service. The method depends on the protocol and server configuration. A valid username with the wrong protocol can still fail; an SSH key does not turn FTP into SFTP.

For SFTP, the client can authenticate with an SSH key pair. The private key stays secret on your computer; the public key is installed or approved by the server administrator. A passphrase can protect the private key file. Never send the private key to the server owner or paste it into a support message.

## Password and key hygiene

Use a unique password for each service and follow the administrator’s password policy. Avoid saving credentials on shared computers. Protect your operating-system account and lock the screen when away. If you suspect a password or key has leaked, notify the administrator and rotate or revoke it promptly.

Example: an admin provides user `learner` and says “SFTP with your approved key.” Select SFTP and the key-based login option. If asked for a passphrase, that is the key’s local unlock phrase, not necessarily the server account password.

## Common authentication mistakes

- Typing an email address when the server expects a separate username.
- Using an account password when the server accepts only keys.
- Selecting FTP when the server expects SFTP.
- Choosing the wrong key file or entering the wrong key passphrase.
- Copying credentials into a screenshot or exported settings file.

## Exercises with answers

1. **Which part of an SSH key pair must remain private?**  
   **Answer:** The private key.

2. **A private-key passphrase and server password are always the same. True or false?**  
   **Answer:** False. They serve different purposes and may be different.

3. **The admin says “key-only SFTP.” Which login method should you try?**  
   **Answer:** SFTP with the approved SSH key, not plain FTP or an assumed password login.

## Challenge: respond to a suspected leak

You accidentally sent your private key to a public channel. What should happen next?

**Solution:** Treat the key as compromised. Notify the server administrator immediately, ask them to revoke/remove its public-key authorization, create or obtain a replacement key using approved guidance, and update the client only after the new key is authorized. Deleting the public message alone is not enough.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
