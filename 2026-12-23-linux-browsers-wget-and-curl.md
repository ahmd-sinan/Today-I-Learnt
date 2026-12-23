# Linux CLI: Text Browsers (`lynx`, `elinks`, `w3m`) & Web Utilities (`wget`, `curl`) 🌐📥

**Date:** 2026-12-23

**Category:** Linux / Networking & System Administration
**Tags:** #Linux #CLI #Networking #lynx #elinks #w3m #wget #curl #SysAdmin

Today I learned how to access web resources on Linux both graphically and directly from the terminal using text-based browsers (`lynx`, `elinks`, `w3m`), as well as how to download files, inspect URLs, and automate web requests using `wget` and `curl`.

---

## Graphical vs. Non-Graphical Browsers
Browsers are used to retrieve, transmit, and explore information resources on the World Wide Web. Linux supports both graphical and terminal-based browsers.

**Common Graphical Browsers in Linux:**
*   Firefox
*   Google Chrome
*   Chromium
*   Konqueror
*   Opera

**Non-Graphical (Text-Based) Browsers:**
When working on a headless server with no GUI—or when you want a lightweight, distraction-free view—you can use terminal browsers:
*   **`lynx`**: Configurable text-based web browser; the earliest of its kind and still widely used.
*   **`elinks`**: Based on `links`/`lynx`; improves on Lynx by displaying HTML tables, frames, and tabs.
*   **`w3m`**: Feature-rich text-based web browser that also doubles as a terminal pager (like `less`).

---

## `lynx` (The Classic Text Browser)
Lynx is fast, minimal, and great for reading documentation, testing local HTML files, or dumping webpage text into scripts.

### `lynx` Keybindings
| Key | What It Does |
| :--- | :--- |
| **`↑` / `↓`** *(Up / Down)* | Jump from one highlighted link to the next |
| **`→`** *(Right)* or **`Enter`** | Open the currently highlighted link |
| **`←`** *(Left)* | Go back to the previous page |
| **`Space` / `PgDn`** | Scroll down one full screen |
| **`b` / `PgUp`** | Scroll up one full screen |
| **`g`** | Open a URL prompt at the bottom to jump to any website |
| **`/`** then **`n`** | Search for text on the current page (`n` jumps to the next match) |
| **`d`** | Download the currently highlighted link |
| **`Backspace`** | View your browsing history for this session |
| **`Ctrl + R`** | Reload the current page |
| **`?`** *(or **`h`**)* | Open Lynx's built-in help menu |
| **`q`** *(then `y`)* | Quit Lynx (**`Q`** in uppercase quits immediately without asking) |

### Launching `lynx` from Bash
```bash
# Open a site directly (text-friendly search!)
$ lynx [https://lite.duckduckgo.com](https://lite.duckduckgo.com)

# Preview a local HTML file inside your terminal
$ lynx index.html

# Print the page text straight to the terminal and exit (great for scripts)
$ lynx -dump [https://example.com](https://example.com)
```
*(Note: Because Lynx skips images, CSS, and JavaScript, heavy modern sites like YouTube or Instagram usually look broken or blank—it shines on documentation, simple web pages, local HTML files, and quick network checks.)*

---

## `ELinks` (Tables, Tabs & Menus)
ELinks is a feature-rich fork of Links that improves on Lynx by rendering HTML tables and frames, supporting multiple tabs, adding a drop-down menu bar, and allowing mouse clicks in most terminal emulators.

### `elinks` Keybindings
| Key | What It Does |
| :--- | :--- |
| **`↑` / `↓`** *(Up / Down)* | Jump from one link to the next (and scroll down/up) |
| **`→`** *(Right)* or **`Enter`** | Open the highlighted link, or trigger `[ OK ]` in a dialog |
| **`←`** *(Left)* | Go back to the previous page |
| **`Space` / `PgDn`** | Scroll down one full screen |
| **`b` / `PgUp`** | Scroll up one full screen |
| **`g` / `G`** | Open the Go to URL dialog (`G` pre-fills the current URL) |
| **`Tab`** | Move between form fields or dialog buttons (`[ OK ]` / `[ Cancel ]`) |
| **`t` / `T`** | Open a new blank tab (`T` opens the highlighted link in a new tab) |
| **`Shift + ,` / `Shift + .`** | Switch to previous / next tab (the `<` and `>` angle-bracket keys) |
| **`c`** | Close the current tab |
| **`/`** then **`n` / `N`** | Search text on the page (`n` next match, `N` previous match) |
| **`d`** | Download the highlighted link |
| **`s` / `a`** | Open Bookmark Manager (`a` adds the current page) |
| **`h`** | Open browsing history |
| **`Esc`** *(or **`F9`**)* | Toggle the top menu bar (`File`, `View`, `Link`, `Setup`, `Help`) |
| **`Ctrl + R`** | Reload the current page |
| **`q`** *(then `Enter`)* | Quit with confirmation (**`Q`** quits immediately without asking) |

