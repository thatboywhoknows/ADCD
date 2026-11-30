## Hypervisors

A hypervisor is the software that creates and manages Virtual Machines (VMs).

---

## Basic Linux Commands and Shortcuts

* **`sudo apt update`:** Used to update the system packages.
* **`clear`:** Used for clearing the terminal screen.
* **`cat`:** Command used for running or viewing the contents of a particular file.
* **Text Editor Navigation:** When using command-line text editors, use `Ctrl + O` to name and save the file, press `Enter`, and use `Ctrl + X` to exit.
* **Terminal Copy/Paste:** Use `Ctrl + Shift + C` to copy and `Ctrl + Shift + V` to paste.
* **`ls -l`:** Provides a detailed view (long list) of files and folders. This view helps identify if an item is a directory or just a file.
* **Creating Hidden Files:** To hide a file on Linux, place a dot (`.`) in front of the file name when saving it.
* **`ls -la`:** Combines both commands to get a detailed list of both normal and hidden files.
* **`ls -a`:** Used specifically for showing all hidden files and folders.

---

## rwx (Read, Write, Execution)

Linux divides file access into three specific categories: **Owner**, **Group**, and **Others**.

* **`r` (Read):** Value of `4`
* **`w` (Write):** Value of `2`
* **`x` (Execution):** Value of `1`

* **`chmod`:** Stands for "change mode."
  * **Example:** `chmod 764 file1` = `rwxrw-r--`

---

## Linux Directory Structure

| Directory | Description |
| :--- | :--- |
| **`/bin`** | Contains system binary files. |
| **`/sbin`** | Contains system binaries. |
| **`/lib`** | System library files. |
| **`/etc`** | Contains system configuration files. |
| **`/home`** | Personal folder for normal users. |
| **`/tmp`** | Stores temporary files. |
| **`/opt`** | Stores optional or add-on files. |
| **`/boot`** | Contains the configuration files needed to boot the Linux operating system. |
| **`/proc`** | Contains running system information. |

---

## User Privileges and Remote Access

* **`sudo su`:** Stands for "switch user"; it allows you to become a privileged user (`root`).
* **Passwords:** System passwords are saved in the `shadow` file. To view passwords and their status, you can use the command `sudo nano shadow`, but you must ensure you are inside the `/etc` directory before typing this command.
