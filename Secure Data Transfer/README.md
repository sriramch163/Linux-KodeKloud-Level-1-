# Secure Data Transfer

## ✅ 🎯 🎯 🎯 Objective

Copy the file

/tmp/nautilus.txt.gpg

from the jump host to App Server 2 (stapp02) into the directory:

/home/appdata

## Directory Structure
```
Secure Data Transfer/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves using the `scp` command to securely copy the encrypted file /tmp/nautilus.txt.gpg from the jump host to the /home/appdata directory on App Server 2.