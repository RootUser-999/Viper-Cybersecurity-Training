# Week 2 -- Day 5 (Friday)

# Linux File Viewing, Searching, and File Types

## 1. Learning Objectives

-   Read file contents and selected portions of files.
-   Search for files and text with `locate`, `find`, and `grep`.
-   View system information from `/proc`.
-   Recognize common Kali terminal colors.
-   Understand Linux file extensions.

## 2. File Viewing Commands

### `cat` --- Display file contents

Displays a file's contents in the terminal.

``` bash
cat filename
cat notes.txt
```

### `more` --- Read page by page

Displays a file one screen at a time. Press `Space` for the next page,
`Enter` for one line, and `q` to quit.

``` bash
more filename
more /etc/passwd
```

### `head` --- First 10 lines

Displays the first 10 lines by default. Use `-n` to choose a line count.

``` bash
head filename
head -n 5 filename
```

### `tail` --- Last 10 lines

Displays the last 10 lines by default. Use `-n` to choose a line count.

``` bash
tail filename
tail -n 5 filename
```

## 3. Help and Manual Pages

  Command       Purpose
  ------------- -------------------------------
  `ls --help`   Shows help for `ls`.
  `man ls`      Opens the `ls` manual page.
  `man grep`    Opens the `grep` manual page.
  `man find`    Opens the `find` manual page.

``` bash
ls --help
man ls
```

Press `q` to exit a manual page.

## 4. Identify File Types

The `file` command identifies a file's type based on its contents and
characteristics.

``` bash
file filename
file notes.txt
file /bin/ls
```

### Linux File Extensions

Linux does not require file extensions. A file can work without `.txt`,
`.sh`, or another suffix. Linux tools often identify file types by
contents and metadata rather than only by the filename extension.

Examples:

``` text
notes
notes.txt
script.sh
image.png
```

## 5. Search for Files and Text

### `locate` --- Search by name

Searches a database of file paths.

``` bash
locate filename
locate passwd
locate notes.txt
```

Note: Newly created files may not appear until the database is updated.
On systems with `plocate` or `mlocate`, updating may be done with:

``` bash
sudo updatedb
```

### `grep` --- Search inside a file

Searches file contents for a matching string or pattern.

``` bash
grep root /etc/passwd
grep -i root /etc/passwd
```

-   `grep`: search utility
-   `-i`: ignore uppercase/lowercase differences
-   `root`: search term
-   `/etc/passwd`: file being searched

### `find` --- Search by criteria

Search for files matching a size unit of 10 megabytes:

``` bash
find / -size 10M
```

Find files smaller than 10 megabytes:

``` bash
find / -size -10M
```

Find files larger than 10 megabytes:

``` bash
find / -size +10M
```

Find files owned by user `kali`:

``` bash
find / -user kali
```

Suppress permission-denied messages during a whole-system search:

``` bash
find / -user kali 2>/dev/null
```

Note: GNU `find` uses rounded-up size units; `-size 10M` is not an exact
byte-for-byte 10 MB match. Searching from `/` may take time and produce
permission errors.

## 6. View CPU Information

`/proc` is a virtual filesystem that provides kernel and system
information. `/proc/cpuinfo` contains CPU details.

``` bash
more /proc/cpuinfo
cat /proc/cpuinfo
less /proc/cpuinfo
```

Information may include CPU model, vendor, processor entries, and
supported features. Files under `/proc` are virtual system information,
not ordinary files saved on disk.

## 7. Kali Linux Terminal Color Patterns

Kali's terminal may use colors to distinguish file types. Common
conventions include:

  Color               Common Meaning
  ------------------- -----------------------------------------------
  Blue                Directory
  White / Default     Regular file
  Green               Executable file
  Red                 Archive or compressed file (often configured)
  Light blue / Cyan   Symbolic link

Show colored file listings:

``` bash
ls --color=auto
ls -la --color=auto
```

Note: Colors depend on terminal and `LS_COLORS` settings. They are
conventions, not a safety indicator. Use `file` to inspect a file type.

## 8. Command Summary

  Command                      Purpose
  ---------------------------- --------------------------------------
  `cat filename`               Display file contents.
  `more filename`              Read page by page.
  `head filename`              Display first 10 lines.
  `tail filename`              Display last 10 lines.
  `head -n 5 filename`         Display first 5 lines.
  `tail -n 5 filename`         Display last 5 lines.
  `ls --help`                  Show command help.
  `man ls`                     Open manual.
  `file filename`              Identify file type.
  `locate filename`            Search file paths using a database.
  `grep -i root /etc/passwd`   Search for root, case-insensitively.
  `find / -size 10M`           Search by the 10M size unit.
  `find / -size -10M`          Search for files smaller than 10M.
  `find / -user kali`          Search files owned by `kali`.
  `more /proc/cpuinfo`         View CPU information page by page.

## 9. Practical Lab Exercises

### Exercise 1 --- Read a file

``` bash
cat /etc/passwd
more /etc/passwd
```

### Exercise 2 --- Show first and last lines

``` bash
head /etc/passwd
head -n 5 /etc/passwd
tail /etc/passwd
tail -n 5 /etc/passwd
```

### Exercise 3 --- Search text

``` bash
grep root /etc/passwd
grep -i root /etc/passwd
```

### Exercise 4 --- Search for files

``` bash
locate passwd
find / -size -10M 2>/dev/null
find / -user kali 2>/dev/null
```

### Exercise 5 --- Identify file types

``` bash
file /etc/passwd
file /bin/ls
```

### Exercise 6 --- View CPU information

``` bash
more /proc/cpuinfo
```

### Exercise 7 --- Explore colors

``` bash
ls --color=auto
ls -la --color=auto
```

## 10. Learning Outcomes

By the end of this session, I learned: - To read files using `cat` and
`more`. - To display first and last lines using `head` and `tail`. - To
use command help and manual pages. - To identify file types with
`file`. - To search for files using `locate` and `find`. - To search
text using `grep`. - To inspect CPU information through
`/proc/cpuinfo`. - To recognize common terminal color conventions. -
That Linux does not require file extensions.

------------------------------------------------------------------------

**Training:** Viper Academy -- Cybersecurity Training\
**Week:** 2\
**Day:** 5 -- Friday\
**Topics:** Linux File Viewing, Searching, File Types, System
Information, and Terminal Colors.
