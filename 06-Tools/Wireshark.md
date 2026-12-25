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
