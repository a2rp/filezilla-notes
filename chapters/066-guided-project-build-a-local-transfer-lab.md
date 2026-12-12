# Chapter 066: Guided Project — Build a Local Transfer Lab

## Goal and safety boundary

Practice client/server concepts with harmless files on a private lab computer or virtual machine. This project is for learning, not for exposing a public service. Keep router forwarding and public firewall access disabled unless an administrator explicitly approves a controlled test.

## Lab plan

1. Install FileZilla Client on your workstation.
2. If you have an approved Windows test host, install the current FileZilla Server release there.
3. Create a dedicated `lab-user` account with access only to a folder named `lab-share`.
4. Configure secure FTP-over-TLS using the installed version’s documentation and a lab certificate; never reuse a production credential.
5. Keep the server reachable only on the private lab network.
6. Connect from Client using the exact protocol, host, port, and identity information.
7. Upload `hello.txt`, download it to another local folder, and compare contents or checksums.
8. Test that the lab user cannot access a folder outside `lab-share`.
9. Remove the test user and sample data when the lab is no longer needed.

## Expected observations

A successful connection should show a verified server identity, an authenticated account, the expected starting directory, and completed queue items. An intentional denied access test should fail safely and create a relevant log entry. If login succeeds but listings fail, check passive networking rather than changing credentials at random.

## Exercises with answers

1. **Why use a dedicated lab account?**  
   **Answer:** It limits access and avoids risking real credentials or files.

2. **What should happen when the user tries a folder outside its share?**  
   **Answer:** Access should be denied; the account should remain confined to the assigned area.

3. **Should the lab be forwarded to the internet by default?**  
   **Answer:** No. Keep it private unless an approved external test is planned.

## Challenge and solution

**Challenge:** Upload succeeds but download returns permission denied. What do you check?

**Solution:** Review the account’s read/download permission for that share, underlying filesystem permissions, and the exact remote path. Adjust only the minimum lab permission needed, reconnect, retest, and restore the intended restriction after the exercise.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
