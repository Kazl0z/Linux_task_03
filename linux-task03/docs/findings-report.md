# Findings Report — Linux Task 03

Replace each prompt with your actual observations after completing the practical.

## Environment
- Date: [enter date]
- Linux distribution/version: [enter]
- VM/lab environment: [describe]

## User setup
- Was `forensic01` created successfully? [actual result]
- Output of `whoami` after switching: [actual output]
- How did you verify sudo group membership? [actual method/result]

## Mock log
- Log path: `/home/forensic01/logs/sys_events.log`
- Number of lines created: [actual count]
- Confirm the file includes timestamps, `ERROR`, `WARNING`, `INFO`, `user01`, and `root`: [describe]

## Log analysis
- Number of lines returned by `grep "ERROR" sys_events.log`: [count]
- What did the `root`/`user01` search find? [summary]
- Was `error_report.txt` created? [path/result]
- What did `head -n 5` show? [brief observation]
- What did `tail -n 5` show? [brief observation]

## Permissions and ownership
- `ls -l confidential.txt` before `chown`: [paste actual output]
- `ls -l confidential.txt` after `chown`: [paste actual output]
- Result of reading as `forensic01`: [actual result]
- Result of editing as `forensic01`: [actual result]
- Why do you think this happened? [explain using owner and mode]

## User management
- Was `guest1` created? [verification]
- Was `guest1` added to sudo? [verification]
- Was `guest2` removed with its home directory? [verification]

## Conclusion
[Summarise what you learned about log filtering, permissions, ownership, and user administration.]

## Evidence
- Screenshot filenames: [list]
- Output files: [list]
