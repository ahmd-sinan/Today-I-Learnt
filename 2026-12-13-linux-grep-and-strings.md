# Linux CLI: Searching Text & Binaries (`grep` & `strings`) 

**Date:** 2026-12-13

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #grep #strings #TextProcessing #Search #SysAdmin

Today I learned how to search text files with precision using **`grep`**, and how to extract human-readable text from compiled binary files using **`strings`**.

---

## Searching Text Files (`grep`)
`grep` (Global Regular Expression Print) is the primary text-searching tool in Linux. It scans files or piped input streams for specified patterns—working with both simple strings and regular expressions—and prints every matching line.

### Core `grep` Commands
| Command | Usage |
| :--- | :--- |
| **`grep [pattern] <filename>`** | Search for a pattern in a file and print all matching lines. |
| **`grep -v [pattern] <filename>`** | Invert match: print all lines that do **not** match the pattern. |
| **`grep [0-9] <filename>`** | Print the lines that contain the numbers **0** through **9**. |
| **`grep -C 3 [pattern] <filename>`** | Print **context** of lines (3 lines above and 3 lines below) around each match. |

### Essential Everyday `grep` Flags
| Flag | Meaning | Example |
| :--- | :--- | :--- |
| **`-i`** | **Case-insensitive** search (matches `error`, `ERROR`, `Error`). | `grep -i "error" /var/log/syslog` |
| **`-n`** | Show **line numbers** alongside matching lines. | `grep -n "Port" /etc/ssh/sshd_config` |
| **`-r`** / **`-R`** | **Recursive** search through an entire directory tree. | `grep -rn "TODO" ./project/` |
| **`-c`** | Print only the **count** of matching lines (not the lines themselves). | `grep -c "Failed password" /var/log/auth.log` |
| **`-l`** | Print only the **filenames** that contain a match. | `grep -rl "localhost" /etc/` |
| **`-E`** | Enable **Extended Regular Expressions** (`\|`, `+`, `?`). | `grep -E "WARN\|ERROR" app.log` |
| **`-A N` / `-B N`** | Print `N` lines **After** (`-A`) or **Before** (`-B`) each match. | `grep -A 5 "Exception" app.log` |

### Practical `grep` Examples
```bash
# Clean up a config file by hiding all comment lines (#) and blank lines
$ grep -v '^#' /etc/ssh/sshd_config | grep -v '^$'

# Find all occurrences of "root" in /etc/passwd with line numbers
$ grep -n "root" /etc/passwd

# Show 3 lines of context before and after every "CRITICAL" log entry
$ grep -C 3 "CRITICAL" /var/log/syslog
```

---

## Extracting Readable Text from Binaries (`strings`)
While `grep` is built for plain text files, running it directly on a compiled executable, image, or binary document usually fails or prints garbled output.

**`strings`** solves this by scanning any binary file and extracting all sequences of **printable human-readable characters** (by default, sequences of **4 or more** printable characters). You can then pipe that clean output straight into `grep`.

### Example 1: Searching Inside a Binary Spreadsheet
```bash
$ strings book1.xls | grep my_string
```

### Example 2: Checking GPL Licenses Across `/usr/bin` Binaries
Using **`strings -f`** prints the **filename** before each extracted string, making it easy to scan multiple compiled programs at once:

```bash
$ cd /usr/bin
$ strings -f [h-k]* | grep GPL
head: License GPLv3+: GNU GPL version 3 or later <%s>.
hostid: License GPLv3+: GNU GPL version 3 or later <%s>.
htop: Released under the GNU GPLv2. See 'man' page for more info.
htop: Released under the GNU GPLv2.
id: License GPLv3+: GNU GPL version 3 or later <%s>.
ifnames: License GPLv3+/Autoconf: GNU GPL version 3 or later
im-config: # (C) 2010-2017 Osamu Aoki <osamu@debian.org>, GPL-2+
im-config: (c) Osamu Aoki <osamu@debian.org>, GPL-2+
info: License GPLv3+: GNU GPL version 3 or later [http://www.gnu.org/licenses/gpl.html](http://www.gnu.org/licenses/gpl.html)
infobrowser: License GPLv3+: GNU GPL version 3 or later [http://www.gnu.org/licenses/gpl.html](http://www.gnu.org/licenses/gpl.html)
install: License GPLv3+: GNU GPL version 3 or later <%s>.
install-info: License GPLv3+: GNU GPL version 3 or later [http://www.gnu.org/licenses/gpl.html](http://www.gnu.org/licenses/gpl.html)
join: License GPLv3+: GNU GPL version 3 or later <%s>.
kernel-install: # SPDX-License-Identifier: LGPL-2.1-or-later
```

### Useful `strings` Options
| Option | Description | Example |
| :--- | :--- | :--- |
| **`-f`** | Print the **filename** before every matched string (essential when scanning multiple files). | `strings -f /usr/bin/[h-k]* \| grep GPL` |
| **`-n <num>`** | Set the **minimum string length** to extract (default is `4`). Increasing this reduces random noise. | `strings -n 8 mystery_binary` |

> 🛡️ **SysAdmin & Security Pro-Tip:**
> `strings` is a go-to first step in **troubleshooting and malware/binary analysis**. Running `strings -n 8 unknown_binary | grep -iE "http|pass|key|/etc/"` can quickly reveal hardcoded URLs, file paths, error messages, or version info hidden inside a compiled executable without ever running it!