> 💡 **Ubuntu GNOME Terminal Tip:**
> `F10` often opens the terminal window's own menu instead of ELinks' menu, so **`Esc`** or **`F9`** is more reliable. (Inside a dialog box, `Esc` cancels the dialog.)

### Launching `elinks` from Bash
```bash
# Open a site directly
$ elinks [https://lite.duckduckgo.com](https://lite.duckduckgo.com)

# Preview a local HTML file inside the terminal
$ elinks index.html

# Print formatted page text to stdout and exit (great for scripts)
$ elinks -dump [https://example.com](https://example.com)

# Dump text without numbered link references ([1], [2], ...)
$ elinks -dump -no-numbering [https://example.com](https://example.com)
```

---

## `w3m` (Vim Keys & Pager Combo)
`w3m` acts as both a text web browser and a terminal pager (similar to `less`). Like ELinks, it renders tables and frames properly and supports tabs, but it uses **Vim-style free cursor movement** across the entire screen.

*(Install on Ubuntu/Debian if needed: `sudo apt install w3m`)*

### `w3m` Keybindings
| Key | What It Does |
| :--- | :--- |
| **`h` `j` `k` `l`** or **Arrow keys** | Move the text cursor freely anywhere on the page |
| **`Tab` / `Shift + Tab`** | Jump forward / backward between links |
| **`Enter`** | Open the highlighted link |
| **`B`** *(uppercase)* | Go back to the previous page |
| **`Space` / `PgDn`** | Scroll down one full screen |
| **`b`** *(lowercase)* / **`PgUp`** | Scroll up one full screen |
| **`U`** *(uppercase)* | Open URL prompt at the bottom (`u` lowercase previews the link's URL) |
| **`T`** *(uppercase)* | Open a new tab |
| **`{` / `}`** | Switch to previous / next tab |
| **`Ctrl + Q`** | Close the current tab |
| **`/` (`?`)** then **`n` / `N`** | Search forward (or backward) on the page (`n` next, `N` previous) |
| **`a`** | Download / save the highlighted link target to a file |
| **`S`** | Save the current rendered page text to a file |
| **`v`** | Toggle between rendered webpage and raw HTML source |
| **`Esc`** then **`b` / `a`** | Open bookmarks / add current page to bookmarks |
| **`Ctrl + H`** | View browsing history |
| **`R`** *(uppercase)* | Reload the current page |
| **`H`** *(uppercase)* | Open w3m's built-in help page |
| **`q`** *(then `y`)* | Quit with confirmation (**`Q`** quits immediately without asking) |

> ⚠️ **Biggest `w3m` Gotcha:**
> Unlike Lynx and ELinks, **`→` does not open a link** (it moves the cursor one character right) and **`←` does not go back**. Use **`Tab` + `Enter`** to open links and uppercase **`B`** to go back!

### Launching `w3m` from Bash
```bash
# Open a site directly
$ w3m [https://lite.duckduckgo.com](https://lite.duckduckgo.com)

# Open a local HTML file
$ w3m index.html

# Print plain text output straight to terminal and exit
$ w3m -dump [https://example.com](https://example.com)

# Pipe command output into w3m as a pager
$ ls -la | w3m
```

---

## Text Browsers Side-by-Side Comparison
| Feature | Lynx | ELinks | w3m |
| :--- | :--- | :--- | :--- |
| **Navigation Style** | Arrow keys snap link-to-link | Arrow keys + mouse + top menu bar | Free Vim cursor (`hjkl`) + `Tab` for links |
| **Go to URL Key** | `g` | `g` / `G` | `U` (uppercase) |
| **Go Back Key** | `←` (Left) | `←` (Left) | `B` (uppercase) |
| **Tables & Frames** | Linear/basic text | Renders tables & frames well | Renders tables & frames well |
| **Tabs** | No | Yes (`t`, `Shift+,` / `Shift+.`, `c`) | Yes (`T`, `{` / `}`, `Ctrl+Q`) |
| **Images** | No | No | Optional inline support (`w3m-img`; generally unavailable in default GNOME Terminal) |
| **JavaScript** | No | Limited/disabled in most default builds | No |

---

## Downloading Files from the CLI (`wget`) 📥
When you need to download files from a script, grab multiple files/directories at once, or work on a server without a browser, **`wget`** is the go-to utility.

**What `wget` Handles Best:**
*   Large file downloads (with built-in resume support)
*   Recursive downloads (mirroring a webpage and the pages it links to)
*   Password-protected downloads
*   Multiple file downloads

### Example: Downloading a Script with `wget`
```bash
$ wget [https://training.linuxfoundation.org/cm/prep/ready-for.sh](https://training.linuxfoundation.org/cm/prep/ready-for.sh)
--2023-01-19 10:33:02--  [https://training.linuxfoundation.org/cm/prep/ready-for.sh](https://training.linuxfoundation.org/cm/prep/ready-for.sh)
Resolving training.linuxfoundation.org (training.linuxfoundation.org)... 151.101.122.132
Connecting to training.linuxfoundation.org (training.linuxfoundation.org)|151.101.122.132|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 205058 (200K) [text/x-sh]
Saving to: ‘ready-for.sh’

ready-for.sh          100%[===================>] 200.25K   655KB/s    in 0.3s

2023-01-19 10:33:04 (655 KB/s) - ‘ready-for.sh’ saved [205058/205058]
```
*(You can then read any downloaded webpage as a local file using a graphical or text browser).*

### Useful `wget` Flags
```bash
# Resume a broken/interrupted large download (-c = continue)
$ wget -c [https://example.com/large-iso.iso](https://example.com/large-iso.iso)

# Save the downloaded file with a custom filename (-O)
$ wget -O custom_name.sh [https://example.com/script.sh](https://example.com/script.sh)

# Download in the background (-b)
$ wget -b [https://example.com/bigfile.tar.gz](https://example.com/bigfile.tar.gz)

# Download quietly with no terminal output (-q, great for cron scripts)
$ wget -q [https://example.com/data.csv](https://example.com/data.csv)
```

---

## Fetching & Inspecting URLs (`curl`) 🔄
**`curl`** (Client URL) is used to transfer data to or from a server, inspect raw webpage source code, test REST APIs, and check HTTP headers directly from the terminal or scripts.

*   **Read a URL to standard output:** `curl http://www.linuxfoundation.org`
*   **Save a webpage to a file (`-o`):** `curl -o saved.html http://www.mysite.com`

### Example: Saving a Page with `curl` & Reading It with `w3m`
```bash
# Save lwn.net to lwn.html
$ curl -o lwn.html [https://lwn.net](https://lwn.net)
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 21674  100 21674    0     0  63747      0 --:--:-- --:--:-- --:--:-- 63560

# Dump the top 10 lines of rendered text using w3m
$ w3m -dump lwn.net | head -10
LWN.net Logo LWN
.net News from the source LWN

  * Content
      □ Weekly Edition
      □ Archives
      □ Search
      □ Kernel
      □ Security
      □ Events calendar
```

### Essential SysAdmin `curl` Flags
```bash
# Follow HTTP redirects automatically (-L = location; very important for modern HTTPS sites!)
$ curl -L [https://linuxfoundation.org](https://linuxfoundation.org)

# Fetch ONLY the HTTP response headers (-I = head; great for checking status codes like 200 OK / 404)
$ curl -I [https://example.com](https://example.com)

# Save using the remote file's original name (-O uppercase)
$ curl -O [https://example.com/archive.tar.gz](https://example.com/archive.tar.gz)

# Quick trick: check your machine's public IP address from the terminal
$ curl ifconfig.me
```

---

## Quick Cheat Sheet: `wget` vs. `curl`
| Feature | `wget` | `curl` |
| :--- | :--- | :--- |
| **Default Behavior** | Saves the file directly to disk | Prints the output directly to the terminal (`stdout`) |
| **Recursive Downloads** | **Yes** (`-r` / `--mirror`) | No |
| **Best Used For** | Simple file downloads, resuming large downloads, mirroring sites | API testing (`GET`/`POST`), inspecting HTTP headers (`-I`), piping data into scripts |
