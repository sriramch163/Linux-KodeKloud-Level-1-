# Process Limit Adjustment

## ✅ 🎯 🎯 Objective of the Task

On the Storage server (ststor01) in the Stratos Datacenter, set maximum process limits for the user nfsuser as follows:

| Limit Type | Required Value |
|------------|----------------|
| Soft limit | 1024          |
| Hard limit | 2027          |

## Directory Structure
```
Process Limit Adjustment/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves modifying the /etc/security/limits.conf file to set soft and hard process limits (nproc) for the nfsuser, controlling the maximum number of processes the user can create.