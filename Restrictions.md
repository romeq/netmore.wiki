## Limitations

- Payload-based detection (service probes, NSE, banners) needs plaintext; TLS and SSH
  encryption hide later traffic. Scan *technique* detection does not depend on payloads.
- `-sW` is indistinguishable from `-sA` on the wire and is reported as ACK/Window.
- Raw-packet probes can carry any source address, and only a completed handshake proves
  one. Idle scans (`-sI`) appear to come from the zombie host and decoys (`-D`) are grouped,
  but any scan alert or report can name an innocent address. Such scans are not banned
  unless you set `ban.require_handshake: false`; then put the addresses you cannot afford
  to block (monitoring, upstream routers, your office) in `allowlist`. Packets tunnelled to
  the host (IP-in-IP, 6in4, 4in6) count as their outer protocol: the inner source is never
  read.
- `auth.log` and `secure` hold whatever any local user sends to syslog as `sshd`
  (`logger -t sshd …`), so on hosts with untrusted local users brute-force bans from these
  files can be forged; journald entries cannot (only entries logged by root count). Use
  `ssh.source: journald` there.
- SCTP scans (`-sY`/`-sZ`) and nmap's IPv6 OS-detection probe set are not specifically
  recognised. IPv6 port scans are, including probes behind hop-by-hop, routing or
  destination-options headers and fragmented ones.
- `-T3`, `-T4` and `-T5` overlap; they are reported as a probe rate.
- Plain `-sU` already sends nmap's protocol payloads (NTP, SNMP, DNS `version.bind`), so
  UDP traffic alone cannot reveal `-sV`. UDP versions are shown when the same scan also ran
  TCP version detection; a UDP-only `-sU -sV` is reported without the VERSION column.
- Latency is the scanner's kernel turnaround measured at this host, usually lower than the
  RTT nmap prints.
- Follow-ups are matched by exact address: an attacker who scans from one address and
  attacks from another (a botnet, another address of its IPv6 /64) gets two unrelated
  timelines. Scans, SSH brute-force counts and bans do group an IPv6 /64.
- A ban is only as fast as fail2ban: very fast scans (`-T4` SYN sweeps) usually finish
  their port phase before it lands; follow-up version, OS and script probing is cut off.

## What is not seen

- **SSH that bypasses sshd** (Tailscale SSH, Teleport) leaves no sshd log lines.
- **Packets dropped before capture**: XDP programs act before packet capture sees
  traffic (`netmore doctor` warns).
- **Interfaces not captured**: the default is the first up, non-loopback interface.
  Traffic on other interfaces needs `interfaces` (or `any` on Linux, which on container
  hosts also captures every bridge and veth).
- **Traffic excluded by `capture.bpf`**, and payload beyond `capture.snaplen` (1024 bytes).
- **Allowlisted sources**: their scans are not recorded.

## Ban backends

- fail2ban's `log` mode bans addresses only; an IPv6 source's network needs `client` mode
  with a ban action that can block networks (`iptables-multiport`, `iptables-allports`,
  `netmore-iptables-raw`; not `nftables` before fail2ban 1.1 or the `ipset` actions).
- fail2ban's `client` mode needs root: it is not available to the
  [unprivileged service](Running-unprivileged) or the containers.
- fail2ban decides how long its bans last, so notifications show no duration for them.
- A ban in `INPUT` does not stop traffic forwarded to containers or NodePorts until the
  jail is changed ([Banning](Banning#bans-on-container-hosts)); on Cilium, block in eBPF.
- `{ip}` in `ban.command` bans the address only, which an IPv6 source can step around;
  use `{net}`.
- CrowdSec decisions last `ban.duration`; they reach CrowdSec Central only as its
  console's sharing settings allow.

## Platforms and installations

- Live capture needs Linux; macOS works for development and offline analysis.
- The install targets and `make upgrade` need a git checkout; the systemd units need
  systemd.
- Upgrades install commits from `5c94c59` on; earlier versions' `make install` overwrote
  changed files.
- In a container, `netmore doctor` cannot see the host's services: only capture, SSH
  sources, CrowdSec and notifier checks run.
- The container images have no `fail2ban-client` and no logrotate: bans go through the
  host's fail2ban in `log` mode or CrowdSec, and the event store in their volume is not
  rotated ([Maintenance](Maintenance#containers)).
- The web frontend speaks plain HTTP; it needs a tunnel, a VPN address or a TLS reverse
  proxy. Its systemd install needs a file system with POSIX ACLs for the event store.

## Resource limits

Sources can be spoofed, so what NetMore keeps is bounded:

| What | Limit |
|---|---|
| Scan tracker | 100 000 sources, 500 000 flows and ICMP probes, and 1 048 576 targets and port records in all (262 144 per source) |
| Fragment reassembly | at most 1024 fragmented datagrams per interface at a time |
| Decoy matching | compares at most 1024 live sessions, remembers at most 1024 finished ones, lists at most 32 decoys |
| SSH/scan correlation | the last 24 hours of up to 100 000 sources |
| SSH tracker | 10 000 sources and 20 000 unfinished connections; per source 256 failure timestamps and 64 user names of at most 64 bytes; `message repeated` counts capped at 65 536; lines over 64 KiB (files) or 1 MiB (journal) skipped |
| Payload | cut to the snap length (1024 bytes by default); at most 1024 bytes of each direction of a flow kept |
| Watched scanners | `followup.max_watched` (50 000) |
| Reverse DNS | at most 20 000 answers cached; lookups may take a fifth of the engine's time, beyond that they are skipped |
| Notifications | 256 queued, plus a separate queue of 64 for SSH logins and critical events; 15-second timeouts; cooldowns for at most 10 000 sources |
| Bans | at most 256 waiting |
| Memory (systemd) | `MemoryMax=1G`, `GOMEMLIMIT=800MiB`; Kubernetes limit 512Mi |

When the records run out, sources that never became scanners are dropped first, then the
largest running scan is reported early; a report that hit its source's limit says so in a
note. When the sources are all scans, the least recently active are reported early to make
room, so a flood of them cannot keep the next scanner out. When the SSH tracker is full,
the least recently active tenth is forgotten.

The event store is bounded only by rotation: a long flood of forged scanners can fill the
file system that holds `/var/lib/netmore` between logrotate runs
([Maintenance](Maintenance#log-rotation-and-the-event-store)).

[Security](Security#what-netmore-does-not-protect-against) lists what NetMore does not
protect against.
