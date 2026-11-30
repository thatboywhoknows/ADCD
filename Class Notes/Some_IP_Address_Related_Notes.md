## The Ping Command and ICMP

When you want to know if another computer or server is online, you use the `ping` command.

* **How it works:** Your computer sends a small packet of data to a target system and waits for a response to see if it is reachable.
* **The Protocol:** Ping runs using **ICMP**, which stands for **Internet Control Message Protocol**.
* **ICMP's Job:** This protocol is specifically used to check for errors in the connection between a source and a target.

---

## IP Address (Internet Protocol Address)

An IP address is used to identify a specific system on a network or the internet, distinguishing it from another.

* **Public IP Address:** This address is visible to the whole internet. Think of this as the exterior street address of your house.
* **Private IP Address:** This address is used inside your home or school networks. Think of this as the internal room numbers that only matter inside the house.

---

## MAC Address (Media Access Control)

While an IP address tells the network where you are, the MAC address is tied to the actual hardware. An IP address is logical and can change, but a MAC address is physical and permanently tied to your device's network card.

---

## Time to Live (TTL)

TTL essentially dictates the lifespan of a data packet while it travels across a network. Once a packet exceeds this allotted lifespan, it automatically self-destructs. This prevents lost data from indefinitely clogging up the internet.

---

## IPv4 and IPv6

* **IPv4:** An IPv4 address is made up of 4 sections, with each section containing 8 bits. This totals **32 bits**.
* **IPv6:** IPv6 is much larger, using 8 sections of 16 bits each, totaling **128 bits**. IPv6 is written using hexadecimal numbers.

**Checking Network Info on Windows:**
* Run `ipconfig` in the command prompt.
* Or navigate to: `Control Panel` → `Network and Internet` → Right-click your connection → `Properties` → `Networking`.

**Conversion Topics:**
* Decimal to Binary
* Binary to Decimal

---

## The 5 Classes of IPv4

| Class | IP Range | Notes |
| :--- | :--- | :--- |
| **Class A** | `1.0.0.0` to `126.255.255.255` | — |
| **Class B** | `128.0.0.0` to `191.255.255.255` | — |
| **Class C** | `192.0.0.0` to `223.255.255.255` | — |
| **Class D** | `224.0.0.0` to `239.255.255.255` | Multicasting |
| **Class E** | `240.0.0.0` to `254.255.255.255` | Experimental |

* **The Loopback Address:** `127`

---

## Unicast, Multicasting, and Broadcasting

* **Unicast (Unique Cast):** Sending data from one point to one specific target.
* **Multicasting:** Sending data to a specific, subscribed group of users.
* **Broadcasting:** Shouting a message out to absolutely everyone on the network at once (e.g., disaster management messages).

---

## Where Do IP Addresses Come From?

By using **DHCP (Dynamic Host Configuration Protocol)**.
