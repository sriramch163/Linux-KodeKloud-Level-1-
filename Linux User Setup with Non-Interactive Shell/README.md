# Linux User Setup with Non-Interactive Shell

## 🎯 Task Objective
Create a user mark on App Server 2, and assign a non-interactive shell (no login capability).

## Directory Structure
```
Linux User Setup with Non-Interactive Shell/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves creating user mark with the `/sbin/nologin` shell to prevent interactive login while maintaining system functionality using the `useradd` command with the `-s` flag.