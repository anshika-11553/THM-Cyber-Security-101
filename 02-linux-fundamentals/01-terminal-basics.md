# Room 1 · Linux Fundamentals Part 1

[Module 2](README.md) · [Next room →](02-files-and-permissions.md)

## Task 1 · My first Linux machine

I started an Ubuntu machine in my browser. I knew Linux ran on web servers, but I also learned where I might use it without seeing a terminal, from shop checkout systems to car displays and Android phones.

## Task 2 · Who am I logged in as?

I ran `whoami` to check which account I was using. That matters because switching accounts can change which files I can read.

```bash
whoami
echo "TryHackMe"
```

`echo` printed the text I gave it. Later, I used the same command to write to a file.

## Task 3 · Finding my way around

I used `ls` in my home directory to count the folders. I opened each one with `cd` and ran `ls` again to see what was inside. Once I found the file, I used `cat` to read it.

| What I wanted to know | What I ran |
| --- | --- |
| Where am I? | `pwd` |
| What's here? | `ls` |
| How do I enter a folder? | `cd folder_name` |
| How do I go back up one level? | `cd ..` |
| What's in the file? | `cat file_name` |

## Task 4 · Finding a flag in a web log

I knew the file was called `access.log`. What I needed was a line inside it, so I searched for the flag prefix.

```bash
cd /home/tryhackme
grep "THM" access.log
```

That narrowed hundreds of lines down to the matches. If I only knew the filename and needed its location, I'd use `find . -name "access.log"`. The dot tells `find` to start in my current directory.

## Task 5 · Saving output and combining commands

I wrote one line to a file called `thm`, added a second line and checked the result.

```bash
echo "TryHackMe" > thm
echo "thm" >> thm
cat thm
```

```text
TryHackMe
thm
```

Both lines were there because I used `>>` the second time. Using `>` again would have replaced the first line.

I also learned why one extra `&` matters.

- `&` lets me run a command in the background and keep using the terminal.
- `&&` runs the next command only if the first succeeds. With `cd /home/tryhackme && grep "THM" access.log`, I only search the log if I reach the right directory.
