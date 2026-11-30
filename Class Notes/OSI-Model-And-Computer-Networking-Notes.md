# Computer Networks & The OSI Reference Model

---

## 1. The OSI Reference Model (ISO 7498)

* **OSI (Open Systems Interconnection):** An internationally standardized network architecture specified in **ISO 7498** that deals with open systems (systems open for communication with other systems).
* **Structure:** Consists of **7 layers**:
  * **Layers 5–7:** Relate to user applications.
  * **Layers 1–4:** Relate to communications technology (with the **communications subnet boundary** sitting between Layer 3 and Layer 4).

### The 7 Layers of the OSI Model

| Layer | Name | Primary Function & Responsibilities |
| :--- | :--- | :--- |
| **Layer 7** | **Application Layer** | Level at which applications access network services. Directly supports software applications for file transfers, database access, electronic mail, etc. |
| **Layer 6** | **Presentation Layer** | Handles representation of transmitted data. Translates different data representations from the Application layer into a uniform standard format and provides **data encryption** and **data compression**. |
| **Layer 5** | **Session Layer** | Allows two applications on different computers to establish, use, and end a session (e.g., file transfer, remote login). Establishes **dialog control** (who transmits, when, and for how long), **token management**, and **synchronization**. |
| **Layer 4** | **Transport Layer** | Manages transmission packets. Repackages long messages into smaller packets, reassembles packets in the correct order at the destination, and handles **error recognition and recovery** (acknowledging delivery and resending missing packets). |
| **Layer 3** | **Network Layer** | Manages addressing and routing within the subnet. Translates logical addresses/names into physical addresses, determines source-to-destination routes, and controls packet congestion. Routing can use **static tables**, be **determined at session start**, or be **determined individually per packet** based on network load. |
| **Layer 2** | **Data Link Layer** | Packages raw bits from the Physical layer into structured **frames**. Provides reliable frame transmission by waiting for receiver acknowledgments and retransmitting unacknowledged frames. |
| **Layer 1** | **Physical Layer** | Transmits raw bits over a physical medium. Defines cable-to-adapter attachment, voltage levels/duration for `0` and `1`, simplex vs. duplex channels, and connector pin counts/functions. |

### Internet Protocols (TCP/IP) vs. OSI Model

| OSI Model Layer | Internet Protocol Equivalent |
| :--- | :--- |
| Application | **Application** |
| Presentation | *(Merged into Application)* |
| Session | *(Merged into Application)* |
| Transport | **TCP** |
| Network | **IP** |
| Data Link | **Network Interface** |
| Physical | **Hardware** |

* **Key Differences:** Explicit Presentation and Session layers are missing in Internet Protocols, and the Data Link and Network layers are redesigned.

---

## 2. Services, Protocols & Layering Principles

* **Layer Interaction:** Each layer provides services to the layer above it and consumes services provided by the layer below it.
* **Entities & Peer Entities:** Active elements within a layer are called **entities**. Entities in the same layer on different machines are called **peer entities**.
* **Data Units & Access Points:**
  * **SAP (Service Access Point):** The interface where an $(N+1)$ Entity (*Service User*) accesses services from an $(N)$ Entity (*Service Provider*).
  * **SDU (Service Data Unit):** Data passed across the SAP between adjacent layers.
  * **PDU (Protocol Data Unit):** Data exchanged between peer entities using the Layer $N$ protocol.

### Connections, Quality of Service & Reliability
* **Connection-Oriented Service:** Works like a telephone system (establishes a dedicated connection first).
* **Connectionless Service:** Works like a postal system (each packet is routed independently).
* **Quality of Service (QoS):** Each service is either **reliable** or **unreliable**:
  * **Reliable Services:** Never lose or corrupt data, but cost more (e.g., **file transfer**).
  * **Unreliable Services:** Faster and lower overhead, tolerating minor loss (e.g., **voice traffic**). Not all applications require connections.

### Service vs. Protocol Decoupling
* **Service:** A set of primitives provided by one layer to the layer above. Defines **what** a layer can do (not *how* it does it).
* **Protocol:** A set of rules governing data communication between peer entities (the format and meaning of frames/packets). Keeping services and protocols decoupled is a core design principle.

---

## 3. Computer Networking Fundamentals

* **Computer Network:** A collection of computing devices connected via physical wires/cables or wireless signals (radio waves, infrared) to communicate and share resources.
* **Node / Host:** Generic term referring to any device connected to a network.
* **Data Transfer Rate:** The speed at which data moves from one place on a network to another (a critical performance factor).

### Client/Server Model
* **Client/Server Interaction:** A **Client** sends a **Request** to a **Server**, which processes it and returns a **Response**.
* **File Server:** A computer that stores and manages files for multiple users on a network.
* **Web Server:** A computer dedicated to responding to browser client requests for web pages.

---

## 4. Network Types & Topologies

### Local-Area Network (LAN)
A network that connects a relatively small number of machines within a close geographical area. Common LAN topologies include:
* **Ring Topology:** Connects all nodes in a closed loop where messages travel in one direction.
* **Star Topology:** Centers around a single central node through which all other nodes connect and send messages.
* **Bus Topology:** Connects all nodes to a single communication line carrying messages in both directions.
* **Ethernet:** A bus technology that has become the industry standard for LANs.

