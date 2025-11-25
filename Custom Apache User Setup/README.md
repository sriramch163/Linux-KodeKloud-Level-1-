# Custom Apache User Setup

## Objective
Create a custom Apache user named ravi on App Server 2 with a unique UID of 1338 and set its home directory to /var/www/ravi to meet the security team's custom user requirements.

## Directory Structure
```
Custom Apache User Setup/
├── README.md
└── cmd.txt
```

## Implementation
The solution involves creating a custom user with specific requirements using the `useradd` command with appropriate flags to set the UID and home directory as specified by the security team.