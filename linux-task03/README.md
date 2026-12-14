# Linux Task 03 — Forensic Log Analysis

A practical Linux command-line exercise covering user setup, log filtering, permissions, ownership, and user management.

## Learning objectives
- Create and manage Linux users and groups.
- Generate and inspect a sample system-event log.
- Filter log entries with `grep`, `less`, `head`, `tail`, and `cat`.
- Redirect filtered output into a report.
- Apply file permissions and change ownership.
- Observe how ownership affects access.
- Record commands, screenshots, and short explanations.

## Lab safety and scope
Use only a Linux VM you own or are authorized to administer. This exercise creates users and changes file ownership and permissions. Do not run it on shared, school, work, or production systems without explicit approval. The sample log entries are fictional mock data, not real system events.

## Repository structure
```text
linux-task-03-forensic-log-analysis/
├── README.md
├── commands_used.txt
├── docs/
│   ├── task-guide.md
│   ├── findings-report.md
│   └── command-explanations.md
└── evidence/
    ├── screenshots/README.md
    └── outputs/README.md
```

## Workflow
1. Read `docs/task-guide.md`.
2. Complete the tasks in order on your authorized Linux lab VM.
3. Record the exact commands you actually execute in `commands_used.txt`.
4. Save `error_report.txt` and other requested outputs in `evidence/outputs/`.
5. Capture key terminal screenshots in `evidence/screenshots/`.
6. Complete `docs/findings-report.md` and `docs/command-explanations.md` using your actual observations.
7. Review the checklist, then commit and push the repository to GitHub.

## Completion checklist
- [.] Created `forensic01` with a home directory and Bash shell.
- [.] Added `forensic01` to the sudo group and set its password.
- [.] Logged in as `forensic01`.
- [.] Created `/home/forensic01/logs/sys_events.log` with at least 20 mock lines.
- [.] Used `grep` to find `ERROR` and `root`/`user01` entries.
- [.] Piped grep results to `less` and saved ERROR results to `error_report.txt`.
- [.] Displayed the first five, last five, and all log lines.
- [.] Created `confidential.txt` with owner-only read/write permissions.
- [.] Changed its owner to `root` and recorded the access behaviour.
- [.] Created `guest1` and `guest2`, added `guest1` to sudo, and removed `guest2` with its home directory.
- [.] Completed explanations and findings report.
- [.] Added `commands_used.txt` and screenshots.

Do not invent scan or command results. If a command fails, document the error and investigate it.
