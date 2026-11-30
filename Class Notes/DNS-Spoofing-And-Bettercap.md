# Class Notes: DNS Spoofing & Bettercap

**Lab:** Advanced Network Attacks Lab  
**Topic:** Domain Hijacking & MITM

This document details the concepts and practical lab steps covering the mechanics of the Domain Name System (DNS), how it can be exploited via DNS Spoofing, and how to execute this attack using the Bettercap framework.

---

## 1. Understanding DNS (Domain Name System)

Computers and servers on the internet communicate using IP Addresses (e.g., `142.250.190.46`). Because humans cannot easily memorize strings of numbers for every website, the **Domain Name System (DNS)** was created.

### Real-Life Analogy: The Phonebook
DNS acts as the internet's phonebook. When you want to call your friend "John," you don't type his 10-digit phone number; you tap his name in your contacts, and your phone dials the underlying number. Similarly, when you type `facebook.com` into your browser, your computer asks a DNS Server for the matching IP address to load the page.

### DNS Caching
To speed up internet browsing, your computer saves (caches) the IP addresses of recently visited websites so it doesn't have to repeatedly ask the DNS server. In a cybersecurity lab environment, if a victim's computer has the real IP cached, a spoofing attack won't work. Clear the victim's DNS cache using the Windows command:
```cmd
ipconfig /flushdns
```

---

## 2. What is DNS Spoofing?

**DNS Spoofing** (also known as **DNS Cache Poisoning**) is a cyberattack in which an attacker alters DNS records to redirect online traffic to a fraudulent website that resembles its intended destination.

* **The Mechanics:** Before DNS spoofing can happen, the attacker must already be in a **Man-in-the-Middle (MITM)** position (usually via ARP Poisoning). When the victim's computer asks the network, *"What is the IP address for facebook.com?"*, the attacker intercepts the question and replies with a fake IP address (typically the attacker's own IP).

### Real-Life Analogy: The Fake Detour
Imagine you are driving to a bank, but an attacker has placed fake detour signs on the road. You follow the signs and arrive at a fake building that looks exactly like the bank. You walk inside, hand the teller your account details, and they steal your money. In this attack, the victim types the correct URL, but the attacker's fake DNS response routes them to a phishing page.

---

## 3. Introduction to Bettercap

While previous labs used Ettercap (which has a graphical user interface), this lab utilizes **Bettercap**—a powerful, flexible, and modern CLI (Command Line Interface) framework designed specifically for executing Man-in-the-Middle attacks, network reconnaissance, and credential sniffing.

Bettercap operates using **modules**, where each module handles a specific part of the attack (such as finding devices on the network, spoofing ARP, or spoofing DNS).

### Bettercap Tutorial: The Basics
* **Starting the Tool:** Launch it in your Kali terminal (replace `eth0` with your active network adapter):
  ```bash
  sudo bettercap -iface eth0
  ```
* **The Help Menu:** Type `help` to see a list of all available modules and whether they are currently "running" or "not running." To see specific parameters for a module, type `help [module_name]` (e.g., `help net.probe`).
* **Passive vs. Active Recon:**
  * `net.recon on` passively listens to network traffic to find devices quietly.
  * `net.probe on` actively sends out UDP broadcast packets to force devices to reveal themselves.

---

## 4. Step-by-Step Lab Execution

Below is the exact workflow executed in the Kali Linux terminal to redirect a victim's web traffic:

| Bettercap Command | Explanation & Action |
| :--- | :--- |
| `net.probe on` | Activates the network discovery module. Bettercap actively sends out packets to find every device (smartphones, laptops, routers) currently connected to the local Wi-Fi. |
| `net.show` | Displays a table of all discovered devices, revealing their IP addresses and MAC addresses. Used to identify the victim's IP. |
| `set arp.spoof.targets [IP]` | Configures the ARP spoofing module by defining the victim's IP address (e.g., `192.168.1.15`). Ensures the attack is targeted rather than breaking the entire network. |
| `arp.spoof on` | **Crucial Step:** Activates ARP Spoofing. You must be the Man-in-the-Middle before you can spoof DNS. Secretly forces the victim's traffic to flow through the attacker's Kali machine. |
| `net.sniff on` | Starts the packet sniffer. If the victim logs into an unencrypted service (like an FTP server), Bettercap instantly captures and displays the plaintext username and password in the terminal. |
| `set dns.spoof.domains [Domain]` | Defines the exact website the attacker wants to hijack (e.g., `set dns.spoof.domains facebook.com`). Using a wildcard like `*.facebook.com` covers all subdomains. |
| `set dns.spoof.address [IP]` | Defines the fraudulent destination. The attacker enters their own Kali Linux IP address here so the victim is redirected to the attacker's machine. |
| `dns.spoof on` | Activates the DNS spoofing module. Bettercap actively listens for the victim to request the targeted domain and injects the fake IP address automatically. |

---

## 5. Verifying the Attack (Victim Side)

To confirm the attack was successful, perform these steps on the victim's Windows machine:

1. Open the Command Prompt (`cmd`).
2. Clear any cached legitimate IP for the target site:
   ```cmd
   ipconfig /flushdns
   ```
3. Ping the targeted domain:
   ```cmd
   ping facebook.com
   ```

* **The Result:** Instead of returning a public Facebook server IP, the terminal shows replies coming directly from the attacker's Kali Linux IP address. If the attacker hosts a fake login page on their local Apache web server, the victim's browser will display it seamlessly, allowing the attacker to harvest credentials.
