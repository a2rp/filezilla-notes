# Chapter 024: ASCII, Binary, and Automatic Transfer Types

## Why transfer type matters

FTP historically supports different transfer representations. **ASCII** mode can translate line endings for text files. **Binary** mode transfers bytes without text conversion and is appropriate for images, archives, executables, PDFs, and most modern files. **Automatic** mode tries to select a mode based on filename rules.

A wrong text-mode conversion can damage a binary file. Binary transfer preserves bytes and is often the safest choice for files whose exact contents matter. Text transfer can be useful when moving plain text between systems with different line-ending conventions, but many current workflows store text in a way that does not require conversion. Follow the server or application guidance.

Examples: `photo.png`, `backup.zip`, and `app.exe` should be treated as binary. A plain `.txt` or source file may be text, depending on the workflow. A file named `data.txt` can still contain binary data, so extension-based automatic selection is not infallible.

## Verify after transfer

If a file opens incorrectly, compare source and destination sizes and, when possible, checksums. Re-transfer using the correct type. Do not repeatedly convert or overwrite the only copy; keep a backup of the original.

## Exercises with answers

1. **What type is appropriate for a ZIP archive?**  
   **Answer:** Binary.

2. **Can automatic mode always know a file’s true contents from its name?**  
   **Answer:** No. A misleading extension can cause a wrong guess.

3. **Why might ASCII mode help with text?**  
   **Answer:** It can translate text line endings between systems.

## Challenge: classify these files

Choose a safe transfer type for `banner.jpg`, `notes.txt`, and `mystery.dat`.

**Solution:** `banner.jpg` is binary. `notes.txt` is plain text and may use ASCII if line-ending translation is required; otherwise binary preserves exact bytes. `mystery.dat` should be treated as binary unless its format is known to be text. Check integrity after transfer.

## References

- [FileZilla usage instructions](https://wiki.filezilla-project.org/Using)
