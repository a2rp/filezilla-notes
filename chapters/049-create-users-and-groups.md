# Chapter 049: Create Users and Groups

## Give each person an account

A user account identifies a person or service when it connects. Avoid shared accounts where individual accountability matters. A group can collect accounts that need similar access rules, making administration easier, but group membership should be reviewed.

Create accounts only for approved people and services. Use unique credentials and an authentication method supported by the server version. Do not give every account administrative permissions. Disable or remove accounts when access is no longer required, following organizational policy.

## Least privilege by role

A download-only user should not receive write or delete access. An upload account might be able to create files in an incoming folder but not read unrelated customer folders. A service account should have narrowly scoped access and a documented owner.

Example group plan: `Uploaders` can write to `/incoming`; `Reviewers` can read `/incoming` and move approved items through an administrator-controlled process; only `Admins` can modify server configuration.

## Exercises with answers

1. **Why avoid a shared team password?**  
   **Answer:** It prevents clear accountability and makes revocation difficult.

2. **Should an upload-only account be able to read every server folder?**  
   **Answer:** No. Scope it to the required directory and actions.

3. **What should happen when a contractor leaves?**  
   **Answer:** Revoke or disable access promptly and review any keys or shared credentials they used.

## Challenge: define two account roles

A team needs one person to download reports and another to upload new reports. Define minimal permissions.

**Solution:** Give the downloader read/list access only to the approved report folder. Give the uploader create/write access only to the incoming folder, with overwrite/delete disabled unless specifically required. Use distinct accounts and test both roles.

## References

- [FileZilla Server documentation](https://wiki.filezilla-project.org/FileZilla_Server)
