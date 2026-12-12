# Linux CLI: File Manipulation Utilities (`sort`, `uniq`, `paste`, `join`, `split`) & Regular Expressions 

**Date:** 2026-12-12

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #sort #uniq #paste #join #split #Regex #TextProcessing #SysAdmin

Today I learned how to manipulate, organize, merge, and break apart text files using five core Linux utilities—`sort`, `uniq`, `paste`, `join`, and `split`—along with the fundamentals of **Regular Expressions (Regex)** for pattern matching.

---

## Sorting Text (`sort`)
`sort` rearranges the lines of a text file in ascending or descending order according to a sort key. By default, it sorts in **ASCII order** (essentially alphabetical, with numbers and uppercase letters coming before lowercase). You can also use `-t` to specify a field delimiter and `-k` to sort by a specific column.

### Essential `sort` Syntax
| Syntax | Usage |
| :--- | :--- |
| **`sort <filename>`** | Sort the lines in the specified file according to the characters at the beginning of each line. |
| **`cat file1 file2 \| sort`** | Combine the two files, then sort all lines and display the output on the terminal. |
| **`sort -r <filename>`** | Sort the lines in **reverse** (descending) order. |
| **`sort -k 3 <filename>`** | Sort the lines by the **3rd field (column)** on each line instead of the beginning. |

### Practical Example: Sorting `/etc/default/grub`
```bash
$ cat /etc/default/grub
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=1G-4G:192M,4G-64G:256M,64G-:512M rhgb quiet"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true

$ sort /etc/default/grub
GRUB_CMDLINE_LINUX="crashkernel=1G-4G:192M,4G-64G:256M,64G-:512M rhgb quiet"
GRUB_DEFAULT=saved
GRUB_DISABLE_RECOVERY="true"
GRUB_DISABLE_SUBMENU=true
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_ENABLE_BLSCFG=true
GRUB_SAVEDEFAULT=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_TIMEOUT=5
```

> 💡 **SysAdmin Pro-Tip (Numeric Sorting `-n` & Delimiters `-t`):**
> By default, `sort` sorts numbers alphabetically (`10` comes before `2`). Always use **`-n`** for numeric sorting! For example, to sort `/etc/passwd` by UID (column 3, separated by `:`):
> ```bash
> $ sort -t: -k 3 -n /etc/passwd
> ```

---

## Removing Duplicates (`uniq`)
`uniq` removes **duplicate consecutive lines** in a text file, making it great for cleaning up logs and lists.

> ⚠️ **Crucial Rule:** Because `uniq` only detects duplicates that are **adjacent (next to each other)**, you almost always run `sort` first and pipe the output into `uniq`—or use **`sort -u`** to sort and deduplicate in a single step!

### Practical Examples
```bash
# Remove duplicate entries across multiple files (two equivalent methods)
$sort file1 file2 \vert{} uniq > file3$ sort -u file1 file2 > file3

# Count how many times each line appears (-c = count)
$ sort logfile.txt | uniq -c

# Show ONLY the lines that are duplicated (-d = duplicates only)
$ sort logfile.txt | uniq -d
```

**Comparing `sort` vs. `sort -u`:**
```bash
$ sort uniqdemo.txt
beaver
beaver
eddie
eddie
june
larry
lumpy
lumpy
wally
wally
ward
whitey

$ sort -u uniqdemo.txt
beaver
eddie
june
larry
lumpy
wally
ward
whitey
```

---

## Merging Files Side-by-Side (`paste`)
Suppose you have one file with employee names (`Robert Norton`, `Ted Yelsky`, etc.) and a second file with their Employee IDs and phone numbers (`E001 834-677-1367`, `E002 831-936-5892`, etc.). **`paste`** merges them horizontally—combining Line 1 of `file1` with Line 1 of `file2`, Line 2 with Line 2, and so on.

### Key `paste` Options
*   **`-d <delimiters>`**: Specifies a custom delimiter (e.g., `,`, `:`, `|`, space) instead of the default **Tab**. If you pass multiple delimiters, `paste` cycles through them in order.
*   **`-s` (Serial)**: Appends data in **series** (horizontally, turning all lines of a single file into one line) rather than in parallel.

### Practical Examples
```bash
$ cat phone
555-123-4567
555-231-3891
555-893-1048
555-732-7320

$ cat names
Wally
Beaver
Lumpy
June

# Default merge (separated by a Tab)
$ paste phone names
555-123-4567    Wally
555-231-3891    Beaver
555-893-1048    Lumpy
555-732-7320    June

# Merge using a colon (:) delimiter
$ paste -d ':' phone names
555-123-4567:Wally
555-231-3891:Beaver
555-893-1048:Lumpy
555-732-7320:June

# Merge into CSV format using a comma (,)
$ paste -d, file1 file2

# Serial mode (-s): turn a vertical list of names into a single comma-separated line
$ paste -s -d ',' names
Wally,Beaver,Lumpy,June
```

---