### Wide-Area Network (WAN) & Metropolitan-Area Network (MAN)
* **MAN (Metropolitan-Area Network):** Communication infrastructures developed in and around large cities.
* **WAN (Wide-Area Network):** Connects two or more LANs over a large geographic distance.
  * **Gateway & Internetworking:** One node on a LAN often acts as a **gateway** to manage communication between that LAN and external networks (a process called **internetworking**).
* **Who Owns the Internet?** No single person or company owns or controls the Internet. It is the ultimate global WAN made up of many smaller networks owned and managed by individuals and organizations.

---

## 5. Internet Connections & Packet Switching

### Infrastructure & Home Connections
* **Internet Backbone:** High-speed networks that carry core Internet traffic (provided by major carriers such as AT&T, GTE, and IBM).
* **Internet Service Provider (ISP):** A company that provides individuals or organizations with access to the Internet.
* **Phone Modem:** Converts digital computer data into analog audio signals for transfer over a telephone line, and back into digital data at the destination.
* **DSL (Digital Subscriber Line):** Uses standard copper phone lines to transfer digital data to and from the phone company's central office.
* **Cable Modem:** Uses the same coaxial line as cable TV signals to transfer data back and forth.
* **Broadband:** Any connection with transfer speeds faster than **128 bits per second** (includes DSL and cable modems). Download speeds may differ from upload speeds.

### Packet Switching
* To transfer data efficiently over shared lines, messages are divided into fixed-sized, numbered **packets**.
* **Routers** direct each packet across the Internet along the most expedient route.
* At the destination, packets are reordered and reassembled into the original message.

---

## 6. Open Systems, TCP/IP & Network Protocols

* **Proprietary System:** Uses private technologies controlled by a single commercial vendor, preventing cross-vendor communication.
* **Interoperability:** The ability of software and hardware on multiple machines from different vendors to communicate.
* **Open Systems:** Systems built on a common network architecture and standardized protocol suite (such as the ISO OSI Reference Model).

### Protocol Stack (TCP/IP)
Network protocols are layered into a **protocol stack** where higher protocols rely on underlying ones:
* **TCP (Transmission Control Protocol):** Breaks messages into packets, passes them to IP for delivery, and reorders/reassembles them at the destination. **Highly reliable**, at the cost of lower speed.
* **UDP (User Datagram Protocol):** An alternative to TCP that is **less reliable**, but **generally faster**.
* **IP (Internet Protocol):** Routes packets through interconnected networks to their final destination.

### High-Level Protocols & MIME Types
* **High-Level Protocols:** Build on top of TCP/IP, including **SMTP** (Simple Mail Transfer Protocol), **FTP** (File Transfer Protocol), **Telnet**, and **HTTP** (HyperText Transfer Protocol).
* **MIME Types (Multipurpose Internet Mail Extension):** Identifies a file's data format so an application program knows how to process it.

### Common Protocol Ports

| Protocol | Port |
| :--- | :--- |
| Echo | **7** |
| File Transfer Protocol (FTP) | **21** |
| Telnet | **23** |
| Simple Mail Transfer Protocol (SMTP) | **25** |
| Domain Name Service (DNS) | **53** |
| Gopher | **70** |
| Finger | **79** |
| HyperText Transfer Protocol (HTTP) | **80** |
| Post Office Protocol (POP3) | **110** |
| Network News Transfer Protocol (NNTP) | **119** |
| Internet Relay Chat (IRC) | **6667** |

---

## 7. Firewalls

* **Firewall:** A machine and its software acting as a special security gateway protecting a LAN from unauthorized access.
* **Functions:** Filters incoming network traffic, verifies message validity, blocks unauthorized packets, and enforces an organization's access control policy.

---

## 8. Network Addresses & Domain Name System (DNS)

### Hostnames & IP Addressing
* **Hostname:** A unique name identifying a specific computer on the Internet (e.g., `matisse.csc.villanova.edu`), consisting of the computer name followed by the domain name.
* **IP Address Structure:** Stored in **4 bytes (32 bits)** and split into a **network address** (identifies the specific network) and a **host number** (identifies the specific machine on that network).
  * **Example:** `148.78.250.12` = `10010100.01001110.11111010.00001100`

### Domain Name System (DNS)
* **DNS:** A distributed database that translates human-readable hostnames into numeric IP addresses. If a local DNS server cannot resolve a hostname, it queries another DNS server.
* **Top-Level Domain (TLD):** The final section of a domain name indicating its category or country.

| General Purpose TLDs | Description | New TLDs | Description | Country Code TLDs | Country |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `.com` | U.S. Commercial | `.biz` | Business | `.au` | Australia |
| `.net` | Network | `.info` | Information | `.br` | Brazil |
| `.org` | Nonprofit Organization | `.pro` | Professional | `.ca` | Canada |
| `.edu` | U.S. Educational | `.museum` | Museums | `.gr` | Greece |
| `.int` | International | `.aero` | Aerospace Industry | `.in` | India |
| `.mil` | U.S. Military | `.coop` | Cooperative | `.ru` | Russian Federation |
| `.gov` | U.S. Government | | | `.uk` | United Kingdom |
