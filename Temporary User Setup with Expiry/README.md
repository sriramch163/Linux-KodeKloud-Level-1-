# Temporary User Setup with Expiry

## ✅ Objective of the Task

To temporarily grant access to a developer named jim for the Nautilus project, you must:

- Create a new user named jim (all lowercase)
- On App Server 2 in the Stratos Datacenter
- Set an expiry date for the account: 2024-04-15
- Ensure the user is created following standard Linux user-management protocol

This ensures temporary access and automatic expiration.

## Directory Structure
```
Temporary User Setup with Expiry/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves creating user jim with an expiry date using the `useradd` command with the `-e` flag to set account expiration, ensuring automatic access termination on the specified date.