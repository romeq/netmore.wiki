For every scanner it sees, NetMore answers what was sent, what it resulted in and where
it came from (see [Home](Home)). It also monitors SSH, follows scanners afterwards
([What scanners do next](What-scanners-do-next)), notifies ([Notifications](Notifications))
and bans ([Banning](Banning)). This page describes how detection works and what it
recognises; [Restrictions](Restrictions) lists what it cannot do.

## How it works

```
 libpcap (live) / pcap file ──► decoder ──► scan tracker ──┐
                                                           ├─► engine ──► fail2ban (ban)
 auth.log / secure / journald ──► sshd parser ──► SSH tracker ┘     ├──► origin lookup (rDNS, GeoIP)
                                                                  ├──► JSONL event store
                                                                  └──► notifiers (ntfy, …)
```

**Probe/response matching.** The tracker keeps one session per source (an address, or an
IPv6 network, see below) and a flow table keyed by initiator → responder. Every probe is
classified when it arrives, and the host's answer (SYN-ACK, RST, UDP reply, ICMP
unreachable with the quoted original datagram) is matched back to it. Probes split into IP
fragments (`-f`, `--mtu`) are reassembled as the host's stack does: only complete
datagrams count, and a fragment that overlaps part of another discards the datagram. Port
states then follow nmap's own rules per technique (e.g. FIN scan: RST → `closed`,
silence → `open|filtered`; UDP: ICMP port-unreachable → `closed`). States with more than
25 ports collapse into a `Not shown:` line, as nmap does.

**Why the reconstruction is the attacker's view.** On Linux, packet capture sees inbound
packets *before* netfilter and outbound packets *after* it. So probes are recorded even
when the firewall (or a fresh fail2ban ban) drops them, and only replies that actually
left the host count. If a ban lands mid-scan, the rest of the scan shows up as filtered or
without versions – exactly what nmap printed. Kernel ICMP rate limiting is reflected too.

**Sessions.** A source becomes a scanner once it probes `detection.min_ports` distinct
ports (10), or 3 ports when the probes carry a scanner fingerprint, or immediately for OS
detection, NSE traffic or nmap service probes. An early `scan_alert` goes out ~1 s after
detection (so bans happen while the scan is running); the full `scan_report` follows after
`session_idle` (90 s) of silence, or every `session_max` (1 h) for very long scans.
Activity below the threshold is remembered for `slow_scan_window` (6 h), so `-T0`/`-T1`
scans still add up.

