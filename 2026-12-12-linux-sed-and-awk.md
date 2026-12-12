# Linux CLI: Text Processing Powerhouses (`sed` & `awk`) 

**Date:** 2026-12-12

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #sed #awk #TextProcessing #Scripting #SysAdmin

Today I learned how to automate text editing, stream filtering, and structured report generation using two of UNIX's most powerful lightweight utilities: **`sed`** and **`awk`**.

## Why Use `sed` and `awk` Instead of Python or Perl?
Many Linux users and administrators write scripts in comprehensive languages like Python or Perl, which is completely fine for complex tasks. However, `sed` and `awk` remain essential because:
*   **Lightweight & Fast:** They consume far fewer system resources and execute much faster than launching a full Python interpreter.
*   **Always Available:** During early system boot or in minimal recovery/container environments, heavy languages like Python may not even be installed or runnable—whereas `sed` and `awk` are always there.

---

## `sed` (Stream Editor) 
`sed` (short for **stream editor**) is one of the oldest and most popular UNIX utilities. It filters text and performs automated substitutions on files or data streams.

**How `sed` Works Under the Hood:**
1. Reads data line-by-line from an input file (or piped stream) into a temporary **working space** (pattern space).
2. Applies the specified list of editing operations/modifications in order.
3. Sends the final modified contents to **standard output** (your terminal or a redirected file), leaving the original file untouched by default.

### `sed` Command Syntax
| Command | Usage |
| :--- | :--- |
| **`sed -e command <filename>`** | Specify editing commands at the command line, process input from a file, and put the output on standard out (e.g., the terminal). |
| **`sed -f scriptfile <filename>`** | Specify a script file containing `sed` commands, operate on `<filename>`, and put output on standard out. |
| **`echo "I hate you" \| sed s/hate/love/`** | Use `sed` to filter standard input, putting output on standard out (`I love you`). |

*(Note: The **`-e`** option lets you chain multiple editing commands at once. It is optional if you are only running a single operation).*

### `sed` Basic Operations
Where `pattern` is the current string and `replace_string` is the new string:

| Command | Usage |
| :--- | :--- |
| **`sed s/pattern/replace_string/ file`** | Substitute the **first** occurrence of `pattern` in every line. |
| **`sed s/pattern/replace_string/g file`** | Substitute **all** occurrences (`g` = global) of `pattern` in every line. |
| **`sed 1,3s/pattern/replace_string/g file`** | Substitute all occurrences **only in lines 1 through 3**. |
| **`sed -i s/pattern/replace_string/g file`** | **In-place edit:** Save changes directly into the same file. |

> ⚠️ **CRITICAL WARNING: Be Careful with `-i`!**
> Using `sed -i` overwrites the file immediately and is **not reversible**. A much safer workflow is to preview or redirect the output to a new file first, verify it, and then replace the original:
> ```bash
> $ sed s/pattern/replace_string/g file1 > file2
> $ cat file2
> $ mv file2 file1
> ```
> *Pro-Tip: If you do use `-i`, pass a backup extension like **`sed -i.bak 's/old/new/g' file1`**—this edits `file1` in-place while automatically saving the original as `file1.bak`!*

### Practical `sed` Examples

**Example 1: Editing a System Config File (`/etc/sysconfig/man-db`)**
```bash
$ cat /etc/sysconfig/man-db
# Set this to "no" to disable man-db update triggered by installation
# of any package containing manual pages
SERVICE="yes"

# Set this to "no" to disable daily man-db update run by
# /etc/cron.daily/man-db.cron
CRON="yes"

# Options used by mandb, we use "-q" as default, too much noise without it
OPTS="-q"

$ sed -e s/yes/no/g /etc/sysconfig/man-db
# Set this to "no" to disable man-db update triggered by installation
# of any package containing manual pages
SERVICE="no"

# Set this to "no" to disable daily man-db update run by
# /etc/cron.daily/man-db.cron
CRON="no"

# Options used by mandb, we use "-q" as default, too much noise without it
OPTS="-q"
```

