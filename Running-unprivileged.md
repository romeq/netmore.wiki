## What needs privileges

| Task | Needs |
|---|---|
| Packet capture | root, or `CAP_NET_RAW` + `CAP_NET_ADMIN` |
| Reading `auth.log` / `secure` | root, or the `adm` group |
| Reading the journal | root, or the `systemd-journal` group |
| fail2ban `client` mode | root: the fail2ban socket is root-only |

The systemd unit runs as a restricted root (see [systemd services](Systemd-services#netmoreservice)).

## Running as the `netmore` user

Set `fail2ban.mode: log` first (if you use fail2ban), then:

```bash
sudo make install-unprivileged && sudo systemctl restart netmore
```

This creates a `netmore` system user in `adm` and `systemd-journal`
(`/usr/local/lib/sysusers.d/netmore.conf`), lets it read `/etc/netmore`, hands the
tmpfiles.d entry for the ban log to it (`/etc/tmpfiles.d/netmore.conf`), and adds a drop-in
(`/etc/systemd/system/netmore.service.d/unprivileged.conf`) that runs the service as that
user with only the two capture capabilities; systemd hands `/var/lib/netmore` and
`/var/log/netmore` over to it.

In detail:

- **The user**: `u netmore - "NetMore network monitor" /var/lib/netmore`, member of `adm`
  and `systemd-journal`, which can read `auth.log`/`secure` and the journal.
- **The configuration**: `/etc/netmore` and `netmore.yaml` get group `netmore`. The
  install warns when `netmore.yaml` is not group-readable (`chmod g+r` it).
  `netmore.env` stays root's: systemd reads it as root before dropping privileges.
- **The drop-in**: `User=netmore`, `Group=netmore`,
  `AmbientCapabilities=CAP_NET_RAW CAP_NET_ADMIN`, and a `CapabilityBoundingSet=` of only
  those two, so the service loses `CAP_DAC_READ_SEARCH`.
- **The ban log**: `/etc/tmpfiles.d/netmore.conf` replaces the vendor entry, so the ban
  log recreated at boot belongs to the `netmore` user, who must append to it.
- **Bans**: fail2ban's socket is root-only, so bans go through the ban log
  (`fail2ban.mode: log`), which the shipped `netmore` jail watches. CrowdSec and
  `ban.command` work as before.

`make upgrade` keeps the service unprivileged: it reinstalls `install-unprivileged`
wherever the drop-in exists.

## Going back to root

Delete the drop-in and restart to run as root again:

```bash
sudo rm /etc/systemd/system/netmore.service.d/unprivileged.conf
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart netmore
```

## Why it is safer

This is the strongest setup: a flaw in a parser then gives an attacker a user that can
capture packets and read logs, not root. With the service unprivileged, the `netmore`
user owns `/var/lib/netmore` and `/var/log/netmore`, and nothing that runs as root writes
through a path in them that the user could replace with a symlink. See
[Security](Security#running-unprivileged) for how the install and upgrades guard against
that, and what remains (logrotate still rotates these files as root).
