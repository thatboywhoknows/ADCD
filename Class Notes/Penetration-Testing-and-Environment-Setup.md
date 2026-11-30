# Penetration Testing & Environment Setup

  
**Topic:** Methodologies, Linux Package Management, Networking, and CTF Workflow

> **Executive Summary:** Covers penetration testing methodologies, web server infrastructure, Linux package management vulnerabilities (MITM), CTF enumeration tactics (DC-2, Vim), and practical networking configurations required for VPN and NAT.

---

## 1. Penetration Testing Methodologies

Penetration testing methodologies dictate the level of information and access a tester is granted regarding the target environment. This defines the starting point and scope of the test rather than the ethical alignment of the hacker.

* **White Box Testing:** The client provides complete information, including the target IP address, domain name, machine details, configurations, and "A to Z" network details. "White" signifies full knowledge and visibility.
* **Grey Box Testing:** The tester receives partial information. The client provides a target endpoint or IP address but withholds domain names and internal configuration details.
* **Black Box Testing:** The tester receives zero technical information—only the company name (e.g., "Amazon"). The tester must independently discover IP addresses, domains, and the scope of the attack surface.
* **Payment Structures:** Despite varying difficulty levels, there is no automatic difference in payment between the three testing types. Payment is generally based on the specific vulnerabilities discovered or standard contract terms.

---

## 2. Web Server Infrastructure

* **Continuous Uptime:** Web servers (such as the one hosting `redteamacademy.com`) must run 24 hours a day to remain accessible globally.
* **Ports:** Web servers keep specific ports open to listen for traffic, typically port `80` (HTTP) and port `443` (HTTPS).
* **Data Centers:** Large physical locations used for storage and hosting to ensure web servers and critical services remain online continuously with high availability.

---

## 3. Linux Package Managers & MITM Attacks

Package managers are command-line tools used to install, update, and manage software packages in Linux environments (e.g., `apt`, `dpkg`, `yum`, `pip`, `npm`, `apk`).

* **The APT Vulnerability Example:** When a user executes a command like `apt-get install bloodhound`, the machine sends a request to download the tool. If the download fails, it automatically retries.
* **Man-in-the-Middle (MITM) Execution:** An attacker positioned between the target machine and the router can capture this download request.
* **Malware Substitution & Evasion:** The attacker modifies the intercepted request to force the target machine to install malware instead of the intended tool. To evade detection, the attacker might rename the malicious file to something visually similar (e.g., `bLOhound` instead of `bloodhound`), betting the user won't read the filename carefully during the installation prompt.
* **The Patch:** This specific MITM vulnerability in package managers has been patched in modern systems by encrypting previously plain-text traffic and verifying package signatures.

---

## 4. CTF Enumeration: The "DC-2" Machine

* **Attack Vector Shift:** For the "DC-2" target machine, standard WordPress exploitation techniques (like `WPScan`) will not work.
* **SSH & FTP:** Instead of attacking WordPress directly, pivot to check the SSH version running on the target. Additionally, a port scan reveals that the FTP service allows **Anonymous** logins, providing a potential foothold.

---

## 5. Vim Text Editor Exploitation

* **Vim Functionality:** A powerful command-line text editing tool, similar in basic function to `nano`, but utilizing different syntax and operational modes.
* **Execution Mode:** Vim operates in multiple modes. Typing `vi -E` (or launching in Ex/Execution mode) opens the editor in Execution mode.
* **Script Execution:** From a security perspective, this is critical because testers or attackers can save scripts and execute them directly from inside the Vim environment, potentially bypassing restricted shells.

---

## 6. Networking, VPNs, and NAT

* **The Routing Problem:** In a typical lab setup, the attacker's Kali machine operates on a local private IP address (e.g., `192.168.30.161`), while the target machine operates on a completely different private IP network (e.g., `10.128.133.111`).
* **No Direct Connection:** Because the Kali machine and the target are on isolated networks and do not share the same router, Kali cannot directly ping or communicate with the target IP.
* **The VPN Solution (Tunneling):** To bridge these two separate networks, connect via a Virtual Private Network (VPN) like OpenVPN. Once connected, the VPN router assigns the Kali machine a **Tunnel IP (`tun0`)**, allowing it to route traffic directly to the target network.
* **Network Address Translation (NAT):** The process of translating one form of an IP address into another to allow proper routing across distinct networks.

---

## 7. Practical Execution: TryHackMe CTF Workflow

1. **Environment Setup:** Download the user-specific OpenVPN configuration file (`.ovpn`) from the TryHackMe profile.
2. **Execution Command:** Initiate the VPN via the terminal to generate the `tun0` interface:
   ```bash
   sudo openvpn <filename.ovpn>
   ```
3. **Target Verification:** Spawn the target machine and run a standard `ping` command against the target IP to verify network connectivity.
4. **Initial Enumeration:** Inspect the page source code (`Ctrl + U`) for hidden developer comments, secret directories, or leaked sensitive information.
5. **Avoid Rabbit Holes:** When navigating CTF rooms (e.g., the "Mr. Robot" room), stay analytical and avoid **Rabbit Holes**—intentionally misleading clues designed to waste time and divert attention from actual vulnerabilities.
