# Linux Networking: File Transfers & Remote Access (`FTP`, `SFTP`, `SSH`, `SCP`) 

**Date:** 2026-12-24

**Category:** Linux / Networking & System Administration
**Tags:** #Linux #CLI #Networking #FTP #SFTP #SSH #SCP #Security #SysAdmin

Today I learned how files are transferred across networks using traditional **FTP** and its encrypted modern alternatives (**SFTP** and **SCP**), as well as how to securely administer remote Linux machines and execute commands over **SSH**.

---

## FTP (File Transfer Protocol)
**FTP** is a classic, client-server protocol used to transfer files between computers over a network or the Internet. Multiple user machines (clients) connect to a central **FTP Server** to upload or download files:

```text
               [ FTP Server ]
              /      |       \
             /       |        \
   [User Machine] [User Machine] [User Machine]
```

*   **History:** Dating back to the **early 1970s**, FTP is one of the oldest network data transfer methods.
*   **Why FTP Has Fallen Out of Favor:** FTP is **intrinsically insecure**—usernames, passwords, and transferred data are sent in **plaintext (without encryption)**, making them easy to intercept on a network.
*   **Modern Reality:** Because of these security risks, many major sites such as ![kernal.org](https://www.kernel.org/) have abandoned FTP in favor of **`rsync`** and **`HTTPS`**.
*   **When FTP Is Still Used:** Only in legacy environments or when security is not a concern (such as **anonymous FTP** for public read-only file archives).

---

## FTP Clients (Graphical vs. CLI) & `sftp`
FTP clients let you connect to remote servers to transfer files. They come in both graphical and command-line flavors:

| Client Type | Examples | Notes |
| :--- | :--- | :--- |
| **Graphical Tools** | **FileZilla**, **Web Browsers** | FileZilla supports easy drag-and-drop transfers. Web browsers historically supported FTP URLs by changing `http://` to `ftp://` (e.g., `ftp://ftp.kernel.org`). |
| **Command-Line Tools** | **`ftp`**, **`sftp`**, **`ncftp`**, **`yafc`** *(Yet Another FTP Client)* | Lightweight, scriptable terminal utilities for transferring files without a GUI. |

### The Secure Alternative: `sftp` (SSH File Transfer Protocol)
**`sftp`** is a secure, encrypted replacement for `ftp` that runs over the **SSH** protocol (port `22`).
*   **Encrypted:** Both your login credentials and file data are encrypted in transit.
*   **Limitation:** Unlike traditional FTP, `sftp` does **not** support anonymous FTP (guest logins without credentials).

### Practical `sftp` Session Example
```bash
# Connect to a remote server using SFTP
$ sftp student@192.168.1.50

# Interactive SFTP commands once connected:
sftp> pwd                    # Show current remote directory
sftp> ls                     # List files on the remote server
sftp> lls                    # List files on your LOCAL machine
sftp> get remote_file.txt    # Download a file from remote to local
sftp> put local_file.txt     # Upload a file from local to remote
sftp> bye                    # Close the SFTP session (or type 'exit')
```

---

## SSH (Secure Shell): Executing Commands Remotely 
**SSH** is a cryptographic network protocol used for secure, encrypted data communication and remote system administration. It creates an encrypted **SSH Tunnel** across an untrusted network (like the Internet) between an **SSH Client** and an **SSH Server**, allowing you to safely administer remote machines or even tunnel traffic to internal services (such as a private Mail Server).

```text
[ SSH Client (Machine C) ] ══════( Encrypted SSH Tunnel )══════> [ SSH Server (Machine S) ]
                                        Internet                             │
                                                                             └──> [ Internal Mail Server ]
```

### Core `ssh` Commands
```bash
# 1. Log in to a remote system using your SAME current username
$ ssh some_system

# 2. Log in as a DIFFERENT user (two equivalent ways)
$ ssh -l someone some_system
$ ssh someone@some_system

# 3. Execute a single command remotely without opening an interactive shell
$ ssh some_system my_command
```

### Practical `ssh` Examples
```bash
# Check disk space on a remote server and immediately return to your local prompt
$ ssh admin@192.168.1.50 "df -h"

# Connect to a server running SSH on a custom port (-p)
$ ssh -p 2222 admin@192.168.1.50

# Connect using a private key file (standard for cloud VMs like AWS EC2)
$ ssh -i my-key.pem ubuntu@203.0.113.10
```

> 💡 **Passwordless SSH Login (SSH Keys):**
> Typing your password every time you run `ssh` or `scp` gets tedious (and is less secure). You can configure key-based authentication in two commands:
> ```bash
> # 1. Generate an SSH key pair on your local machine
> $ ssh-keygen -t ed25519
>
> # 2. Copy your public key to the remote server
> $ ssh-copy-id student@some_system
> ```

---

## Copying Files Securely with `scp` (Secure Copy) 
**`scp`** copies files and directories securely between two networked hosts using the **SSH** protocol underneath. Just like `ssh`, it prompts for the remote password unless you have SSH keys configured.

### Basic Syntax (Local → Remote)
```bash
$ scp <localfile> <user@remotesystem>:/home/user/
```

### Everyday `scp` Examples
```bash
# 1. Upload a local file to a remote server
$ scp report.txt student@192.168.1.50:/home/student/

# 2. Download a remote file to your current local directory (.)
$ scp student@192.168.1.50:/home/student/backup.tar.gz .

# 3. Copy an entire directory recursively (-r)
$ scp -r ./my_project student@192.168.1.50:/home/student/projects/

# 4. Copy using a custom SSH port (NOTE: uppercase -P for scp!)
$ scp -P 2222 report.txt student@192.168.1.50:/home/student/

# 5. Copy using an SSH private key file (-i)
$ scp -i my-key.pem app.py ubuntu@203.0.113.10:/home/ubuntu/
```

---

## Quick Comparison: `FTP` vs. `SFTP` vs. `SCP` vs. `SSH`
| Protocol / Tool | Default Port | Encrypted? | Best Used For |
| :--- | :--- | :--- | :--- |
| **`ftp`** | `21` | **No** (Plaintext) | Legacy systems or public anonymous read-only archives only. |
| **`sftp`** | `22` (SSH) | **Yes** | Interactive, encrypted file browsing, uploading, and downloading. |
| **`scp`** | `22` (SSH) | **Yes** | Fast, one-line encrypted file/folder copies between local and remote hosts. |
| **`ssh`** | `22` | **Yes** | Remote terminal login, running remote commands, and secure tunneling. |