## Merging Files on a Common Field (`join`)
`join` is like an enhanced, database-style version of `paste`. Instead of blindly stitching lines together, it checks whether two files share a **common field** (like a phone number or Employee ID) and merges matching lines **without repeating the common column**.

### Practical Example (`phonebook` + `cities`)
```bash
$ cat phonebook
555-123-4567    Wally
555-231-3891    Beaver
555-893-1048    Lumpy
555-732-7320    June

$ cat cities
555-123-4567    Seattle
555-231-3891    Copenhagen
555-893-1048    Madison
555-732-7320    Corvallis

$ join phonebook cities
555-123-4567 Wally Seattle
555-231-3891 Beaver Copenhagen
555-893-1048 Lumpy Madison
555-732-7320 June Corvallis
```

> ⚠️ **SysAdmin Pro-Tip:**
> By default, `join` matches on the **1st column** of both files and requires both files to be **pre-sorted** on that join field! If your files use a custom delimiter (like `,`), pass `-t ','`.

---

## Breaking Up Large Files (`split`)
`split` breaks a large file into smaller, equal-sized chunks for easier viewing, transferring, or processing.
*   **Default behavior:** Splits into **1,000-line** segments, leaving the original file untouched, and names the output files with the prefix **`x`** (`xaa`, `xab`, `xac`, ...).
*   **Custom prefix:** `split <infile> <prefix>` (e.g., `lwordsaa`, `lwordsab`, ...).

### Practical Example: Splitting a Dictionary File
```bash
# Check the total lines, words, and bytes using wc
$ wc /usr/share/dict/linux.words
479826 479826 4953598 /usr/share/dict/linux.words

# Split into 1,000-line chunks prefixed with 'lwords'
$ split /usr/share/dict/linux.words lwords

# Inspect the first 10 generated segments
$ ls -l lwords* | head -10
-rw-rw-r-- 1 coop coop  8699 Jan 12 09:15 lwordsaa
-rw-rw-r-- 1 coop coop 10091 Jan 12 09:15 lwordsab
-rw-rw-r-- 1 coop coop 10689 Jan 12 09:15 lwordsac
-rw-rw-r-- 1 coop coop 10177 Jan 12 09:15 lwordsad
-rw-rw-r-- 1 coop coop  9850 Jan 12 09:15 lwordsae
...

# Verify all chunks add up to the exact original total
$ wc lwords* | grep total
479826 479826 4953598 total
```

### Bonus `split` Options & Reassembling
```bash
# Split by custom line count (e.g., 500 lines per file)
$ split -l 500 biglog.txt chunk_

# Split by file size (e.g., 10 MB per file — great for large backups/uploads)
$ split -b 10M archive.tar.gz part_

# Reassemble split files back into the original file using cat
$ cat part_* > restored_archive.tar.gz
```

---

## Regular Expressions (Regex) & Search Patterns 
**Regular expressions** are text strings used to match specific patterns or positions (such as the start or end of a line). They combine normal characters with special **meta-characters** (like `.`, `*`, `^`, `$`).

*   **Where Regex is used:** `grep`, `sed`, `awk`, `vi`/`vim`, `find`, and programming languages like Python, Perl, and Ruby.
*   **Regex vs. Shell Wildcards:** Regular expressions are **not** the same as Bash filename wildcards (globbing). For example, in Bash `*` means *"any characters"*, whereas in Regex `*` means *"0 or more repetitions of the preceding character"*.

### Core Regex Search Patterns
| Pattern | Usage |
| :--- | :--- |
| **`.` (dot)** | Match any **single** character. |
| **`a\|z`** | Match **`a` or `z`** (alternation). |
| **`$`** | Match the **end** of a line. |
| **`^`** | Match the **beginning** of a line. |
| **`*`** | Match the preceding item **0 or more times**. |

### Practical Regex Examples
Applied to the sentence: **`the quick brown fox jumped over the lazy dog`**

| Regex Pattern | What It Matches | Why |
| :--- | :--- | :--- |
| **`a..`** | `azy` | Matches `a` followed by any two characters. |
| **`b.\|j.`** | `br` and `ju` | Matches `b` + any 1 char **OR** `j` + any 1 char. |
| **`..$`** | `og` | Matches the last two characters at the end of the line. |
| **`l.*`** | `lazy dog` | Matches `l` followed by 0 or more of any character to the end of the line. |
| **`l.*y`** | `lazy` | Matches `l`, then anything in between, ending at `y`. |
| **`the.*`** | `the quick brown fox jumped over the lazy dog` | Matches `the` followed by everything else on the line. |

> 💡 **SysAdmin Pro-Tip (`grep -E` for Extended Regex):**
> Basic `grep` treats `|` as a literal character unless you escape it (`\|`). Always use **`grep -E`** (Extended Regex) when using `|` or `+`:
> ```bash
> # Search a log file for lines containing either "ERROR" or "CRITICAL"
> $ grep -E "ERROR|CRITICAL" /var/log/syslog
> ```
