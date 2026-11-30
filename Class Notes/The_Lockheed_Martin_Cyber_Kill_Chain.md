## The Lockheed Martin Cyber Kill Chain

### 1. Recon / Information Gathering
Before attacking, the hacker learns about the target.
* **Passive Information Gathering:** The attacker collects data without ever touching the target's actual system. They use public sources like a company's website, social media, and news articles.
* **Active Information Gathering:** The attacker directly interacts with the target.

### 2. Weaponization
This is the "tool-creating step." The attacker uses the intel from Phase 1 to build a custom malicious weapon, like a PDF infected with a virus specifically designed for the target's operating system.
* **Prevention Strategy:** Organizations must use periodic VAPT (Vulnerability Assessment and Penetration Testing) and apply software patches. If your systems are patched and tested, the attacker's newly created weapon won't have a vulnerability to exploit.

### 3. Delivery
The attacker launches the weapon at the target. This could be sending an infected email or dropping a malicious USB drive in the company parking lot.
* **Prevention Strategy:** Use an antivirus to catch and prevent the delivery of these known malicious files.

### 4. Exploitation
Once the weapon is delivered, it triggers and takes advantage of a vulnerability to execute malicious code. To stop this, defenders use tools that monitor the system's source code and activity using two specific detection methods:
* **Signature-based Detection:** The system looks for known, specific patterns (like a digital fingerprint) of already-identified malware.
* **Behavioral / Anomaly-based Detection:** The system looks for unusual activity, such as a calculator app suddenly trying to connect to the internet.

### 5. Installation
The attacker installs malware or a backdoor to ensure they can stay in the system permanently, even if the computer restarts.
* **APTs (Advanced Persistent Threats):** These are incredibly sophisticated attacks orchestrated by enterprise-level threat actors, nation-state networks, or state-sponsored hacker groups.

### 6. Command and Control (C2)
The installed malware reaches out to the internet to open a secret communication channel back to the attacker's server. This gives the attacker direct remote access to control the infected machine from anywhere in the world.

### 7. Actions on Objectives
The attacker finally executes their main goal. This could be stealing a sensitive database, holding files for ransom, or destroying the system entirely.
