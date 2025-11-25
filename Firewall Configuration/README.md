# Firewall Configuration

## ✅ 🎯 🎯 🎯 Objective of the Task

On the Nautilus backup server (stbkp01):

- Allow incoming connections on TCP port 6300 through firewalld
- Ensure the traffic is allowed in the public firewall zone
- No reboot is needed.

## Directory Structure
```
Firewall Configuration/
├── Commands/
│   ├── cmd - 1.1.png
│   └── cmd - 1.2.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves using `firewall-cmd` commands to permanently add TCP port 6300 to the public zone, reload the firewall configuration, and verify the port is allowed without requiring a system reboot.