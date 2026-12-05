# Linux CLI: Users, Groups & Privilege Escalation (`root`, `su`, `sudo`) 

**Date:** 2026-12-05

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #Users #Groups #Root #Sudo #Security #SysAdmin

Today I learned how Linux manages user accounts, organizes permissions using groups, and handles superuser privileges safely using `su` and `sudo`.

## Basics of Users and Groups
All Linux users are assigned a unique **User ID (`UID`)**, which is just an integer:
*   **`0`**: Reserved strictly for the `root` (superuser) account.
*   **`1 – 999`**: Typically reserved for system/service accounts (daemons like `www-data`, `sshd`).
*   **`1000+`**: Standard human user accounts start at `1000` or greater.

**Groups** are collections of accounts with shared permissions. They allow administrators to grant access rights to files, directories, and devices to multiple users at once for security and convenience.
*   Every user belongs to a **default (primary) group** (usually matching their username and `UID`).
*   Users can also belong to one or more **supplementary (secondary) groups** (like `sudo`, `docker`, or `adm`).

### Where Account Info Lives (`/etc/passwd` & `/etc/group`)
Numeric IDs (`UID` and `GID`) are mapped to human-readable names in two core system files:

**1. `/etc/passwd` (User Accounts):**
```text
john:x:1002:1002:John Garfield:/home/john:/bin/bash
```
Each line has 7 colon-separated fields:
| Field | Value | Meaning |
| :--- | :--- | :--- |
| 1. Username | `john` | Login name |
| 2. Password | `x` | Placeholder (actual encrypted password is stored securely in `/etc/shadow`) |
| 3. UID | `1002` | Unique User ID |
| 4. GID | `1002` | Primary Group ID |
| 5. GECOS | `John Garfield` | Full name / comment |
| 6. Home Dir | `/home/john` | Path to user's home directory |
| 7. Shell | `/bin/bash` | Default login shell |

**2. `/etc/group` (Group Memberships):**
```text
john:x:1002:
developers:x:1005:john,sarah
```
*(Format: `group_name : password_placeholder : GID : comma_separated_members`)*

---

## Adding and Removing Users (`useradd`, `userdel`, `id`)
While desktop Linux distributions have graphical tools for managing accounts, SysAdmins rely on CLI commands for servers and automation scripts. **Only the `root` user (or someone with `sudo`) can add or remove users and groups.**

### Adding a New User (`useradd`)
In its simplest form, creating a new account for `bjmoose`:
```bash
$ sudo useradd bjmoose
```
By default, this:
1. Sets the home directory to `/home/bjmoose` and populates it with starter template files copied from **`/etc/skel`** (like `.bashrc` and `.profile`).
2. Sets the default shell to `/bin/bash`.
3. Appends a new entry to `/etc/passwd`:
   ```text
   bjmoose:x:1002:1002::/home/bjmoose:/bin/bash
   ```

> 💡 **SysAdmin Pro-Tip (Ubuntu/Debian & Passwords):**
> On Ubuntu/Debian, `useradd` does not always create the home directory unless you pass **`-m`**, and the new account is locked until you set a password with `passwd`:
> ```bash
> $ sudo useradd -m -s /bin/bash bjmoose
> $ sudo passwd bjmoose
> ```

### Removing a User (`userdel`)
*   **Keep Home Directory (Temporary Inactivation):**
    ```bash
    $ sudo userdel bjmoose
    ```
    Removes the account, but leaves `/home/bjmoose` intact in case you need their files or plan to reactivate them later.
*   **Delete Home Directory Too (`-r`):**
    ```bash
    $ sudo userdel -r bjmoose
    ```
    Completely removes both the user account and their home directory/mail spool.

### Checking User & Group IDs (`id`)
Running `id` with no arguments prints your own `UID`, primary `GID`, and all group memberships:
```bash
$ id
uid=1002(bjmoose) gid=1002(bjmoose) groups=106(fuse),1002(bjmoose)
```
Pass another username as an argument to inspect their IDs instead:
```bash
$ id john
```

---

