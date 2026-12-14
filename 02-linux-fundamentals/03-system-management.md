# Room 3 · Linux Fundamentals Part 3

[← Previous room](02-files-and-permissions.md) · [Module 2](README.md)

## Tasks 1–2 · Setting up the lab

I started the AttackBox and the Ubuntu lab machine, then connected with `ssh tryhackme@MACHINE_IP`. Keeping track of which terminal I was using mattered when I transferred a file between them.

## Task 3 · Editing files in Nano

In Part 1, I used `echo` to save a line of text. For multiple lines, I could open the file in Nano and edit exactly what I needed.

```bash
nano myfile
nano /home/tryhackme/task3
```

I created a file first, then opened `task3` to find the flag. In Nano, `^` means Ctrl. I used `Ctrl+W` to search, `Ctrl+O` followed by Enter to save, and `Ctrl+X` to exit. I also learned that Vim supports custom shortcuts and syntax highlighting.

## Task 4 · Moving a file between two machines

**On the lab machine**, I started a temporary web server in the directory containing the file.

```bash
cd /home/tryhackme
python3 -m http.server 8000
```

**On the AttackBox**, I opened a second terminal and downloaded the file. The leading dot was part of its name.

```bash
wget http://MACHINE_IP:8000/.flag.txt
cat .flag.txt
```

I kept the first terminal open until the download finished, then stopped the server with `Ctrl+C`. The server made the whole directory available, so outside this lab I'd use a separate folder containing only the files I wanted to share.

I also learned how `scp` copies files over SSH. I read each command from left to right, with the source first and the destination second.

```bash
# Local file to remote machine
scp important.txt ubuntu@192.168.1.30:/home/ubuntu/transferred.txt

# Remote file to local machine
scp ubuntu@192.168.1.30:/home/ubuntu/documents.txt notes.txt
```

## Task 5 · Processes and services

I used `ps` to see processes in my terminal and `ps aux` to look across users. For the process flag, I checked the command column. For a live view of CPU and memory usage, I'd use `top`.

A PID identifies a running process. The room's counting example goes from `300` to **301**. On a live machine, I check the PID because Linux can reuse IDs.

| What I want to do | Command or shortcut |
| --- | --- |
| Ask a process to exit cleanly | `kill -TERM PID` sends `SIGTERM` |
| Force it to stop without cleanup | `kill -KILL PID` sends `SIGKILL` |
| Suspend a process | `kill -STOP PID` sends `SIGSTOP` |
| Pause my foreground job | `Ctrl+Z` |
| Resume a paused job in the background | `bg` |
| Bring a job back to the foreground | `fg` |

On Ubuntu, `systemd` normally runs as PID 1 and manages services. I use `systemctl` to check or change their state.

| Action | Right now | At boot |
| --- | --- | --- |
| Start the service | `systemctl start myservice` | `systemctl enable myservice` |
| Stop or disable the service | `systemctl stop myservice` | `systemctl disable myservice` |

I can check the current state with `systemctl status myservice`. Enabling a service by itself doesn't start it immediately.

## Task 6 · Reading a cron schedule

I used `crontab -l` to list my scheduled jobs. I'd use `crontab -e` to edit them. I read a standard user crontab entry in this order.

```text
minute  hour  day-of-month  month  day-of-week  command
```

The room's backup example helped me understand the timing.

```cron
0 */12 * * * cp -R /home/cmnatic/Documents /var/backups/
```

The `0` means minute zero, and `*/12` in the hour field gives midnight and noon. The remaining stars allow every day and month. To answer the lab question, I needed the schedule on the deployed machine itself.

## Task 7 · Managing packages with APT

I read through the Sublime Text example because the lab machine had no internet access. I learned that APT reads configured package sources, including files under `/etc/apt/sources.list.d/`, and uses trusted signing keys to verify repository metadata.

- `apt update` refreshes the list of available packages.
- `apt install sublime-text` installs the editor once its repository is configured.
- `apt remove sublime-text` removes the package. Removing the repository is a separate step.

## Task 8 · Reading Apache logs

I needed to work out which IP requested a file and what file it requested. I started in the log directory I learned about in Part 2.

```bash
cd /var/log/apache2
ls
less access.log
```

Here's how I'd read a sample entry.

```text
192.0.2.10 - - [01/Jan/2026:10:15:00 +0000] "GET /notes.txt HTTP/1.1" 200 512
```

The first field gives the client IP (`192.0.2.10`). The path after `GET` tells me which file it requested (`/notes.txt`). The `200` means the request succeeded. These values are an example for practice.

I'd check `error.log` for server errors. For older activity, I'd also check rotated logs because Linux can archive earlier entries in separate files.

## Task 9 · What clicked for me

In Part 1, I searched for a flag because I already knew the text to look for. By Part 3, I could read a request line and work out what happened even when I didn't know the IP or filename in advance. I terminated the lab machine when I finished.
