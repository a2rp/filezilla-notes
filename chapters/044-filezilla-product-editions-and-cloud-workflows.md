# Chapter 044: FileZilla Product Editions and Cloud Workflows

## Product editions

FileZilla Client is used for common file-transfer protocols such as FTP, FTPS, and SFTP. FileZilla Pro is a separate commercial edition that adds integrations for supported cloud-storage services. Which providers and operations are available can change, so check the current official feature list before designing a workflow or buying a license.

Do not confuse object storage with an FTP server. A cloud provider may store objects in buckets or containers rather than ordinary folders. The Client’s interface may present a folder-like view, but permissions, object names, versioning, and deletion behavior can differ from a traditional filesystem.

## Plan a cloud transfer carefully

Confirm the correct account, region, bucket/container, and role. Use least-privilege credentials and avoid exposing access keys. Understand whether deleting or replacing an item changes versions or permanently removes data. Test with a harmless object and verify the destination before bulk transfer.

Example: a team needs to send sample images to a cloud bucket. Confirm the provider integration is supported in the edition, authenticate through the approved method, choose a test prefix, upload one sample, and verify it in the provider’s console before moving a large batch.

## Exercises with answers

1. **Does every FileZilla edition necessarily include every cloud provider integration?**  
   **Answer:** No. Check the current edition and feature availability.

2. **Are cloud buckets always identical to normal folders?**  
   **Answer:** No. They can have different permissions, versioning, and object semantics.

3. **What should you do before a bulk cloud upload?**  
   **Answer:** Test with one harmless object and confirm account, bucket, permissions, and destination.

## Challenge: compare two workflows

A company has an SFTP host and an object-storage bucket. What should you compare before choosing a route?

**Solution:** Compare approved protocol/provider support, identity and secret handling, access policies, retention/versioning, network path, audit logs, destination semantics, cost/quotas if applicable, and recovery behavior. Test the chosen route in a non-production location.

## References

- [FileZilla Client features](https://filezilla-project.org/client_features.php)
