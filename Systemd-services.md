## The units

| Unit | Installed by | What it does |
|---|---|---|
| `netmore.service` | `make install` | captures, follows sshd logs, notifies and bans |
| `netmore-upgrade.service` | `make install` | runs `netmore-upgrade` once ([Maintenance](Maintenance#upgrading)) |
| `netmore-upgrade.timer` | `make install` | runs the upgrade service daily; off until you enable it |
| `netmore.service.d/unprivileged.conf` | `make install-unprivileged` | drop-in that runs the service as the `netmore` user ([Running without root](Running-unprivileged)) |
| `netmore-web.socket`, `netmore-web.service` | `make install-web` | the read-only [web frontend](Web-frontend#with-systemd) |

The units live in `/usr/local/lib/systemd/system` (vendor location; under `/etc` for
prefixes other than `/usr` and `/usr/local`). Put your changes in drop-ins, which
upgrades never touch:

```bash
sudo systemctl edit netmore
```

`netmore doctor` warns when a full copy of the unit in `/etc/systemd/system` shadows the
installed one; versions before the vendor location installed it there, and upgrades
remove that copy if it is unchanged.

## `netmore.service`

```bash
sudo systemctl enable --now netmore
```

The unit is `Type=notify`: `systemctl start` returns once capture and log following are
running, and `systemctl status netmore` shows what NetMore is doing:

```
     Active: active (running) since Thu 2026-11-19 08:53:06 UTC; 2h ago
     Status: "capturing on eth0: 1843022 packets, 3 sessions, 0 dropped"
```

- **Command.** `netmore run -c /etc/netmore/netmore.yaml`, after `network-online.target`
  and `fail2ban.service`.
- **Watchdog.** `WatchdogSec=2min`. NetMore pings systemd only while its capture loop
  keeps turning, so a stuck pipeline is aborted and restarted (`Restart=on-failure`,
  after 5 seconds), with a dump of every goroutine in the journal
  (`journalctl -u netmore`).
- **Sandbox.** It runs as root, but limited to the capabilities it needs
  (`CAP_NET_RAW`, `CAP_NET_ADMIN`, and `CAP_DAC_READ_SEARCH` for auth logs owned by
  `syslog:adm`). The filesystem is read-only except `/var/lib/netmore`,
  `/var/log/netmore` and the fail2ban socket, `/etc/shadow` and `/etc/gshadow` are hidden,
  and devices, IPC, kernel tunables, namespaces and system calls are restricted. Memory
  is capped at 1 GB (`MemoryMax=`, with `GOMEMLIMIT=800MiB` so the Go runtime collects
  garbage harder before the kernel has to kill it). `systemd-analyze security netmore`
  rates it 2.7 ("OK"). `fail2ban-client`, `journalctl`, `ban.command` and `command`
  notifiers run under the same limits. [Security](Security#the-systemd-service) lists
  every setting, what was left out on purpose and how to tighten it further.
- **Environment.** `/etc/netmore/netmore.env` is read for `${VAR}` references in the
  config, e.g. `NTFY_TOKEN=…`. Keep it mode 0600: systemd reads it as root, and
  `netmore doctor` warns when other users can read it or the config. Commands run by
  hand (`sudo netmore show`, `test-notify`, `check-config`) read the `netmore.env` next
  to the config themselves, for variables not already set; they refuse one that another
  user owns or can write.
- **Stopping** flushes running scans as reports and delivers pending notifications
  (`TimeoutStopSec=30s`).
- **Directories.** `StateDirectory=netmore` and `LogsDirectory=netmore` (mode 0750,
  `UMask=0027`), so events, the ban log and doctor state are not world-readable.
- **Logs.** NetMore's own log goes to the journal (`log.format: json` for shippers that
  read it). `/var/lib/netmore/events.jsonl` and `/var/log/netmore/bans.log` are rotated
  monthly by `/etc/logrotate.d/netmore` (`copytruncate`, so NetMore needs no signal).
  A tmpfiles.d entry recreates `/var/log/netmore/bans.log` at boot: fail2ban refuses to
  start – with all its jails – while a jail's log file is missing.
- **Checks.** At startup and every hour NetMore runs the `netmore doctor` checks, logs
  what stops it from working and notifies new problems (`doctor` in the config; see
  [Running alongside other software](Running-alongside-other-software)).
- **Configuration changes** take effect on restart: `sudo netmore check-config && sudo
  systemctl restart netmore`.

Common drop-ins:

```ini
# Tools that write state need a writable path (CSF writes /etc/csf and /var/lib/csf).
[Service]
ReadWritePaths=/etc/csf /var/lib/csf
```

```ini
# Tighter: no writable-executable memory (breaks command notifiers in Node.js or Java).
[Service]
MemoryDenyWriteExecute=yes
```

## `netmore-upgrade.service` and `netmore-upgrade.timer`

`netmore-upgrade.service` is a oneshot that runs `/usr/local/bin/netmore-upgrade`: it
follows the branch the checkout is on, or stays on the commit it is pinned to; a version
that fails is rolled back and reported by `netmore doctor`. It is not sandboxed: it
installs files under the prefix and `/etc` and restarts `netmore.service`. It finds Go in
`/usr/local/go/bin`, runs with `HOME=/root` for Go's caches, at `Nice=10` with idle I/O
priority, and may take up to 30 minutes.

`netmore-upgrade.timer` runs it once a day, at a random time in the four hours after
midnight (`OnCalendar=daily`, `RandomizedDelaySec=4h`, `Persistent=true`, so a run missed
while the host was off happens at boot). It is off until you enable it:

```bash
sudo systemctl enable --now netmore-upgrade.timer
```

```bash
journalctl -u netmore-upgrade
```

[Maintenance](Maintenance#upgrading) describes what an upgrade does, and
[Security](Security#upgrades) what it trusts.

## `netmore-web.socket` and `netmore-web.service`

Installed by `make install-web`: the socket listens on `127.0.0.1:9180` and starts the
service on the first connection; the service runs as a throwaway user in the
`netmore-readers` group with no network and no capabilities. See
[Web frontend](Web-frontend#with-systemd).

## Podman

The [Podman](Podman) Quadlet generates its own `netmore.service` that runs the container;
its settings are in `/etc/containers/systemd/netmore.container`, not in a drop-in.

## Useful commands

| Command | What |
|---|---|
| `systemctl status netmore` | state and the status line |
| `journalctl -u netmore -f` | NetMore's log, problems found by the checks, goroutine dumps |
| `sudo systemctl restart netmore` | apply configuration changes |
| `sudo systemctl edit netmore` | add a drop-in |
| `systemd-analyze security netmore` | rate the sandbox |
| `systemctl list-timers netmore-upgrade.timer` | when the next upgrade runs |
| `journalctl -u netmore-upgrade` | what upgrades did |
| `journalctl -u netmore-web` | the web frontend's log |
