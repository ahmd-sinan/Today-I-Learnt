# Linux CLI: Environment Variables (`env`, `export`, `HOME`, `PATH`, `PS1`) 

**Date:** 2026-12-06

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #EnvironmentVariables #Bash #PATH #PS1 #SysAdmin

Today I learned how Linux uses **environment variables** to pass configuration data to the shell and running applications, how to export variables to child processes, and how core system variables like `HOME`, `PATH`, `SHELL`, and `PS1` work.

## What Are Environment Variables?
Environment variables are named character strings that store specific values utilized by the command shell (such as `bash`), utilities, and applications.
*   **System-preset variables:** Automatically set by Linux on login (most can be overridden).
*   **User-defined variables:** Set directly by you at the command line or inside startup scripts like `~/.bashrc`.

### Viewing Environment Variables
You can inspect currently set variables using three main commands:
*   **`env`** (or `printenv`) — Lists all **exported** environment variables available to child processes.
*   **`export`** (or `export -p`) — Lists all exported variables in a format that can be reused as shell input.
*   **`set`** — Lists **everything**: environment variables, local shell variables, and shell functions (prints many more lines than `env` or `export`).

---

## Setting & Exporting Environment Variables
By default, a variable created in your terminal or a script is **local**—only the current shell can see it. **Child processes (sub-shells)** will not inherit it unless you use the **`export`** command.

| Task | Command |
| :--- | :--- |
| **Show the value of a specific variable** | `echo $SHELL` |
| **Export a new variable value** | `export VARIABLE=value` *(or `VARIABLE=value; export VARIABLE`)* |
| **Add a variable permanently** | Edit `~/.bashrc` and add `export VARIABLE=value`. Then run `source ~/.bashrc` (or `. ~/.bashrc`), or start a new shell by typing `bash`. |

### One-Shot Environment Variables
You can pass temporary environment variables to **just a single command** without exporting them to the rest of your shell session. For example:

```bash
$ SDIRS="s_0*" KROOT=/lib/modules/$(uname -r)/build make modules_install
```
*Here, `SDIRS` and `KROOT` are fed exclusively to `make modules_install` for that one execution and disappear immediately afterward.*

> 💡 **SysAdmin Pro-Tip (`unset`):**
> To delete an environment variable from your current session, use `unset`:
> ```bash
> $ unset VARIABLE
> ```

---

## The `HOME` Variable
`HOME` stores the full path to the current user's home (login) directory.
*   Running `cd` with **no arguments** automatically jumps to `$HOME`.
*   The tilde character (**`~`**) is a built-in shorthand for `$HOME`. Therefore, `cd $HOME`, `cd ~`, and `cd` are completely equivalent.

### Practical `HOME` Examples
| Command | Explanation |
| :--- | :--- |
| `$ echo $HOME`<br>`/home/student`<br>`$ cd /bin` | Show the value of the `HOME` environment variable, then change directory (`cd`) to `/bin`. |
| `$ pwd`<br>`/bin` | Where are we? Use print working directory (`pwd`) to confirm we are in `/bin`. |
| `$ cd` | Change directory without an argument... |
| `$ pwd`<br>`/home/student` | ...takes us right back to `HOME`. |

**Using `cd $HOME` explicitly:**
```bash
$echo$HOME
/home/student
$cd /usr/bin$ pwd
/usr/bin
$ cd $HOME$ pwd
/home/student
```

---

## The `PATH` Variable
`PATH` is an ordered, colon-separated (`:`) list of directories that Linux scans from left to right whenever you type a command, looking for the matching executable program or script.

### Null (Empty) Directory Entries
An empty directory name (or `./`) in `PATH` represents the **current working directory** at any given time:
*   `:path1:path2` — Null directory *before* the first colon.
*   `path1::path2` — Null directory *between* `path1` and `path2`.

> ⚠️ **Security Warning:**
> Avoid putting `.` or an empty `::` entry in your `PATH` (especially for `root`). If you `cd` into a shared folder like `/tmp` and type `ls`, Linux could accidentally execute a malicious script named `ls` sitting in that folder instead of `/bin/ls`!

### Adding a Private `bin` Directory to `PATH`
To prefix your own custom scripts folder (`$HOME/bin`) to the front of your `PATH`:

```bash
$ export PATH=$HOME/bin:$PATH
$echo$PATH
/home/student/bin:/usr/local/bin:/usr/bin:/bin/usr
```

> 💡 **Tip (`which`):**
> Want to know *which* directory in `$PATH` Linux actually pulled a command from? Run `which`:
> ```bash
> $ which ls
> /usr/bin/ls
> ```

---

## The `SHELL` Variable
The `SHELL` variable points to the user's default command shell (the program interpreting what you type, usually `bash`) and stores its full pathname:

```bash
$echo$SHELL
/bin/bash
```

---

## The `PS1` Variable & Customizing the Prompt
**PS1** (Prompt Statement 1) is the primary prompt variable that controls what your command-line prompt looks like.

### Common `PS1` Special Escape Characters
| Code | Meaning |
| :--- | :--- |
| **`\u`** | Current username |
| **`\h`** | Hostname (up to the first `.`) |
| **`\w`** | Current working directory (with `~` for `$HOME`) |
| **`\!`** | History number of this command |
| **`\d`** | Current date (e.g., `Sun Dec 06`) |

### Customizing & Reverting `PS1`
Always wrap `PS1` escape sequences in **single quotes (`'...'`)** so Bash evaluates them dynamically on every new prompt:

```bash
# View current prompt format
$ echo $PS1$

# Set a new prompt showing user@host:directory$
$export PS1='\u@\h:\w$ '
student@example.com:~$ # new prompt

# Revert manually
student@example.com:~$ export PS1='$'$
```

### Best Practice: Save Your Original Prompt First
Before experimenting with `PS1`, back up your original prompt into a temporary variable so you can restore it effortlessly:

```bash
# 1. Save the original prompt
$OLD_PS1=$PS1

# 2. Experiment with a new prompt
$export PS1='[\d] \u@\h:\w (\!)$ '

# 3. Restore the original prompt anytime
$PS1=$OLD_PS1
```