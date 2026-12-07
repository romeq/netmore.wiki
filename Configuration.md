Everything is in one YAML file, `/etc/netmore/netmore.yaml`;
[`netmore.example.yaml`](https://github.com/romeq/netmore/blob/main/netmore.example.yaml)
lists every key with its default (installed as
`/usr/local/share/doc/netmore/netmore.example.yaml`). Every key is optional. Unknown keys
are rejected. Check a file with:

```bash
sudo netmore check-config
```

Changes take effect when the service restarts (`sudo systemctl restart netmore`).

## Variables and secrets

`${VAR}` and `${VAR:-default}` are expanded from the environment and from the
`netmore.env` next to the config (the systemd unit reads `/etc/netmore/netmore.env` too),
so secrets need not be in the file:

```yaml
notify:
  targets:
    - type: ntfy
      topic: netmore-7f3c9a1e2b
      token: ${NTFY_TOKEN}
```

```
# /etc/netmore/netmore.env, mode 0600
NTFY_TOKEN=tk_...
```

They are expanded after the file is parsed, so a variable is always one value: a line
break or `key: value` in a secret cannot add settings. A variable that is a whole list
setting may hold a flow list, such as `NETMORE_INTERFACES='[eth0, eth1]'`.

Keep `netmore.env` mode 0600 and the configuration owned by root: it names commands that
run as root (`ban.command`, `command` notifiers, `fail2ban.client`, `ssh.journalctl`).
`netmore doctor` warns otherwise ([Security](Security#installation)). Commands run by hand
read the `netmore.env` next to the config for variables not already set, and refuse one
that another user owns or can write.

The container images take their settings from `NETMORE_*` variables instead; see
[Docker](Docker#settings).

## The most important settings

| Key | Default | Meaning |
|---|---|---|
| `interfaces` | first up non-loopback | capture interfaces (`any` on Linux for all) |
| `allowlist` | – | trusted sources: never reported as scanners, never banned, notified only about logins and critical events, subject to `min_severity` |
| `ipv6_prefix` | 64 | IPv6 sources in one prefix this long count as one source and are banned together; 128 keeps each address apart |
| `capture.bpf` | `ip or ip6` | kernel filter; exclude trusted bulk traffic on busy hosts |
| `detection.min_ports` | 10 | distinct ports before plain connections count as a scan |
| `detection.session_idle` | 90s | silence that ends a scan and sends the full report |
| `ssh.source` | auto | `auto` (existing files, else journald), `file`, `journald` |
| `notify.min_severity` | medium | lower-severity events are stored, not sent |
| `notify.cooldown` | 10m | one notification per (kind, source) per cooldown; logins are exempt |
| `notify.scan_progress` | true | send a short alert when a scan starts; the report then arrives silently on targets that delivered it |
| `notify.compact` | false | title and a few lines per notification; `compact` on a target overrides it |
| `ban.on`, `ban.min_severity` | `scan_report`, `ssh_bruteforce`, medium | which events ban their source (`scan_return` bans when a scanner comes back) |
| `ban.require_handshake` | true | ban a scanner only once it completed a TCP handshake, which a forged source cannot |
| `fail2ban.enabled` | false | ban through fail2ban |
| `crowdsec.enabled` | false | ban through a CrowdSec LAPI |
| `ban.command` | – | ban by running a program (CSF, firewalld, ipset, …) |
| `doctor.interval` | 1h | how often the service checks the software around it |
| `followup.enabled` | true | watch scanners after their scan ([What scanners do next](What-scanners-do-next)) |
| `followup.window` | 168h | how long a scanner stays watched after its latest activity |
| `followup.quiet` | 10m | silence before an address with 2+ entries gets its first verdict |
| `followup.update_interval` | 24h | after that, how often a verdict update sends new entries (if any) |
| `followup.interval` | 10m | how often new entries are stored |
| `followup.max_wait` | 1h | first verdict at the latest this long after the second entry |
| `followup.max_watched` | 50000 | watched addresses kept; the least recently active is dropped first |
| `followup.indexers` | – | extra `reverse_dns` suffixes and `asn` numbers of known indexers |
| `store.path` | `/var/lib/netmore/events.jsonl` | event log used by `stats` and `show` |

## Reference

Durations are Go durations (`90s`, `10m`, `24h`). Severities, lowest first: `info`,
`low`, `medium`, `high`, `critical`.

### Host

| Key | Default | Meaning |
|---|---|---|
| `hostname` | the system's host name | name used in notifications |
| `interfaces` | `[]` | interfaces to capture on; empty = first up, non-loopback interface; `any` on Linux captures every interface (on container hosts that includes every bridge and veth) |
| `local_addresses` | `[]` | extra addresses/CIDRs that belong to this host (interface addresses are detected automatically and refreshed every minute), e.g. MetalLB or kube-vip addresses |
| `allowlist` | `[]` | sources that are never reported as scanners and never banned (monitoring systems, your office, load balancer health checks); only their SSH logins and critical events are notified, the rest is stored for `stats` and `show`, and their scans are not recorded |
| `ipv6_prefix` | `64` | IPv6 sources in one prefix this long count as one source: their probes and failed logins add up, and a ban covers the prefix too; `128` keeps each address apart (for providers that give unrelated hosts addresses of one /64) |

### `capture`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | capture packets |
| `snaplen` | `1024` | bytes kept per packet; enough for headers plus banners and HTTP heads |
| `promiscuous` | `false` | promiscuous mode |
| `bpf` | `ip or ip6` | kernel filter. On very busy hosts you can exclude bulk traffic you trust, e.g. `"ip or ip6 and not (src net 10.0.0.0/8 and tcp port 5432)"` |
| `buffer_mb` | `8` | capture buffer |

### `detection`

| Key | Default | Meaning |
|---|---|---|
| `min_ports` | `10` | distinct ports a source must probe before ordinary connection attempts count as a scan |
| `min_ports_signature` | `3` | distinct ports needed when probes carry a scanner fingerprint (nmap raw SYN, ZMap, option-less SYN); OS detection, NSE and nmap service probes qualify immediately |
| `session_idle` | `90s` | a scan ends, and its full reconstruction is sent, after this much quiet |
| `session_max` | `1h` | long scans are reported at least this often |
| `slow_scan_window` | `6h` | sub-threshold probes are remembered this long, so slow (`-T0`/`-T1`) scans still add up |

### `ssh`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | follow sshd's log |
| `source` | `auto` | `auto`: follow whichever of `files` exist, else journald; `file` or `journald` force one |
| `files` | `[/var/log/auth.log, /var/log/secure]` | syslog files to follow |
| `journalctl` | `journalctl` | the `journalctl` program |
| `from_start` | `false` | replay existing log content on start (default: only new lines) |
| `bruteforce_threshold` | `5` | failures from one source within the window that raise a brute-force alert; raised again each time the count doubles |
| `bruteforce_window` | `10m` | |
| `notify_logins` | `true` | notify successful logins; ordinary ones are low severity, so they are sent only to targets whose `min_severity` is `low` or `info` |

### `origin`

| Key | Default | Meaning |
|---|---|---|
| `reverse_dns` | `true` | look up reverse DNS of sources (with it off, known indexers are recognised by AS number only) |
| `geoip_city_db` | – | MaxMind (GeoLite2) City database, e.g. `/usr/share/GeoIP/GeoLite2-City.mmdb` |
| `geoip_asn_db` | – | MaxMind ASN database, e.g. `/usr/share/GeoIP/GeoLite2-ASN.mmdb` |

### `store`

| Key | Default | Meaning |
|---|---|---|
| `path` | `/var/lib/netmore/events.jsonl` | every event as one JSON line; read by `netmore stats`, `netmore show` and the web frontend |

### `notify`

| Key | Default | Meaning |
|---|---|---|
| `min_severity` | `medium` | events below this severity are stored but not sent |
| `cooldown` | `10m` | the same kind of event from the same source is sent at most once per cooldown (successful SSH logins are exempt) |
| `scan_progress` | `true` | send an alert as soon as a scan is detected, before its final report |
| `compact` | `false` | title plus a few lines of facts; a target can set its own |
| `targets` | – | where to send; see [Notifications](Notifications). With none, `NETMORE_NTFY_TOPIC` (plus `NETMORE_NTFY_URL`, `NETMORE_NTFY_TOKEN`) creates an ntfy target |

### `ban`

| Key | Default | Meaning |
|---|---|---|
| `on` | `[scan_report, ssh_bruteforce]` | event kinds that ban their source through every enabled backend; `scan_alert` bans while the scan runs, `scan_return` when a scanner comes back |
| `min_severity` | `medium` | |
| `require_handshake` | `true` | ban a scanner only once it completed a TCP handshake with this host |
| `recheck` | `10m` | don't re-issue a ban for the same address within this interval |
| `duration` | `24h` | ban length for CrowdSec and the command; fail2ban uses its jail's `bantime` |
| `command` | `[]` | run a program for every ban (no shell); placeholders `{ip}`, `{net}`, `{family}`, `{kind}`, `{reason}`, `{duration}` (`24h0m0s`), `{seconds}` |
| `command_timeout` | `15s` | the command is killed after this long |

See [Banning](Banning).

### `fail2ban`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | ban through fail2ban |
| `mode` | `client` | `client`: `fail2ban-client set <jail> banip <ip>`, then the network of an IPv6 source (immediate, needs root); `log`: append to `log_path`, watched by the shipped jail (no root needed); `both` |
| `jail` | `netmore` | |
| `client` | `fail2ban-client` | |
| `log_path` | `/var/log/netmore/bans.log` | |

`fail2ban.on`, `fail2ban.min_severity` and `fail2ban.recheck` from earlier versions still
work; they are read when the `ban.` keys are unset.

### `crowdsec`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | ban through a CrowdSec Local API |
| `credentials` | – | machine credentials file (keys `url`, `login`, `password`) from `cscli machines add netmore --auto -f /etc/netmore/crowdsec.yaml`; not the agent's `local_api_credentials.yaml` |
| `url` | the file's `url`, else `http://127.0.0.1:8080` | the LAPI; overrides the file's URL |
| `login`, `password` | – | instead of a credentials file; override the file's |
| `ca_file` | – | trust a private CA |
| `insecure_skip_verify` | `false` | skip TLS certificate verification |
| `share` | `false` | send bans as alerts, which CrowdSec shares with CrowdSec Central as the console's `share_custom` allows; off, they count as manual decisions, shared only with `share_manual_decisions` |
| `whitelists` | `/etc/crowdsec/parsers/s02-enrich` | addresses in these CrowdSec parser whitelists are never banned; `"-"` ignores them |

### `followup`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | watch every address that scans the host and record what it does next |
| `window` | `168h` | how long an address stays watched after its latest scan or follow-up |
| `quiet` | `10m` | silence after which an address with 2 or more entries gets its first verdict notification |
| `update_interval` | `24h` | after the first verdict, how often a verdict update sends new entries (only when there are any) |
| `interval` | `10m` | how often new entries are stored, for `netmore show` (before `update_interval` existed, it set how often updates were sent) |
| `max_wait` | `1h` | first verdict at the latest this long after the second entry, even if the address never goes quiet |
| `max_watched` | `50000` | watched addresses kept; the least recently active is dropped first |
| `indexers.reverse_dns` | `[]` | extra domain suffixes of known indexers, e.g. `[censys-scanner.com, binaryedge.ninja]` |
| `indexers.asn` | `[]` | extra AS numbers of known indexers (needs `origin.geoip_asn_db`) |

See [What scanners do next](What-scanners-do-next).

### `doctor`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | check for software and settings that stop NetMore from working at startup and every interval |
| `interval` | `1h` | |
| `notify` | `true` | notify new problems (`setup_warning`), at most once a week each |

See [Running alongside other software](Running-alongside-other-software).

### `log`

| Key | Default | Meaning |
|---|---|---|
| `level` | `info` | `debug`, `info`, `warn`, `error` |
| `format` | `text` | `text` or `json` (for shippers that read the journal) |

## Example

```yaml
hostname: web1
allowlist:
  - 192.0.2.0/24        # office
  - 203.0.113.7         # monitoring
notify:
  targets:
    - type: ntfy
      topic: ${NETMORE_NTFY_TOPIC}
      token: ${NTFY_TOKEN}
    - type: pagerduty
      routing_key: ${PAGERDUTY_ROUTING_KEY}
      min_severity: high
ban:
  on: [scan_report, ssh_bruteforce]
fail2ban:
  enabled: true
  mode: log
```
