# Chapter 040: Command-Line and Launch Options

## What the Client command line can do

FileZilla Client can be launched with options for tasks such as opening Site Manager, connecting to a named saved site, selecting a local folder, showing help, or displaying the version. These options start or control the graphical Client; they do not turn every edition into a full unattended transfer engine.

Typical examples documented by the project include:

```text
filezilla --help
filezilla --site-manager
filezilla --version
filezilla --local="C:\Practice Files"
```

The exact executable name and how to invoke it depend on operating system and installation path. On Windows, quote paths containing spaces. For a saved-site connection, the full site path may require special escaping; verify the installed version’s help/documentation and test with a non-production profile.

## Protect credentials

Never put a real password in a command-line URL or script. Command history, logs, process inspection, or shortcut properties may reveal it. Use the Client’s interactive prompt or an approved credential mechanism. Avoid putting usernames or hostnames in public screenshots if they identify private systems.

## Exercises with answers

1. **What is `--help` for?**  
   **Answer:** Displaying supported command-line help for the installed Client version.

2. **Why quote `C:\Practice Files`?**  
   **Answer:** The space would otherwise split the path into separate command arguments.

3. **Is embedding a password in a launch command safe?**  
   **Answer:** No. It can be exposed through history or process details.

## Challenge: make a safe shortcut

Create a shortcut that opens FileZilla with the local folder `C:\Training Files`. What safety detail matters?

**Solution:** Use the supported local-path option for the installed version and quote the path because it contains a space. Do not include a password or private key secret in the shortcut. Verify that the Client opens the intended folder before connecting.

## References

- [FileZilla documentation](https://wiki.filezilla-project.org/Documentation)
