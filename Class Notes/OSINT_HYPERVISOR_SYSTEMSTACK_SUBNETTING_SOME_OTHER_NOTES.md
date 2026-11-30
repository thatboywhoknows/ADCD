## OSINT (Open Source Intelligence)

The practice of gathering information from publicly available sources. An example of OSINT application is the investigation of the Cameroon atrocity by BBC News.

* **OSINT Framework:** A resource used for organizing and accessing these public intelligence tools.

---

## Three Layers of the Web

* **Surface Web:** The publicly accessible internet indexed by standard search engines.
* **Deep Web:** Sections of the internet hidden behind logins, paywalls, or authentication.
* **Dark Web:** Intentionally hidden networks that require specific software to access.

---

## Subnetting and CIDR Notation

* **CIDR Notation:** Represents a subnet mask by counting the number of active "1" bits. For example, a `/16` corresponds to `255.255.0.0`, while a `/17` corresponds to `255.255.128.0`.
* **Subnet Range Example:** For the network `192.168.10.0/25`, the address space is divided into two subnets:
  * **Subnet 1:** `192.168.10.0` to `192.168.10.127`
  * **Subnet 2:** `192.168.10.128` to `192.168.10.255`

---

## Routing Protocols

Routes dictate how data travels and can be either **Static** (manually configured) or **Dynamic** (automatically updated).

### Dynamic Routing Protocols
* **OSPF:** Open Shortest Path First
* **IGRP:** Interior Gateway Routing Protocol
* **EIGRP:** Enhanced Interior Gateway Routing Protocol
* **BGP:** Border Gateway Protocol
* **RIP:** Routing Information Protocol

---

## General OS vs. Security OS

* **General OS:** Operating systems like Windows 11 are designed for everyday, general-purpose tasks like web browsing and media consumption.
* **Security OS:** Kali Linux is a dedicated security OS built specifically for penetration testing, vulnerability assessment, and offensive security tasks.

---

## Closed Source vs. Open Source

* **Closed Source:** Windows is a closed-source operating system owned by Microsoft. The underlying source code is locked and cannot be viewed or modified by the public.
* **Open Source:** Linux, originally created by Linus Torvalds, is open-source. This means the core code (the kernel) is freely available for anyone to view, modify, and distribute.

---

## Linux Tools: `apt` and `man`

* **`apt` (Advanced Package Tool):** This is the package manager used in Kali Linux. It is the command-line interface used to safely download, install, update, and remove software packages from the system.
* **`man` (Manual Page):** This command opens the instruction manual for other commands. If you type `man apt` into the terminal, the system will open a detailed manual page explaining exactly how the `apt` tool works and all the available options you can use with it.

---

## The Standard System Stack

* **Hardware:** The physical, tangible components of the computer (CPU, RAM, hard drive).
* **Firmware:** The low-level software permanently programmed into the hardware (like the BIOS) that helps it start up.
* **Kernel:** The core engine of the operating system that translates software requests into instructions the hardware can understand.
* **OS (Operating System):** The user-facing software layer that you actually interact with.

---

## Why Use Virtualization?

If you try to install multiple operating systems directly onto a single hard drive without virtualization, they can conflict with each other, overwrite boot records, or crash. Virtualization solves this by using a **Hypervisor** to safely divide the physical computer's resources so multiple OSs can run at the exact same time without interfering with one another.

---

## Hypervisor Types and Architecture

* **Type 2 Hypervisor (Hosted):** This is a software application installed on top of an already running operating system.
  * **Architecture:** `Hardware` → `Firmware` → `Kernel` → `Host OS` → `Type 2 Hypervisor (like VirtualBox)` → `Guest OS`
* **Type 1 Hypervisor (Bare Metal):** This hypervisor is installed directly onto the raw hardware (bare metal), completely eliminating the need for a bulky host operating system. It is much faster and is used in professional enterprise servers.

---

## Boot Loaders and Desktop Environments

* **Kali Boot Loader (GRUB):** GRUB stands for **GRand Unified Bootloader**. It is the very first software program that runs when a computer starts, taking over immediately after the hardware's firmware (BIOS/UEFI) finishes its initial checks.
* **GNOME:** **GNU Network Object Model Environment** is a popular "Desktop Environment" for Linux operating systems.
