# File Permission Correction

## ✅ 🎯 Objective of the Task

On Nautilus App Server 2 (stapp02), modify access to the file /etc/hosts as follows:

- File owner user and group must be set to root
- Others should have read-only permission
- User rose must have no permissions
- User garrett must have read-only permission

These changes must be done using ACL (Access Control Lists).

## Directory Structure
```
File Permission Correction/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves using `chown` to set root ownership, `chmod` for basic permissions, and `setfacl` commands to configure Access Control Lists for specific user permissions on the /etc/hosts file.