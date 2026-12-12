# Chapter 001: Your FileZilla Learning Map

## What you will learn

FileZilla is a family of tools for moving files between computers. These notes explain two parts:

- **FileZilla Client** is the app you use on your computer to connect to another computer and upload or download files.
- **FileZilla Server** is software that lets a computer offer file-transfer access to approved users.

A client and a server are roles in a conversation. Your laptop can be the client while a remote machine is the server. In a practice lab, one computer can even run both roles.

## A simple picture

Imagine you need to publish a website file. Your local computer has `index.html`; a remote web host has a folder for the website. You connect with a supported protocol, choose the correct remote folder, and upload the file. FileZilla shows connection messages and transfer results so you can tell whether the operation worked.

```text
Your computer (Client)  -- secure file-transfer connection -->  Remote computer (Server)
       index.html       ------------------------------------->  website/index.html
```

The protocol matters. FTP, FTPS, and SFTP are different ways to transfer files. FTPS protects FTP with TLS. SFTP is a file-transfer protocol carried over SSH; despite the similar name, it is not FTP with an “S”. Later chapters compare them and show how to configure each one.

## How to use this course

The chapter numbers are a suggested path. Start with the basic vocabulary, then learn the client, connections, transfers, and troubleshooting. After that, study server setup and safe operation. Try each exercise before reading its answer. Use a test folder and test server for practice; never experiment on important production files.

A good practice routine is:

1. Read the explanation once without copying commands.
2. Repeat the example using your own harmless test files.
3. Predict what should happen before clicking a control.
4. Compare the result with the expected answer.
5. Write down the exact error text if something fails.

## A tiny worked example

Suppose the local folder is `C:\Practice\site` and the remote folder is `/var/www/example`.

1. Connect using the site’s approved secure protocol and credentials.
2. On the local side, open `C:\Practice\site`.
3. On the remote side, open `/var/www/example`.
4. Select `index.html` locally and upload it.
5. Confirm the transfer queue reports success, then check that the remote file is present.

The path names are examples only. A server may use a different remote directory, and you should ask its administrator which directory is intended.

## Exercises

### 1. Identify the roles
You use FileZilla Client on your laptop to send `photo.jpg` to a company server. Which computer is the client, and which is the server?

**Answer:** The laptop running FileZilla Client is the client. The company computer accepting the connection is the server.

### 2. Choose a safe practice file
You want to learn uploading. Should you test with your only copy of an important document or with a duplicate in a practice folder?

**Answer:** Use a duplicate in a practice folder. Practice transfers can overwrite, rename, or move files if the wrong action is selected.

### 3. Explain the workflow
Put these actions in order: choose a remote folder, connect, select a local file, verify the result.

**Answer:** Connect, choose the remote folder, select and transfer the local file, then verify the result in the queue and remote listing.

## Coding-free challenge

Create a local folder named `filezilla-practice`. Inside it, create two harmless text files named `upload-me.txt` and `keep-local.txt`. Write one sentence in each. Before transferring anything, say which file you intend to upload and which should stay local.

**Solution:** The intended upload is `upload-me.txt`; `keep-local.txt` stays on the computer. The exercise is complete when you can identify the target file and destination before starting a transfer.

## Key ideas

- Client software starts a connection; server software accepts it.
- A transfer needs a destination, a protocol, and permission to access the relevant files.
- Check the destination before uploading, downloading, overwriting, or deleting.
- Learn in a harmless practice environment before working with valuable data.

## References

- [FileZilla Client documentation](https://wiki.filezilla-project.org/Documentation)
