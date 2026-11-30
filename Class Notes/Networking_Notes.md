## Ports

A port in computing is a point where information enters or leaves a device. Ports are classified into two types:

### Physical Ports
Physical ports are the actual, touchable slots on computer hardware where you plug in cables.
* **Examples:** USB ports, HDMI ports, etc.

### Virtual Ports
Virtual ports are invisible, software-based "doors" that an operating system uses to organize different types of internet traffic.
* **Example:** When your computer browses a website and downloads an email at the same time, web traffic enters through one virtual port, and email enters through an entirely different virtual port so the data does not mix.

---

## Virtual Ports and the Well-Known 1024

There are exactly 65,535 virtual ports available on a computer network. The first 1,024 ports are called **Well-Known Ports**. They are permanently assigned to essential, standardized internet services. This guarantees that computers worldwide always know exactly which "door" to knock on to get a specific service, much like dialing a universal emergency number reliably connects you to the police anywhere in the country.

### Famous Port Numbers

| Port | Protocol | Purpose |
| :--- | :--- | :--- |
| **80** | HTTP | The door used for standard, unencrypted web browsing. |
| **443** | HTTPS | The door used for secure, encrypted web browsing. |
| **21** | FTP | File Transfer Protocol. |
| **22** | SSH | Secure Shell, used by IT admins to securely control remote computers via text. |
| **53** | DNS | Domain Name System, translates `google.com` into computer-readable IP addresses. |

---

## HTTP and HTTPS

* **HTTP (Hypertext Transfer Protocol):** The set of rules used to transfer data across the web. When you type a web address, HTTP is the language your browser uses to ask a distant server to send back the webpage.
* **HTTPS (Hypertext Transfer Protocol Secure):** The exact same process as HTTP, but wrapped in a layer of strong encryption. This scrambles the data so that hackers cannot intercept and read your passwords or credit card numbers while they travel across the internet.

---

## HTML and XML

* **HTML (HyperText Markup Language):** The standard language used to display data on a web page. It tells the web browser how to visually format text, load images, and place buttons on the screen.
* **XML (eXtensible Markup Language):** A language designed to store and transport data. While HTML focuses on how data looks to a human, XML focuses on organizing what the data actually is, making it easy for different software systems to read and share information behind the scenes.

---

## Network and Nodes

* **Network:** A group of two or more computers or electronic devices connected together to share resources and communicate.
* **Node:** Any individual device connected to that network that can send, receive, or create information.

### Types of Nodes
* **End Devices:** The ultimate destinations where data originates or finishes its journey. They are the devices actual humans interact with (e.g., laptops, smartphones).
* **Networking Devices:** The specialized hardware nodes that direct, manage, and control the flow of data between end devices (e.g., routers, switches).

---

## Internet of Things (IoT)

The Internet of Things refers to everyday physical objects—other than traditional computers and phones—that are now equipped with sensors, chips, and software to connect to the internet (e.g., internet-controlled security cameras, smart refrigerators).

---

## RJ45 Connector

An RJ45 (Registered Jack 45) is the standardized plastic connector found on the ends of an Ethernet network cable. It looks like a slightly wider version of a classic landline telephone plug and provides a stable, wired internet connection.

---

## Interfaces: CLI, GUI, and RDP

* **CLI (Command-Line Interface):** A purely text-based way of interacting with a computer. Instead of clicking icons, a user types specific text commands into a dark screen to tell the computer what to do. Hackers and IT professionals prefer CLI because it requires less processing power and allows for incredibly fast, complex operations.
* **GUI (Graphical User Interface):** The visual way most people use computers today. It uses graphics like windows, clickable icons, menus, and a mouse pointer.
* **RDP (Remote Desktop Protocol):** A software tool created by Microsoft that allows a user to connect to another computer over a network and see its GUI. It feels exactly like sitting in front of that remote computer, allowing you to view its screen, click its icons, and open files from miles away.

---

## IANA (Internet Assigned Numbers Authority)

IANA is the global organization responsible for keeping the internet organized. They act as the internet's ultimate record-keeper. IANA manages the official global assignments of IP addresses, domain names, and the standardized virtual port numbers so that the entire global internet functions smoothly without overlapping rules or communication errors.

---

## Network Topology

Topology is simply the physical or logical shape of the network.

* **Bus:** All devices share a single main cable (the "bus").
* **Star:** All devices connect to a central hub or switch.
* **Tree:** A hierarchy that combines star and bus layouts.
* **Ring:** Devices connect in a closed loop, passing data in one direction.
* **Mesh:** Devices interconnect with multiple other devices, offering high redundancy.
* **Hybrid:** A combination of two or more different topologies.

---

## Network Scale

* **PAN (Personal Area Network):** Covers a very small area, typically for a single person (e.g., Bluetooth headphones connecting to a phone).
* **LAN (Local Area Network):** Connects devices within a single building or localized area, like a home or an office floor.
* **MAN (Metropolitan Area Network):** Spans a larger physical area like a city or a large college campus.
* **WAN (Wide Area Network):** Covers vast geographical distances, connecting smaller networks worldwide. The internet is the largest WAN.
