# String Replacement

## ✅ 🎯 🎯 Objective

On the backup server (stbkp01), update the XML file located at:

/root/nautilus.xml

Replace every occurrence of the word:

String

with:

Architecture

## Directory Structure
```
String Replacement/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves using the `sed` command with global replacement flag to find and replace all occurrences of "String" with "Architecture" in the /root/nautilus.xml file on the backup server.