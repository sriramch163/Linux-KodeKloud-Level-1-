# Restrict Cron Access

## ✅ 🎯 🎯 🎯 Objective of the Task

On App Server 2, configure cron access such that:

| User  | Crontab Access |
|-------|----------------|
| james | ✔ Allowed to create/edit cron jobs |
| rod   | ❌ Denied access to cron jobs |

## Directory Structure
```
Restrict Cron Access/
├── Command/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves creating /etc/cron.allow file to grant cron access to user james and /etc/cron.deny file to restrict cron access for user rod, controlling crontab permissions on the server.