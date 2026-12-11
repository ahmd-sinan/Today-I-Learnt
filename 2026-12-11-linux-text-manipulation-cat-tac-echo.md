# Linux CLI: Manipulating Text Files (`cat`, `tac`, `echo`) 

**Date:** 2026-12-11

**Category:** Linux / System Administration
**Tags:** #Linux #CLI #TextManipulation #cat #tac #echo #Bash #SysAdmin

Irrespective of the role you play with Linux (system administrator, developer, or user), you constantly need to browse, parse, and extract data from text files. Doing this at the command line is faster than using a GUI and makes it easy to automate repetitive tasks in shell scripts.

## Viewing & Combining Files (`cat` and `tac`)

### `cat` (Concatenate)
`cat` is short for **concatenate** and is one of the most frequently used Linux utilities. While it is commonly used to quickly read and print a file's contents to the terminal, its primary purpose is combining multiple files together.

```bash
$ cat readme.txt
```

| Command | Usage |
| :--- | :--- |
| **`cat file1 file2`** | Concatenate multiple files and display the output (the entire content of `file1` followed by `file2`) |
| **`cat file1 file2 > newfile`** | Combine multiple files and save the output into a new file |
| **`cat file >> existingfile`** | Append a file to the end of an existing file |
| **`cat > file`** | Any subsequent lines typed will go into the file, until **`CTRL-D`** is pressed |
| **`cat >> file`** | Any subsequent lines typed are appended to the file, until **`CTRL-D`** is pressed |

### `tac` (Reverse `cat`)
`tac` (`cat` spelled backwards) prints the lines of a file in **reverse order** (last line first). Each individual line stays intact, but the order of the lines is inverted. Its syntax is identical to `cat`:

```bash
$tac file$ tac file1 file2 > newfile
```

> 💡 **Useful `cat` Flag (`-n`):**
> Add `-n` to number every output line—super handy when inspecting config files or logs:
> ```bash
> $ cat -n /etc/hosts
> ```

---

## Using `cat` Interactively (Without an Editor)
If no input files are specified, `cat` reads directly from **standard input** (your keyboard). Combined with redirection (`>` to create/overwrite, `>>` to append), you can quickly create files without opening `vim` or `nano`.

### Method A: Ending with `CTRL-D`
1. Run `cat > filename` and press `Enter`.
2. Type your text line by line.
3. Press **`CTRL-D`** at the beginning of a new line to save and exit.

### Method B: Here Documents (`<< EOF`)
You can also define a custom end-of-file delimiter using `<< EOF`. Type your content, and when you're done, type `EOF` on its own line to exit. *(Note: `EOF` is case-sensitive, and you can use any custom word like `STOP` instead).*

**Example (with Variable & Command Substitution):**
```bash
$ cat << EOF > somefile
> Anything typed will go in the file
> This is an environment variable: $HOME
> This is a substitution expression $(echo Hello$USER)
> This is the last line, have fun!
> EOF

$ cat somefile
Anything typed will go in the file
This is an environment variable: /home/student
This is a substitution expression Hello student
This is the last line, have fun!
```

> 🛡️ **SysAdmin Pro-Tip (Preventing Variable Expansion):**
> Notice in the example above that `$HOME` and `$(echo Hello $USER)` were automatically evaluated before being written to the file. If you want to write literal `$` signs (like when generating a Bash script or config file), wrap `EOF` in single quotes (`'EOF'`):
> ```bash
> $ cat << 'EOF' > script.sh
> echo "Your home is $HOME"
> EOF
> ```

---

## Displaying Text & Variables (`echo`)
`echo` simply displays (echoes) a string of text to standard output (the terminal), or redirects it into a file using `>` (overwrite) or `>>` (append).

```bash
$ echo "Hello Linux"
```

### Common `echo` Commands
| Command | Usage |
| :--- | :--- |
| **`echo string > newfile`** | The specified string is placed in a new file (overwrites if it exists) |
| **`echo string >> existingfile`** | The specified string is appended to the end of an already existing file |
| **`echo $variable`** | The contents of the specified environment variable are displayed |

### Interpreting Escape Characters (`echo -e`)
Use the **`-e`** option to enable backslash escape sequences:
*   **`\n`** — Newline
*   **`\t`** — Horizontal tab

**Examples:**
```bash
# Print with newlines and tabs
$ echo -e "Name:\tStudent\nRole:\tSysAdmin"
Name:   Student
Role:   SysAdmin

# Print an environment variable
$echo$USER
student

# Quickly append a line to a config file
$ echo "alias ll='ls -alF'" >> ~/.bashrc
```