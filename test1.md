# Disk Analysis

## Challenge Information
- Platform: picoCTF
- Category: Forensics
- Tools: fls, icat

## 1. Investigation

First, I examined the disk image
using the fls command.

## 2. Commands

\```bash
fls -r -o 360448 disk.flag.img | grep -i "\.txt"
\```

\```bash
icat -o 360448 disk.flag.img 2371
\```

## 3. Solution

I found flag.uni.txt and extracted
its contents using icat.

## 4. What I learned

- How to examine a filesystem
- How to extract files using inode numbers
