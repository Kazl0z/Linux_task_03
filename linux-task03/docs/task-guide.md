# Task Guide — Linux Task 03

Perform this exercise on your own Linux VM or a system you are authorized to administer. Some steps require an administrator account or `sudo`. Never include passwords in your notes or screenshots.

## Part 1 — New user setup

Create `forensic01` with a home directory and `/bin/bash` shell, add it to the sudo group, set its password, then log in as that user.

```bash
sudo useradd -m -s /bin/bash forensic01
sudo usermod -aG sudo forensic01
sudo passwd forensic01
su - forensic01
whoami
mkdir -p /home/forensic01/logs
```

Record the exact commands you actually use. On some distributions the administrator group may differ; follow the distribution used in your lab and document any change.

## Create mock log data

Create `/home/forensic01/logs/sys_events.log` using `cat` and/or `echo`. Include at least 20 fictional lines with timestamps and the terms `ERROR`, `WARNING`, `INFO`, `user01`, and `root`.

Example format only:
```text
2026-12-11 08:00:00 INFO user01 session started
2026-12-11 08:03:12 WARNING root configuration check required
2026-12-11 08:05:40 ERROR user01 sample authentication failure
```
These are mock entries, not real system logs.

## Part 2 — Log filtering and analysis

```bash
cd /home/forensic01/logs
grep "ERROR" sys_events.log
grep -E "root|user01" sys_events.log
grep "ERROR" sys_events.log | less
grep -E "root|user01" sys_events.log | less
```
Press `q` to exit `less`.

Save the ERROR matches:
```bash
grep "ERROR" sys_events.log > error_report.txt
```

Show the first five lines, last five lines, and entire file:
```bash
head -n 5 sys_events.log
tail -n 5 sys_events.log
cat sys_events.log
```

## Part 3 — Permissions and ownership

Create `confidential.txt`, set read/write access for the owner only, and inspect its permissions:
```bash
touch confidential.txt
chmod 600 confidential.txt
ls -l confidential.txt
```

Change the owner to root and inspect again:
```bash
sudo chown root confidential.txt
ls -l confidential.txt
```

As `forensic01`, try to read and edit the file. Record the actual outcome. Explain it using the displayed owner and permissions. Do not assume the result; do not use `sudo` for the ordinary-user access test.

## Part 4 — User management

Create two temporary users, add `guest1` to the sudo group, then remove `guest2` including its home directory:
```bash
sudo useradd -m guest1
sudo useradd -m guest2
sudo usermod -aG sudo guest1
sudo userdel -r guest2
```

Verify the account and group changes. Only delete the temporary `guest2` account created for this exercise.

## Submission requirements
- `commands_used.txt`: exact commands used, in order.
- Screenshots: grep results, `ls -l`, permission checks, and other key terminal evidence.
- `docs/command-explanations.md`: 2–3 lines each explaining `grep`, `chown`, and `usermod`.
- `docs/findings-report.md`: explain what happened when `forensic01` tried to access `confidential.txt` after ownership changed.
- Place screenshots in `evidence/screenshots/` and output files in `evidence/outputs/`.
