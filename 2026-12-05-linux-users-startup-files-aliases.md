# Linux CLI: User Identification, Shell Startup Files & Aliases 

**Date:** 2026-12-05

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #Bash #Bashrc #Aliases #StartupFiles #SysAdmin

Today I learned how to identify active users on a multi-user Linux system, how Bash reads startup configuration files in a specific order, how `~/.bashrc` stores aliases in memory, and how to create and manage custom command aliases.

## Identifying the Current User (`whoami` & `who`)
Linux is a multi-user operating system, meaning multiple users can be logged into the same machine simultaneously (locally or over SSH).

*   **`whoami`**: Identifies the exact username of the current active user.
*   **`who`**: Lists all users currently logged into the system, along with their terminal (`TTY`) and login time.
*   **`who -a`**: Displays much more detailed information, including system boot time, runlevel, and dead processes.

### Examples
```bash
$ whoami
student

$ who
student  tty2         2026-12-03 09:15 (tty2)
admin    pts/0        2026-12-03 10:02 (192.168.1.45)

$ who -a
           system boot  2026-12-03 09:14
           run-level 5  2026-12-03 09:14
student  + tty2         2026-12-03 09:15 01:12        1420 (tty2)
admin    + pts/0        2026-12-03 10:02   .          3891 (192.168.1.45)
```

---

## User Startup Files
In Linux, the command shell program (generally **Bash**) uses one or more startup files to configure your user environment before handing you the prompt.

*   **Global Settings (`/etc`):** Files inside `/etc` (like `/etc/profile` or `/etc/bash.bashrc`) define system-wide defaults for **all** users.
*   **User Settings (`~/`):** Hidden initialization files in your home directory can include and/or override those global settings just for your account.

**What Startup Files Configure:**
*   Customizing the terminal prompt (`PS1`)
*   Defining command-line shortcuts and aliases
*   Setting the default text editor (`$EDITOR`, `$VISUAL`)
*   Setting the `$PATH` variable so Linux knows where to find executable programs

---

## Order of the Startup Files (Login vs. Non-Login Shells)
Which files Bash reads depends on whether you are performing a **full system login** or simply opening a **new terminal window/tab**.

### A. Login Shell (First System Login / SSH)
When you first log into Linux, Bash reads and evaluates **`/etc/profile`** first. Next, it searches your home directory (`~/`) for the following files **in this exact order**:
1. `~/.bash_profile`
2. `~/.bash_login`
3. `~/.profile`

> ⚠️ **First-Match Rule:**
> The login shell evaluates **whichever file it finds first and completely ignores the rest**. For example, if `~/.bash_profile` exists, Bash will ignore `~/.bash_login` and `~/.profile`. (Different Linux distributions use different defaults; recent distros like Ubuntu often don't even include `.bash_profile` or `.bash_login`, using only `.profile`).

### B. Interactive Non-Login Shell (New Terminal Window / Tab)
Every time you open a new terminal window or tab inside your desktop, you are **not** performing a full system login. Instead, Bash only reads and evaluates:
*   **`~/.bashrc`**

Although `~/.bashrc` isn't automatically read by a login shell on its own, most distributions (and users) explicitly include a snippet inside `~/.profile` or `~/.bash_profile` that loads `~/.bashrc` so your settings stay consistent everywhere.

| File | When It Runs | Best Used For |
| :--- | :--- | :--- |
| **`~/.profile`** (or `~/.bash_profile`) | Runs **only once** when you first log into your system/desktop. | Environment variables (`PATH`, `EDITOR`), one-time login tasks. |
| **`~/.bashrc`** | Runs **every single time** you open a new terminal window or tab. | Aliases, custom prompt colors, shell functions, auto-running tools like `fastfetch`. |

---

## 4. What Do People Actually Put Inside `~/.bashrc`? 
Every time you open a new terminal window or tab, Bash quietly reads `~/.bashrc` from top to bottom and executes whatever commands are inside before giving you your prompt.

*   **Shortcuts (`alias`):** Tired of typing long commands? Add `alias update='sudo apt update && sudo apt upgrade'` so you only have to type `update`.
*   **Terminal Looks & Prompt:** Controls the colors and format of your `student@Ubuntu:~$` prompt, and lets you auto-run tools like `fastfetch` the second a terminal opens.
*   **Environment Variables (`PATH`):** Tells Linux where to look for your custom scripts or programming tools (e.g., `export PATH="$HOME/scripts:$PATH"`).

---

## Under the Hood: How Does `~/.bashrc` Remember Aliases? 
If `~/.bashrc` only runs *once* when the terminal opens, how does Bash still understand your aliases 10 minutes later after you've run other commands?

Think of `~/.bashrc` as a **setup checklist** that Bash reads once on startup:
1.  **When Bash sees `fastfetch`:** It launches `fastfetch`, prints your system info on screen, and `fastfetch` exits. Job done.
2.  **When Bash sees `alias ll='ls -alF'`:** It runs Bash's built-in `alias` command, which saves the mapping `ll → ls -alF` into **Bash's internal lookup table in RAM**.
3.  **Later, when you type `ll`:** Bash does **not** re-read `~/.bashrc`. Instead, every time you press Enter, Bash checks its in-memory lookup table first, sees `ll`, swaps it for `ls -alF`, and runs it.
4.  **When you close the terminal:** That `bash` process shuts down and its RAM is wiped. That is why a temporary alias typed directly into your terminal works until you close the tab—and then vanishes!

### Inspecting Aliases in RAM
To see every alias currently stored in your terminal's RAM:
```bash
$ alias
```

To see exactly how Bash translates a command before running it, use **`type`**:
```bash
$ type ls
ls is aliased to `ls --color=auto'

$ type ll
ll is aliased to `ls -alF'
```

---

## Creating and Managing Aliases (`alias` & `unalias`)
You can create customized commands or modify the default behavior of existing ones using `alias`. Place them in `~/.bashrc` to make them permanent across all future terminal sessions.

### Syntax Rules
1.  **No spaces around `=`:** `alias name='command'` (putting spaces like `name = 'command'` will cause an error).
2.  **Use quotes for spaces:** If the command contains spaces or flags, wrap it in single (`'...'`) or double (`"..."`) quotes.

### Practical Examples
```bash
# Create a temporary alias (lives in RAM until terminal closes)
$ alias update='sudo apt update && sudo apt upgrade'
$alias ll='ls -alF'$ alias gs='git status'

# List all currently defined aliases
$ alias

# Remove an alias from the current session
$ unalias update
```

### Making Aliases Permanent & Reloading
After adding a new alias to `~/.bashrc`, your **current** terminal won't see it yet because `~/.bashrc` already ran at startup. Instead of closing and reopening the terminal, reload it immediately with **`source`** (or `.`):

```bash
# 1. Edit your config file
$ nano ~/.bashrc

# 2. Reload ~/.bashrc into the current terminal's RAM
$ source ~/.bashrc
# (Shorthand equivalent: $ . ~/.bashrc)
```

> 💡 **SysAdmin Pro-Tip: Temporarily Bypassing an Alias**
> If you have an alias like `alias rm='rm -i'` (which asks for confirmation) or `alias ls='ls --color=auto'` and want to run the **original, un-aliased command** just once without deleting the alias, put a backslash (`\`) in front of it:
> ```bash
> $ \ls
> ```