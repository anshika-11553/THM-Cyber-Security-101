# Module 4 · Command Line

[← Cyber Security 101](../README.md)

In Module 3, I used Task Manager to see what was running. This time I started with a different question. If I see a connection on port 22, how do I find the program behind it? I followed the process ID in Command Prompt, then tried the same check in PowerShell.

| Room | What I practised |
| --- | --- |
| [1 · Windows Command Line](#room-1) | Reading network output, navigating files and matching ports to processes |
| [2 · Windows PowerShell](#room-2) | Filtering objects, checking accounts and comparing service names |
| [3 · Linux Shells](#room-3) | Choosing a shell, writing Bash scripts and searching logs |

I’ve labelled values from the room examples. For challenges where I don’t have the final VM output, I’ve kept the steps to find it.

<a id="room-1"></a>

## Room 1 · Windows Command Line

[TryHackMe room](https://tryhackme.com/room/windowscommandline)

### Task 1 · Connecting to Windows

I used `ssh user@MACHINE_IP` from the AttackBox terminal, replacing `MACHINE_IP` with the address assigned to the lab. The password stays invisible while I type. SSH gives me the remote session. **`cmd.exe`** is the Windows command interpreter used in this room.

A CLI is handy over a slow connection. I can repeat a check from command history or save several commands in a batch file.

### Task 2 · Identifying the machine

| What I want to know | Command | What I look for |
| --- | --- | --- |
| Where does Windows look for programs? | `set PATH` | Directories on the `Path=` line |
| Which Windows version is this? | `ver` | `10.0.17763.1821` in the example |
| Which machine am I on? | `systeminfo` | `Host Name` was `WIN-SRV-2019` in the example, running Windows Server 2019 Datacenter |
| Which drivers are installed? | `driverquery` | Driver names and types |

I can also run a program by its full path. For long output I use `driverquery | more`. Space advances a page, Enter advances a line and Ctrl+C stops the listing. `help` lists commands, `dir /?` explains one command and `cls` clears the screen.

### Task 3 · Checking the network

I work through these checks in order so I can tell what each result actually proves.

1. **Configuration.** `ipconfig` gives me the IP address, subnet mask and gateway. For the MAC address I run `ipconfig /all` and read **Physical Address**. The same output shows DHCP and DNS settings.
2. **Name resolution.** `nslookup example.com` asks my configured DNS server. `nslookup example.com 1.1.1.1` lets me compare another resolver’s answer.
3. **Reachability.** `ping example.com` returned four replies with an average round trip of 78 ms in the example. A timeout alone is inconclusive because a host can block ICMP.
4. **Route.** `tracert example.com` showed timeouts at hops 2–8, yet the destination replied at hop 16. Those routers could still forward traffic without answering the probes.

To see which program owns a connection, I use these commands in the lab.

```bat
netstat -abon
tasklist /FI "PID eq 2116"
```

`-a` includes listeners, `-b` shows executables when permissions allow, `-o` adds PIDs and `-n` keeps addresses and ports numeric. In the example, PID **2116** belongs to `sshd.exe`. Its `LISTENING` row means it can accept connections. The `ESTABLISHED` row shows an active session.

| Local TCP port | Service name | How I read it |
| --- | --- | --- |
| 135 | `RpcSs` | Remote Procedure Call, shown under `svchost.exe` in the excerpt |
| 3389 | `TermService` | Usual Remote Desktop Services name. I’d confirm the listener’s PID with `tasklist /svc` on the VM. |

### Task 4 · Finding and managing files

For the Hunt question, I started at the root of C and checked the exact filename before opening it.

```bat
cd /d C:\
dir
cd Treasure
dir /a
type Hunt
```

If the listing shows an extension, I include it in the last command. The answer is the text that `type` prints.

| Task | Commands I use |
| --- | --- |
| Show my location or go up one level | `cd` or `cd ..` |
| Include hidden items, search subfolders or see the folder structure | `dir /a`, `dir /s`, `tree` |
| Create or remove an empty directory | `mkdir backup_files`, `rmdir backup_files` |
| Create or overwrite a file, then read it | `echo Hello > hello.txt`, `type hello.txt` |
| Page through a longer file | `more file.txt` |
| Copy a file and move the copy up a level | `copy test.txt test2.txt`, `move test2.txt ..` |
| Copy every Markdown file into an existing folder | `copy *.md C:\Markdown` |
| Delete a file | `del test.txt` or `erase test.txt` |

### Tasks 5–6 · Processes and shutdown options

`tasklist` shows each process name, PID and memory use. Several instances can have the same name, so I check the PID before stopping one.

| Room question | Answer |
| --- | --- |
| How do I list just the Notepad processes? | `tasklist /FI "imagename eq notepad.exe"` |
| How do I stop PID 1516 in the exercise? | `taskkill /PID 1516` |
| How do I restart Windows? | `shutdown /r` |
| How do I cancel a pending shutdown? | `shutdown /a` |

`shutdown /s` shuts down the machine. For maintenance, `chkdsk` checks the file system and `sfc /scannow` checks protected Windows files and attempts repairs.

<a id="room-2"></a>

## Room 2 · Windows PowerShell

[TryHackMe room](https://tryhackme.com/room/windowspowershell)

### Tasks 1–3 · What changes in PowerShell?

PowerShell takes an **object-oriented** approach. A file object has properties such as `Name` and `Length`, and methods such as `CopyTo()`. I can sort by the actual byte count without splitting a line of terminal output into columns.

Cmdlets follow a `Verb-Noun` pattern. Once I know the action I want, I can look up the rest.

| Question | Answer |
| --- | --- |
| Which commands start with Remove? | `Get-Command -Name Remove*` |
| Which cmdlet does `echo` refer to? | `Write-Output`, which I can check with `Get-Alias echo` |
| How do I see examples for creating a local user? | `Get-Help New-LocalUser -Examples` |

`Get-Command -CommandType Function` narrows the list to functions. `Find-Module -Name PowerShell*` searches a module repository. Installing a module is a separate step with `Install-Module`.

### Task 4 · Working with files

`Get-Content` is the equivalent of CMD’s `type`. For the room’s directory question, I use the first line to list the entries and the second to count exactly what the first returned.

```powershell
Get-ChildItem -Path C:\Users
(Get-ChildItem -Path C:\Users | Measure-Object).Count
```

The sample listing is for `C:\Users\captain`, one level deeper. Counting those folders would answer a different question.

I use `Set-Location` to change directories. `New-Item` can create a file or folder depending on `-ItemType`. Here’s a small example using a temporary practice folder.

```powershell
New-Item -Path .\practice -ItemType Directory
New-Item -Path .\practice\notes.txt -ItemType File
Copy-Item .\practice\notes.txt .\practice\copy.txt
Move-Item .\practice\copy.txt .\practice\renamed.txt
Remove-Item .\practice\renamed.txt
```

### Task 5 · Filtering and sorting objects

**How do I find items larger than 100 bytes?**

```powershell
Get-ChildItem | Where-Object -Property Length -gt 100
```

`-gt` excludes a file of exactly 100 bytes. `-ge` includes it. The other comparisons are `-eq` (equal), `-ne` (unequal), `-lt` (less than) and `-le` (at most). For a wildcard match I use `-like`, as in `Name -like 'ship*'`.

To find the largest file, I sort the files by size, take the first result and keep just the fields I need.

```powershell
Set-Location C:\Users\captain\Documents\captain-cabin
Get-ChildItem -File | Sort-Object Length -Descending |
    Select-Object -First 1 -Property Name,Length
Select-String -Path .\captain-hat.txt -Pattern 'hat'
```

The largest file in the example was **`ship-flag.txt` (2,116 bytes)**. The last command searches inside a file, much like `grep`. It found “Don’t touch my hat!” on line 8.

### Tasks 6–7 · Following the pirate’s clues

I use `Get-ComputerInfo` for the OS and hardware, `Get-NetIPConfiguration` for the gateway and DNS servers, and `Get-NetIPAddress` for individual IPv4 and IPv6 addresses.

The pirate challenge connects a local account, a file and a service. The sample account list only shows two enabled accounts, so I need the VM’s actual output to identify the extra one.

```powershell
$crew = Get-LocalUser | Where-Object {
    $_.Enabled -and $_.Name -notin @('Administrator', $env:USERNAME)
}
$crew | Select-Object Name, Description
```

1. **Account and motto.** I read `Name` and `Description` from the extra enabled account.
2. **Treasure.** I list files under that account’s profile. `-Force` includes hidden items. I use the full path of the clue file to read it and calculate its hash.
3. **Service.** I compare the motto with each service’s `DisplayName`. The room asks for the shorter **`Name`** field.

```powershell
Get-ChildItem -Path "C:\Users\$($crew.Name)" -File -Recurse -Force |
    Select-Object FullName, Length
$treasure = Read-Host 'Full path of the treasure file'
Get-Content -LiteralPath $treasure
(Get-FileHash -LiteralPath $treasure -Algorithm SHA256).Hash
Get-Service | Where-Object DisplayName -eq $crew.Description |
    Select-Object Name, DisplayName, Status
```

This assumes one extra enabled account, as described in the challenge. The shortened hash shown for the captain’s `ship-flag.txt` belongs to a different example.

**Which TCP property identifies the process?** `OwningProcess` holds the PID. I can pass it straight to `Get-Process` to repeat my port 22 check.

```powershell
Get-NetTCPConnection -LocalPort 22 -State Listen |
    Select-Object -ExpandProperty OwningProcess -Unique |
    ForEach-Object { Get-Process -Id $_ }
```

I also revisited NTFS alternate data streams from Module 3. In the separate `Get-Item -Path C:\House\house_log.txt -Stream *` example, `:$DATA` holds the usual file contents and `housinginfo` is an extra stream attached to the same file.

### Tasks 8–9 · Running a repeatable check

I can save a series of checks in a `.ps1` script. For a one-off service check on the authorised lab computer RoyalFortune, the room asks for this command.

```powershell
Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }
```

`-ScriptBlock` contains the commands to run. `-FilePath` lets me supply a saved script instead. I can review both forms with `Get-Help Invoke-Command -Examples`.

<a id="room-3"></a>

## Room 3 · Linux Shells

[TryHackMe room](https://tryhackme.com/room/linuxshells)

### Tasks 1–2 · Reading the prompt

The **shell** interprets my commands and acts as the interface between me and the OS. In `user@tryhackme:~$`, I’m logged in as `user` on `tryhackme` and `~` represents my home directory.

| Question | Answer |
| --- | --- |
| Which shell is common by default on Linux? | Bash (Bourne Again Shell) |
| Where am I? | `pwd` showed `/home/user` in the example |
| How do I enter the Desktop folder and list its contents? | `cd Desktop` followed by `ls` |
| How do I read a file? | `cat filename.txt` |
| How do I search a file for a pattern? | `grep THM dictionary.txt` |

### Task 3 · Comparing shells

| Shell | What I’d use it for |
| --- | --- |
| Bash · Bourne Again Shell | Writing scripts for the lab. It has history and tab completion, with no automatic command spelling correction by default. |
| Fish · Friendly Interactive Shell | Interactive work with built-in syntax highlighting and suggestions. Its scripting syntax differs from Bash. |
| Zsh · Z Shell | Custom prompts, advanced completion and optional spelling correction. Plugins can add syntax highlighting. |

`echo "$SHELL"` usually shows my configured login shell. If I start `zsh` inside Bash, that variable can still say `/bin/bash`. I use `ps -p "$$" -o comm=` in Bash or Zsh to check the running shell.

`cat /etc/shells` lists valid login shells. `chsh -s /usr/bin/zsh` changes my login shell if that path is available and permitted. **`history`** shows recorded commands, which can include earlier sessions.

### Task 4 · Writing a Bash script

I create `first_script.sh` with `nano first_script.sh`. The **shebang** goes on the first line so the system knows which interpreter to use when I run the file directly.

```bash
#!/bin/bash
read -r -p "What's your name? " name
echo "Welcome, $name"

# Print one number per line.
for i in {1..10}; do
    echo "$i"
done
```

I save in nano with Ctrl+X, Y and Enter. Then I run `chmod +x first_script.sh` to grant execute permission and `./first_script.sh` to run the file in this directory.

`read` stores input in a variable, `$name` retrieves it and a **loop** repeats the instructions between `do` and `done`. A comment starts with `#`. An `if` statement chooses which branch runs and ends with `fi`.

### Task 5 · Why did the locker deny access?

The loop in the exercise collects three fields, one per iteration. It gives the user one attempt. I rewrote the same check with separate prompts so I could see exactly which values the final condition compares.

```bash
#!/bin/bash
read -r -p "Username: " username
read -r -p "Company: " company
read -r -s -p "PIN: " pin
echo
if [[ "$username" == "John" && "$company" == "Tryhackme" && "$pin" == "7385" ]]; then
    echo "Authentication successful"
else
    echo "Authentication denied"
fi
```

The example used `1349`. The correct lab PIN is **`7385`**. All three comparisons must pass because they’re joined by `&&`. Hiding input with `-s` still leaves the PIN visible in the source, so this is only a scripting exercise.

### Tasks 6–7 · Finding the matching log entry

The supplied script in `/home/user` has two empty values. I need the directory `/var/log` and the literal keyword `thm-flag01-script`. I can cross-check the script’s result with one command in the lab.

```bash
sudo grep -HnF -- 'thm-flag01-script' /var/log/*.log
```

`-H` prints the filename, `-n` adds the line number and `-F` treats the keyword as plain text. I read the result from left to right.

- **Which file contains the keyword?** The path before the first colon identifies the file.
- **Where is the cat sleeping?** The message after the line number contains the location.

The keyword is the search term. I need the matching log line to answer both questions.

## My quick reference

| What I need | Windows CMD | PowerShell | Bash |
| --- | --- | --- | --- |
| Current directory | `cd` | `Get-Location` | `pwd` |
| List hidden items too | `dir /a` | `Get-ChildItem -Force` | `ls -a` |
| Read a file | `type app.log` | `Get-Content app.log` | `cat app.log` |
| Find matching lines | `findstr error app.log` | `Select-String -Path app.log -Pattern error` | `grep error app.log` |
| List processes | `tasklist` | `Get-Process` | `ps -ef` |

The biggest change in how I work is choosing what to filter. If I’m looking for a message in a log, I search the text. If I’m looking for the process behind a connection, I follow the PID so I can identify the exact instance.
