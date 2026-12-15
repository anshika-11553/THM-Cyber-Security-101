# Module 3 · Windows Fundamentals

[← Cyber Security 101](../README.md)

In Linux, I used `whoami` to check which account I was working with. The same command works in Windows. This time I wanted to understand why two people using the same computer might have different access to a folder, an installer or the Control Panel.

| Room | What I practised |
| --- | --- |
| [1 · Windows Fundamentals 1](#room-1) | Checking file permissions, local accounts and elevation prompts |
| [2 · Windows Fundamentals 2](#room-2) | Investigating startup behaviour, system events and resource use |
| [3 · Windows Fundamentals 3](#room-3) | Reading security alerts and comparing protection and recovery options |
| [4 · Active Directory Basics](#room-4) | Managing users, delegating tasks and applying policies across a domain |

<a id="room-1"></a>

## Room 1 · Windows Fundamentals 1

[TryHackMe room](https://tryhackme.com/room/windowsfundamentals1xbx)

### Tasks 1–2 · Which version am I using?

The room follows Windows from XP and Vista through Windows 7, 8, 10 and 11. The part that stood out to me was how much work an upgrade can involve. A hospital might need to test whether its existing equipment works with a new OS before support for the old one ends.

I checked **System Information** on the lab VM. It ran **Windows Server 2019 Standard**, which explained why some menus differed from the desktop examples. The lab was available in the browser or through Remote Desktop Protocol (RDP).

One edition difference worth remembering is **BitLocker Drive Encryption**. Windows Pro provides full BitLocker management. Some Home devices support a simpler Device Encryption feature.

### Task 3 · Finding my way around the desktop

The Start menu gave me access to apps, account options, Settings and power controls. I used the taskbar to switch windows and the notification area to check the clock, network and volume.

| What I wanted to change | Where I looked in the lab |
| --- | --- |
| Hide the search box | Right-click the taskbar → Search → Hidden |
| Hide Task View | Clear **Show Task View button** in the taskbar menu |
| Change resolution or orientation | Right-click the desktop → Display settings |
| Change the wallpaper or theme | Right-click the desktop → Personalize |

### Task 4 · Who can change a file?

I checked the drive's **Properties** to identify its file system. **NTFS** stands for **New Technology File System**. It supports files larger than FAT32's 4 GB limit, compression, permissions and file encryption through the Encrypting File System (EFS). Its journal helps restore file system consistency after an interruption.

To inspect access, I opened **Properties → Security** on a folder and selected a user or group.

| Permission | What it allows |
| --- | --- |
| Read | Open a file and view its contents |
| List folder contents | See names inside a folder |
| Read & execute | Read files and run programs |
| Write | Create files or write data |
| Modify | Read, write and delete |
| Full control | Modify contents, manage permissions and take ownership |

For example, a classmate who can read a shared report might still be unable to save edits. I'd check their group memberships and effective permissions before changing anything.

NTFS also supports **Alternate Data Streams (ADS)**. A downloaded file can carry its origin in a stream called `Zone.Identifier`. File Explorer usually shows only the main content, so a file can have metadata I can't see in the folder listing.

### Task 5 · Locating Windows and System32

I can enter `%windir%` in **Win + R** to open the Windows installation directory even if its location differs from the usual `C:\Windows`. The `System32` folder inside it contains essential system files and utilities.

### Tasks 6–7 · Accounts, profiles and User Account Control

I used `lusrmgr.msc` to inspect **Users** and **Groups**. An account identifies the user. The profile holds their files and settings and is usually created at first sign-in under `C:\Users\<username>`. A user can belong to several groups.

A standard user can work within their assigned permissions. An administrator can also manage accounts and make system-wide changes. **User Account Control (UAC)** prompts when an action needs elevated privileges.

The Wireshark installer made this clear. The shield on its icon indicated elevation. In the standard user session, Windows asked for administrator credentials. Without approval, the installation didn't proceed. An administrator in Admin Approval Mode typically gets a consent prompt instead.

### Tasks 8–10 · Installed apps and running processes

I used **Settings** for everyday changes and **Control Panel → Programs → Programs and Features** to review installed desktop software, publishers and versions. **Ctrl + Shift + Esc** opens Task Manager. Its **Processes** tab shows what's running now, while **Performance** shows overall CPU and memory usage.

An installed app can be closed. That's why I'd check Task Manager first if the laptop suddenly slowed down.

<a id="room-2"></a>

## Room 2 · Windows Fundamentals 2

[TryHackMe room](https://tryhackme.com/room/windowsfundamentals2x0x)

### Tasks 1–2 · What starts with Windows?

I opened **System Configuration** with `msconfig`. Each tab helped answer a different question.

| Tab | What I checked |
| --- | --- |
| General | Whether startup was Normal, Diagnostic or Selective |
| Boot | Which boot options were configured |
| Services | Which background services were running or stopped |
| Startup | Where to review sign-in applications |
| Tools | Which command launches each administrative utility |

The server VM lacked the Startup tab I expected in Task Manager. I used **Win + R → `shell:startup`** to inspect the current user's Startup folder. That folder only covers one way programs can start. Scheduled tasks and services have their own settings.

Under **Advanced system settings**, I followed two paths.

- **Performance → Settings → Advanced → Virtual memory** shows the page file configuration. Windows can use disk space to hold memory pages and support a larger memory commitment.
- **Startup and Recovery → Settings** shows what Windows saves after a crash. A small dump contains limited diagnostic information. Kernel, complete and automatic dumps offer other levels of detail.

### Task 3 · When does Windows ask for approval?

`UserAccountControlSettings.exe` opens the UAC slider. The four positions range from always notifying, through two app-triggered options with or without desktop dimming, to never notifying. The default app prompt uses the secure desktop. I learned to check which application is requesting elevation before approving it.

### Task 4 · Investigating activity with Computer Management

I opened `compmgmt.msc`. If a program appears every time someone signs in, I'd start with **Task Scheduler Library**. The **Triggers** tab tells me when a task runs. **Actions** tells me what it launches. I used this distinction when looking at the lab's `npcapwatchdog` task.

| Tool | Question it helps answer |
| --- | --- |
| Event Viewer | What happened around the time of a problem? |
| Shared Folders | Which folders are shared, who is connected and which files are open? |
| Local Users and Groups | Which groups does this account belong to? |
| Performance Monitor | How did resource use change over time? |
| Device Manager | Which hardware devices does Windows recognise? |
| Disk Management | How are volumes, partitions and drive letters arranged? |
| Services | What is the service's executable path, current state and startup type? |
| WMI Control | Where can I inspect Windows Management Instrumentation settings? |

In **Event Viewer → Windows Logs**, I'd look in **Application** for an app error, **System** for a service failure and **Security** for audited sign-ins. The left pane selects the log, the middle lists events and the right offers actions such as filtering.

A service's **status** and **startup type** answer different questions. A service can be running now even if its startup type is Manual because another program started it. Automatic, Manual and Disabled describe how it can start.

### Tasks 5–6 · System Information and Resource Monitor

`msinfo32.exe` shows the system name, OS and processor in **System Summary**. I could also inspect Hardware Resources, Components and Software Environment. Under **Environment Variables**, `ComSpec` points to the command interpreter, usually `C:\Windows\System32\cmd.exe`.

`resmon.exe` opens Resource Monitor. If Task Manager shows high disk activity, I can select a process in **Disk** and check which files it's reading or writing. The CPU, Memory and Network tabs let me investigate the same process from other angles.

### Task 7 · Commands I want to remember

| Command in Command Prompt | What I look for |
| --- | --- |
| `hostname` | Computer name |
| `whoami` | Current account and its domain or computer prefix |
| `ipconfig` | IP address, subnet mask and default gateway |
| `ipconfig /all` | Detailed adapter information including DNS and DHCP settings |
| `ipconfig /?` | Help and available switches |
| `netstat` | Active TCP connections |
| `net help user` | Syntax and options for the user subcommand |
| `cls` | Clear the console screen |
| `control.exe` | Open Control Panel |

### Tasks 8–9 · The Windows Registry

`regedit.exe` opens Registry Editor. Windows stores configuration in a hierarchy of keys and values covering user preferences, applications and hardware. For this exercise, I focused on reading settings. A change to a shared system key can affect multiple users.

<a id="room-3"></a>

## Room 3 · Windows Fundamentals 3

[TryHackMe room](https://tryhackme.com/room/windowsfundamentals3xzx)

### Tasks 1–3 · Reading Windows Security alerts

Windows Update delivers security fixes, feature updates and Defender intelligence updates. Microsoft typically releases its monthly security updates on the second Tuesday, known as **Patch Tuesday**. Urgent fixes can arrive separately.

The lab VM had no internet access. An empty list of available updates couldn't tell me whether the machine was current. **View update history → Definition Updates** was the place to check when definitions had actually been installed.

In Windows Security, green means no action is recommended, yellow suggests a review and red calls for immediate attention. The room's warning was under **Virus & threat protection** because **real-time protection** was off in the isolated VM.

### Task 4 · Choosing a Defender scan

| Scan | When I'd choose it |
| --- | --- |
| Quick | Check locations where threats commonly appear |
| Full | Review files and running programs across the device |
| Custom | Check a specific folder or file, such as a download |

I also learned to distinguish **quarantined** items, which Defender isolates, from **allowed** items, which the user has permitted. Protection history helps explain what Defender detected and what action it took.

Real-time protection checks activity as it happens. Cloud-delivered protection and automatic sample submission support threat assessment. **Controlled folder access** helps protect files from changes by untrusted apps. Scan exclusions reduce coverage, so an exclusion deserves careful review.

### Tasks 5–6 · Network traffic and downloaded files

Windows Defender Firewall uses profiles to apply different rules depending on the network. The advanced console opens with `wf.msc`.

| Profile | Example |
| --- | --- |
| Domain | A domain-joined laptop on a network where it authenticates to a domain controller |
| Private | A trusted home network |
| Public | Airport or café Wi-Fi |

For an unfamiliar download, **Microsoft Defender SmartScreen** checks the reputation of sites, apps and files. **Exploit protection** provides additional safeguards for applications. These controls address different risks from the firewall's network rules.

### Tasks 7–8 · Protecting the device and its data

- **Memory integrity** uses virtualization-based security to help prevent untrusted code from running in the Windows kernel.
- A **Trusted Platform Module (TPM)** protects cryptographic keys and supports integrity checks during startup.
- **BitLocker** encrypts a volume to protect data if a laptop or drive is lost. The room describes a USB **startup key** for a configuration without a compatible TPM. A recovery key serves a separate purpose when normal unlocking fails.

BitLocker wasn't available in this VM, so this part of the room was conceptual.

### Tasks 9–10 · What could I recover?

The **Volume Shadow Copy Service (VSS)** coordinates point-in-time snapshots. System Protection can use snapshots for restore points. System Restore can roll back system changes, while restoring a personal document depends on having a suitable previous version or backup.

Local snapshots can disappear if a drive fails or ransomware damages recovery data. I'd keep a separate, tested backup. Another lesson from this room was **living off the land**. Legitimate Windows tools can be misused, so the account, timing and action matter when reviewing an event.

<a id="room-4"></a>

## Room 4 · Active Directory Basics

[TryHackMe room](https://tryhackme.com/room/winadbasics)

### Tasks 1–2 · One account across many computers

A college lab helped me picture a Windows domain. I might sign in to several lab PCs with my college account while the IT team restricts which settings I can change.

In the room's `thm.local` domain, **Active Directory Domain Services (AD DS)** maintains a directory of users, computers, groups and other objects. A **Domain Controller (DC)** runs AD DS and handles domain authentication. This lets administrators manage identities and policies centrally.

### Task 3 · Organisational units and security groups

I used **Active Directory Users and Computers** to understand how the directory is organised. People and services can have user accounts. A domain-joined computer has a machine account. For example, `TOM-PC` has the account `TOM-PC$`.

| Question | Organisational unit (OU) | Security group |
| --- | --- | --- |
| What is it for? | Organise objects, apply policies and delegate administration | Assign permissions to resources |
| How many can a user belong to? | One direct parent container, with possible parent OUs above it | Multiple groups |
| Example | Put Quality Assurance staff in a QA OU for department settings | Grant selected staff access to a shared reports folder |

A user can stay in the Sales OU and also join a group with access to a cross-department project. That was the example that made the distinction click for me.

**Domain Admins** manage a domain. **Enterprise Admins** have forest-wide administrative authority. Other built-in groups include Account Operators, Server Operators and Backup Operators. Each carries specific privileges, so membership deserves review.

### Task 4 · Delegating a helpdesk task

The exercise started with comparing the department OUs and accounts against an organisation chart. An OU can contain users, groups and child OUs, which explains why accidental deletion protection matters.

The helpdesk example involved Phillip and Sophie. Phillip needed permission to reset passwords for Sales users. The **Delegate Control** wizard on the Sales OU let the administrator limit that responsibility to a particular task and department. Sophie could then be required to change the temporary password at her next sign-in.

This is how I'd explain **least privilege** in an interview. Start with the action someone needs to perform, identify which accounts it should affect and grant only that scope.

### Task 5 · Organising computers by role

Newly joined member computers normally appear in the **Computers** container. The lab separated laptops and desktops into **Workstations**, moved service hosts into **Servers**, and kept **Domain Controllers** in their existing OU. That makes it easier to apply different settings to each type of machine.

### Task 6 · Applying Group Policy

A **Group Policy Object (GPO)** contains user or computer settings. In Group Policy Management, I looked at both **Settings** and **Scope**. The first tells me what changes. The second helps me work out who receives the change.

| Lab requirement | Configuration | Where the policy was linked |
| --- | --- | --- |
| Set a minimum password length of 10 characters for domain accounts | Computer Configuration → Account Policies → Password Policy | Domain root through Default Domain Policy |
| Restrict Control Panel and PC settings for non-IT users | User Configuration → Administrative Templates → Control Panel | Sales, Marketing and Management OUs |
| Lock inactive sessions after 5 minutes | Computer Configuration → Security Options → Interactive logon → Machine inactivity limit of 300 seconds | Domain root so the computer OUs inherit it |

The numbers above were the exercise settings. Child OUs normally inherit policies, and security filtering can narrow the scope. Domain controllers share the file-based parts of Group Policy through **SYSVOL**.

To request a refresh on the lab computer, I used the following command.

```cmd
gpupdate /force
```

My check for the Control Panel policy was to compare a Marketing account with an IT account on the same machine. Marketing should see a restriction and IT should retain access. Checking both catches a policy that was linked too broadly.

### Task 7 · Kerberos and NTLM

**Kerberos** is the preferred authentication protocol in an Active Directory domain. I followed what happens when a signed-in user opens a shared folder.

1. The **Key Distribution Center (KDC)** authenticates the user and issues a **Ticket Granting Ticket (TGT)** and a session key.
2. The client uses the TGT to request a service ticket from the **Ticket Granting Service (TGS)**. A **Service Principal Name (SPN)** identifies the intended service.
3. The client presents the service ticket to the file server. The server validates the ticket and checks whether the user has permission to access the folder.

**NTLM** uses a challenge and response. The server sends a challenge, and the client computes a response using secret material derived from the password. For a domain account, the DC can validate the response. The password itself isn't sent over the network.

The distinction I want to remember is that a successful sign-in establishes identity. The folder's permissions still determine whether I can open or edit it.

### Tasks 8–9 · Trees, forests and trusts

A **tree** contains domains in a continuous DNS namespace, such as `thm.local`, `uk.thm.local` and `us.thm.local`. A **forest** can contain one or more trees, including trees with different DNS names.

I found one-way trusts easiest to understand by starting with the file. Suppose a file lives in Domain A and the employee belongs to Domain B. If **A trusts B**, A can recognise B's user and grant that user access. The file still needs the right permissions. A two-way trust allows this in both directions.

## What I'd check next time access is denied

1. Run `whoami` to confirm the account and whether it's local or domain-based.
2. Identify the action that failed. Opening a file, installing software and opening Control Panel involve different controls.
3. For a file, check group membership and effective permissions. For an installer, look for an elevation prompt. For a restricted setting, check the relevant user or computer policy.
4. Compare the result with an account that should have access and review relevant events around the same time.

That gives me a way to investigate the problem before asking for broader permissions.
