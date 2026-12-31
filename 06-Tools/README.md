# Module 6 · Tools

[← Cyber Security 101](../README.md)

In Module 5, I learned how packets travel across a network. Here’s how I choose a tool depending on what I want to find out.

| My question | Tool |
| --- | --- |
| What traffic can I see from the terminal? | [tcpdump](#tcpdump) |
| Which services are reachable on my lab machine? | [Nmap](#nmap) |
| What’s inside a packet? | [Wireshark](#wireshark) |
| Did a login succeed after repeated failures? | [Splunk](#splunk) |
| What did my browser send when I clicked Next? | [Burp Suite](#burp-suite) |

## tcpdump

tcpdump is a command-line packet capture tool. I can watch traffic on a network interface or read packets from a saved capture file.

```bash
tcpdump -nn -r lab.pcap 'port 53'
```

This example reads a saved capture (`-r`) and keeps IP addresses and port numbers numeric (`-nn`). The filter shows packets with source or destination port 53, commonly used for DNS.

**What I look for** — In a typical DNS lookup, the query goes to port 53 and the reply comes back from port 53. The `>` symbol in tcpdump points from the sender to the receiver.

### How do I save a short capture?

On my own Linux lab machine, I list the interfaces first. I replace `eth0` with the interface carrying the traffic I want to study and choose a fresh filename.

```bash
tcpdump -D
sudo tcpdump -i eth0 -c 20 -w dns.pcap 'udp port 53'
tcpdump -nn -r dns.pcap
```

The second command writes packets to a file, so the terminal can look quiet. The limit is **20 matching packets**, not 20 seconds. If there are fewer, I press Ctrl+C and read what was saved. I keep raw captures private because even a DNS query can reveal a domain someone visited.

### Which packets does my filter include?

These examples use a general capture called `lab.pcap` and sample addresses. I substitute the addresses from my file.

| Question | Filter |
| --- | --- |
| Which packets came from the client? | `src host 192.0.2.10` |
| Which UDP packets went to the DNS service? | `udp dst port 53` |
| Which UDP packets came back from that port? | `udp src port 53` |

To keep both directions for one client across two ports, I group the alternatives.

```bash
tcpdump -nn -r lab.pcap 'host 192.0.2.10 and (port 53 or port 443)'
```

Without the parentheses, tcpdump evaluates `and` and `or` left to right. That would let port 443 traffic from unrelated hosts into my results.

### Did the resolver answer this query?

```bash
tcpdump -nn -tttt -r dns.pcap 'udp port 53'
```

Illustrative output with the date and trailing byte counts omitted

```text
10:15:00.100000 IP 192.0.2.10.53001 > 192.0.2.53.53: 4217+ A? example.test.
10:15:00.124000 IP 192.0.2.53.53 > 192.0.2.10.53001: 4217 1/0/0 A 198.51.100.7
```

I read the last number after each IPv4 address as the port. The query asks for an IPv4 address (`A?`). The reply reverses the endpoints, including client port `53001`, and repeats transaction ID `4217`. Together those clues pair the lines.

The answer is `198.51.100.7`. The timestamps are **24 ms apart** at the capture point. That interval includes network travel as well as resolver processing.

### Did the TCP connection open?

Using a general capture, I narrow the output to one server and one client port.

```bash
tcpdump -nn -r lab.pcap 'tcp and host 198.51.100.7 and port 443 and port 51000'
```

Here’s a simplified example of the opening packets.

| Direction | Flags | What happened |
| --- | --- | --- |
| Client 51000 → server 443 | `[S]` | The client sends SYN to start the connection. |
| Server 443 → client 51000 | `[S.]` | The server replies with SYN and ACK. |
| Client 51000 → server 443 | `[.]` | The client acknowledges the server’s SYN. |

The dot means ACK. I check the order because ACK also appears later during data transfer. This sequence shows a TCP handshake. I still need separate evidence to tell whether TLS succeeded or the page loaded.

### Why is the output empty?

If I can’t find a reply, I work backwards from the saved file.

```bash
tcpdump -nn -r lab.pcap -c 10
tcpdump -nn -r lab.pcap 'host 192.0.2.10'
tcpdump -nn -r lab.pcap 'host 192.0.2.10 and port 53'
```

1. **Check the file.** Do the first ten packets look like the right network and time window?
2. **Check the direction.** A filter like `dst port 53` hides typical replies. Removing `dst` lets me see both directions.
3. **Check what was recorded.** If I saved only UDP port 53 traffic, I can’t recover TCP packets by changing the read filter. For a fresh capture I check the interface and start recording before the lookup.

If I only see the query, I write “No matching reply visible in this capture.” The capture may have stopped before the response arrived.

[Command options](https://man7.org/linux/man-pages/man1/tcpdump.1.html) · [Filter syntax](https://man7.org/linux/man-pages/man7/pcap-filter.7.html)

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

**[Wireshark · The Basics](Wireshark.md)** — Inspect a 58,620-packet capture, trace an HTTP response and extract a JPEG. The [navigation exercises](Wireshark.md#packet-navigation) include answers you can reveal after trying each task.

**[Task 5 · Packet filtering](Wireshark.md#packet-filtering)** — Choose a filter by protocol, port or IP, then [try frames 4 and 33790](Wireshark.md#practice-with-exercisepcapng) to count HTTP packets and read the server’s response.

**[Mini lab · Why did checkout take two seconds?](Wireshark.md#why-did-checkout-take-two-seconds)** — Use a 13-frame sample trace to time DNS and TCP, match two HTTP replies and explain why the browser showed an error despite a 200 OK. No download required.

## Splunk

Wireshark helps me inspect packets. To find out whether a user actually signed in, I’d start with the application’s authentication logs. Splunk lets me search those logs across hosts and turn individual events into a timeline or a summary.

In **Search & Reporting**, I pick a time range and write a query in **SPL** (Search Processing Language). Each pipe (`|`) passes the results to the next command.

### How I find the right logs

If my lab stores authentication events in an index called `auth`, I start with the last 15 minutes.

```spl
index=auth earliest=-15m latest=now
| table _time host source sourcetype _raw
```

I check the event time (`_time`), the host, where the event came from (`source`) and the data format (`sourcetype`). I read the original event (`_raw`) to see how it records the username, IP address and login outcome. If the search is empty, I check the index name, my access and the time range first.

### How I read an SPL pipeline

| Command | What I use it for |
| --- | --- |
| `makeresults count=6` | Create six temporary results for practice. |
| `streamstats count AS attempt` | Number the results in the order they arrive. |
| `eval` | Create or change a field, such as the outcome of each attempt. |
| `sort 0 + _time` | Put all results in chronological order. The `0` removes the usual row limit. |
| `table` | Keep only the columns I want to inspect. |
| `where` | Keep rows that match a condition. |
| `stats count BY user` | Collapse the events into one row per user with an event count. |

### Mini lab · Did the user eventually get in?

I can paste this example into Splunk without uploading a file. It generates six sample events, one minute apart.

```spl
| makeresults count=6
| streamstats count AS attempt
| eval _time=_time-(6-attempt)*60
| eval user=if(attempt<=4,"alex","sam"), src_ip=if(attempt<=4,"192.0.2.10","192.0.2.20")
| eval outcome=if(attempt=4 OR attempt=6,"success","failure")
| sort 0 + _time
| table _time user src_ip outcome
```

Reading from oldest to newest, I expect three failures followed by a success for Alex. Sam has one failure followed by a success.

**Who had the most failures?** I append these lines to the same search.

```spl
| where outcome="failure"
| stats count AS failures BY user src_ip
| sort - failures
```

| user | src_ip | failures |
| --- | --- | ---: |
| alex | 192.0.2.10 | 3 |
| sam | 192.0.2.20 | 1 |

**What the summary hides** — The filter removed both successful logins. To check what happened after Alex’s third failure, I replace the three appended lines with `| where user="alex"`. That brings the fourth event back into view.

Before escalating, I’d check whether Alex recognises the device and what the account did next. A few failed attempts followed by a successful login could also mean someone mistyped their password.

### Practice · Can I keep the timeline and the counts?

I run the original six-event search again and append the following lines instead of filtering out successful logins.

```spl
| eval failed=if(outcome="failure",1,0)
| streamstats sum(failed) AS failures_so_far BY user src_ip
| table _time user src_ip outcome failures_so_far
```

**My self-check** — The six counts should read `1, 2, 3, 3, 1, 1`. Alex’s success adds zero, so the fourth row still shows three failures. Sam’s first attempt starts a separate count because the user and IP pair changes.

I keep the oldest event first because `streamstats` works in row order. This counts all failures so far for each pair. A success doesn’t reset the count, so I can’t use it to measure a streak of consecutive failures.

### How many failures did each user have by the end?

For each exercise below, I start fresh with the six-event mini lab and append just that exercise’s SPL after `table _time user src_ip outcome`.

```spl
| eval failed=if(outcome="failure",1,0)
| streamstats sum(failed) AS so_far BY user src_ip
| eventstats sum(failed) AS final_total BY user src_ip
| table user outcome so_far final_total
```

Alex’s first row shows `1` under `so_far` and `3` under `final_total`. On the fourth row both show `3`. [eventstats](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/10.6/search-commands/eventstats) puts the group total on every row, so it includes failures that happened later. I use the running count when I need to know what was visible at the time.

### Did a successful login break the streak?

I change Alex’s second attempt to a success so I can see the counter restart. I filter to Alex first because the reset applies to all accumulated statistics in this search.

```spl
| where user="alex"
| streamstats count AS step
| eval outcome=if(step=2,"success",outcome)
| eval failed=if(outcome="failure",1,0)
| streamstats reset_before=(failed=0) sum(failed) AS streak
| table step outcome streak
```

| Step | Outcome | Streak |
| ---: | --- | ---: |
| 1 | failure | 1 |
| 2 | success | 0 |
| 3 | failure | 1 |
| 4 | success | 0 |

I count two failures overall. The longest uninterrupted run is only one. [reset_before](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/9.4/search-commands/streamstats) clears the counter before processing each success.

### How long did each user take to sign in?

```spl
| eval failure_time=if(outcome="failure",_time,null())
| eval success_time=if(outcome="success",_time,null())
| stats min(failure_time) AS first_failure min(success_time) AS first_success BY user src_ip
| where first_success>first_failure
| eval seconds=first_success-first_failure
| table user src_ip seconds
| sort - seconds
```

I expect **180 seconds for Alex** and **60 seconds for Sam**. Alex’s four attempts span three one-minute gaps. I subtract the numeric timestamps before formatting them.

This shortcut works here because each user has one successful login at the end. If the first success came before the first failure, the filter would drop that pair even if a later login succeeded.

### Was one IP associated with several accounts?

I keep the four failed attempts and simulate both users sharing one public IP.

```spl
| where outcome="failure"
| eval src_ip="192.0.2.10"
| stats count AS failures dc(user) AS accounts values(user) AS users BY src_ip
```

I expect one row with **4 failures across 2 accounts** (`alex` and `sam`). [dc(user)](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/9.3/statistical-and-charting-functions/aggregate-functions) counts each username once, even when Alex retries.

**My self-check** — If I remove the `eval src_ip` line, I get two rows. The first IP has three failures and the second has one. Each IP now has one account. Before treating a shared address as suspicious, I’d check whether both users were on the same office network or VPN.

[Splunk reference · Generating sample events with makeresults](https://help.splunk.com/en/splunk-cloud-platform/search/search-reference/10.3.2512/search-commands/makeresults)

### Web log lab · Which requests failed?

I want to find out why a checkout page looks unreliable. I can run this search in **Search & Reporting** without an index or a log upload. It creates six fictional requests, ten seconds apart. The first one starts at the beginning of the previous minute.

```spl
| makeresults count=6
| streamstats count AS request_id
| eval _time=relative_time(now(),"-1m@m")+(request_id-1)*10
| eval path=if(request_id=2 OR request_id=5,"/cart","/checkout")
| eval code=case(request_id=3 OR request_id=4,"503",request_id=6,"-",true(),"200")
| eval log_line="GET ".path." HTTP/1.1 ".code
| fields _time request_id log_line
| rex field=log_line "^GET (?<endpoint>[^ ]+) HTTP/1[.]1 (?<status>[0-9]{3})$"
| table _time request_id log_line endpoint status
```

I use [rex](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/rex) to extract fields from text. In `GET /checkout HTTP/1.1 503`, the first named group captures `/checkout` and the second captures `503`.

**Try it** — Look at request 6. I can read `/checkout` in the log, yet both extracted fields are blank. The final dash fails the three-digit check, so the whole pattern fails to match.

### Why did one checkout request disappear?

If I group by `endpoint` now, the sixth request drops out of the summary. I replace the `rex` and `table` lines above with these lines so each field can match independently.

```spl
| rex field=log_line "^GET (?<endpoint>[^ ]+)"
| rex field=log_line " HTTP/1[.]1 (?<status>[0-9]{3})$"
| eval result=case(isnull(status),"unknown",match(status,"^5"),"server_error",true(),"other")
| table _time request_id endpoint status result
```

I expect **four checkout requests** and **two cart requests**. Request 6 now has an endpoint and an `unknown` result. I’d check the original logging system before deciding whether that request succeeded or failed.

For each exercise below, start with this corrected search and append just the block for that exercise.

### What percentage of checkout requests returned a server error?

```spl
| stats count AS requests count(status) AS known count(eval(result="server_error")) AS errors BY endpoint
| eval missing=requests-known
| eval error_pct=if(known>0,round(100*errors/known,1),null())
| sort - errors
```

| endpoint | requests | known | errors | missing | error_pct |
| --- | ---: | ---: | ---: | ---: | ---: |
| /checkout | 4 | 3 | 2 | 1 | 66.7 |
| /cart | 2 | 2 | 0 | 0 | 0 |

I can confirm two server errors among three known checkout responses. Dividing by all four requests gives 50%, which answers a different question. Keeping `missing` visible tells me how much data I still need. If every status is missing, I leave the rate blank.

### Did the errors happen together?

```spl
| eval window=_time
| bin window span=30
| eventstats count(eval(result="server_error")) AS errors_in_window BY window endpoint
| where errors_in_window>0
| sort 0 + _time
| table _time request_id endpoint status result errors_in_window
```

I copy the timestamp before using [bin](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.0/search-commands/bin) so I can still see the exact request times. The copy holds Unix seconds, so `span=30` groups requests into 30-second intervals. [eventstats](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.1/search-commands/eventstats) adds the group count to each matching row.

**Prediction** — Requests 3 and 4 returned 503 at seconds 20 and 30. They're only ten seconds apart, but each falls in a different interval. I expect rows 1, 3, 4 and 6, each showing one error in its group. The cart rows disappear because their endpoint had no server errors.

**Change one thing** — With `span=60`, the same four rows each show two errors. A rule looking for two errors in a fixed interval would give different answers here. I’d include the exact timestamps in my investigation notes and check the checkout service logs around both requests.

### Can I catch both errors across the boundary?

I append this block to the corrected web search above. I use a 15-second [rolling window](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/9.3/search-commands/streamstats) and read events from oldest to newest.

```spl
| where result="server_error"
| sort 0 + _time
| streamstats time_window=15s count AS recent_errors BY endpoint
| where recent_errors>=2
| table _time endpoint request_id recent_errors
```

Only request **4** should appear. Its window includes request 3, ten seconds earlier. With `time_window=5s`, I expect no matches. Both errors still happened, even though the shorter window never counted them together.

### Cloud audit lab · Who accessed the reports bucket?

A teammate sees eight log rows and asks whether someone downloaded eight files. I want to check what each row represents first. These fictional events use simplified fields and run without a cloud account or an index.

```spl
| makeresults count=8
| streamstats count AS row_no
| eval event_id=if(row_no=4,3,row_no)
| eval _time=relative_time(now(),"-10m@m")+event_id*30
| eval actor=if(event_id<=5,"maya","backup-role")
| eval bucket=if(event_id=8,"archive","reports")
| eval operation=if(event_id=1,"ListBucket","GetObject")
| eval outcome=if(event_id=2 OR event_id=3,"denied","allowed")
| eval object_key=case(event_id=1,null(),event_id<=5,"jan.csv",event_id=6,"feb.csv",true(),"mar.csv")
| table _time row_no event_id actor bucket operation outcome object_key
```

**First check** — Rows 3 and 4 have the same event ID and timestamp. Row 1 lists a bucket and has no object key. Row 8 belongs to a different bucket.

For each cloud exercise below, append only that exercise’s block to the original eight-row search.

### Which event appears twice?

```spl
| stats count AS copies values(row_no) AS rows BY event_id
| where copies>1
```

I expect event **3** with two copies, from rows **3 and 4**. In this sample the same event was collected twice. I can use `dedup event_id` because each distinct request here has its own ID. With real logs I’d verify the ID scope and compare the records before dropping a copy.

### How many reads were allowed?

```spl
| dedup event_id
| where bucket="reports" AND operation="GetObject"
| stats count AS attempts count(eval(outcome="denied")) AS denied count(eval(outcome="allowed")) AS allowed BY actor
| sort 0 - attempts
```

| actor | attempts | denied | allowed |
| --- | ---: | ---: | ---: |
| maya | 3 | 2 | 1 |
| backup-role | 2 | 0 | 2 |

Eight rows become seven distinct events. Removing the listing and the archive request leaves five reads. Three were allowed. The sample has no transfer size or completion details.

### Did the same identity get access later?

```spl
| dedup event_id
| where bucket="reports" AND operation="GetObject"
| sort 0 + _time
| eval denial_time=if(outcome="denied",_time,null())
| streamstats max(denial_time) AS last_denial BY actor bucket object_key
| where outcome="allowed" AND isnotnull(last_denial)
| eval gap_seconds=_time-last_denial
| table actor bucket object_key event_id gap_seconds
```

I expect **maya** on `reports/jan.csv` at event **5**, exactly **60 seconds** after event 3. Grouping by all three fields keeps a denial on one file from being paired with access to another. This search returns every later allowed read with a prior denial in the sample.

### Can two objects have the same name?

This time I keep both buckets.

```spl
| dedup event_id
| where operation="GetObject" AND outcome="allowed"
| eval object_path=bucket."/".object_key
| stats count AS reads dc(object_key) AS names dc(object_path) AS paths values(object_path) AS objects BY actor
```

For `backup-role` I expect **3 reads, 2 names and 3 paths**. Both `reports/mar.csv` and `archive/mar.csv` end in the same name. Counting just the key hides one object. Maya has one read, one name and one path.

### What would I put in the investigation note?

> The reports bucket recorded three distinct allowed GetObject requests. Maya’s request for jan.csv was allowed 60 seconds after the second distinct denial. The backup role read two other keys in reports. The sample doesn’t explain why Maya’s access changed or how many bytes were transferred.

**Next check** — I’d compare the session identifiers and permission changes around events 3 and 5, then check transfer logs for the response size.

**Test the conclusion** — In the cloud lab, insert this line immediately before the original `table` command and rerun the denial timeline.

```spl
| eval object_key=if(event_id=5,"apr.csv",object_key)
```

The timeline should now be empty. Maya still has one allowed read, but it’s for a different file. If the query still returns Maya, I’d check whether `object_key` is missing from the grouping.

## Burp Suite

I use Burp Proxy to match a browser action to its HTTP request and response. In Repeater, I can change one query parameter and compare the results.

**[Burp Suite · The Basics](Burp-Suite.md)** — Read a catalogue request, distinguish interception from recording and [try the pagination exercise](Burp-Suite.md#repeater-exercise) to see why three successful responses can tell different stories.

### More Burp Suite practice

| Question | Exercise |
| --- | --- |
| Which request loaded the products? | [Scope and site map](Burp-Suite.md#scope-and-site-map) |
| Why does a search term contain `%26`? | [Decoder](Burp-Suite.md#decoder) |
| Can equal-length responses contain different results? | [Comparer](Burp-Suite.md#comparer) |
| Why did clicking Next clear the search? | [Investigate a missing query parameter](Burp-Suite.md#practice--where-did-my-search-go) |
