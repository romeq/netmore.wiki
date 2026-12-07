NetMore does not manage firewall rules itself: it asks the blocking system the host
already runs. Bans are triggered by the event kinds in `ban.on` (default `scan_report`,
`ssh_bruteforce`; add `scan_alert` to ban while a scan is still running) at or above
`ban.min_severity` (default `medium`) and go to every enabled backend:
[fail2ban](#fail2ban), [CrowdSec](#crowdsec) and [any other firewall](#any-other-firewall)
through a command. Successful logins never cause bans.

```yaml
ban:
  on: [scan_report, ssh_bruteforce]
  min_severity: medium
fail2ban:
  enabled: true
```

## Only proven sources

A raw probe can carry any source address, so three forged SYN packets would otherwise
ban whatever address they name (your router, your resolver, you) and, with
`crowdsec.share`, report it to CrowdSec. With `ban.require_handshake` (the default) a
scanner is banned only once it completed a TCP handshake with this host, acknowledging
the host's SYN-ACK, which a forged address cannot do. Connect scans (`-sT`), version
detection and NSE complete handshakes; plain `-sS`, `-sF`, `-sA` and `-sU` scans are
reported with `not banned: no TCP handshake` but not banned. sshd logs only completed
connections, so brute force always bans, and a scanner that comes back (`scan_return`) is
banned for a connection that carried data or reached SSH.

Setting `ban.require_handshake: false` bans raw scans too; then put the addresses you
cannot afford to block (monitoring, upstream routers, your office) in `allowlist`.

## Never banned

Addresses in `allowlist`, the host's own addresses, its gateways (every route's next hop)
and DNS resolvers (`/etc/resolv.conf` and systemd-resolved's upstream servers, refreshed
every minute), loopback and addresses that name no host (`0.0.0.0`, `::`, multicast,
`255.255.255.255`) are never banned, and neither are addresses the backend's own admin
settings exempt: the netmore jail's `ignoreip` and CrowdSec's parser whitelists (both are
otherwise bypassed by direct ban requests). These backend exemptions stop that backend's
ban only: the other backends still ban, and the events are notified as usual.

## IPv6 networks

An IPv6 source can switch to any address of its /64, so its ban covers the network
(`ipv6_prefix`) as well as the address, and another address of it that triggers a ban later
is banned too. The network is left out, with the reason in the event's actions, when it
overlaps the allowlist, the host's own addresses, gateways or resolvers, the jail's
`ignoreip` or a CrowdSec whitelist. Where unrelated hosts share a /64 (some providers hand
out single addresses of one), set `ipv6_prefix: 128`.

## Timing

Bans run beside detection, one at a time, so a slow backend never holds up capture or SSH
alerts. An event waits up to 5 s for its ban and then goes out with `ban pending`; the
`ban` event is stored once the backend answers. An address is banned once per
`ban.recheck` (10m) and per hour. (`fail2ban.on`, `fail2ban.min_severity` and
`fail2ban.recheck` from earlier versions still work.)

A ban is only as fast as its backend: very fast scans (`-T4` SYN sweeps) usually finish
their port phase before it lands; follow-up version, OS and script probing is cut off.

## Watch first, ban later

By default a scanner is banned when its scan ends (`ban.on` includes `scan_report`), if it
completed a TCP handshake, so you see that it came back, not what it would have tried. To
see it, ban on the return instead; the scanner then gets one attempt before the ban:

```yaml
ban:
  on: [scan_return, ssh_bruteforce]
```

See [What scanners do next](What-scanners-do-next).

## fail2ban

fail2ban owns ban time, unbanning, recidive and the firewall backend. Install the shipped
jail, filter and action:

```bash
sudo make install-fail2ban && sudo fail2ban-client reload
```

Then set `fail2ban.enabled: true`. Modes:

- `client` (default) – runs `fail2ban-client set netmore banip <ip>`, then `banip` for an
  IPv6 source's network; immediate, needs root (the fail2ban socket is root-only). Ban
  actions that cannot block a network, such as `nftables` before fail2ban 1.1 (its sets
  lack `flags interval`) or the `ipset` ones, log that failure in fail2ban's own log; the
  address stays banned. Actions that hand the address to `iptables -s`
  (`iptables-multiport`, `iptables-allports`, `netmore-iptables-raw`) block networks.
- `log` – appends `… netmore[pid]: BAN <ip> kind=… reason="…"` to
  `/var/log/netmore/bans.log`, which the `netmore` jail watches. Works when NetMore runs
  unprivileged and from containers. It bans addresses only.
- `both` – both of the above.

`make install-fail2ban` installs:

| File | What |
|---|---|
| `/etc/fail2ban/jail.d/netmore.conf` | the jail |
| `/etc/fail2ban/filter.d/netmore.conf` | matches `netmore[pid]: BAN <host>` lines; the address is taken right after `BAN`, so text after it cannot name another address |
| `/etc/fail2ban/action.d/netmore-iptables-raw.conf` | a raw-table action for container hosts (below) |
| `/usr/local/lib/tmpfiles.d/netmore.conf`, `/var/log/netmore/bans.log` | the ban log, recreated at boot |

