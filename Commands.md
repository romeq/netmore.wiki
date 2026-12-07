## `netmore`

```
netmore run          [-c config]                 monitor live traffic and SSH logs
netmore analyze      -r capture.pcap [flags]      reconstruct scans from a capture
netmore analyze      --auth-log /var/log/auth.log summarise SSH activity from a log
netmore stats        [-c config] [-since 24h]     summarise stored events
netmore show         [-c config] <id|ip>          print the stored nmap reconstruction
netmore test-notify  [-c config]                  send a test notification
netmore check-config [-c config]                  validate the configuration
netmore doctor       [-c config] [-json]          check for software and settings that stop NetMore
netmore version
```

`-c` defaults to `/etc/netmore/netmore.yaml`. `netmore <command> -h` lists a command's
flags. Commands run by hand read the `netmore.env` next to the config for variables not
already set, and refuse one that another user owns or can write. Text from the event
store is printed with control characters and bidirectional overrides replaced by `?`, so
stored text cannot send escape sequences to your terminal.

### `run`

```bash
netmore run -c /etc/netmore/netmore.yaml
```

Captures live traffic, follows sshd's log, notifies and bans: what the
[systemd service](Systemd-services#netmoreservice) runs. It reports readiness, a status
line and watchdog pings to systemd, and stops on `SIGINT`/`SIGTERM` after flushing
running scans as reports and delivering pending notifications.

### `analyze`

```bash
netmore analyze -r capture.pcap --local 203.0.113.10 --summary
```

`analyze` reconstructs every scan in a pcap/pcapng file (`tcpdump -s 1024 -w
capture.pcap` is enough). Without `--local`, any address that received probes is treated
as a target. `--json` prints full reports; `--auth-log /var/log/auth.log` summarises
logins, brute-force sources and probes from an SSH log. It needs no configuration, no
privileges and no libpcap, and runs on macOS too.

| Flag | Default | Meaning |
|---|---|---|
| `-r FILE` | | pcap/pcapng file to analyse (repeatable) |
| `--auth-log FILE` | | sshd syslog file to analyse (repeatable) |
| `--local ADDR` | any scanned address | address(es)/CIDRs of the monitored host |
| `--min-ports N` | 10 | distinct ports before plain connections count as a scan |
| `--json` | | print reports as JSON lines |
| `--summary` | | print the event summary above each reconstruction |
| `--bruteforce-threshold N` | 5 | SSH failures per source before reporting brute force |
| `--ipv6-prefix N` | 64 | IPv6 sources in one prefix this long count as one source (128: each address) |

### `stats`

```bash
netmore stats -since 168h
```

`stats` aggregates the event store (event kinds, top sources, techniques, tools, what
scanners did next, open ports seen by scanners, SSH users tried, countries, logins, bans).

| Flag | Default | Meaning |
|---|---|---|
| `-since D` | 24h | look back this far |
| `-top N` | 10 | rows per table |
| `-store PATH` | `store.path` | event store path (overrides the config) |

### `show`

```bash
netmore show 198.51.100.23
```

`show <ip>` prints the address's timeline and verdict, then its latest scan
reconstruction (`-all` for every one); `show <event-id>` prints that event. `-store`
overrides the event store path.

`stats` and `show` read the rotated `events.jsonl.1` too.

### `test-notify`

Sends a sample alert to every notification target.

### `check-config`

Validates the configuration file (with the variables from `netmore.env`). Upgrades run the
new version's `check-config` before installing it.

### `doctor`

Checks the software around NetMore and exits 1 when it finds a problem; `-json` for
machine-readable output. See [Running alongside other software](Running-alongside-other-software).

### `version`

Prints the version (`git describe` of the commit it was built from).

## `netmore-web`

The read-only web frontend. See [Web frontend](Web-frontend#by-hand) for its flags.

```bash
NETMORE_WEB_PASSWORD=... netmore-web -listen 127.0.0.1:9180 -store /var/lib/netmore/events.jsonl
```

## `netmore-upgrade`

```bash
sudo netmore-upgrade [BRANCH|COMMIT|TAG]
```

Upgrades or reverts the install from its git checkout; installed by `make install` with
the checkout and the install layout filled in, and run daily by `netmore-upgrade.timer`
once enabled. Without an argument it follows the checked-out branch (a pinned checkout
stays where it is); a branch is followed from then on; a commit or tag is installed and
pinned. Exit status: 0 upgraded, already up to date, pinned, or skipped a commit that
failed before; 1 the upgrade failed; 2 refused (usage, local changes). See
[Maintenance](Maintenance#upgrading).

## `make`

The install, upgrade and uninstall targets are listed in
[Installation](Installation#make-targets).
