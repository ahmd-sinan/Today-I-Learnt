# Linux CLI: Essential Text Utilities (`tr`, `tee`, `wc`, `cut`) 

**Date:** 2026-12-14

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #tr #tee #wc #cut #TextProcessing #Pipes #SysAdmin

Today I learned four lightweight, pipe-friendly Linux text utilities used to translate or delete characters (`tr`), split output streams (`tee`), count lines/words/bytes (`wc`), and extract specific columns (`cut`).

---

## Translating & Deleting Characters (`tr`)
`tr` (translate) reads from standard input and translates specified characters into other characters, squeezes repeated characters, or deletes them completely.

### General Syntax
```bash
$ tr [options] set1 [set2]
```
*   **`set1`**: The list of characters in the text to be replaced or removed (required).
*   **`set2`**: The list of replacement characters (optional—not needed when deleting with `-d`).
*   **Quoting Tip:** Always wrap sets in **single quotes (`'...'`)** so Bash doesn't misinterpret special characters (like `{}` or `\n`) before `tr` sees them.

### Common `tr` Commands & Usages
| Command | Usage |
| :--- | :--- |
| **`tr abcdefghijklmnopqrstuvwxyz ABCDEFGHIJKLMNOPQRSTUVWXYZ`** | Convert all lowercase letters to uppercase (shorthand: `tr 'a-z' 'A-Z'`). |
| **`tr '{}' '()' < inputfile > outputfile`** | Translate curly braces `{}` into parentheses `()`. |
| **`echo "This is for testing" \| tr [:space:] '\t'`** | Translate whitespace into tabs (`\t`). |
| **`echo "This is for testing" \| tr -s [:space:]`** | Squeeze repeated occurrences of characters into a single one using **`-s`**. |
| **`echo "the geek stuff" \| tr -d 't'`** | Delete all occurrences of specified characters using **`-d`** (outputs: `he geek suff`). |
| **`echo "my username is 432234" \| tr -cd [:digit:]`** | **Complement** (`-c`) + delete (`-d`): deletes everything *except* digits (outputs: `432234`). |
| **`tr -cd [:print:] < file.txt`** | Remove all non-printable (control/binary) characters from a file. |
| **`tr -s '\n' ' ' < file.txt`** | Join all lines in a file into a single space-separated line. |

### Practical `tr` Examples

**Example 1: Converting a mixed-case file to uppercase**
```bash
$ cat city | tr 'a-z' 'A-Z'
```

**Example 2: Translating only a specific range (`a-l` to `A-L`) in `/etc/passwd`**
```bash
$ head /etc/passwd
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
...

$ cat /etc/passwd | tr 'a-l' 'A-L' | head
root:x:0:0:root:/root:/BIn/BAsH
BIn:x:1:1:BIn:/BIn:/sBIn/noLoGIn
DAEmon:x:2:2:DAEmon:/sBIn:/sBIn/noLoGIn
...
```

---

## Splitting Output Streams (`tee`)
Named after a T-shaped plumbing pipe, **`tee`** takes the output of a command and splits it into two directions simultaneously:
1. Displays it live on **standard output** (your terminal screen).
2. Saves a copy of it to a **file** on disk.

### Practical `tee` Examples

**Example 1: View directory listing AND save it to a file**
```bash
$ ls -l | tee newfile
$ cat newfile          # Displays the exact same ls -l output
```

**Example 2: Finding config files in `/etc` while logging the results**
```bash
$ sudo find . -name "f*.conf" | tee /tmp/tee_output
./firewalld/firewalld.conf
./fprintd.conf
./highlight/filetypes.conf
./modprobe.d/firewalld-sysctls.conf
./fonts/fonts.conf
./security/faillock.conf
./libreport/forbidden_words.conf
./fuse.conf
./sane.d/fujitsu.conf

$ cat /tmp/tee_output
./firewalld/firewalld.conf
./fprintd.conf
...
```

> 🛡️ **SysAdmin Pro-Tips for `tee`:**
> *   **Append instead of overwrite (`-a`):** By default, `tee` overwrites the target file. Use **`tee -a logfile.txt`** to append!
> *   **Writing to `root`-owned files:** Running `sudo echo "127.0.0.1 myapp.local" >> /etc/hosts` fails because the shell handles `>>` as your normal user. Use `sudo tee -a` instead:
>     ```bash
>     $ echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
>     ```

---

## Counting Lines, Words & Bytes (`wc`)
`wc` (word count) counts the number of **lines**, **words**, and **bytes** in one or more files (or piped input). By default, all three counts are displayed in that exact order.

### `wc` Options
| Option | Description |
| :--- | :--- |
| **`-l`** | Displays the number of **lines**. |
| **`-c`** | Displays the number of **bytes**. |
| **`-w`** | Displays the number of **words**. |
| **`-m`** | *(Bonus)* Displays the number of **characters** (useful for multi-byte UTF-8 text). |

### Practical `wc` Examples

**Example 1: Count only the number of lines in a file**
```bash
$ wc -l filename
```

**Example 2: Count multiple files at once (with automatic total)**
```bash
$ wc *h
   66   191   1640 autogroup.h
   26    80    637 cpudeadline.h
   29    86    775 cpupri.h
  103   376   2647 features.h
  235   805   6177 pelt.h
 3231 10584  85973 sched.h
   14    58    616 sched-pelt.h
   15    47    406 smp.h
  310  1233   9482 stats.h
 4029 13460 108353 total
```

**Example 3: Piping into `wc -l` (Everyday SysAdmin Habit)**
```bash
# Count how many files/folders are in the current directory
$ ls -1 | wc -l

# Count how many user accounts exist on the system
$ wc -l /etc/passwd
```

---

## Extracting Columns (`cut`)
`cut` is designed for slicing out specific columns (fields) or character positions from structured, column-based files.
*   **Default delimiter:** The **`TAB`** character.
*   **Custom delimiter:** Use **`-d`** (e.g., `-d":"`, `-d","`, `-d" "`).
*   **Field selection:** Use **`-f`** (e.g., `-f2`, `-f1,3`, `-f1-4`).

### Practical `cut` Examples

**Example 1: Extracting the 2nd column from a tab-delimited file (`tabfile`)**
```bash
$ cat tabfile
Dobie   Gillis
Maynard Krebs
Zelda   Gilroy
Thalia  Menninger
Milton  Armitage

$ cut -f2 tabfile
Gillis
Krebs
Gilroy
Menninger
Armitage
```

**Example 2: Extracting the 3rd column delimited by a space**
```bash
$ ls -l | cut -d" " -f3
```

**Example 3: Extracting usernames (field 1) and shells (field 7) from `/etc/passwd`**
```bash
$ cut -d: -f1,7 /etc/passwd | head -5
root:/bin/bash
daemon:/usr/sbin/nologin
bin:/usr/sbin/nologin
sys:/usr/sbin/nologin
sync:/bin/sync
```

**Example 4: Cutting by exact character positions (`-c`)**
```bash
# Extract only the first 10 characters of every line (e.g., permission bits from ls -l)
$ ls -l | cut -c 1-10
```

> 💡 **Note on `cut` vs. `awk` for Space-Separated Output:**
> `cut -d" "` treats *every single space* as a separate delimiter, which can shift columns if a command like `ls -l` aligns text with multiple consecutive spaces. If you run into that, either squeeze the spaces first with `tr -s ' '` (`ls -l | tr -s ' ' | cut -d' ' -f3`) or use `awk '{print $3}'`!
