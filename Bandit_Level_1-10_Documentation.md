<div style="background:#1F4E79;color:#ffffff;padding:28px 24px;border-radius:6px;text-align:center;">
  <div style="letter-spacing:3px;font-size:12px;color:#D6E4F0;margin-bottom:8px;">OVER THE WIRE</div>
  <h1 style="margin:0;font-size:32px;color:#ffffff;">OverTheWire Bandit Wargame Documentation</h1>
  <p style="margin:10px 0 0 0;font-size:16px;color:#D6E4F0;">Levels 1–10 (Level 0 to Level 9 Walkthrough)</p>
</div>

---

## Cover Page

| Field | Details |
|---|---|
| **Name** | Bishal Lamichhane |
| **ID** | 260330 |
| **Teacher** | Pratyush Prajapati |
| **Deadline** | 23 December 2026 |

---

## Abstract

This report documents the process of completing OverTheWire Bandit levels 0 through 9, which provide the credentials needed to access Bandit levels 1 through 10. Bandit is a beginner-oriented wargame that builds basic Linux command-line and security skills. For each level, the report states the goal, the connection details used, the commands executed, and the reasoning behind the solution.

The work covers practical skills such as navigating the filesystem, reading files with unusual names, locating hidden and specific files, and extracting information from text data. The results show that careful observation and correct use of standard Linux tools are sufficient to solve these introductory challenges. For security and fair use, the actual passwords retrieved during the exercise are not included in this report.

---

## Table of Contents