The jail (`/etc/fail2ban/jail.d/netmore.conf`) uses `maxretry = 1` (one NetMore ban
request is enough: NetMore already decided the source is hostile), `findtime = 1h`,
`bantime = 1d`, `backend = polling`, `skip_if_nologs = true` and the distribution's
`banaction_allports` (nftables on Debian, firewalld on Fedora/RHEL, …). The same jail
serves `fail2ban-client set netmore banip`, so both modes share ban time, unbanning and
recidive. Put your changes in `/etc/fail2ban/jail.d/netmore.local`, which NetMore never
touches:

```ini
# /etc/fail2ban/jail.d/netmore.local
[netmore]
bantime = 7d
ignoreip = 127.0.0.1/8 ::1 192.0.2.0/24
```

An older `netmore.local` installed by NetMore is removed if unchanged, otherwise it is
kept and now acts as your overrides. `fail2ban-client set netmore banip` bypasses
`ignoreip`, so NetMore reads it and never bans those addresses itself.

`netmore doctor` checks the jail: whether it exists (or which file disables it), its log
file, `maxretry`, `logpath` and `backend` that ignore NetMore's ban log, actions that only
notify, a ban action whose tool or service is missing, the socket hidden from the sandbox
and a short `bantime` (see [Running alongside other software](Running-alongside-other-software)).

### Bans on container hosts

On Docker, rootful Podman and Kubernetes hosts a ban in `INPUT` (or nftables' `input`
hook, UFW, firewalld) does not stop traffic forwarded to published ports and NodePorts.
`netmore doctor` detects this and prints the override, e.g. for nftables:

```ini
# /etc/fail2ban/jail.d/netmore.local
[netmore]
chain     = f2b-netmore
protocol  = tcp, udp
banaction = nftables[type=allports, chain_hook=prerouting, blocktype=drop]
```

or, without nftables, the shipped raw-table action (`banaction = netmore-iptables-raw`,
`chain = PREROUTING`, `protocol = all`). Restart fail2ban after changing a ban action.
Kubernetes in IPVS mode needs neither (IPVS runs after `INPUT`); Cilium handles service
traffic in eBPF before netfilter, so block there.

## CrowdSec

NetMore posts its bans to the CrowdSec Local API as a machine, so CrowdSec's bouncers
enforce them (on this host and, with a shared LAPI, across the fleet):

```bash
sudo cscli machines add netmore --auto -f /etc/netmore/crowdsec.yaml
```

```yaml
crowdsec:
  enabled: true
  credentials: /etc/netmore/crowdsec.yaml
```

Decisions last `ban.duration` (24h) and appear as scenario `netmore/<kind>`
(`cscli decisions list`); an IPv6 source's network is a `Range` decision next to the `Ip`
one. They count as manual decisions, which CrowdSec's console only shares with CrowdSec
Central if you enabled `share_manual_decisions`; `crowdsec.share: true` sends them as
alerts instead (shared per `share_custom`). Use a machine of its own – not the agent's
`local_api_credentials.yaml` – and make sure a bouncer is running (`netmore doctor`
checks both, and on forwarding hosts the firewall bouncer's `iptables_chains` /
`nftables_hooks`).

Addresses in CrowdSec's parser whitelists (`crowdsec.whitelists`, default
`/etc/crowdsec/parsers/s02-enrich`) are never banned: CrowdSec applies them to its logs,
not to decisions posted to the API. The client verifies TLS certificates unless
`insecure_skip_verify` is set; `ca_file` trusts a private CA instead. It follows no
redirects.

Containers and Kubernetes pods set `NETMORE_CROWDSEC=true`, `NETMORE_CROWDSEC_URL`,
`NETMORE_CROWDSEC_LOGIN` and `NETMORE_CROWDSEC_PASSWORD` ([Kubernetes](Kubernetes#banning)).

## Any other firewall

`ban.command` runs a program (no shell) for every ban, with `{ip}`, `{net}` (an IPv6
source's network, else the address), `{family}` (`ipv4`, `ipv6`), `{kind}`, `{reason}`,
`{duration}` and `{seconds}` substituted:

```yaml
ban:
  command: [csf, -td, "{net}", "{seconds}", "netmore {kind}"]          # CSF/LFD
  # command: [firewall-cmd, "--add-rich-rule=rule family={family} source address={net} drop", "--timeout={seconds}"]
  # command: [ipset, add, netmore, "{net}", timeout, "{seconds}", -exist]   # a hash:net set
```

`{ip}` alone bans the address only, which an IPv6 source can step around. Each placeholder
is substituted within one argument, and line breaks are removed from `{reason}`. If you
wrap it in `sh -c`, pass the placeholders as arguments
(`[sh, -c, 'ipset add netmore "$1"', sh, "{ip}"]`) instead of pasting them into the
script. The command is killed after `ban.command_timeout` (15s), and a child it leaves
running cannot hold NetMore up. It inherits the service's environment, so it sees every
variable in `netmore.env`.

Under the systemd unit the filesystem is read-only: tools that write state (CSF writes
`/etc/csf` and `/var/lib/csf`) need `ReadWritePaths=` in `sudo systemctl edit netmore`.
