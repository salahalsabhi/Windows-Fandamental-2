0# Windows-Fandamental-2 Cybersecurity-learning-journey

TryHackMe-Writeups

I just completed Windows Fundamentals 2 room on TryHackMe! In part 2 of the Windows Fundamentals module, discover more about System Configuration, UAC Settings, Resource Monitoring, the Windows Registry and more..



## 📌Overview
This room builds on the basics of Windows and inferments immerial system tools, configurations, and networking utilities.

---

## 🧠Topics Covered
- System Configuration (msconfig)
- Services and Processes
- Windows Registry
- Networking Tools
- Advanced Windows Utilities

---

## ⚙️System Configuration (msconfig)

The System Configuration tool is used to manage:
- Startup programs
- Boot options
- Services

### Key Tabs:
- General: Normal / Diagnostic / Selective startup
- Boot: Safe mode options
- Services: Enable/Disable services
- Startup: Redirects to Task Manager

📌Useful for troubleshooting slow systems or malware persistence.

---

# 🔄# Services and Processes

### Services
Background processes that run without user interaction.

Examples:
- Windows Update
- Print Spooler

You can services manage user:

————————————————————————————————————————

Services.msc
### Processes
Programs currently running on the system.

Check them used:

Task Manager
📌Important for detecting suspicious activity.

---

## 🌐Networking Tools

### ipconfig
Displays IP configuration.

ipconfig
###ipconfig /all
Shows detailed network information:
- IP Address
- MAC Address
- DNS Servers

ipconfig /all
### ipconfig/release
Releases current IP

ipconfig /release
### ipconfig /renew
Requests a new IP

ipconfig /renew
📌Very important for troubleshooting network issues.

---

🧰##Secorder Utilities

###msinfo32
Displays detailed system information:

msinfo32
---

### dxdiag
DirectX Diagnostic Tool:

dxdiag
---

####regedit
Opens Windows Registry Editor:

regedit
📌Registry critical systems configurations.

---

🗂️##Windows Registry

The registry is a database that stores:
- System settings
- User preferences
- Application configurations

### Structure:
- HKEY_LOCAL_MACHINE
- HKEY_CURRENT_USER

⚠️Important:
Editing incorrect registry can break the system.

---

# # 🔍Searching in Windows

You can use:
- Start Menu Search
- File search Explorer

Useful for:
- Finding programs
- Locating configuration files

---

# What 🧠I Learned

- How to manage and services using msconfig
- How to analyze processs detect and suspicious behavior
- How to use networking tools like ipconfig
- Understanding the importance of Windows Registry
- Using system utilities for diagnostics

---

# # 🚀Key Takeaways

- Windows has built-in tools for troubleshooting
Networking commands are essential for cybersecurity
- Services and processes can reveal malicious activity
- Registry is a critical component for system control

---

## ⚠️Disclaimer
This write-up is for educational purposes and only does not include direct answers or flags from the TryHackMe platform.

0
