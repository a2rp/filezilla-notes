# Chapter 065: Guided Project — Secure File Publishing

## Goal

Publish a small static page to a staging server without exposing secrets or overwriting production content. Use a server you are authorized to access. If no test server is available, complete the planning steps without connecting.

## Prepare the files

Create a local folder named `practice-site` containing:

```text
practice-site/
  index.html
  styles.css
  images/logo.png
```

Put only harmless sample content in these files. Do not include `.env`, private keys, database backups, or customer data. Make a short expected-file list so you can compare it with the remote result.

## Publish step by step

1. Create a clearly named Site Manager profile such as `Staging - SFTP` or the exact secure protocol supported by your host.
2. Verify the server identity and authenticate using the assigned account.
3. Open the approved staging web directory on the remote side.
4. Open local `practice-site` and confirm both path bars.
5. Upload the three expected files and wait for every queue item to finish.
6. Compare the remote list with the expected list; verify sizes or checksums where available.
7. Ask the site owner to review the staging page before any production release.

## Exercises with answers

1. **Why is staging used?**  
   **Answer:** It allows review and testing without changing the live production site.

2. **Which files must stay out of the public folder?**  
   **Answer:** Secrets such as private keys, `.env` credentials, and unrelated confidential data.

3. **What proves all three files were accounted for?**  
   **Answer:** Successful queue results plus a remote listing matching the expected file list and paths.

## Challenge and solution

**Challenge:** The remote directory already contains `index.html`. How do you avoid destroying it before review?

**Solution:** Do not blindly overwrite it. Use a separate staging subfolder or a unique filename such as `index-preview.html`, verify the path, and obtain approval. Keep a backup and use a reviewed promotion process for production.

## References

- [FileZilla Client tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