## Adding, Modifying & Removing Groups
Group management commands directly update `/etc/group`.

### Creating & Deleting Groups (`groupadd`, `groupdel`)
```bash
# Create a new group
$ sudo /usr/sbin/groupadd anewgroup

# Delete an existing group
$ sudo /usr/sbin/groupdel anewgroup
```

### Adding a User to an Existing Group (`usermod -aG`)
First, check which groups the user currently belongs to:
```bash
$ groups rjsquirrel
rjsquirrel : rjsquirrel
```
Next, add them to `anewgroup` using **`-a`** (append) and **`-G`** (supplementary groups):
```bash
$ sudo /usr/sbin/usermod -a -G anewgroup rjsquirrel

$ groups rjsquirrel
rjsquirrel : rjsquirrel anewgroup
```

> ⚠️ **CRITICAL WARNING: Never Forget `-a`!**
> If you run `usermod -G anewgroup rjsquirrel` **without `-a`**, Linux will **overwrite** the user's supplementary group list—removing them from every other group they belonged to (including `sudo`!). Always use **`-aG`** when adding a group.

### Modifying Group Properties (`groupmod`)
Use `groupmod` to rename a group (`-n`) or change its numeric GID (`-g`):
```bash
# Rename 'anewgroup' to 'devops'
$ sudo groupmod -n devops anewgroup

# Change the GID of 'devops' to 2000
$ sudo groupmod -g 2000 devops
```

### Removing a User from a Group
Using `usermod -G` to remove a user from a group requires listing **all the groups you want them to keep** (omitting the one you want to remove):
```bash
$ sudo /usr/sbin/usermod -G rjsquirrel rjsquirrel

$ groups rjsquirrel
rjsquirrel : rjsquirrel
```

> 💡 **Safer Alternative (`gpasswd -d`):**
> Instead of manually retyping every group a user should keep, you can cleanly remove a user from a single group with:
> ```bash
> $ sudo gpasswd -d rjsquirrel anewgroup
> ```

---

## The `root` Account
The **`root`** account (known as the **superuser** in Linux, or Administrator in other OSes) has unrestricted, total control over the entire system.
*   You must be extremely cautious before granting full `root` access; it is rarely justified.
*   External cyberattacks frequently aim to exploit vulnerabilities to escalate privileges to `root`.
*   Instead of sharing the `root` account, use **`sudo`** to grant limited privileges:
    *   Only on a **temporary basis**.
    *   Only for a **specific subset of commands**.

---

## `su` vs. `sudo` (Elevating Privileges)

| Feature | `su` (Switch / Substitute User) | `sudo` (Superuser Do) |
| :--- | :--- | :--- |
| **How it works** | Launches a brand-new shell running as another user (defaults to `root`) until you `exit`. | Runs **just one command** with elevated privileges, then immediately drops back to your normal user. |
| **Password needed** | The **target user's** password (e.g., the `root` password). | **Your own** user password. |
| **Security & Risk** | **High risk** — easy to forget you are `root` and accidentally delete vital system files; requires sharing the root password. | **Preferred & Safer** — granular permissions, logged in system logs, no need to share the `root` password. |
| **Default Setup** | Available by default if a root password is set. | Must be enabled per-user (Ubuntu enables it by default for the main user). |

### Examples of Elevating Privileges
```bash
# Switch to a root shell (prompts for the root password)
$ su
# (Or 'su -' to also load root's environment variables and home directory)

# Run a single command as root (prompts for YOUR password)
$ sudo apt update

# Switch to another standard user
$ su - john
```

### Where `sudo` Configuration Lives
`sudo` rules and permissions are stored in:
*   **`/etc/sudoers`** — The main configuration file.
*   **`/etc/sudoers.d/`** — A directory for modular drop-in rule files (empty by default).

> 🛡️ **SysAdmin Golden Rule (`visudo`):**
> **Never** edit `/etc/sudoers` directly with `nano` or `vim`! A single syntax typo can break `sudo` for everyone and lock you out of administrative access. Always run **`sudo visudo`**, which checks your syntax before saving!