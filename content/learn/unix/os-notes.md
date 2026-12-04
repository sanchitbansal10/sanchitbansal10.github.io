---
title: "Operating Systems Study Notes"
date: "2026-11-30"
description: "Notes from interactive hands-on learning of OS concepts, Linux commands, and shell mechanics"
tags: ["os", "unix", "linux", "study-notes"]
---

## 1. Processes

Everything running on your computer is a process. The Operating System (OS) manages them.

### Key Concepts

- **PID (Process ID):** A unique number assigned to every running process.
- **PPID (Parent Process ID):** The PID of the process that spawned it. Processes create child processes.
- **Process States:**
  - `R` = Running (using the CPU)
  - `S` = Sleeping (waiting for an event, using no CPU)
  - `Z` = Zombie (exited, but parent hasn't cleaned it up yet)

### Essential Commands

```bash
ps aux                # List all running processes
ps --forest           # Show parent-child tree structure
top / htop            # Real-time system monitor
kill <PID>            # Send SIGTERM (politely ask to stop)
kill -9 <PID>         # Send SIGKILL (force kill, uncatchable)
```

---

## 2. Memory Management

The OS gives every process its own isolated memory space, but physical RAM is shared.

### Key Concepts

- **Virtual Memory (VmSize):** The total address space a process *thinks* it owns.
- **Physical RAM (VmRSS):** The actual RAM currently used by the process.
- **Why is Virtual > Physical?**
  The OS uses "lazy allocation." It promises memory but doesn't hand over real RAM pages until the process actually writes to them (Page Faults).

### Essential Commands

```bash
free -h                           # System RAM overview
cat /proc/<PID>/status | grep Vm  # Memory details of a specific process
```

---

## 3. The Linux Shell & Command Line

You asked about several core shell operators and commands. These are the foundation of Linux.

### Pipes vs. Redirection (Concept Clarified)

- **Pipe `|`:** Sends the output of one *command* as input to another *command*.
  ```bash
  ps aux | grep bash   # ps sends text to grep to filter
  ```
- **Redirection `>`:** Sends the output of a command to a *file* on disk (overwrites).
  ```bash
  ps aux > list.txt    # ps saves output to a file
  ```
- **Append `>>`:** Adds output to the end of a file without deleting the old content.
- **Standard Error `2>/dev/null`:**
  - `2>` redirects error messages.
  - `/dev/null` is the "bit bucket" that throws data away.
  - Combined: "If there's an error, hide it."

### Shell Variables & Backgrounding

- **`&` (Ampersand):** Runs a command in the *background*. Without it, the terminal waits for the command to finish. With `&`, you get your keyboard back immediately.
- **`$!`:** A special shell variable that holds the **PID** of the very last background process you started (the one you ran with `&`).
- **`$VAR` vs `VAR=value`:** `VAR=value` saves a value. `$VAR` retrieves it (e.g., `SLEEP_PID=$!` saves the PID into a variable named SLEEP_PID).

### Common POSIX Commands

*(POSIX is the standard Unix specification; these commands work on all Linux/macOS systems)*

- `grep <text>`: Search/filter lines containing text.
- `head -n`: Show the first N lines.
- `tail -n`: Show the last N lines.
- `sort`: Sort lines alphabetically or numerically.
- `cut`: Extract specific columns from text.
- `wc -l`: Count lines.
- `find`: Search for files by name, size, or date.

---

## 4. File Systems

In Unix, almost everything is a file.

### Key Concepts

- **Inodes:** The OS tracks files by an internal ID called an inode. Filenames are just human labels pointing to an inode.
- **Flags:**
  - `ls -i`: Print **i**nodes.
  - `ls -l`: Print **l**ong details (permissions, size, date).

### Reading Permissions

Format: `[Type] [Owner] [Group] [Others]`
Example: `-rw-r--r--`

- **Type:** `-` = file, `d` = directory, `l` = symbolic link.
- **rwx:** Read, Write, Execute.
- **Numeric system:** `r=4`, `w=2`, `x=1`. Add them up (e.g., `rwx` = 7, `r--` = 4).

### Changing Permissions (chmod)

```bash
chmod 755 filename   # Owner: rwx (7), Group: r-x (5), Others: r-x (5)
```

### Hard Links vs. Symbolic Links

| Feature | Hard Link | Symbolic Link (Symlink) |
| :--- | :--- | :--- |
| **What is it?** | A second name for the exact same inode | A file storing a path to another file (like a shortcut) |
| **Delete original?** | File stays alive (link count drops) | Symlink breaks (target is gone) |
| **Crosses filesystems?** | No | Yes |

### Creating Links

```bash
ln <original> <link_name>       # Create a Hard Link
ln -s <original> <link_name>    # Create a Symbolic Link
```

---

## 5. CPU Scheduling

The OS decides which process gets the CPU and when.

### Key Concepts

- **Priority (`pri`):** The scheduler's view of importance (lower number = higher priority).
- **Nice Value (`ni`):** A value from -20 (very high priority) to 19 (very low priority) that you can adjust.
- **Multi-Core Note:** Nice values only limit a process when CPU is scarce. If you have free cores, a "low priority" process will still use 100% of one core.

### Essential Commands

```bash
ps -eo pid,comm,pri,ni,%cpu --sort=-%cpu | head -5  # Top 5 CPU users
renice 10 <PID>                                      # Lower priority of a process
```

---

## 6. Inter-Process Communication (IPC)

How do isolated processes talk to each other?

1. **Pipes (`|`):** Connect output of one to input of another.
2. **Files:** One writes to disk, another reads it.
3. **Signals:** The OS sends messages to processes.
   - `kill <PID>` (or `kill -TERM`): Sends **SIGTERM (15)**. Polite request to stop. Processes *can* catch/ignore this.
   - `kill -9 <PID>`: Sends **SIGKILL**. The "nuclear option". Handled directly by the kernel, so it **cannot** be ignored or caught. The process is removed immediately.

---

## 7. System Calls

Programs don't talk to the OS directly. They use **System Calls** (syscalls) — special functions that switch the CPU from "User Mode" to "Kernel Mode" to request services (open files, allocate memory, network I/O).

### The Spy Tool: `strace`

`strace` is a powerful debugging tool that intercepts system calls made by a program and prints them. It's like a window into the OS kernel.

**Why use it?**

- To see why a command is failing (permission denied? file not found?).
- To see how much time a program spends waiting for disk or network (IO).
- To debug programs when you don't have the source code.

**Basic Usage:**

```bash
# Trace a new command
strace cat /etc/hostname

# Trace only specific calls (useful for less noise)
strace -e trace=openat,read,write cat /etc/hostname

# Attach to an ALREADY running process (like a background daemon)
strace -p <PID>

# Show the time spent in each call (great for performance bottlenecks)
strace -T sleep 1
```

---

## 8. The Linux Manual (`man`)

When you don't know a command or need to find a specific flag, don't guess—check the manual. Every standard Linux command has a built-in manual page.

### Key Commands

- **`man <command>`:** Opens the manual for that command.
  - *Example:* `man ls`, `man grep`, `man ps`.
- **Navigation:**
  - `Spacebar`: Scroll down one page.
  - `q`: Quit and return to the prompt.
  - `/ <word>`: Search for a word inside the manual (press `n` to find the next match).

### System Call Manual

- **`man 2 <syscall>`:** The number `2` refers to "System Calls" (Section 2 of the manual).
  - *Example:* `man 2 read` explains exactly how the `read` system call works under the hood.

---

## 9. Disk I/O & The Page Cache

Programs never talk to the disk directly. The OS sits in the middle with a **page cache** in RAM.

### Key Concepts

- **Page Cache:** When a program writes a file, data goes to RAM first. The OS flushes it to disk later in batches. This makes writes feel instant and lets the kernel optimize disk access.
- **Cached Reads:** If a file is already in the page cache, reading it comes from RAM (~10 GB/s) instead of disk (~2 GB/s on NVMe, ~200 MB/s on HDD).
- **`sync`:** Forces the OS to flush cached data to disk immediately. Use this when you need the guarantee the data survived a crash.
- **`fsync()` (system call):** What `sync` does under the hood. Programs like databases call `fsync()` to ensure critical data hits disk.
- **`oflag=direct` (dd flag):** Skips the page cache entirely. Useful for benchmarks or programs that manage their own caching.

### Essential Commands

```bash
# Write a large file and time it (goes through cache)
time dd if=/dev/zero of=test.tmp bs=1M count=100

# Write with direct I/O (bypasses cache)
time dd if=/dev/zero of=test.tmp bs=1M count=100 oflag=direct

# Read a file (served from cache if already read)
time dd if=test.tmp of=/dev/null bs=1M

# Clear the page cache (forces next read from disk)
echo 3 | sudo tee /proc/sys/vm/drop_caches

# Watch real-time disk I/O per process
sudo iotop -Pa
```

### Performance Proof (from experiments)

| Operation | Speed | Source |
|-----------|-------|--------|
| Write (cached) | 1.7 GB/s | RAM page cache |
| Write (direct) | 2.3 GB/s | NVMe disk (no cache overhead) |
| Read (cold cache) | 2.1 GB/s | NVMe disk |
| Read (warm cache) | **9.9 GB/s** | Page cache (RAM) |

**Key insight:** The page cache is why your computer feels fast. Without it, every program would be waiting for the disk.

---

## 10. Swap

When physical RAM is full, the OS needs a place to put data for programs that aren't actively being used.

### Key Concepts

- **Swap:** A region on the disk that acts as "emergency RAM."
- **How it works (The Analogy):** RAM is your desk (fast). Swap is a filing cabinet across the room (slow). When the desk is full, you move papers you aren't using to the cabinet.
- **Thrashing:** If the OS is constantly moving data back and forth between RAM and Swap instead of doing work, the system becomes incredibly slow.
- **Swappiness:** A setting (0-100) that tells the kernel how eager it should be to use swap.
  - `0` = "Don't touch swap unless RAM is literally empty."
  - `60` = "Standard balance (your system's default)."
  - `100` = "Aggressive swapper."
- **VmSwap:** You can see how much of a specific process has moved to swap by checking `/proc/<PID>/status`.

### Essential Commands

```bash
free -h                             # See total RAM and Swap usage
cat /proc/sys/vm/swappiness         # Check how eager the OS is to use swap
cat /proc/<PID>/status | grep Swap  # See how much of one process is in swap
```

---

## 11. Namespaces & Containers
Containers (Docker, Kubernetes) are not full virtual machines. They are just normal processes wearing "masks" created by the kernel. These masks are called **Namespaces**.

### Key Concepts
- **Namespace:** A "bubble" or isolation layer. A process inside a namespace sees only what the OS lets it see.
- **The illusion of isolation:** Inside the bubble, you have your own hostname, your own root directory, and your own network card. Outside the bubble, you're just another user on the same computer.

### Types of Namespaces
| Namespace | What it isolates |
| :--- | :--- |
| **`pid`** | Processes. You can't see or kill processes outside your bubble. |
| **`mnt`** | Mounts (Filesystem). You have a different `/` root directory. |
| **`net`** | Network. You have your own IP addresses and ports. |
| **`uts`** | Hostname. You can have a different computer name. |
| **`user`** | Permissions. You can be "root" inside a container but a regular user outside. |
| **`cgroup`** | Resources. Limits how much CPU/RAM a process can use. |

### Essential Commands
```bash
ls -l /proc/1/ns/                  # See the "ID tags" of the main system process
sudo unshare --uts hostname foobar # Create a new Hostname bubble and change it
sudo unshare --mount ...           # Create a new Filesystem bubble
```

---

## 12. Networking (Sockets & Ports)

When two programs talk over the network, the OS needs a way to deliver data to the right application.

### Key Concepts
- **IP Address:** The address of the building (the computer).
- **Port:** The apartment number inside the building. Ports are numbers from 1 to 65535.
- **Socket:** The full address: `IP + Port`.
- **Ephemeral Ports:** Temporary ports used by the *client* (your machine) when making outbound connections. They are randomly chosen from a specific range to ensure replies go to the right program.

### Essential Commands
```bash
ss -tulnp            # List all open listening ports
ss -t state established  # Show active connections
ss -s                # Socket summary (dashboard)
cat /proc/sys/net/ipv4/ip_local_port_range  # See the range of ephemeral ports
```

### `ss -s` (Socket Summary) Breakdown
- **`estab`**: **Estab**lished connections. Active conversations happening right now.
- **`closed`**: Sockets that have been closed by the program but the OS is still cleaning up the connection.
- **`orphaned`**: Sockets with no parent process attached. `0` is ideal (means no abandoned network connections).
- **`timewait`**: Sockets recently closed. The OS keeps them open briefly to catch any stray "reply" packets from the old conversation.

---

## 13. Process Inspection (`/proc` filesystem)

Every running process has a virtual directory at `/proc/<PID>/` exposing its internal state to you in real time.

### Key Files
| Path | Meaning |
|---|---|
| `/proc/<PID>/fd/` | List of all open file descriptors (files, sockets, pipes) |
| `/proc/<PID>/cmdline` | The exact command used to start the process |
| `/proc/<PID>/status` | Memory usage, current state, parent PID, etc. |
| `/proc/<PID>/environ` | Environment variables |
| `/proc/<PID>/cwd` | Symlink to the process's current working directory |

### Command Output Conventions
- Most Linux commands (`ls`, `ss`, `grep`, `cat`) **do not print column headers**.
- The column order is fixed and documented in the `man` page (e.g., `man ls`).
- Exceptions like `ps` and `ss` print headers by default, but piping them through other tools often strips them.
- When in doubt, run the command without pipes first to see the headers, or check `man <command>`.

---

## 14. DNS (Domain Name System)

The "phonebook" of the internet. It translates human-readable names (like `google.com`) into machine-readable IP addresses (like `142.250.206.14`).

### The Lookup Journey
1. **Local Cache:** Your OS checks if it already knows the answer (stored in `systemd-resolved` at `127.0.0.53`).
2. **Stub Resolver:** If not cached, your computer asks its local resolver.
3. **Router / ISP DNS:** The local resolver asks your router (`192.168.1.1`) or your ISP's public DNS server (e.g., Google's `8.8.8.8`).
4. **The Internet DNS Hierarchy:** The public DNS server traverses the DNS tree:
   - **Root Servers** (`.`) -> "I don't know Google, but ask the `.com` servers."
   - **TLD Servers** (`.com`) -> "I don't know Google's IP, but ask their specific authoritative server."
   - **Authoritative Servers** (`google.com`) -> "Here is the IP: 142.250.206.14."

