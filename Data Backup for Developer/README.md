# Data Backup for Developer

## Objective

The objective of this task is:

To create a compressed backup of developer Anita's data and move it to a safe location on the Storage Server.

More specifically:

- Archive the directory /data/anita
- Create a compressed file named anita.tar.gz containing all files inside /data/anita.
- Transfer the generated archive to the /home directory on the Storage Server

This ensures the backup is stored safely and can be accessed later if needed.

## Directory Structure
```
Data Backup for Developer/
├── Commands/
│   └── cmd.png
├── Task/
│   ├── Reference.png
│   └── Task.png
├── README.md
└── cmds.txt
```

## Implementation
The solution involves using the `tar` command with compression flags to create anita.tar.gz from the /data/anita directory and moving it to the /home directory on the Storage Server for safe storage.