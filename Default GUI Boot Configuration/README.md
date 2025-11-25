# Default GUI Boot Configuration

## ✅ 🎯 Objective of the Task

Update the default system runlevel (target) on all 3 App Servers in the Stratos Datacenter (stapp01, stapp02, stapp03) so that the systems boot into GUI mode (graphical target) by default — without rebooting.

- GUI mode = graphical.target
- Current default mode = most likely multi-user.target

We must change only the default target, and do not reboot.

## Directory Structure
```
Default GUI Boot Configuration/
├── Commands/
│   ├── banner@stapp03/
│   │   ├── cmd - 1.3.png
│   │   └── cmds.txt
│   ├── steve@stapp02/
│   │   ├── cmd - 1.2.png
│   │   └── cmds.txt
│   └── tom@stapp01/
│       ├── cmd - 1.1.png
│       └── cmds.txt
├── Task/
│   ├── Reference.png
│   └── Task.png
└── README.md
```

## Implementation
The solution involves using the `systemctl set-default graphical.target` command on all three App Servers to change the default boot target from multi-user.target to graphical.target without requiring a system reboot.