### Essential Commands
```bash
dig google.com +short    # Just give me the IP (quiet mode)
dig google.com           # Show the full detailed "receipt" of the query
dig +trace google.com    # Follow the entire "hop by hop" journey from Root to final IP
```

---

## 15. TCP Connections & HTTP

The full request flow: **DNS → TCP Handshake → TLS Handshake → HTTP Request → Response**

### The Flow (step by step)

1. **DNS Resolution:** curl resolves `httpbin.org` to an IP address (IPv6 first, then IPv4 fallback)
2. **TCP 3-Way Handshake:** Client sends SYN → Server replies SYN-ACK → Client sends ACK. The kernel handles this; curl just prints `Connected` when done.
3. **TLS Handshake (Encryption):** Sets up a secure channel before any HTTP data is sent:
   - `Client Hello`: Your machine proposes TLS version and supported encryption methods
   - `Server Hello`: Server picks the encryption method
   - `Certificate`: Server sends its digital ID (public key cert)
   - `CERT verify` + `Finished`: Server proves it owns the cert; both sides confirm — encryption channel is open
4. **HTTP Request:** curl sends the actual HTTP request (GET, POST, etc.)
5. **HTTP Response:** Server replies with status code, headers, and body

### `curl -v` Output Legend

| Prefix | Meaning |
|--------|---------|
| `* message` | curl's own info messages (connection, TLS steps) |
| `< header` | Response headers **from** the server |
| `> header` | Request headers curl **sent** to the server |
| Progress bar line | Download stats (disable with `-s` silent flag) |

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success — resource found |
| 301/302 | Redirect — go somewhere else |
| 400 | Bad Request — your request was malformed |
| 403 | Forbidden — you lack permission |
| 404 | Not Found — resource doesn't exist |
| 500 | Internal Server Error — server crashed |

