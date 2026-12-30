# Wireshark · The Basics

[← Module 6 · Tools](README.md#wireshark) · [TryHackMe room](https://tryhackme.com/room/wiresharkthebasics)

My starting point was a capture with **58,620 packets**. I wanted to see how much I could learn from the file itself before opening a single packet.

## Capture basics

I use Wireshark to investigate slow connections, check unexpected hosts or ports, and see how protocols work. It reads traffic without changing the packets on the network. It can flag unusual behaviour, but it isn't an intrusion detection system. I still need to check what happened.

### What do I capture?

On the start screen, I pick an interface. On Linux, `lo` carries traffic within the machine, while names like `eth0` and `ens33` can identify Ethernet interfaces. I use the toolbar’s blue fin to start, red square to stop and green restart button to start again. The status bar shows packet counts and the active profile.

| When | Example | What happens |
| --- | --- | --- |
| Before capture | `tcp port 80` | The capture filter keeps only TCP traffic involving port 80. |
| During review | `tcp.port == 80` | The display filter shows matching packets. Clearing it brings the other captured packets back. |

I can open a saved PCAP or PCAPNG through **File → Open**, drag it into Wireshark or double-click a recent file. To combine two captures, I open the first, choose **File → Merge**, select the second and save the result under a new name.

### What can the file tell me?

In `Exercise.pcapng`, I open **Statistics → Capture File Properties**. This shows the file hashes, capture times, interfaces, statistics and file comments. A file comment applies to the whole capture. A packet comment belongs to one frame.

<details>
<summary>Check my answers · File properties</summary>

| Field | Value |
| --- | --- |
| Capture file comment | `TryHackMe_Wireshark_Demo` |
| Total packets | `58620` |
| SHA-256 of the capture | `f446de335565fb0b0ee5e5a3266703c778b2f3dfad7efeaeccb2da5641a6d6eb` |

</details>

### How do I read the screen?

I select a row in **Packet List**, expand a field in **Packet Details**, then look at the highlighted hex bytes and ASCII in **Packet Bytes**. Double-clicking a packet opens it in a separate window.

**View → Coloring Rules** lets me save rules in my profile. I can also temporarily colour a conversation from the right-click menu. **Colorize Packet List** toggles the colours. A colour tells me a rule matched. I check the fields before deciding what it means.

## Packet dissection

A dissector decodes bytes into labelled fields. Wireshark can also use custom dissectors. The rows in Packet Details don't map one-to-one to the seven OSI layers. **Frame** describes the capture, and reassembly describes how pieces fit together.

### What changed between packets 1 and 38?

I press **Ctrl + G**, enter `1` and check the TCP flags. The client `145.254.160.237:3372` sends a SYN to `65.208.228.223:80` to start a connection. In frame 38 the addresses and ports are reversed. The server is sending data back.

| What I expand in frame 38 | What I look for |
| --- | --- |
| Frame | Arrival time and total frame length |
| Ethernet II · Layer 2 | Source and destination MAC addresses on this link |
| Internet Protocol Version 4 · Layer 3 | Source and destination IPs and Time to Live (TTL). Each forwarding router reduces TTL. |
| Transmission Control Protocol · Layer 4 | Ports, sequence number, flags and TCP segment length |
| Reassembled TCP Segments | Which segments contributed to this message |
| Hypertext Transfer Protocol · Layer 7 | Response headers including the ETag, which identifies a resource version for cache validation |
| eXtensible Markup Language | The decoded application content below HTTP |

### Why are there three different sizes?

The whole frame is **478 bytes**. In this packet, Ethernet takes 14 bytes, IPv4 takes 20 and TCP takes 20. That leaves **478 − 14 − 20 − 20 = 424 bytes** of TCP payload. Header sizes can change, so I check **TCP Segment Len** on each packet.

Wireshark also shows **18,364 bytes** under Reassembled TCP. That combines data from **14 segments**. Reassembly is normal when a message spans multiple segments.

<details>
<summary>Check my answers · Packet 38</summary>

| Question | Answer |
| --- | --- |
| Markup language below HTTP | eXtensible Markup Language (XML) |
| Arrival date (MM/DD/YYYY) | `05/13/2004` |
| IPv4 TTL | `47` |
| TCP payload in bytes | `424` |
| HTTP ETag | `9a01a-4696-7e354b00` |

</details>

## Packet navigation

Every frame has a unique number within the capture. If I know the number, I use **Ctrl + G**. If I only know the content, I use **Ctrl + F**.

### 1. Find Artist 1 from a fragment

I open **Edit → Find Packet**, choose **Packet Details** and **String**, enter `r4w` and click **Find**. I expand the matching field to read the full artist name.

Two choices matter when a search comes back empty.

- **Where to search** — Packet List searches the summary, Packet Details searches decoded fields and Packet Bytes searches the underlying data.
- **What to match** — String finds text, Hex finds byte sequences, Regex matches a pattern and Display Filter tests a condition such as `http`. For text, I also check the case sensitivity setting.

### 2. Follow the comment on packet 12

I jump to frame `12` and expand **Packet comments**. The note points to frame `39765`. There I select the **JPEG** entry in Packet Details, right-click **Export Packet Bytes** and save the selected image as `image.jpg` on the lab desktop.

```bash
cd ~/Desktop
md5sum image.jpg
```

The first part of the output is the MD5 requested by the lab. I hash the extracted JPEG. Hashing the entire capture or exporting the whole frame would give a different result.

### 3. Find the alien’s name

I open **File → Export Objects → HTTP**, look for `.txt` or `text/plain` and preview the text or save it and read it in a text editor.

| What I want to keep | What I use |
| --- | --- |
| A temporary bookmark | **Ctrl + M** toggles a mark. Marked rows normally appear black and marks disappear when I close the capture. |
| A note for the next analyst | Add a packet comment and save the PCAPNG file. |
| Selected frames with their headers | **File → Export Specified Packets** and choose the marked packets. |
| A transferred file | **File → Export Objects** for supported protocols such as HTTP, SMB, TFTP, IMF and DICOM. |

### 4. Count warnings

I clear the display filter, open **Analyze → Expert Information** and read the total for **Warning**. Counting the grouped rows can undercount repeated events.

| Severity | Colour | Meaning |
| --- | --- | --- |
| Chat | Blue | Ordinary protocol activity |
| Note | Cyan | Something worth checking, such as an application response code |
| Warning | Yellow | A possible problem |
| Error | Red | A decoding or protocol problem, such as a malformed packet |

Groups describe the kind of finding, such as **Checksum**, **Deprecated**, **Malformed** or **Comment**. A warning can flag harmless behaviour (false positive), and a real issue can go unflagged (false negative).

To compare an event with server logs, I use **View → Time Display Format → UTC Date and Time of Day**. A relative timestamp like `4.846969` tells me how many seconds elapsed since capture began. UTC gives me a common clock across systems.

<details>
<summary>Check my answers · Navigation</summary>

| Exercise | Expected result |
| --- | --- |
| Artist 1 in frame 43362 | `r4w8173` |
| MD5 of the exported JPEG | `911cd574a42865a956ccde2d04495ebf` |
| Alien’s name | `Packetmaster` |
| Warning count in the room | `1636` |

</details>

## Packet filtering

**Task 5** starts with the same 58,620 packets in `Exercise.pcapng`. I use the display filter bar above the packet list and press **Enter**. Clearing it with **X** restores every captured packet. Traffic excluded by a capture filter before recording is unavailable.

### Which filter answers my question?

| I want to see | Display filter |
| --- | --- |
| Packets Wireshark decoded as HTTP | `http` |
| DNS or ARP traffic | `dns or arp` |
| All TCP or all UDP packets, separately | `tcp` or `udp` |
| TCP traffic using port 80 or 443 at either end | `tcp.port == 80 or tcp.port == 443` |
| UDP traffic using port 53 at either end | `udp.port == 53` |
| Either direction for one IPv4 address | `ip.addr == 192.168.1.2` |
| Only packets from that address | `ip.src == 192.168.1.2` |
| Only packets to that address | `ip.dst == 192.168.1.2` |

**Why do the counts differ?** Frame 1 from the earlier exercise is a TCP SYN to port 80. It matches `tcp.port == 80` before the client has sent any HTTP data. The `http` filter skips that handshake packet. HTTP can also travel over other ports.

### Build a filter from a field

When I forget the syntax, I select a field in **Packet Details** and right-click it. The field I choose determines what Wireshark matches.

- **Apply as Filter → Selected** runs the query immediately.
- **Prepare as Filter → Selected** puts it in the bar so I can edit it first. I can add a second field with **…and Selected** or **…or Selected**, then press **Enter**.
- **Apply as Column** puts a field beside each packet. I use this on **IPv4 → Time to Live** to compare TTL values without opening every row. I can hide the column by right-clicking a column heading.

For example, `http and ip.src == 65.208.228.223` shows HTTP packets sent by the server from frame 38. Replacing `ip.src` with `ip.addr` includes HTTP packets in both directions. Using `or` instead of `and` would also include unrelated HTTP traffic and non-HTTP packets from that source.

### Follow a conversation

I start with a packet in the list and choose the right-click option that fits the question.

| My question | Action | What changes |
| --- | --- | --- |
| Which packets went between these endpoints? | **Conversation Filter → TCP** | Only packets matching the address and port pair remain visible, in both directions. |
| What else happened around the same time? | **Colorize Conversation** | Related rows stand out while surrounding traffic stays visible. |
| What did the browser ask for and what came back? | **Follow → HTTP Stream** | A separate window shows the reconstructed exchange. Wireshark also applies a stream filter. |

In Follow Stream, client data is red and server data is blue by default. I can also follow TCP or UDP when available. The capture needs readable application data for me to see the message text. Following an encrypted stream alone won't decrypt it.

After closing the window, I clear the stream filter with **X**. To undo temporary highlighting, I use **View → Colorize Conversation → Reset Colorization**.

### Practice with Exercise.pcapng

**Frame 4 · Which packets contain HTTP?**

1. Press **Ctrl + G**, type `4` and press **Enter**.
2. In Packet Details, right-click the **Hypertext Transfer Protocol** heading itself and choose **Apply as Filter → Selected**. Selecting a field inside it would make the query more specific.
3. Read the query in the filter bar. At the bottom, record **Displayed** separately from the total packet count.

<details>
<summary>Check the query and packet count</summary>

1. Filter query — `http`
2. Displayed packets — `1089` out of `58620`

</details>

**Frame 33790 · What did the server return?**

1. Clear the filter with **X**. Press **Ctrl + G** and jump to `33790`.
2. Right-click the packet and select **Follow → HTTP Stream**.
3. Search for `artist` in the server responses. Count the artist entries and read the second name exactly as written. The number of packets in the stream answers a different question.

<details>
<summary>Check the artist count and name</summary>

3. Total artists — `3`
4. Second artist — `Blad3`

</details>

[Lab walkthrough used to cross-check answers](https://kevinovitz.github.io/TryHackMe_Writeups/wiresharkthebasics/wiresharkthebasics/)

## Why did checkout take two seconds?

The browser shows an error after a long pause. Did the name lookup take too long? Did the connection open? Or did the browser wait for an HTTP reply?

This **synthetic trace** is a paper exercise. The frame numbers belong only to this table. I can solve it here and reuse the display filters on a similar plaintext HTTP capture in Wireshark.

| Frame | Time (s) | From → To | What I see |
| ---: | ---: | --- | --- |
| 1 | 0.000 | Client → Resolver | DNS query A checkout.test, ID 0x0042 |
| 2 | 0.018 | Resolver → Client | DNS reply 0x0042, A 192.0.2.20 |
| 3 | 0.020 | Client → Shop | TCP 51000 → 80, SYN |
| 4 | 0.042 | Shop → Client | TCP 80 → 51000, SYN/ACK |
| 5 | 0.043 | Client → Shop | TCP 51000 → 80, ACK |
| 6 | 0.045 | Client → Shop | HTTP GET /checkout |
| 7 | 0.047 | Client → Shop | TCP 51001 → 80, SYN |
| 8 | 0.061 | Shop → Client | TCP 80 → 51000, ACK for the GET |
| 9 | 0.069 | Shop → Client | TCP 80 → 51001, SYN/ACK |
| 10 | 0.070 | Client → Shop | TCP 51001 → 80, ACK |
| 11 | 0.071 | Client → Shop | HTTP GET /logo.svg on 51001 |
| 12 | 0.105 | Shop → Client | HTTP 200 OK on 51001 |
| 13 | 2.045 | Shop → Client | HTTP 503 Service Unavailable on 51000 |

The shop is `192.0.2.20`. Times are relative to frame 1. Each HTTP message fits in one frame. Before checking the answers, pick the reply that belongs to frame 6.

### Did DNS cause the wait?

```wireshark
dns.qry.name == "checkout.test" && dns.id == 0x0042
```

I check the name, transaction ID and reversed endpoints together. IDs can repeat. In the reply, I expand **Answers** and compare the A record with the destination of the next SYN.

<details>
<summary>Check the lookup time</summary>

Frames 1 and 2 are 18 ms apart. Frame 3 goes to the returned address, 192.0.2.20. The two-second pause comes later.

</details>

### Which connection carried checkout?

```wireshark
ip.addr == 192.0.2.20 && tcp.port == 80
```

This shows both connections. To isolate checkout in this example, I add `&& tcp.port == 51000`. In a longer capture I select the GET, expand **Transmission Control Protocol** and apply the **Stream index** as a filter. That keeps later connections that reuse a port out of my results.

<details>
<summary>Check the handshake and the extra SYN</summary>

Frames 3–5 complete the handshake in 23 ms (0.043 − 0.020). Frame 7 starts a separate connection from port 51001. Counting both SYNs as retries would give the wrong diagnosis.

</details>

### Why did I see a 200 before the error?

```wireshark
http.request || http.response
```

I select the checkout GET and look for **Response in frame** under HTTP when Wireshark has linked the messages. If that field is missing, I inspect the stream and check the request order.

<details>
<summary>Match the two replies</summary>

| Request | Reply | Elapsed |
| --- | --- | ---: |
| Frame 6 · /checkout | Frame 13 · 503 | 2,000 ms |
| Frame 11 · /logo.svg | Frame 12 · 200 | 34 ms |

Frame 8 acknowledges receipt of TCP data. It says nothing about whether the shop processed the order. The first HTTP response in the packet list belongs to the logo.

</details>

### What would I report?

To measure the gap in Wireshark, I set the checkout GET as a time reference and use the time display relative to the reference. I read the timestamp on its matching reply. Subtracting the previous displayed packet's time could accidentally measure from the logo response.

> The client received a 503 two seconds after sending GET /checkout. DNS took 18 ms and the TCP handshake took 23 ms. A separate request for /logo.svg succeeded in 34 ms. Most of the observed wait was between the checkout request and its response.

**Next check** — I would use the actual capture timestamp and a request ID, if available, to compare gateway and application logs. The trace alone cannot tell me which component produced the 503 or how much time it spent processing the request.

**What if the site uses HTTPS?** Without decryption, I can still inspect TCP timing for HTTPS over TCP. The path and HTTP status are encrypted. An empty HTTP filter alone does not tell me whether checkout succeeded.
