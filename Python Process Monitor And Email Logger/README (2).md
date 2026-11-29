# Python Process Monitor & Email Logger

## Project Name
**Python Process Monitor & Email Logger**

## Overview
A command-line Python utility to inspect running processes on a system, search for processes by name, write process details to log files, and optionally email a process log as an attachment.

The project is organized into three Python files:

- `MarvellousProcess.py` — shared functions for retrieving process information, logging, directory validation, and sending email.
- `ProcInfo.py` — lists all running processes or filters processes by a supplied name.
- `ProcInfoLog.py` — saves the system's process information to a log file in a specified directory and can optionally email that log.

## Features
- Retrieves process ID (PID), process name, and username.
- Lists all running processes.
- Searches running processes by name (case-insensitive partial match).
- Writes process information to log files.
- Creates the requested output directory if it does not exist.
- Optionally emails a log file as an attachment.

## Requirements
- Python 3
- `psutil`

Install the dependency:

```bash
python -m pip install psutil
```

## Project Structure

```text
Python-Process-Monitor/
├── MarvellousProcess.py
├── ProcInfo.py
├── ProcInfoLog.py
└── README.md
```

## Usage

Run commands from the directory containing all three Python files.

### 1. List all processes

```bash
python ProcInfo.py
```

The process information is written to `ProcInfo.log` in the current working directory.

### 2. Search for a process by name

```bash
python ProcInfo.py chrome
```

Replace `chrome` with a process name or part of a process name. Matching process details are written to `ProcInfo.log`.

### 3. Save process information to a directory

```bash
python ProcInfoLog.py logs
```

This creates the `logs` directory if needed and writes the process information to:

```text
logs/ProcInfoLog.log
```

### 4. Email the process log (optional)

```bash
python ProcInfoLog.py logs recipient@example.com
```

Configure email credentials securely before using this feature. Do not store a Gmail password or app password directly in the source code. Use environment variables or another secret-management method, and enable Gmail 2-Step Verification with an app password if required.

## Log Format
Each process entry contains:

- Process name
- Process ID (PID)
- Username

Log entries include timestamps and log levels.

## Notes
- Some process details may be unavailable because of operating-system permissions.
- Process information can vary depending on the operating system and the permissions of the account running the script.
- The email feature uses Gmail SMTP with STARTTLS on port `587`.

## Security
Email credentials should never be committed to GitHub. If a real credential has been included in a source file, revoke it immediately and replace it with a new credential stored outside the code.