1. [Cover Page](#cover-page)
2. [Abstract](#abstract)
3. [Table of Contents](#table-of-contents)
4. [List of Figures](#list-of-figures)
5. [Introduction](#introduction)
6. [Environment and General Method](#environment-and-general-method)
7. [Level 0 → Level 1](#level-0--level-1)
8. [Level 1 → Level 2](#level-1--level-2)
9. [Level 2 → Level 3](#level-2--level-3)
10. [Level 3 → Level 4](#level-3--level-4)
11. [Level 4 → Level 5](#level-4--level-5)
12. [Level 5 → Level 6](#level-5--level-6)
13. [Level 6 → Level 7](#level-6--level-7)
14. [Level 7 → Level 8](#level-7--level-8)
15. [Level 8 → Level 9](#level-8--level-9)
16. [Level 9 → Level 10](#level-9--level-10)
17. [Conclusion](#conclusion)
18. [References](#references)

---

## List of Figures

> Note: Add screenshots in the indicated places during your own run. Figure numbers correspond to the level being documented.

| Figure    | Description                                                                    |
| --------- | ------------------------------------------------------------------------------ |
| Figure 1  | SSH login to Bandit Level 0 and reading the `readme` file.                     |
| Figure 2  | Reading the file named `-` in Level 1.                                         |
| Figure 3  | Reading the file with spaces in its name in Level 2.                           |
| Figure 4  | Listing hidden files in the `inhere` directory (Level 3).                      |
| Figure 5  | Identifying the human-readable file in `inhere` (Level 4).                     |
| Figure 6  | Using `find` to locate the target file by size and permissions (Level 5).      |
| Figure 7  | Using `find` to locate the file by owner, group, and size (Level 6).           |
| Figure 8  | Extracting the password line containing `millionth` from `data.txt` (Level 7). |
| Figure 9  | Finding the unique line in `data.txt` using `sort` and `uniq` (Level 8).       |
| Figure 10 | Extracting readable strings and locating the password in `data.txt` (Level 9). |

---

## Introduction

OverTheWire Bandit is an online wargame designed to teach the basics of using the Linux command line in a security context. Each level runs on a remote server and requires the player to find the password for the next level. The password is stored somewhere on the system, and the player must use appropriate commands to locate and read it.

This document covers Levels 1–10 as requested, interpreted as the sequence from the initial login (Level 0) up to obtaining the password for Level 10. The scope includes:

- Connecting to the Bandit server over SSH.
- Handling files with unusual names.
- Finding hidden files.
- Identifying file types and readable content.
- Searching the filesystem using file properties.
- Filtering and processing text data.

The purpose of this documentation is to show the method used for each level, not only the final result. Commands are included with brief explanations so the steps can be reproduced.

---

## Environment and General Method

| Item                 | Value                                       |
| -------------------- | ------------------------------------------- |
| **Target host**      | `bandit.labs.overthewire.org`               |
| **Port**             | `2220`                                      |
| **Protocol**         | SSH                                         |
| **Username pattern** | `bandit<N>` (where `N` is the level number) |

**Typical connection command:**

```bash
ssh bandit<N>@bandit.labs.overthewire.org -p 2220
```

**General approach used for each level:**

1. Read the level goal on the OverTheWire Bandit website.
2. Inspect the home directory using `ls`, `ls -la`, or `pwd`.
3. Use the appropriate tool based on the hint (for example `cat`, `file`, `find`, `grep`, `sort`, `uniq`, or `strings`).
4. Record the password shown in the command output.
5. Exit the session and use the password to log in to the next level.

> **Note:** Passwords are included below as recorded during the exercise. In a public writeup, consider redacting them to follow OverTheWire's fair-use expectations.

---

## Level 0 → Level 1

### Goal
Log into the game using SSH and read the password for Level 1 stored in a file named `readme` in the home directory.

### Steps and Commands
1. Connect to the server as `bandit0`:
   ```bash
   ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```
2. When prompted for a password, enter the initial password provided by OverTheWire: `bandit0`.
3. List the files in the home directory:
   ```bash
   ls
   ```
4. Read the `readme` file:
   ```bash
   cat readme
   ```

### Result
The `readme` file displayed the password for `bandit1`.

**Password for next level (bandit1):** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

### Explanation
This level confirms that SSH access works and introduces basic file listing and reading. `ls` shows visible files in the current directory, and `cat` prints a file's contents to the terminal.

**Evidence (Figure 1):**

![Figure 1: Level 0 to Level 1 screenshot](screenshot/bandit0.png)

---

## Level 1 → Level 2

### Goal
Read the password for Level 2 stored in a file named `-` located in the home directory.

### Steps and Commands
1. Log in as `bandit1` using the password obtained from Level 0.
2. Confirm the file exists:
   ```bash
   ls
   ```
3. Read the file using a path that prevents `-` from being interpreted as an option:
   ```bash
   cat ./-
   ```

### Result
The command displayed the password for `bandit2`.

**Password for next level (bandit2):** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

### Explanation
A filename of `-` is problematic because many commands treat `-` as standard input or as an option marker. Prefixing it with `./` tells the shell and command to treat it as a file in the current directory.

**Evidence (Figure 2):**

![Figure 2: Level 1 to Level 2 screenshot](screenshot/bandit1.png)

---

## Level 2 → Level 3

### Goal
Read the password for Level 3 stored in a file named `--spaces in this filename--` in the home directory.

### Steps and Commands
1. Log in as `bandit2`.
2. List files:
   ```bash
   ls
   ```
3. Read the file. Because the name begins with `--` and contains spaces, use `./` with quotes:
   ```bash
   cat ./"--spaces in this filename--"
   ```
   Equivalent command (using `--` to stop option parsing):
   ```bash
   cat -- "--spaces in this filename--"
   ```

### Result
The command displayed the password for `bandit3`.

**Password for next level (bandit3):** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

### Explanation
Spaces normally separate arguments in the shell, so the name must be quoted. Because the filename also starts with `--`, commands may treat it as an option; prefixing with `./` or using `--` tells the command to treat it as a filename.

**Evidence (Figure 3):**

![Figure 3: Level 2 to Level 3 screenshot](screenshot/bandit2.png)

---

## Level 3 → Level 4

### Goal
Find the password for Level 4, which is stored in a hidden file inside the `inhere` directory.

### Steps and Commands
1. Log in as `bandit3`.
2. Move into the `inhere` directory and list all files, including hidden ones:
   ```bash
   cd inhere
   ls -la
   ```
3. Read the hidden file (the exact name is shown by `ls -la`; in this level it is a dotfile such as `...Hiding-From-You`):
   ```bash
   cat ./...Hiding-From-You
   ```

### Result
The hidden file contained the password for `bandit4`.

**Password for next level (bandit4):** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

### Explanation
Files whose names begin with `.` are hidden from normal `ls` output. The `-a` option shows all files, including hidden entries. The `-l` option gives a detailed listing, which helps confirm the file is a regular readable file.

**Evidence (Figure 4):**

![Figure 4: Level 3 to Level 4 screenshot](screenshot/bandit3.png)

---

## Level 4 → Level 5

### Goal
Find the password for Level 5. It is stored in the only human-readable file in the `inhere` directory.

### Steps and Commands
1. Log in as `bandit4`.
2. Inspect the directory:
   ```bash
   cd inhere
   ls
   ```
3. Check the type of each file:
   ```bash
   file ./*
   ```
4. Read the file identified as ASCII text / human-readable (confirmed by the `file` output):
   ```bash
   cat ./-file07
   ```

### Result
The human-readable file contained the password for `bandit5`.

**Password for next level (bandit5):** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

### Explanation
The `file` command examines file contents and reports their type. This is faster and safer than opening every file blindly, especially when some files contain binary data that would clutter the terminal.

**Evidence (Figure 5):**

![Figure 5: Level 4 to Level 5 screenshot](screenshot/bandit4.png)

---

## Level 5 → Level 6

### Goal
Find the password for Level 6 somewhere under the `inhere` directory. The file must be human-readable, 1033 bytes in size, and not executable.

### Steps and Commands
1. Log in as `bandit5`.
2. Move into the directory:
   ```bash
   cd inhere
   ```
3. Search for files matching the known properties:
   ```bash
   find . -type f -size 1033c ! -executable
   ```
4. Confirm and display the matching file (path returned by `find`):
   ```bash
   file ./maybehere07/.file2
   cat ./maybehere07/.file2
   ```

### Result
The file matching all three conditions contained the password for `bandit6`.

**Password for next level (bandit6):** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

### Explanation
`find` can filter by file type, size, and permissions. `-type f` limits results to regular files, `-size 1033c` matches files exactly 1033 bytes (`c` means bytes), and `! -executable` excludes executable files. This avoids manually checking many directories.

**Evidence (Figure 6):**

![Figure 6: Level 5 to Level 6 screenshot](screenshot/bandit5.png)

---

## Level 6 → Level 7

### Goal
Find the password for Level 7 somewhere on the server. The file is owned by user `bandit7`, owned by group `bandit6`, and 33 bytes in size.

### Steps and Commands
1. Log in as `bandit6`.
2. Search from the root directory:
   ```bash
   find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
   ```
3. Read the matching file (path returned by `find`):
   ```bash
   cat /var/lib/dpkg/info/bandit7.password
   ```

### Result
The matching file contained the password for `bandit7`.

**Password for next level (bandit7):** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

### Explanation
Because the file could be anywhere on the system, the search starts at `/`. The `-user` and `-group` tests narrow results by ownership. `2>/dev/null` redirects permission-denied errors away from the terminal, making the useful result easier to see.

**Evidence (Figure 7):**

![Figure 7: Level 6 to Level 7 screenshot](screenshot/bandit6.png)

---

## Level 7 → Level 8

### Goal
Find the password for Level 8. It is stored in `data.txt` next to the word `millionth`.

### Steps and Commands
1. Log in as `bandit7`.
2. Confirm the file is present:
   ```bash
   ls
   ```
3. Search for the line containing `millionth`:
   ```bash
   grep "millionth" data.txt
   ```

### Result
The line containing `millionth` also contained the password for `bandit8`.

**Password for next level (bandit8):** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

### Explanation
`grep` searches text for a pattern and prints matching lines. Since the password is on the same line as the keyword, this directly reveals the needed value without manually scanning the file.

**Evidence (Figure 8):**

![Figure 8: Level 7 to Level 8 screenshot](screenshot/bandit7.png)

---

## Level 8 → Level 9

### Goal
Find the password for Level 9. It is stored in `data.txt` and is the only line of text that occurs only once.

### Steps and Commands
1. Log in as `bandit8`.
2. Sort the file and filter for unique lines:
   ```bash
   sort data.txt | uniq -u
   ```

### Result
The command printed the single line that appears only once, which is the password for `bandit9`.

**Password for next level (bandit9):** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

### Explanation
`uniq` detects repeated adjacent lines, so the input must be sorted first. `sort` groups identical lines together, and `uniq -u` prints only lines that occur once. This combination is a standard way to isolate unique entries in a text file.

**Evidence (Figure 9):**

![Figure 9: Level 8 to Level 9 screenshot](screenshot/bandit8.png)

---

## Level 9 → Level 10

### Goal
Find the password for Level 10. It is stored in `data.txt` in one of the few human-readable strings, preceded by several `=` characters.

### Steps and Commands
1. Log in as `bandit9`.
2. Extract readable strings and filter for lines containing `=`:
   ```bash
   strings data.txt | grep "="
   ```
3. Inspect the output and identify the line that contains the password after the `=` characters.

### Result
The filtered output revealed a human-readable string containing the password for `bandit10`.

**Password for next level (bandit10):** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

### Explanation
`data.txt` contains binary/non-printable data, so `cat` is not useful on its own. `strings` extracts sequences of printable characters from a file. Piping the result to `grep "="` narrows the output to lines matching the hint.

**Evidence (Figure 10):**

![Figure 10: Level 9 to Level 10 screenshot](screenshot/bandit9.png)

---

## Conclusion

Completing Bandit Levels 0 through 9 required a small but important set of Linux skills: connecting over SSH, navigating directories, reading files, handling unusual filenames, finding hidden files, identifying file types, searching by file attributes, and processing text with filters. Each level built on the previous one by introducing a slightly different obstacle that could be solved with standard command-line tools.

The main lesson from these levels is that most problems can be solved by understanding how the shell interprets input and by choosing the right tool for the job. These same skills form a foundation for later system administration and security tasks, where locating and interpreting information accurately matters more than guessing.

---

## References

1. OverTheWire. (n.d.). *Bandit Wargame*. https://overthewire.org/wargames/bandit/
2. OverTheWire. (n.d.). *Bandit Level 0*. https://overthewire.org/wargames/bandit/bandit0.html
3. OverTheWire. (n.d.). *Bandit Level 1*. https://overthewire.org/wargames/bandit/bandit1.html
4. OverTheWire. (n.d.). *Bandit Level 2*. https://overthewire.org/wargames/bandit/bandit2.html
5. OverTheWire. (n.d.). *Bandit Level 3*. https://overthewire.org/wargames/bandit/bandit3.html
6. OverTheWire. (n.d.). *Bandit Level 4*. https://overthewire.org/wargames/bandit/bandit4.html
7. OverTheWire. (n.d.). *Bandit Level 5*. https://overthewire.org/wargames/bandit/bandit5.html
8. OverTheWire. (n.d.). *Bandit Level 6*. https://overthewire.org/wargames/bandit/bandit6.html
9. OverTheWire. (n.d.). *Bandit Level 7*. https://overthewire.org/wargames/bandit/bandit7.html
10. OverTheWire. (n.d.). *Bandit Level 8*. https://overthewire.org/wargames/bandit/bandit8.html
11. OverTheWire. (n.d.). *Bandit Level 9*. https://overthewire.org/wargames/bandit/bandit9.html
12. Linux man-pages project. (n.d.). *Linux manual pages (ssh, ls, cat, file, find, grep, sort, uniq, strings)*. https://man7.org/linux/man-pages/
