# Chapter 067: Capstone — Secure File-Transfer Workflow

## Scenario

A small team receives monthly reports from two partners and publishes approved summaries to a website. Partners must not see each other’s files. Internal reviewers can read submissions. Only a release owner can publish approved summaries. The workflow must use secure transport, keep an audit trail, and avoid overwriting production data accidentally.

## Design before connecting

Create distinct accounts for Partner A, Partner B, Reviewer, and Release Owner. Each partner gets a separate incoming folder and can upload only there. Reviewers can read incoming data and write to a review area. The release owner can upload approved public summaries to a staging directory, then promote them through a reviewed release process. Server administration remains limited to the administrator.

Use the secure protocol supported by the chosen service. Verify certificates or host keys. Protect credentials and keys. Define file retention, backups, logging, and incident contacts. Avoid placing raw partner data or secrets in the public web root.

## Monthly workflow

1. Confirm partner identities and expected filenames.
2. Connect with the assigned profile and verify the server identity.
3. Partners upload to their own incoming folder.
4. Reviewers compare the submitted files with the expected manifest and verify integrity.
5. Reject or quarantine unexpected files; do not execute or open untrusted attachments casually.
6. The release owner prepares an approved summary in staging.
7. Review the remote path and overwrite decision, upload the summary, and verify the result.
8. Record completion and follow the retention schedule.

## Exercises with answers

1. **Can Partner A browse Partner B’s folder?**  
   **Answer:** No. Account and filesystem permissions should isolate the folders, and this must be tested.

2. **Who publishes the public summary?**  
   **Answer:** The designated release owner after review and approval.

3. **Should raw partner files be placed in the public website directory?**  
   **Answer:** No. Keep them in restricted storage.

4. **What proves the monthly batch is complete?**  
   **Answer:** Every expected file is accounted for, transfer results are successful, integrity checks pass where required, and the process is recorded.

## Capstone challenge and solution

**Challenge:** Partner B uploads a file with a name that matches an existing approved report. What should happen?

**Solution:** Do not overwrite automatically. Verify the sender, expected manifest, and approval status. Preserve the current approved copy, place the new submission in a distinct incoming/quarantine name or folder, let reviewers compare it, and publish only after explicit approval. Record the decision and keep rollback data according to policy.

## Completion checklist

- Secure profile and identity verified.
- Separate partner accounts and folders tested.
- Reviewer and release permissions tested.
- No private files in public destinations.
- Queue outcomes and integrity checks reviewed.
- Logs, backups, retention, and incident contacts documented.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
