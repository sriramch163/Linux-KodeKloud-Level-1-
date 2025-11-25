# Secure Root SSH Access

## 🎯 Objective of the Task

To disable direct SSH root login on all application servers in the Stratos Datacenter.

## Directory Structure
```
Secure Root SSH Access/
├── Commands/
│   ├── banner@stapp03/
│   │   ├── cmd - 1.1.png
│   │   ├── cmd - 1.2.png
│   │   └── cmds.txt
│   ├── steve@stapp02/
│   │   ├── cmd - 1.1.png
│   │   ├── cmd - 1.2.png
│   │   └── cmds.txt
│   └── tom@stapp01/
│       ├── cmd - 1.1.png
│       ├── cmd - 1.2.png
│       └── cmds.txt
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves modifying the SSH configuration file `/etc/ssh/sshd_config` on all application servers to set `PermitRootLogin no` and restarting the SSH service to apply the security changes across the datacenter.