**IPv6 sources.** An IPv6 host can use any address of its /64, so the addresses of one
/64 (`ipv6_prefix`) count as one source: their probes add up to one scan, their failed
SSH logins to one brute-force count, and a ban covers the network too (see
[Banning](Banning#ipv6-networks)). Reports name the network and the addresses that sent
probes. Addresses of networks this host is on, unique-local (`fc00::/7`) and link-local
addresses count on their own.

**Bounded state.** Sources can be spoofed, so everything NetMore keeps per source is
bounded; [Restrictions](Restrictions#resource-limits) lists the limits.

## What is recognised

| Technique | Recognised by | Reconstructed states |
|---|---|---|
| TCP SYN `-sS` | raw SYN; nmap shape = window 1024–4096 + single MSS 1460 option; scanner kernel RSTs our SYN-ACK | open / closed / filtered |
| TCP connect `-sT` | OS-stack SYN (SACK/timestamps/wscale), full handshake, immediate close | open / closed (conn-refused) / filtered |
| FIN / NULL / Xmas / Maimon `-sF -sN -sX -sM` | flag combinations no real stack sends | closed / open\|filtered / filtered |
| ACK / Window `-sA -sW` | stray ACKs, with or without data, with nmap window and no options, or answered by RST | unfiltered / filtered |
| Custom flags `--scanflags` | any other flag combination, including SYN-ACKs a scanner built (nmap's shape or no options; a stack's SYN-ACK, such as backscatter, is ignored) | by SYN/FIN semantics |
| UDP `-sU` | datagrams to unopened flows, empty or protocol payloads | open / closed / open\|filtered / filtered |
| IP protocol `-sO` | non-TCP/UDP/ICMP protocols to the host | open / closed / open\|filtered |
| Host discovery `-sn -PE -PP -PM -PS443 -PA80` | ICMP echo (empty payload) / timestamp / netmask, SYN 443 + ACK 80 next to them | host up / down |
| OS detection `-O` | the 16-probe set: SEQ1–6 (TSval 0xFFFFFFFF, windows 1/63/4/4/16/512), ECN (win 3, urg 0xF7F5), T2–T7, IE1/IE2 (ICMP code 9), U1 (300 × `C`). Sent to more than 4 ports of a target, the same shapes are a port scan, reported from the first probe | probes answered; whether a fingerprint was obtainable; this host's OS as exposed |
| Version detection `-sV` | nmap service probes (`GET / HTTP/1.0`, `HTTPOptions`, `GenericLines`, the `nice ports,/Trinity.txt.bak` 404 probe, `SIPOptions`, `mstshash=nmap`, RPC/X11/LPD probes), and repeat connections to found ports (NULL-probe banner grabs) | VERSION column from what this host sent back – see [Service versions](#service-versions) |
| NSE `-sC` / `--script` | `Nmap Scripting Engine` User-Agent, `nmaplowercheck`, `SSH-…-Nmap-…` client idents, default-script paths (`/robots.txt`, `OPTIONS`, `PROPFIND`, `/.git/HEAD`). Version-category scripts run by plain `-sV` (`/HNAP1`, `/evox/about`, `POST /sdk`) are not mistaken for `-sC` | HTTP requests and SSH client strings listed |
| Fragmentation `-f` `--mtu` | probes in IP fragments, reassembled first | `-f` in the command, a note with the count |
| Timing `-T0`…`-T2` | median gap between probes (5 min / 15 s / 0.4 s) | `-T3`/`-T4`/`-T5` reported as a probe rate |
| Port selection | contiguous ranges → `-p a-b`, 65 535 → `-p-`, ~1000 non-contiguous → default top ports, ~100 → `-F` | |
| Decoys `-D` / distributed scans | several sources sending the same probe order at the same moment | up to 32 listed; note that spoofed sources may be innocent |
| Other tools | ZMap (IP ID 54321), option-less raw SYN (masscan-like), OS-socket scanners | `Tool:` line |
| Scanner origin | TTL of the scanner's *kernel* packets (nmap randomises raw-packet TTLs, so those are never used for distance), MAC on the local segment, rDNS, GeoIP/ASN | `Source:` line |

IPv6 port scans are recognised too, including probes behind hop-by-hop, routing or
destination-options headers and fragmented ones.

### Service versions

When a scan includes version detection, the VERSION column is filled from this host's
own answers – what the scanner received, parsed without contacting anything:

| Area | Services and what is read |
|---|---|
| Remote access | SSH ident; Telnet (negotiation stripped, first banner line); RDP (negotiated security: standard RDP, TLS, CredSSP/NLA, or "server requires NLA"); VNC protocol; X11 (open / access denied) |
| Web and VoIP | HTTP, RTSP and SIP `Server:` / `User-Agent:`, including UPnP `OS/x UPnP/1.0 product/y` strings |
| Mail and files | product and version from FTP, SMTP, POP3 and IMAP greetings: vsftpd, ProFTPD, Pure-FTPd, FileZilla, Microsoft FTP, Postfix, Exim, Sendmail, Exchange, OpenSMTPD, Dovecot, Courier, Cyrus, Zimbra; SMB1/SMB2 negotiate (dialect, "SMBv1 enabled") |
| Databases and caches | MySQL/MariaDB handshake; PostgreSQL startup error (protocol range); MongoDB reply (`version`); Redis/Valkey `INFO` (version, cluster mode) and auth errors; Memcached `version`/`stats` |
| Messaging | AMQP protocol header and `Connection.Start` (e.g. RabbitMQ and version); MQTT `CONNACK` (accepted / not authorized); XMPP stream (domain); IRC server notices |
| Infrastructure | DNS `version.bind` (BIND, dnsmasq, Unbound, Knot, PowerDNS, NSD) over TCP and UDP; LDAP responses (Active Directory recognised); TLS ServerHello version (1.0–1.3, via `supported_versions`) or alert |
| UDP | NTP (version, stratum; `ntpd` version from mode 6 replies); SNMP v1/v2c (community that worked, first returned value – nmap asks for `sysName`); SNMPv3 engine ID vendor (net-snmp, Cisco, Juniper, MikroTik, …); SSDP `SERVER:`; SIP |

If several answers reach one port, the most revealing one is kept (an `INFO` reply beats an
earlier `NOAUTH` error).

## SSH monitoring

SSH monitoring parses sshd messages from `/var/log/auth.log`, `/var/log/secure`, journald
(`sshd`, `sshd-session`, `sshd-auth`), RFC 3164 and RFC 3339 syslog, busybox syslog and
bare `sshd -E` files, including rsyslog's `message repeated N times`. From journald only
entries logged by root count (`_UID` 0, which journald takes from the kernel; the
identifier `sshd` is anyone's to use), except logouts, which the user's session process
logs. The client chooses its user name, and a name like `x from 203.0.113.50 port 22` is
still attributed to the address sshd logged after it. Control characters and
bidirectional overrides in user names and client messages are replaced with `?`. It
reports:

- `ssh_login` – every accepted login (user, method, key fingerprint). *Low*, so by default
  stored but not sent; *high* for root. Escalated to *critical* when it follows ≥ threshold
  failures from the same address ("possible successful brute force") or comes from an address
  that scanned the host in the last 24 h; at least *high* from one still watched for an
  earlier scan.
- `ssh_bruteforce` – failures from one source reach `bruteforce_threshold` within
  `bruteforce_window`; raised again each time the count doubles. Key-only servers are
  covered: invalid-user connections that close without a password attempt count too.
- `ssh_probe` – banner grabs and scanner handshakes (`Did not receive identification
  string`, bad/mismatched protocol versions, failed key exchange). Flagged when the client
  calls itself Nmap or the source was scanning. Stored only: verdicts and `show` list them.

Failed SSH logins from addresses that never scanned are stored too (`ssh_failures`, one
record per burst, not notified), so `show` and `stats` see them below the brute-force
threshold. All event kinds and their severities: [Notifications](Notifications#events-and-severities).

## Correlation and enrichment

- **SSH and scans.** A login from an address that scanned the host in the last 24 hours is
  critical; for linking SSH activity to earlier scans and bans, the last 24 hours of up to
  100 000 sources are remembered.
- **After the scan.** Every scanner stays watched for a week; its later SSH attempts,
  connections and new scans form a timeline with a verdict
  ([What scanners do next](What-scanners-do-next)).
- **Origin.** Reverse DNS (`origin.reverse_dns`), and with MaxMind GeoLite2 databases
  country, city and AS number (`origin.geoip_city_db`, `origin.geoip_asn_db`). Internet
  indexers (Shodan, Censys, Shadowserver, Stretchoid) are labelled.

## Offline analysis

`netmore analyze` reconstructs every scan in a pcap/pcapng file and summarises an sshd log
without a running service, on Linux or macOS ([Commands](Commands#analyze)):

```bash
netmore analyze -r capture.pcap --local 203.0.113.10 --summary
```

## Verification

Besides unit tests (`make test`), the detector was checked against real nmap 7.95 traffic
between Linux containers, capturing on the target. For `-sS -sV -O`, `-sU --top-ports 25`,
`-sF`, `-sX`, `-sA`, `-sT -sC` and `-sS -p-` the reconstructed port tables match nmap's
own output state-for-state (25/25 UDP states, 65 533 closed + 2 open for `-p-`), the
OS-probe answer count matches nmap's fingerprint (`T2/T3` unanswered), and the inferred
commands are the ones that were run. Those captures and nmap's output are kept in
`internal/scan/testdata` and replayed by `TestRealNmapScans`. A live run with fail2ban
banned an SSH brute-forcer after the 5th failure and an nmap scanner mid-scan; nmap's
`-sV` phase then got nothing, and NetMore's report showed the same, delivered to a local
ntfy server.
