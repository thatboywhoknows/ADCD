## Some Linux File Systems and Navigation

* **`/` (Root Directory):** This is the very beginning of the Linux file system. Every file and folder originates from here.
* **`~` (Home Directory):** This represents the current user's default home folder.
* **`..` (Parent Directory):** Represents the directory exactly one level above your current location.
* **`pwd` (Print Working Directory):** Outputs your exact current location in the file system.
* **`cd` (Change Directory):** Used to move between folders. You can navigate using absolute paths.

---

## File and Directory Management

* **`mkdir <name>`:** Creates a new directory.
* **`touch <name>`:** Creates a new, empty file.
* **`rm <file>`:** Removes (deletes) a specific file.
* **`rm -rf <directory>`:** Forcefully removes a directory and all of its contents (use when a directory is not empty).
* **`mv <source> <destination>`:** Moves a file or folder from one location to another.
* **`cp <source> <destination>`:** Copies a file or folder to a new location.

---

## File Viewing and Editing

* **`file <filename>`:** Identifies what specific type of data a file contains.
* **`find`:** A powerful tool to search for files across the system based on criteria like size, user ownership, or executability.
* **`nano <filename>`:** Opens a simple, terminal-based text editor to modify file contents.
* **`sudo`:** Superuser Do.

**Other Topics Noted:**
* Loopback Address
* Apache Web Server

---

## Nmap

**Nmap (Network Mapper)** is an open-source, command-line tool. It is primarily used by penetration testers to discover open ports and identify the specific services running on a target machine.

---

## SSH (Secure Shell Protocol)

SSH is a secure, encrypted protocol used to remotely connect to and manage machines over a network.

* **Syntax:** `ssh <username>@<IP Address or Domain>`
* **Default Port:** By default, SSH operates on TCP port **22**.

---

## Some Important Notes

* **TCP 3-Way Handshake:** The foundational process of establishing a reliable connection:
  1. `SYN`
  2. `SYN-ACK`
  3. `ACK`
* **Other TCP Flags:** `FIN`, `RST`, `PSH`, `URG`
* **Network Diagnostic Commands:** `ping`, `tracert`, `traceroute`

### SYN Stealth Scan vs. TCP Connection Scan
A **TCP Connect scan** completes the full 3-way handshake, meaning the target server logs your IP. A **SYN Stealth scan** sends a `SYN`, receives a `SYN-ACK`, but then sends an `RST` instead of an `ACK`. The connection is never completed, making it stealthier and less likely to be logged by basic firewalls.

### Tools & Resources Mentioned
* `Hydra`
* `rockyou.txt`
* `ssh2john`
* `gunzip`
* **Book:** *Ghost in the Wires* (Autobiography by Kevin Mitnick)

---

## Anonymity with Proxychains and Tor

* **Tor:** A network that routes your web traffic through multiple volunteer-operated servers (relays) worldwide, encrypting it at every step to hide your original IP address.
* **Proxychains:** A tool that forces any TCP connection made by a specific application to run through proxies like Tor, SOCKS4, SOCKS5, or HTTP.
* **Configuration File:** `/etc/proxychains4.conf`
* **Verification:** `dnsleaktest`
