# copy /b in CMD

/b = binary mode (as opposed to /a = ASCII/text mode). Tells copy to treat the file as raw binary data — copies it byte-for-byte without stopping at an EOF character (Ctrl+Z / 0x1A) the way text mode does.

### Syntax:
copy /b source destination.

## Why it matters:
1. In /a (text) mode, copy stops reading at the first 0x1A byte it finds — fine for .txt files, but it'll silently truncate binary files (images, exes, zips) if they happen to contain that byte sequence.
1. /b forces a full, exact copy regardless of content — this is the default for most files but you specify it explicitly to be safe, especially when scripting or when combining files.

### Common use — concatenating/merging files (binary append):

copy /b file1.jpg + file2.txt output.jpg
  * This appends file2.txt's bytes onto the end of file1.jpg, byte-for-byte, without any text-mode interference. Output is still a valid jpg (viewers ignore trailing junk) but now also contains the hidden file's raw bytes.

## on Linux:
foremost -i photo_with_secret.jpg -o output_dir



