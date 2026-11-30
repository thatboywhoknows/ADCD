## Wifite (Wi-Fi Hacking Tool)

Wifite is an automated cybersecurity tool used to audit and attack wireless networks.

* **How Wifite operates:** The tool targets a specific Wi-Fi network name (SSID). It then sends various types of data packets directly at the router and carefully analyzes the responses it gets back. By studying these responses, the tool attempts to calculate and crack the Wi-Fi password.

---

## Types of Encryption

1. **Symmetric Key Encryption:** Uses one single shared key to both lock (encrypt) and unlock (decrypt) the data.
2. **Asymmetric Key Encryption:** Uses a pair of keys: a **Public Key** to lock the data, and a **Private Key** to unlock it.

---

## Wi-Fi Security Protocols

* **WEP (Wired Equivalent Privacy):** Created in 1997, this was the first Wi-Fi security protocol. It is incredibly weak because it uses the exact same static key (password) for every single packet of data sent. An attacker using tools like Kali Linux can capture packets and easily calculate a WEP password in minutes.
* **WPA (Wi-Fi Protected Access):** Released in 2003 as an emergency fix for WEP. It introduced **TKIP (Temporal Key Integrity Protocol)**, which automatically creates a brand new, unique key for every single packet of data. However, it still relied on a weak underlying encryption engine to support older routers, eventually allowing hackers to bypass it.
* **WPA2 (The Current Standard):** Released in 2004, this protocol runs on almost every home router today. It uses **AES (Advanced Encryption Standard)**, a highly secure mathematical lock. Its main vulnerability is the "4-Way Handshake" used when a device connects. Hackers can capture this handshake from the air and use a massive dictionary text file to guess the password offline.
* **WPA3 (The Modern Fortress):** Released in 2018, this is the newest and strongest Wi-Fi protocol. It replaces the vulnerable handshake with **SAE (Simultaneous Authentication of Equals)**. This completely blocks offline brute-force attacks by forcing the attacker to guess the password directly to the router, one guess at a time. If they guess wrong a few times, the router permanently blocks them.

---

## The Flipper Zero

This is a pocket-sized, portable multi-tool used by cybersecurity penetration testers to interact with physical hardware, wireless signals, and access control systems.

* **Signal Capturing and Replay Attacks:** The device can listen to a wireless signal floating in the air, record it into its memory, and "replay" it later to trick a system into opening or granting access.
* **Infrared (IR):** It has built-in infrared blasters, allowing it to act like a universal remote control. It can easily clone the signals for household devices like televisions, air conditioners, and office projectors.
* **Sub-GHz Radio:** This frequency is used by older technology. The Flipper can intercept signals from old car key fobs, automated parking barriers, and toll gates.
* **NFC and RFID Emulation:** The device can read and save the data from physical access cards, such as hotel room keys or tap-to-enter office ID badges. It can then emulate (pretend to be) that exact card to open the door.
* **BadUSB:** When plugged directly into a computer's USB port, the Flipper Zero pretends to be a physical keyboard. It can type and execute pre-written malicious scripts at superhuman speeds before the user even realizes what is happening.
* **Hardware Expansion (GPIO):** The device features **GPIO (General-Purpose Input/Output)** pins on the top edge. This allows users to plug in external hardware modules, like stronger antennas or specialized Wi-Fi boards (such as the ESP32), to greatly expand its hacking capabilities.

### Defense Against RFID/NFC Scanning
To protect your physical office badges and credit cards from being secretly scanned by a device like the Flipper Zero in a crowd, you should use an **RFID-blocking wallet**. These wallets act as a miniature "Faraday cage," blocking the electromagnetic radio waves from reaching the chip inside your card.
