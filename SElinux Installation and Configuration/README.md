# SElinux Installation and Configuration

## ✅ 🎯 Objective of the Task

On App Server 3 (stapp03) in the Stratos Datacenter:

- Install required SELinux packages
- Permanently disable SELinux (it will be enabled later)
- Do NOT reboot the server now — a reboot will happen later automatically
- The final SELinux status after reboot should be disabled

## Directory Structure
```
SElinux Installation and Configuration/
├── Commands/
│   ├── cmd - 1.1.png
│   ├── cmd - 1.2.png
│   └── cmd - 1.3.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves installing SELinux packages using `yum`, modifying the /etc/selinux/config file to set SELINUX=disabled for permanent configuration, and verifying the changes without rebooting the server.