### HTTP/2 vs HTTP/1.1

- `ALPN` (Application Layer Protocol Negotiation) lets client and server agree on which HTTP version to use
- HTTP/2 multiplexes multiple requests over one connection (faster, less overhead)
- HTTP/1.1 sends one request per connection (or pipelines them)

### Connection Reuse

- `Connection #0 to host ... left intact` — curl keeps the TLS connection open
- If you make another request to the same server, it reuses the connection instead of re-negotiating encryption
- This is called **connection pooling** or **keep-alive**

### Essential Commands

```bash
# See the full connection flow (first 30 lines = DNS, TCP, TLS handshake)
curl -v https://httpbin.org/get 2>&1 | head -30

# See the HTTP request/response (last 30 lines)
curl -v https://httpbin.org/get 2>&1 | tail -30

# Silent mode (no progress bar, only error messages)
curl -s https://httpbin.org/get

# See only headers (no body)
curl -I https://httpbin.org/get

# Custom headers (e.g., User-Agent spoofing)
curl -H "User-Agent: MyBrowser" https://httpbin.org/get

# POST with data
curl -d '{"key":"value"}' -H "Content-Type: application/json" https://httpbin.org/post
```

### Key Insight

Every web request is layers of protocols stacked on top of each other:
- **DNS** finds the address
- **TCP** guarantees delivery
- **TLS** encrypts the channel
- **HTTP** carries the actual request and response
- The **kernel** handles TCP/TLS; **curl** (or your browser) handles HTTP
