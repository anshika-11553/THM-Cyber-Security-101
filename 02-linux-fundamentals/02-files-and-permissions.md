# Room 2 · Linux Fundamentals Part 2

[← Previous room](01-terminal-basics.md) · [Module 2](README.md) · [Next room →](03-system-management.md)

## Tasks 1–3 · Which machine am I using?

This time I had two machines. I used the AttackBox as my workstation and connected to the lab machine from its terminal using SSH (Secure Shell).

```bash
ssh tryhackme@MACHINE_IP
```

I replaced `MACHINE_IP` with the lab machine's IP address and used the account details from the room. The password stayed invisible as I typed. Once I logged in, commands in that session ran on the remote machine.

## Task 4 · What did I miss with ls?

In the room's example, `ls` showed only `folder1`. Adding `-a` revealed `.hiddenfolder` because Linux normally hides names that start with a dot.

| Command | What I used it for |
| --- | --- |
| `ls -a` | Include hidden entries |
| `ls -lh` | Check permissions, owners and sizes in readable units |
| `ls --help` | Look up available options quickly |
| `man ls` | Read the full manual and press `q` to exit |

In `ls -a Documents`, `-a` changes how the listing works and `Documents` tells it which directory to list.

## Task 5 · Copying, moving and deleting files

To copy `important` under a new name, I'd use `cp important homework`. For the lab, I wanted to keep the original name and put a copy in an existing directory.

```bash
cp note Documents/
ls Documents/
```

The trailing slash makes my intention clear. If `Documents` doesn't exist, the command fails instead of creating a file named `Documents`.

| Example | What happens |
| --- | --- |
| `touch recipe` | Creates an empty file if it's missing, or updates its timestamps |
| `mkdir mydirectory` | Creates a directory |
| `cp recipe recipe2` | Makes a copy and keeps the original |
| `mv recipe dinner` | Renames the original |
| `rm dinner` | Deletes the file |
| `rm -R mydirectory` | Deletes the directory and its contents recursively |

## Task 6 · Where would I look?

I had to keep two paths straight. `/` is the top of the filesystem. `/root` is the root user's home directory.

| Path | What I'd look for |
| --- | --- |
| `/home` | Regular users' home directories |
| `/etc` | System configuration, including `/etc/sudoers` |
| `/var` | Data that changes as services run |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files that may be cleared automatically |

## Task 7 · Why could user2 read the file?

I used `ls -l` to check the owner, group and permissions. Here's how I read the room's example.

```text
-rw-r--r-- 1 tryhackme tryhackme 0 Feb 19 10:37 file1
```

The first `-` means it's a regular file. I split the next nine characters into three groups. The owner has `rw-` (read and write), the group has `r--` (read only) and everyone else has `r--` too. Nobody has execute permission (`x`).

For the lab, I switched to `user2` with a login shell and read `important` from that user's home directory.

```bash
su -l user2
whoami
pwd
cat important
```

This is where `whoami` and `pwd` from Part 1 came together. Switching users changed both the account I was using and the directory I was working in.
