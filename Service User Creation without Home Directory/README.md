# Service User Creation without Home Directory

## 🎯 Task Summary
Create a user named siva on App Server 1 WITHOUT a home directory.

## Directory Structure
```
Service User Creation without Home Directory/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves creating user siva using the `useradd` command with the `-M` flag to prevent the creation of a home directory, suitable for service accounts that don't require user directories.