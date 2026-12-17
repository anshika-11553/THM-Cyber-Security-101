# Module 5 · Networking

[← Cyber Security 101](../README.md)

| Room | What I wanted to understand |
| --- | --- |
| [1 · Networking Concepts](#room-1) | How does a browser request travel across networks? |
| [2 · Networking Essentials](#room-2) | How does my laptop get online and find its next hop? |
| [3 · Networking Core Protocols](#room-3) | What do browsers and mail clients send behind the scenes? |
| [4 · Networking Secure Protocols](#room-4) | What can I still see after encryption? |

I’ve used the room examples for packet values and commands. In the TryHackMe AttackBox, I replace `MACHINE_IP` with the address on the current lab card. I’ve marked missing lab results separately.

<a id="room-1"></a>

## Room 1 · Networking Concepts

### Task 1 · Introduction

In Module 4, I used a process ID to find the program behind a connection. This time I wanted to follow the data itself. When I open TryHackMe, how does my browser’s request get from my laptop to the web server?

One distinction helped me right away. An IP address helps route packets to a network interface. It can’t uniquely identify a person. For example, several students using the same college Wi-Fi can share one public IP address.

### Task 2 · OSI model

The **Open Systems Interconnection (OSI)** model breaks network communication into seven layers. I remember them from bottom to top with **Please Do Not Throw Spinach Pizza Away**.

| Layer | What it does | Examples |
| --- | --- | --- |
| 1 · Physical | Carries bits as electrical, optical or radio signals | Copper, fibre, radio waves |
| 2 · Data Link | Delivers frames across the local network using MAC addresses | Ethernet, Wi-Fi |
| 3 · Network | Routes packets between networks using logical addresses | IP, ICMP |
| 4 · Transport | Delivers data between applications using ports | TCP, UDP |
| 5 · Session | Starts, maintains and synchronises sessions | RPC, session checkpoints |
| 6 · Presentation | Handles encoding, compression and encryption | Unicode, JPEG |
| 7 · Application | Provides network services to applications | HTTP, DNS, SMTP |

**How I tell Layers 2 and 3 apart**

When I send a request to a server outside my network, my laptop sends the local frame to my default gateway. The frame uses the gateway’s MAC address, while the IP packet inside it carries the remote server’s destination IP. That’s how the next local hop and the final destination can be different.

A typical Ethernet MAC address is six bytes long. In `00:1A:2B:3C:4D:5E`, each pair of hexadecimal digits represents one byte.

#### Room questions

| Question | My answer |
| --- | --- |
| Which layer handles end-to-end communication between running applications? | **4** · Transport |
| Which layer routes packets to the correct network? | **3** · Network |
| Which layer encodes application data? | **6** · Presentation |
| Which layer transfers data between hosts on the same network segment? | **2** · Data Link |

### Task 3 · TCP/IP model

TCP/IP stands for **Transmission Control Protocol/Internet Protocol**. I used the four-layer model from RFC 1122 to see where the protocols I use fit into the OSI model.

| TCP/IP layer | Corresponding OSI layers | Examples |
| --- | --- | --- |
| Application | 7 · Application, 6 · Presentation, 5 · Session | HTTP, DNS, SSH |
| Transport | 4 · Transport | TCP, UDP |
| Internet | 3 · Network | IP, ICMP |
| Link | 2 · Data Link | Ethernet, Wi-Fi |

RFC 1122 doesn’t list a separate Physical layer. The five-layer version I saw in the room includes it below Link.

**Following one web request** helped me remember the mapping. For an HTTP/1.1 request over TCP, HTTP describes what my browser wants. TCP delivers the bytes in order. IP handles addressing across networks, and Wi-Fi carries the frame over my local wireless link.

#### Room questions

| Question | My answer |
| --- | --- |
| To which layer does HTTP belong in the TCP/IP model? | **Application Layer** |
| How many OSI layers does the TCP/IP Application layer cover? | **3** · Session, Presentation and Application |

### Task 4 · IP addresses and subnets

An IPv4 address has four 8-bit octets. Each can hold a number from 0 to 255. That gives 2³² possible addresses, including reserved ones.

I can check my configuration with `ipconfig` on Windows or `ip address show` (short form `ip a s`) on Linux. The room’s `ifconfig` example shows the same mask in dotted decimal.

| What I read from the example | Value |
| --- | --- |
| Wireless interface | `wlo1` |
| Host address | `192.168.66.89/24` |
| Subnet mask | `255.255.255.0` |
| Network | `192.168.66.0` |
| Usable hosts | `192.168.66.1` through `192.168.66.254` |
| Broadcast | `192.168.66.255` |

The first 24 bits identify this subnet. That leaves 8 host bits, so I get 2⁸ − 2 = **254 usable addresses**. The prefix determines which addresses are reserved. The final octet alone can’t tell me that.

For a destination like `192.168.66.42`, my laptop can send directly on this subnet. For `192.168.67.42`, it needs a route, usually through the default gateway.

**Private IPv4 ranges (RFC 1918)**

| Prefix | First address | Last address |
| --- | --- | --- |
| `10.0.0.0/8` | `10.0.0.0` | `10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0` | `172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0` | `192.168.255.255` |

| Room question | My answer |
| --- | --- |
| Which option falls outside the private ranges? | `49.69.147.197`. The tricky option, `172.23.182.251`, falls inside the 16–31 range. |
| Which IPv4 address is invalid? | `192.168.305.19` because 305 exceeds 255. |

### Task 5 · UDP and TCP

An IP address gets the packet to the host. The transport protocol and port help the operating system deliver the data to the right application.

| Feature | TCP | UDP |
| --- | --- | --- |
| Full name | Transmission Control Protocol | User Datagram Protocol |
| Setup | Three-way handshake | No handshake |
| Delivery | Ordered byte stream with acknowledgements and retransmission | Independent datagrams with no built-in delivery or ordering guarantee |
| Example | HTTP/1.1 | A typical DNS query |

I remember the handshake by following who speaks first.

1. **SYN** — The client sends its initial sequence number.
2. **SYN-ACK** — The server acknowledges it and sends its own initial sequence number.
3. **ACK** — The client acknowledges the server’s number.

The acknowledgement number tells me which byte the receiver expects next.

| Room question | My answer |
| --- | --- |
| Which protocol needs a three-way handshake? | **TCP** |
| Approximately how many thousands of port numbers are there? | **65**. A 16-bit field covers 0–65,535, with port 0 reserved. |

### Task 6 · Encapsulation

I followed a search request down the stack. Each layer adds the information it needs to deliver the data.

| Stage | What gets added | Result |
| --- | --- | --- |
| Application | HTTP method, path and headers | Application data |
| Transport | TCP or UDP header with ports | TCP segment or UDP datagram |
| Internet | IP header with source and destination | IP packet |
| Link | Wi-Fi or Ethernet header and trailer | Frame |

At each router, the incoming frame is removed. The router checks the destination IP, reduces the TTL and builds a new frame for the next link. The destination host unpacks the layers in reverse. I learned this as **decapsulation**.

| Room question | My answer |
| --- | --- |
| What carries an IP packet on Wi-Fi? | **Frame** |
| What carries application data in UDP? | **Datagram** |
| What carries application data in TCP? | **Segment** |

### Task 7 · Telnet

The port I choose determines which lab service answers. Without a port, Telnet defaults to TCP 23.

| AttackBox command | What I expect |
| --- | --- |
| `telnet MACHINE_IP 7` | Echo repeats my text. |
| `telnet MACHINE_IP 13` | Daytime returns the date and time, then disconnects. |
| `telnet MACHINE_IP 80` | The web server waits for an HTTP request. |

After connecting to port 80, I enter these lines and press Enter once more to finish the headers.

```http
GET / HTTP/1.1
Host: telnet.thm

```

The host header identifies the site. If I get a 400 response, I check the header and the blank line. To exit Telnet, I press Ctrl + ] and type `quit`.

- **HTTP server name and version** — A [published room walkthrough](https://github.com/thabobosvark/TryHackMe/blob/main/TryHackMe/Rooms/Networking%20Concepts.md) reports `lighttpd/1.4.63`. I’d confirm it in the lab’s `Server` header.
- **Flag on the home page** — Pending. The supplied response omits the HTML body after the headers.

### Task 8 · What I took away

A successful TCP connection tells me the service accepted a connection. I still need the HTTP response to know whether the server returned the page I asked for.

<a id="room-2"></a>

## Room 2 · Networking Essentials

### Task 1 · Joining a network

When I connect to a café’s Wi-Fi, I need an address and mask, a gateway for other networks and a DNS resolver for names. This room showed me how those pieces fit together.

### Task 2 · DHCP

Dynamic Host Configuration Protocol uses UDP **67** on the server and **68** on the client. I followed one lease in the room capture with `tshark -r DHCP-G5000.pcap -n`. All four messages share transaction ID `0xfb92d53f`.

| DORA step | What happens in the capture |
| --- | --- |
| Discover | The client broadcasts to find a server. |
| Offer | `192.168.66.1` offers `192.168.66.133`. |
| Request | The client requests the offered address. |
| Acknowledge | The server confirms the lease. |

| Room question | My answer |
| --- | --- |
| How many steps are in the initial exchange? | **4** |
| Destination IP of DHCP Discover? | `255.255.255.255` |
| Source IP before the client has an address? | `0.0.0.0` |

### Task 3 · ARP

Address Resolution Protocol maps a local IPv4 address to a MAC address. For a remote website, I look up the gateway’s MAC. ARP travels directly inside an Ethernet frame.

```bash
tshark -r arp.pcapng -n
tcpdump -r arp.pcapng -n -v
```

The request asks who owns `192.168.66.1`. The reply gives me the mapping I need to build the frame.

| Room question | My answer |
| --- | --- |
| Destination MAC of the broadcast ARP request? | `ff:ff:ff:ff:ff:ff` |
| MAC address of `192.168.66.1` in this capture? | `44:df:65:d8:fe:6c` |

### Task 4 · ICMP and troubleshooting

Internet Control Message Protocol carries diagnostic and error messages. In IPv4, ping sends an Echo Request (type 8) and waits for an Echo Reply (type 0).

```bash
ping -c 4 192.168.11.1
traceroute example.com
```

The ping example shows four replies, 0% loss and an average round-trip time of 10.596 ms. A missing reply alone doesn’t prove a host is down because a firewall can filter ICMP.

Traceroute starts with a TTL of 1 and increases it for each round. When TTL reaches zero, a router can return ICMP Time Exceeded (type 11). In the example, hops 5–7 show `* * *`, yet hop 8 replies. The path continued even though those probes timed out. On Windows I use `tracert`.

| Room question | My answer |
| --- | --- |
| How many data bytes are in the [first Echo Request screenshot](https://cdn-images.tryhackme.com/user-uploads/5f04259cf9bf5b57aed2c476/room-content/5f04259cf9bf5b57aed2c476-1719849226558.png)? | **40**. The separate Linux example uses 56 bytes of data + 8 ICMP + 20 IPv4 = 84 bytes. |
| Which IP field must reach zero? | **TTL** (Time to Live) |

### Task 5 · Routing

| Protocol | How I remember it |
| --- | --- |
| OSPF · Open Shortest Path First | Builds a topology map and calculates paths by cost. |
| EIGRP · Enhanced Interior Gateway Routing Protocol | Cisco-developed protocol using metrics such as bandwidth and delay. |
| BGP · Border Gateway Protocol | Exchanges routes between autonomous systems, including ISPs. |
| RIP · Routing Information Protocol | Prefers fewer hops. |

**Which protocol does the room identify as Cisco proprietary?** EIGRP.

### Task 6 · NAT

Network Address Translation explains how devices can share a public address. In the room’s port-based example (PAT), the router maps `192.168.0.129:15401` to `212.3.4.5:19273`. It uses the mapping to deliver replies to the right device.

| Room question | My answer |
| --- | --- |
| Which public IP does the phone appear to use? | `212.3.4.5` |
| How many thousand connections if each uses a unique translated port? | **65** under the room’s assumption. Real limits depend on port reuse, destinations and router capacity. |

### Task 7 · Closing exercise

**View Site flag** — Pending. The interactive result wasn’t included.

My troubleshooting order is to check the lease, confirm the gateway mapping, then test reachability and inspect the route.

<a id="room-3"></a>

## Room 3 · Networking Core Protocols

### Task 1 · Behind the interface

I wanted to understand what happens when I type a domain, download a file or check my inbox. I used the room transcripts to match each action to a protocol and a server response.

### Task 2 · DNS

The Domain Name System answers different questions depending on the record type. A typical lookup uses UDP 53. DNS also supports TCP 53.

```bash
nslookup www.example.com
tshark -r dns-query.pcapng -n
```

In the capture I can pair each query with its reply using the transaction ID. The A query uses `0x2e0f`, while the AAAA query uses `0x96e1`.

| Record | What I’m looking for |
| --- | --- |
| A | IPv4 address, such as `93.184.215.14` in the sample |
| AAAA | IPv6 address |
| CNAME | Canonical name behind an alias |
| MX | Mail server for the domain |

**Room answers** — IPv6 uses **AAAA**. The email server record is **MX**.

### Task 3 · WHOIS

DNS tells me where a name points. WHOIS shows registration details, such as the registrar and creation date. Contact details may be redacted. I checked the registration date separately from the last update and expiry dates.

| Which domain was registered when? | Creation date |
| --- | --- |
| [x.com](https://www.whois.com/whois/x.com) | `1993-04-02` |
| [twitter.com](https://www.whois.com/whois/twitter.com) | `2000-01-21` |

### Task 4 · HTTP and HTTPS

I use **GET** to retrieve a resource, **POST** to submit data, **PUT** to create or replace a resource at a specific URL and **DELETE** to request its removal.

**What flag is in the lab’s `flag.html`?** Pending. After connecting with `telnet MACHINE_IP 80`, I request the specific path and finish with a blank line.

```http
GET /flag.html HTTP/1.1
Host: MACHINE_IP

```

I check the status line first, then the HTML body. A successful request for `/` can still return a different page from `/flag.html`.

### Task 5 · FTP

File Transfer Protocol uses TCP 21 for commands and a separate data connection for listings and file transfers. The client translates `ls` to `LIST` and `get` to `RETR`. Uploads use `STOR`.

**What is inside `flag.txt`?** Pending. The example downloads `coffee.txt`. For the challenge I open `ftp MACHINE_IP`, use the lab’s anonymous login and enter these commands at the FTP prompt.

```text
ls
type ascii
get flag.txt
quit
```

Back in the local shell, `cat flag.txt` displays the downloaded text. A directory listing alone only tells me the file exists.

### Task 6 · SMTP

Simple Mail Transfer Protocol handles outgoing mail. I followed the order of the conversation in the sample.

1. `HELO` or `EHLO` introduces the client.
2. `MAIL FROM` and `RCPT TO` identify the envelope sender and recipient.
3. `DATA` starts the message. A blank line separates its headers from its body.
4. A single period on its own line ends the message. The server’s `250` response confirms acceptance.

| Room question | My answer |
| --- | --- |
| Which command begins the email contents? | `DATA` |
| What ends the message? | `.` on a line by itself |

### Task 7 · POP3

Post Office Protocol version 3 lets a client retrieve messages. In the example, `STAT` returns `+OK 3 1264`, meaning three messages totalling 1,264 octets. `LIST` gives individual sizes. `RETR` downloads a message, while `DELE` marks it for deletion when the session ends normally with `QUIT`.

| Room question | My answer |
| --- | --- |
| Which server appears in the greeting? | **Dovecot** |
| What flag appears in the fourth message? | Pending. The sample shows `RETR 3`. The lab question needs the body returned by `RETR 4`. |

### Task 8 · IMAP

Internet Message Access Protocol keeps the mailbox on the server. If I mark a message as read on my phone, my laptop can see the same change. I can also move or copy messages between folders.

**Which command retrieves the fourth email?** `FETCH 4 BODY[]`. In a Telnet session, I include a tag so I can match each command to its response.

```text
B SELECT INBOX
C FETCH 4 BODY[]
D LOGOUT
```

### Task 9 · How I remember the mail protocols

When I send an email, SMTP handles delivery. When I open it, POP3 can download a copy or IMAP can synchronise my mailbox. The room’s plaintext transcripts show why these connections need protection.

<a id="room-4"></a>

## Room 4 · Networking Secure Protocols

### Task 1 · What needs protecting?

For an online payment, I want three things. **Confidentiality** keeps the details private. **Integrity** lets the receiver detect changes to the amount in transit. **Authentication** helps my browser verify which server it reached.

### Task 2 · TLS and certificates

Transport Layer Security (TLS) developed from Secure Sockets Layer (SSL). The room traces the progression from SSL 2.0 in 1995 to TLS 1.0 in 1999 and TLS 1.3 in 2018.

A server administrator creates a certificate signing request (CSR). A certificate authority (CA) verifies the request and signs the certificate. My browser checks the trust chain, hostname and validity period. A self-signed certificate needs an independent reason to trust it.

| Room question | My answer |
| --- | --- |
| Which protocol did TLS build on? | **SSL** |
| Which certificates alone cannot establish public trust in a server? | **Self-signed certificates** |

### Task 3 · HTTPS in Wireshark

In the room’s HTTP/1.1 example, the browser establishes TCP and sends the request. With HTTPS, it negotiates TLS before sending that request. I can still see IP addresses, ports, timing and packet sizes. The HTTP path is encrypted.

| Question about the room capture | Reference answer |
| --- | --- |
| How many packets did the room count for negotiation and establishment? | **8** |
| Which packet contains `GET /login` after decryption? | **10** |

These values come from a [published walkthrough](https://www.sharonjebitok.com/networking-networking-secure-protocols-tryhackme). They apply to that capture. Other TLS sessions can use different packet counts.

### Task 4 · Secure email and port reference

| Service | Plain TCP port | Protected option |
| --- | --- | --- |
| Web | HTTP 80 | HTTPS 443 |
| Mail transfer or submission | SMTP 25 for relay | Submission on 465 with implicit TLS or 587 with STARTTLS |
| Mail retrieval | POP3 110 | POP3S 995 |
| Mail synchronisation | IMAP 143 | IMAPS 993 |
| Remote terminal | Telnet 23 | SSH 22 |
| File transfer | FTP 21 for control | SFTP 22, implicit FTPS 990 or explicit FTPS 21 |

**Which of SMTPS, POP3S and IMAP can expose a plaintext login?** **IMAP**, when the session has no TLS protection. I check whether STARTTLS was negotiated before drawing conclusions from the port alone.

### Task 5 · SSH

Secure Shell protects remote terminal sessions. With `ssh username@hostname`, I check the server’s host key and then authenticate. SSH supports passwords, public keys, tunnelling and graphical applications through X11 forwarding with `-X`.

**Which open-source implementation does the room use?** **OpenSSH**.

### Task 6 · SFTP and FTPS

I remember the difference by asking what protects the file transfer. **SFTP** runs over SSH. **FTPS** adds TLS to FTP and keeps separate control and data connections.

In an SFTP session opened with `sftp username@hostname`, I use `get filename` to download and `put filename` to upload.

**View Site flag** — Pending. The interactive result wasn’t included.

### Task 7 · VPN

A Virtual Private Network protects traffic inside a tunnel. A **site-to-site VPN** joins branch networks. A **remote-access VPN** connects an individual device to an organisation’s network.

With a full tunnel, websites usually see the VPN exit address. With split tunnelling, only selected routes use the VPN. I still use HTTPS because the VPN tunnel ends at the VPN gateway.

**What connects remote company offices to the main branch?** **VPN**, specifically a site-to-site VPN.

### Task 8 · Wireshark challenge

The room pairs `Documents/randy-chromium.pcapng` with a matching browser session key log, `Documents/ssl-key.log`. The capture records what crossed the network. The session secrets let Wireshark interpret protected application data for the matching lab session.

**What password did the user submit?** The pasted material contains the setup instructions only. I’ve kept passwords and session secrets out of these notes.

## My end-to-end recap

When I open TryHackMe on a new Wi-Fi network, DHCP supplies my settings. DNS resolves the name. For a remote destination, ARP helps me reach the local gateway. Routers forward packets, and my home router may translate the source address and port. In the room’s HTTPS example, TCP establishes the connection, TLS protects the exchange and HTTP asks for the page.

That gives me a way to narrow down a problem. If a name resolves and TCP connects but the browser reports a certificate error, I’d check the certificate’s hostname, dates and trust chain next.