**Example 2: Chaining Multiple Edits (`-e`) — Converting Month Numbers to Names**
```bash
sed -e 's/01/JAN/' \
    -e 's/02/FEB/' \
    -e 's/03/MAR/' \
    -e 's/04/APR/' \
    -e 's/05/MAY/' \
    -e 's/06/JUN/' \
    -e 's/07/JUL/' \
    -e 's/08/AUG/' \
    -e 's/09/SEP/' \
    -e 's/10/OCT/' \
    -e 's/11/NOV/' \
    -e 's/12/DEC/'
```

**Example 3: Bonus SysAdmin `sed` Tricks**
```bash
# Delete all blank lines from a file (d = delete)
$ sed '/^$/d' config.txt

# Use a custom delimiter (|) when replacing file paths so you don't have to escape '/'
$ sed 's|/usr/local/bin|/opt/bin|g' script.sh
```

---

## `awk` (Pattern Scanning & Data Extraction) 
`awk` is used to extract, filter, and print specific contents of a file, and is widely used to construct clean reports. Created at Bell Labs in the 1970s, its name comes from the last names of its authors: **A**lfred **A**ho, **P**eter **W**einberger, and **B**rian **K**ernighan.

**Core Features of `awk`:**
*   It is both a command-line utility and a full interpreted programming language.
*   It excels at manipulating structured data files, retrieving columns, and processing text.
*   It organizes input into **records** (essentially lines in a file) and **fields** (individual columns inside each line, referenced as `$1`, `$2`, `$3`, etc., while `$0` represents the entire line).

### `awk` Invocation Syntax
Just like `sed`, short commands can be written directly at the CLI (wrapped in **single quotes `'...'`**), while complex scripts can be saved to a file and run with **`-f`**:

| Command | Usage |
| :--- | :--- |
| **`awk 'command' file`** | Specify a command directly at the command line. |
| **`awk -f scriptfile file`** | Specify a file that contains the `awk` script to be executed. |

### `awk` Basic Operations
`awk` reads the input file one line at a time, checks if the line matches a pattern, and executes the requested action.
*   By default, `awk` splits columns by **whitespace** (spaces/tabs).
*   Use **`-F`** to specify a custom **Field Separator** (e.g., `-F:` for `/etc/passwd`, which uses colons `:`, or `-F,` for CSV files).

| Command | Usage |
| :--- | :--- |
| **`awk '{ print $0 }' /etc/passwd`** | Print the entire file (`$0` = whole line). |
| **`awk -F: '{ print $1 }' /etc/passwd`** | Print the **1st field** (username) of every line, separated by a colon. |
| **`awk -F: '{ print $1 $7 }' /etc/passwd`** | Print the **1st and 7th fields** (username and shell) of every line. |

### Practical `awk` Examples

**Example 1: Formatting a Clean Report from `/etc/passwd`**
```bash
$ head -10 /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
...

$ awk -F: '{print "name: "$1 "    shell: " $7}' /etc/passwd | head -10
name: root    shell: /bin/bash
name: daemon    shell: /usr/sbin/nologin
name: bin    shell: /usr/sbin/nologin
name: sys    shell: /usr/sbin/nologin
name: sync    shell: /bin/sync
name: games    shell: /usr/sbin/nologin
name: man    shell: /usr/sbin/nologin
name: lp    shell: /usr/sbin/nologin
name: mail    shell: /usr/sbin/nologin
name: news    shell: /usr/sbin/nologin
```

**Example 2: Bonus SysAdmin `awk` Tricks**
```bash
# List only human users (where UID in column $3 is 1000 or greater)
$ awk -F: '$3 >= 1000 { print $1, $3, $7 }' /etc/passwd

# Print the line number (NR) alongside the last column (NF) of each line
$ awk '{ print NR, $NF }' logfile.txt
```

---

## Quick Cheat Sheet: `sed` vs. `awk`
| Need | Best Tool | Example |
| :--- | :--- | :--- |
| Find & replace text across a file or stream | **`sed`** | `sed 's/old/new/g' file.txt` |
| Delete specific lines or line ranges | **`sed`** | `sed '1,5d' file.txt` |
| Extract specific columns from logs/CSVs | **`awk`** | `awk -F: '{ print $1, $7 }' /etc/passwd` |
| Filter rows by numeric conditions & build reports | **`awk`** | `awk '$3 >= 1000 { print $1 }' /etc/passwd` |