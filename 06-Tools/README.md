# Module 6 · Tools

[← Cyber Security 101](../README.md)

In Module 5, I learned how packets travel across a network. Here’s how I choose a tool depending on what I want to find out.

| My question | Tool |
| --- | --- |
| What traffic can I see from the terminal? | [tcpdump](#tcpdump) |
| Which services are reachable on my lab machine? | [Nmap](#nmap) |
| What’s inside a packet? | [Wireshark](#wireshark) |

## tcpdump

tcpdump is a command-line packet capture tool. I can watch traffic on a network interface or read packets from a saved capture file.

```bash
tcpdump -nn -r lab.pcap 'port 53'
```

This example reads a saved capture (`-r`) and keeps IP addresses and port numbers numeric (`-nn`). The filter shows packets with source or destination port 53, commonly used for DNS.

**What I look for** — In a typical DNS lookup, the query goes to port 53 and the reply comes back from port 53. The `>` symbol in tcpdump points from the sender to the receiver.

## Nmap

Nmap stands for Network Mapper. It sends probes to discover hosts and check which ports are reachable. I use it only on machines I have permission to test.

| Port state | How I read it |
| --- | --- |
| Open | An application is listening on that port. |
| Closed | The port is reachable, but no application is listening. |
| Filtered | A firewall or another network filter prevents Nmap from telling whether the port is open or closed. |

**What I keep in mind** — If I see `80/tcp open http`, I know TCP port 80 is open. The service name can come from the usual port assignment, so I’d need more evidence to confirm it’s HTTP.

## Wireshark

Wireshark is a graphical packet analyser. I can open the same `lab.pcap` file and inspect individual packets in three panes.

- **Packet List** shows one row per packet, including the time, source, destination and protocol.
- **Packet Details** lets me expand layers such as IP, UDP and DNS.
- **Packet Bytes** shows the raw bytes of the selected packet.

To follow a DNS lookup, I enter `dns` in the display filter bar. I select a query, expand **Domain Name System** and check the requested name. Then I look for the matching response and check the **Answers** section for the returned address.

A display filter only changes which packets I see. Clearing it brings the full capture back into view.
