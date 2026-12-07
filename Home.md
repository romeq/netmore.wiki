NetMore watches a host's network traffic and SSH logs, recognises attack-surface
reconnaissance (nmap and similar scanners), and answers three questions for every
scanner it sees:

1. **What was sent** – which techniques and probes (`-sS`, `-sU`, `-O`, `-sV`, NSE, …),
   and the nmap command that would reproduce them.
2. **What it resulted in** – an nmap-style report rebuilt from *this host's own replies*,
   i.e. exactly what the scanner learned, including service versions that leaked.
3. **Where it came from** – address, reverse DNS, optional GeoIP/ASN, hop distance and
   OS family of the scanner's stack, MAC address when it is on the local segment.

It also monitors SSH access (every successful login, brute force, pre-auth probes),
correlates the two ("login from an address that scanned you an hour ago"), keeps watching
every scanner afterwards to tell an attacker who comes back to try something from a bot
that only catalogues ports (see [What scanners do next](What-scanners-do-next)), sends
[notifications](Notifications) (ntfy.sh by default) and [blocks hostile sources](Banning)
through fail2ban, CrowdSec or any firewall command. It is built to run on top of whatever
else the server runs – UFW, firewalld, CrowdSec, Docker, Kubernetes, log shippers –
without touching their configuration, and `netmore doctor` says when their configuration
stops NetMore from working (see [Running alongside other software](Running-alongside-other-software)).

```
[HIGH] web1: 192.168.155.3 scanned 1000 ports, 2 open
→ Banned for 24h via CrowdSec

Scanner saw and could have fingerprinted
• OS: Linux 6.12.48
• 22/tcp  OpenSSH 9.7 (protocol 2.0)
• 80/tcp  nginx
• 998 others closed

Scan (nmap, HTTP probes)
• Requested GET /, POST /sdk, GET /HNAP1 (+2 more)
• nmap -sS -sV -O 192.168.155.2
   • 1000 ports in 18s, from 07:00:52
   • OS detection: 14 of 16 probes answered

From 192.168.155.3
• Private network
• Linux/BSD/macOS-like TTL

Previously
• 2 scans (nmap, unidentified scanner)
• 2 SSH probes, 10 HTTP connections, 1 failed SSH login
```

`netmore show 192.168.155.3` prints what the scanner saw as nmap would have:

```
# NetMore reconstruction of a scan from 192.168.155.3
Nmap scan report for 192.168.155.2
Host is up (0.0000040s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE REASON  VERSION
22/tcp open  ssh     syn-ack OpenSSH 9.7 (protocol 2.0)
80/tcp open  http    syn-ack nginx

OS detection: 14/16 fingerprint probes answered; the scanner likely identified this host's OS (Linux 6.12.48)
Service detection: probes GetRequest, NULL
Nmap done: 1 IP address (1 host up) scanned in 17.79 seconds
```

## Contents

| | Page | What it covers |
|---|---|---|
| 1 | [Installation](Installation) | Requirements and every way to install: [on a host with systemd](Install-on-a-host), [without root](Running-unprivileged), [Docker](Docker), [Podman](Podman), [Kubernetes](Kubernetes), the [web frontend](Web-frontend) |
| | [systemd services](Systemd-services) | The units NetMore installs, what they do and how to change them |
| | [Maintenance](Maintenance) | Upgrades, rollbacks, unattended and signed upgrades, log rotation, routine checks |
| 2 | [Configuration](Configuration) | The configuration file, environment variables and every key |
| | [Notifications](Notifications) | Notification targets, message format, events and severities |
| | [Banning](Banning) | When sources are banned, and the fail2ban, CrowdSec and command backends |
| 3 | [Running alongside other software](Running-alongside-other-software) | `netmore doctor`, firewalls, container hosts, CrowdSec, sshd, log shippers |
| 4 | [Capabilities](Capabilities) | How detection works and what is recognised: scan techniques, service versions, SSH |
| | [What scanners do next](What-scanners-do-next) | Timelines and verdicts for every scanner |
| | [Commands](Commands) | `netmore`, `netmore-web` and `netmore-upgrade` reference |
| 5 | [Restrictions](Restrictions) | Limitations, resource bounds, platform restrictions |
| 6 | [Security](Security) | Trust model, hardening, what is left to the operator, reporting vulnerabilities |
| 7 | [Uninstallation](Uninstallation) | Removing NetMore from a host, containers or a cluster |
| | [Development](Development) | Source layout, tests, fuzzing, CI |

## Quick start

On a Linux host with Go ≥ 1.27, a C compiler and the libpcap headers:

```bash
sudo git clone https://github.com/romeq/netmore /srv/netmore && cd /srv/netmore
```

```bash
sudo make install
```

```bash
sudoedit /etc/netmore/netmore.yaml
```

```bash
sudo netmore check-config && sudo netmore test-notify
```

```bash
sudo systemctl enable --now netmore
```

[Installation](Installation) has the details and the other ways to run it.
