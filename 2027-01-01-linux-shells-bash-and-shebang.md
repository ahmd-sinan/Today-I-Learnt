# Linux CLI: Shells (`sh`, `bash`, `dash`, `zsh`, `fish`) & The Shebang (`#!`) 

**Date:** 2027-01-01

**Category:** Linux / Shell Scripting & System Administration
**Tags:** #Linux #CLI #Bash #ShellScripting #Shebang #sh #dash #zsh #SysAdmin

Today I learned that Linux shells like `sh` and `bash` are actually **both a program and a programming language** (specifically, an interpreted scripting language), why so many different shells exist, how Bash compares to C and Python, and how the `#!` (shebang) line controls script execution.

---

## 1. Two Jobs at Once: Program & Scripting Language
Think of a Linux shell as having two roles:
1. **Interactive Mode (The Shell):** The program sitting inside your terminal reading commands you type (`ls`, `ip a`, `cat`) and asking the Linux kernel to execute them.
2. **Scripting Mode (The Language):** Taking those exact same terminal commands and saving them inside a file (e.g., `my-script.sh`) alongside variables, `if/else` conditions, loops, and functions so Linux runs the entire workflow automatically.

Because shells interpret commands line-by-line instead of compiling into machine code first, they are called **shell scripting languages**—often nicknamed **"glue languages"** because they glue other Linux CLI tools together. 

---

## Why Are There So Many Shells (`sh`, `dash`, `bash`, `zsh`, `fish`)?
They are different generations and "dialects" of the same core idea—most are descendants or relatives of the original 1970s UNIX shell:

| Shell | Full Name | What It's About | Where You Typically See It |
| :--- | :--- | :--- | :--- |
| **`sh`** | Bourne Shell | The classic 1970s original and universal POSIX standard—minimal, super portable, fewer fancy features. | System startup scripts and scripts meant to run on *any* Linux/UNIX machine. |
| **`dash`** | Debian Almquist Shell | A tiny, super-fast, strictly POSIX-compatible version of `sh` (no extra interactive bells and whistles). | On Ubuntu/Debian, `/bin/sh` typically points to `dash` so boot and system scripts run fast. |
| **`bash`** | Bourne Again SHell | The upgraded GNU version of `sh`—adds arrays, `[[ ]]` tests, tab-completion, command history, and nicer syntax. | Default terminal shell on most Linux distros (including Ubuntu) and heavily used in cloud/server automation. |
| **`zsh`** | Z Shell | Bash-like, packed with heavy customization, plugins, and themes (like Oh My Zsh). | Default shell on macOS and very popular with developers on Linux. |
| **`fish`** | Friendly Interactive Shell | Modern shell with built-in color syntax and auto-suggestions—uses slightly different scripting syntax. | Developers who want a slick interactive terminal out of the box. |

### Quick Checks in the Terminal
```bash
# Proof that /bin/sh points to dash on Ubuntu/Debian
$ ls -l /bin/sh
lrwxrwxrwx 1 root root 4 Mar 31 2026 /bin/sh -> dash

# Check your current default shell
$ echo $SHELL
/bin/bash

# List all valid login shells installed on your system
$ cat /etc/shells
```

---

## How Does Bash Compare to Python and C?
Comparing shell scripting side-by-side with general-purpose languages makes it easy to know which tool to pick:

| Feature | Shell (`bash` / `sh`) | Python | C |
| :--- | :--- | :--- | :--- |
| **Main Superpower** | Automating OS tasks, chaining CLI tools (`grep`, `sed`, `apt`, `df`) | General apps, APIs, web backends, automation, data | High-speed software, OS kernels, hardware control |
| **How It Runs** | Interpreted line-by-line by `/bin/bash` or `/bin/sh` | Interpreted / bytecode via `python3` | Compiled by `gcc` into a fast machine-code binary |
| **Data Types** | Mostly plain text strings (even numbers need special syntax for math) | Dynamic types (`int`, `str`, `list`, `dict`) | Strict static types (`int`, `char`, pointers, structs) |
| **Best Use Case** | Boot scripts, backups, server setup, cron jobs | Complex logic, APIs, web apps, parsing JSON | Operating systems, databases, game engines, CLI tools |

### Simple Rule of Thumb
*   Need to run 5 Linux commands, check disk space, and move some logs? **Use Bash**—it takes 5 lines instead of 30 lines of Python `subprocess` code.
*   Need heavy math, complex data structures, APIs, or a web app? **Switch to Python**.
*   Need maximum raw speed and direct memory control? **Use C**.

> ⚙️ **Fun Fact:** Bash itself is written in **C**, and most of the commands Bash calls—like `ls`, `grep`, and `sed`—are compiled C programs too!

---

## The Secret Line for Scripts: The Shebang (`#!`)
In Windows, file extensions like `.exe` or `.py` decide how a file runs. In Linux, the `.sh` extension is mostly just a visual label for humans—what actually tells the OS **which interpreter** to use is the **shebang (`#!`)** on **Line 1** (combined with execute permission `x` from `chmod +x`).

### Complete Example Script (`system-update.sh`)
```bash
#!/bin/bash

name="Admin"
echo "Started...!"

if [ -d "$HOME/Desktop" ]; then
    echo "Desktop exists for $name!"
fi

sudo apt update
sudo apt upgrade -y
df -h
echo "All done!"
```

### Common Shebang Lines
*   **`#!/bin/bash`** — Tells Linux: *"Read this file using the Bash interpreter."*
*   **`#!/bin/sh`** — Tells Linux: *"Read this using the basic POSIX `sh` interpreter."* (Bash-only extras like arrays or `[[ ... ]]` will generally fail if run with `sh`!)
*   **`#!/usr/bin/env python3`** — Works the exact same way, telling Linux to locate `python3` in your `$PATH` and run the file as a Python script!

---

## How to Make & Run a Shell Script 
Once you save your script (e.g., `system-update.sh`), you can run it in two ways:

### Method 1: Make It Executable (Standard Way — Uses the Shebang)
```bash
# 1. Grant execute (+x) permission
$ chmod +x system-update.sh

# 2. Run it directly from the current directory
$ ./system-update.sh
```
*(Why `./`? Because Linux does not search the current directory in `$PATH` by default for security reasons, so `./` tells the shell "run the script right here.")*

### Method 2: Pass It Directly to an Interpreter (Overrides the Shebang)
```bash
# Runs using bash even without chmod +x
$ bash system-update.sh
```
*(Note: If you explicitly run `sh system-update.sh`, Linux ignores `#!/bin/bash` and forces `sh`/`dash` to read the file instead!)*