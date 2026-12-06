# Linux CLI: Bash Command History, Substitutions & Keyboard Shortcuts 

**Date:** 2026-12-06

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #Bash #History #Shortcuts #Productivity #SysAdmin

Today I learned how Bash tracks previously executed commands in a history buffer, how to configure history behavior using environment variables, how to search and re-execute commands with `CTRL-R` and `!` substitutions, and the essential keyboard shortcuts for navigating the terminal like a pro.

## Recalling Previous Commands (`history`)
Bash keeps track of previously entered commands and statements in a **history buffer**.
*   **Quick Recall:** Use the **Up** and **Down** arrow keys to step through previous commands one by one.
*   **Full List:** Type `history` to display the numbered list of previously executed commands (with the most recent command appearing last).
*   **Storage Location:** Command history is saved in **`~/.bash_history`**.

> 📝 **Multi-Terminal Note:**
> If you have multiple terminal windows open at the same time, the commands typed in each session live in that shell's RAM and are **not written to `~/.bash_history` until that session terminates**.

```bash
# View your command history
$ history

# View only the last 10 commands
$ history 10
```

---

## History Environment Variables
You can inspect and customize how Bash stores your command history using several built-in environment variables (see `man bash` for the full list):

| Variable | Description |
| :--- | :--- |
| **`HISTFILE`** | The file path where command history is saved (default: `~/.bash_history`). |
| **`HISTFILESIZE`** | The maximum number of lines kept inside the `~/.bash_history` file on disk (default: `500` on some systems, `2000` on Ubuntu). |
| **`HISTSIZE`** | The maximum number of commands stored in memory for the current terminal session. |
| **`HISTCONTROL`** | Controls *how* commands are stored (e.g., `ignoredups` skips consecutive duplicates, `ignorespace` skips commands starting with a space, `ignoreboth` does both). |
| **`HISTIGNORE`** | A colon-separated list of patterns specifying which command lines should **not** be saved to history at all. |

### Practical `~/.bashrc` Configuration Example
```bash
# Keep a larger history and avoid cluttering it with duplicates or simple commands
export HISTSIZE=5000
export HISTFILESIZE=10000
export HISTCONTROL=ignoreboth
export HISTIGNORE="ls:pwd:clear:exit"
```
*(With `ignorespace` enabled, typing a single leading space before a command—like ` export API_KEY=secret`—keeps it out of your history!)*

---

## Finding and Using Previous Commands
Instead of mashing the Up arrow 50 times, use these built-in keys to jump straight to what you need:

| Key | Usage |
| :--- | :--- |
| **`Up` / `Down` arrow keys** | Browse through the list of commands previously executed |
| **`!!`** *(Pronounced "bang-bang")* | Execute the previous command |
| **`CTRL-R`** | Search previously used commands (reverse intelligent search) |

### Reverse Intelligent Search (`CTRL-R`)
Pressing **`CTRL-R`** starts a live backward search through your history. As you type more letters, the match becomes more specific:

```bash
$ ^R                                        # Press Ctrl-R (all happens on 1 line)
(reverse-i-search)`s': sleep 1000           # Typed 's'; matched "sleep 1000"
$ sleep 1000                                # Press Enter to execute immediately
```

> 💡 **Tips for `CTRL-R`:**
> *   Press **`CTRL-R` again** to cycle backward to older matches.
> *   Press **`Enter`** to run the matched command immediately, or press **Right Arrow / `Esc`** to put it on your prompt so you can edit it before running.
> *   Press **`CTRL-G`** (or `CTRL-C`) to cancel the search.

---

## Executing Previous Commands (History Substitutions)
All history substitutions start with an exclamation mark (**`!`**).

| Syntax | Task |
| :--- | :--- |
| **`!`** | Start a history substitution |
| **`!$` ** | Refer to the **last argument** in the previous command line |
| **`!n`** | Refer to the **$n^{th}$** command line in `history` |
| **`!string`** | Refer to the most recent command starting with `string` |

### Practical Examples

**1. Re-running by Number (`!n`) and Prefix (`!string`):**
```bash
$ history
1  echo $SHELL
2  echo $HOME
3  echo $PS1
4  ls -a
5  ls -l /etc/passwd
6  sleep 1000
7  history

$ !1                      # Execute command #1 above
echo $SHELL
/bin/bash

$ !sl                     # Execute the most recent command beginning with "sl"
sleep 1000
```

**2. Using `!$` (The Last Argument):**
If you run `ls -l /bin /etc /var`, then `!$` refers to **`/var`**:
```bash
$ ls -l /bin /etc /var
$ cd !$                   # Expands to: cd /var
```

**3. The Most Famous Linux Trick (`sudo !!`):**
Forgot to type `sudo` before a long administrative command? Don't retype it—just run `sudo !!`:
```bash
$ apt update
E: Could not open lock file - open (13: Permission denied)

$ sudo !!                 # Expands to: sudo apt update
```

---

## Essential Terminal Keyboard Shortcuts ⌨
You can navigate and edit command lines rapidly using keyboard shortcuts. **Case does not matter** (e.g., `CTRL-a` is identical to `CTRL-A`).

| Keyboard Shortcut | Task |
| :--- | :--- |
| **`CTRL-L`** | Clears the screen (same as typing `clear`, but keeps your current typed line!) |
| **`CTRL-S`** | Temporarily halt (freeze) output to the terminal window |
| **`CTRL-Q`** | Resume (unfreeze) output to the terminal window |
| **`CTRL-D`** | Exits the current shell (sends End-of-File / EOF) |
| **`CTRL-Z`** | Puts the current process into suspended background and returns to prompt |
| **`CTRL-C`** | Kills the current process |
| **`CTRL-H`** | Works the same as Backspace |
| **`CTRL-A`** | Goes to the **beginning** of the line |
| **`CTRL-E`** | Goes to the **end** of the line |
| **`CTRL-W`** | Deletes the **word** before the cursor |
| **`CTRL-U`** | Deletes from the **beginning of the line** to the cursor position |
| **`Tab`** | Auto-completes files, directories, and binaries |

> ⚠️ **Note on Applications:**
> Some terminal applications override these shortcuts (for example, `emacs` uses `CTRL-S` for search and `CTRL-U` for universal arguments).

> 🛡️ **SysAdmin Pro-Tip (The "Frozen Terminal" Rescue):**
> If your terminal ever suddenly freezes and stops showing anything you type, you probably accidentally hit **`CTRL-S`** (thinking "Save"!). Just press **`CTRL-Q`** to instantly unfreeze it!