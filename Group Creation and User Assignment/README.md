# Group Creation and User Assignment

## Objective
Create a group named nautilus_noc on all App servers (stapp01, stapp02, stapp03) and ensure that the user stark is a member of this group on each server. If the user does not exist on any server, create the user and then add them to the nautilus_noc group.

## Directory Structure
```
Group Creation and User Assignment/
├── Commands/
│   ├── cmd - 1.1.png
│   ├── cmd - 1.2.png
│   └── cmd - 1.3.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
├── banner-cmds.txt
├── steve-cmds.txt
└── tom-cmds.txt
```

## Implementation
The solution involves creating the nautilus_noc group on each server and ensuring user stark exists and is added to the group using `groupadd`, `useradd`, and `usermod` commands across all three App servers.