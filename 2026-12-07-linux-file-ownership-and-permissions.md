# Linux CLI: File Ownership & Permissions (`chmod`, `chown`, `chgrp`) 

**Date:** 2026-12-07

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #Permissions #chmod #chown #chgrp #Security #SysAdmin

Today I learned how Linux controls access to files and directories through user/group ownership and permission modes, and how to modify them using `chmod`, `chown`, and `chgrp`.

## File Ownership Overview
In Linux and other UNIX-based operating systems, every file and directory is associated with:
*   **A User (Owner):** The individual account that owns the file.
*   **A Group:** A subset of users who share an interest in the file and are granted specific access rights.
*   **Others (World):** Everyone else on the system who is neither the owner nor a member of the file's group.

### Core Ownership & Permission Utilities
| Command | Usage |
| :--- | :--- |
| **`chown`** | Used to change **user** ownership of a file or directory (and optionally the group too). |
| **`chgrp`** | Used to change **group** ownership. |
| **`chmod`** | Used to change the **permissions** on a file or directory, separately for **owner**, **group**, and the rest of the **world** (often called **other**). |

---

## File Permission Modes & `chmod`
Every file has three basic permission types:
*   **`r` (Read):** View file contents (or list files inside a directory).
*   **`w` (Write):** Modify/edit a file (or create/delete files inside a directory).
*   **`x` (Execute):** Run a file as a program/script (or `cd` into a directory).

These three permissions are arranged into **three groups of three** (9 bits total):

```text
  rwx   :   rwx   :   rwx
   u         g         o
(owner)   (group)   (others)
```

*(Note: In `ls -l` output, the very first character before these 9 bits shows the file type: `-` for a regular file, `d` for a directory, `l` for a symbolic link).*

### Method 1: Symbolic Notation (`u`, `g`, `o`, `a`)
You can add (`+`), remove (`-`), or set exact (`=`) permissions using letters:
*   **`u`** = user (owner)
*   **`g`** = group
*   **`o`** = other (world)
*   **`a`** = all (`u`, `g`, and `o` combined)

**Example: Give owner & others execute (`+x`), and remove group write (`-w`):**
```bash
$ ls -l somefile
-rw-rw-r-- 1 student student 1601 Mar 9 15:04 somefile

$ chmod uo+x,g-w somefile

$ ls -l somefile
-rwxr--r-x 1 student student 1601 Mar 9 15:04 somefile
```

### Method 2: Numeric (Octal) Shorthand
Symbolic syntax can be tedious to type when setting all permissions at once. Instead, SysAdmins commonly use **octal (numeric) notation**, where a single digit represents all three permission bits for each entity by adding:
*   **`4`** = Read (`r`)
*   **`2`** = Write (`w`)
*   **`1`** = Execute (`x`)
*   **`0`** = No permission (`-`)

| Digit | Math | Permissions | Meaning |
| :--- | :--- | :--- | :--- |
| **`7`** | `4 + 2 + 1` | `rwx` | Read, Write, Execute |
| **`6`** | `4 + 2 + 0` | `rw-` | Read, Write |
| **`5`** | `4 + 0 + 1` | `r-x` | Read, Execute |
| **`4`** | `4 + 0 + 0` | `r--` | Read only |
| **`0`** | `0 + 0 + 0` | `---` | No access |

You pass **three digits** to `chmod` (one each for `u`, `g`, and `o`):

```bash
$touch somefile$ ls -l somefile
-rw-r--r-- 1 student users 0 Jan 17 11:46 somefile

$chmod uo+x,g-w somefile$ ls -l somefile
-rwxr--r-x 1 student users 0 Jan 17 11:46 somefile

$chmod 755 somefile$ ls -l somefile
-rwxr-xr-x 1 student users 0 Jan 17 11:46 somefile
```

### Common Industry Permission Presets
| Mode | Symbolic | Common Use Case |
| :--- | :--- | :--- |
| **`755`** | `rwxr-xr-x` | Standard for **directories** and **executable scripts** (owner can edit/run; everyone else can read/run). |
| **`644`** | `rw-r--r--` | Standard for **regular text/config files** (owner can edit; everyone else can read). |
| **`700`** | `rwx------` | Private directories or personal scripts (owner only). |
| **`600`** | `rw-------` | Highly sensitive files like **SSH private keys** (`~/.ssh/id_rsa`) or `.env` secrets. |
| **`777`** | `rwxrwxrwx` | **Avoid in production!** Gives every user on the system full read, write, and execute access. |

---

## Changing File Ownership (`chown`)
Only the superuser (`sudo`/`root`) can transfer file ownership to another user. You can change just the owner (`chown user file`), or change **both owner and group at the same time** using a colon (`chown user:group file`).

### Practical `chown` Walkthrough
```bash
# 1. Create two empty files (owned by current user 'coop' and group 'coop')
$touch file1 file2$ ls -l file?
-rw-rw-r-- 1 coop coop 0 Jan  5 11:48 file1
-rw-rw-r-- 1 coop coop 0 Jan  5 11:48 file2

# 2. Change ONLY the user owner of file2 to root (requires sudo)
$sudo chown root file2$ ls -l file?
-rw-rw-r-- 1 coop coop 0 Jan  5 11:48 file1
-rw-rw-r-- 1 root coop 0 Jan  5 11:48 file2

# 3. Change BOTH owner and group of file1 & file2 to root:root
$ sudo chown root:root file?
$ ls -l file?
-rw-rw-r-- 1 root root 0 Jan  5 11:48 file1
-rw-rw-r-- 1 root root 0 Jan  5 11:48 file2

# 4. Attempt to delete as normal user (fails — only root can remove them now!)
$ rm file?
rm: remove write-protected regular empty file 'file1'? y
rm: cannot remove 'file1': Operation not permitted
rm: remove write-protected regular empty file 'file2'? y
rm: cannot remove 'file2': Operation not permitted

# 5. Delete using sudo
$ sudo rm file?
```

---

## Changing Group Ownership (`chgrp`)
Use `chgrp` when you only want to change the **group** associated with a file or directory, leaving the user owner untouched.

### Practical `chgrp` Walkthrough
```bash
# 1. Create file1 (owned by user 'coop', group 'coop')
$touch file1$ ls -l file1
-rw-rw-r-- 1 coop coop 0 Jan  5 12:00 file1

# 2. Change the group ownership to 'bin'
$sudo chgrp bin file1$ ls -l file1
-rw-rw-r-- 1 coop bin 0 Jan  5 12:00 file1

# 3. Remove file1 (succeeds without sudo because 'coop' is still the file owner!)
$ rm file1
rm: remove regular empty file 'file1'? y
```

---

## SysAdmin Pro-Tips 
*   **Recursive Changes (`-R`):** To apply permission or ownership changes to an entire directory and *every* file and subfolder inside it, add `-R`:
    ```bash
    # Change owner and group of an entire web directory
    $ sudo chown -R www-data:www-data /var/www/myapp/

    # Give a group read/write access to a shared project folder
    $ chmod -R g+rw /srv/shared_project/
    ```
*   **Quickly Make a Script Executable:** Instead of calculating numbers, just run:
    ```bash
    $ chmod +x backup.sh
    ```