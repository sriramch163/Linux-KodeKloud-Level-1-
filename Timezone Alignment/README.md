# Timezone Alignment

## ✅ 🎯 🎯 Objective of the Task

Update the timezone on all Nautilus Application Servers (stapp01, stapp02, stapp03) in the Stratos Datacenter so that they match the datacenter's timezone:

Africa/Addis_Ababa

No reboot is required after changing the timezone.

## Directory Structure
```
Timezone Alignment/
├── Commands/
│   ├── banner@stapp03/
│   │   ├── cmd.png
│   │   └── cmds.txt
│   ├── steve@staapp02/
│   │   ├── cmd.png
│   │   └── cmds.txt
│   └── tony@stapp01/
│       ├── cmd.png
│       └── cmds.txt
├── Task/
│   ├── Reference.png
│   └── Task.png
└── README.md
```

## Implementation
The solution involves using the `timedatectl set-timezone Africa/Addis_Ababa` command on all three Application Servers to synchronize their timezone with the datacenter's timezone without requiring a system reboot.