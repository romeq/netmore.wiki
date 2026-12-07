The standard installation: NetMore built from a git checkout and run by systemd. See
[Installation](Installation#requirements) for the requirements.

## Install

Install from a clone that stays where it is; upgrades run from it (see
[Maintenance](Maintenance#upgrading)):

```bash
sudo git clone https://github.com/romeq/netmore /srv/netmore && cd /srv/netmore
```

```bash
sudo make install
```

`make install` builds as root. If `sudo` cannot find `go` (its `secure_path` usually
leaves out `/usr/local/go/bin`, where the official tarball puts it), run
`sudo env "PATH=$PATH" make install`. The checkout may belong to another user; the build
still finds its version.

Then set a notification target and start it:

```bash
sudoedit /etc/netmore/netmore.yaml
```

```bash
sudo netmore check-config && sudo netmore test-notify
```

```bash
sudo systemctl enable --now netmore
```

`make dist` builds `linux-amd64` and `linux-arm64` binaries in a Go container (musl,
dynamically linked to libpcap) for hosts without a compiler.

## What `make install` puts in place

`make install` puts the binary and `netmore-upgrade` in `/usr/local/bin`, the example
config in `/etc/netmore/netmore.yaml` and an empty `/etc/netmore/netmore.env` (mode 0600,
for secrets) if they do not exist, the systemd unit, the upgrade service and timer and a
tmpfiles.d entry in `/usr/local/lib/systemd/system` and `/usr/local/lib/tmpfiles.d`
(vendor locations, so your own changes live in `/etc`), a logrotate config in
`/etc/logrotate.d`, and the example files for Kubernetes, Podman and log shippers in
`/usr/local/share/doc/netmore`. It ends by running `netmore doctor`.

| Path | Mode | What |
|---|---|---|
| `/usr/local/bin/netmore` | 0755 | the binary |
| `/usr/local/bin/netmore-upgrade` | 0755 | [the upgrade script](Maintenance#upgrading), with this checkout and install layout filled in |
| `/etc/netmore` | 0750 | group `netmore` when [unprivileged](Running-unprivileged) |
| `/etc/netmore/netmore.yaml` | 0640 | the [configuration](Configuration), created from `netmore.example.yaml` only if missing |
| `/etc/netmore/netmore.env` | 0600 | secrets the configuration refers to, created empty if missing; systemd reads it as root |
| `/usr/local/lib/systemd/system/netmore.service` | | [the service](Systemd-services#netmoreservice) |
| `/usr/local/lib/systemd/system/netmore-upgrade.service`, `netmore-upgrade.timer` | | [unattended upgrades](Systemd-services#netmore-upgradeservice-and-netmore-upgradetimer), off until enabled |
| `/usr/local/lib/tmpfiles.d/netmore.conf` | | recreates `/var/log/netmore/bans.log` at boot (fail2ban refuses to start while a jail's log file is missing) |
| `/etc/logrotate.d/netmore` | | [rotation](Maintenance#log-rotation-and-the-event-store) of the event store and the ban log |
| `/usr/local/share/doc/netmore` | | `README.md`, `netmore.example.yaml`, and the `logging`, `kubernetes` and `podman` examples |
| `/usr/local/share/netmore/dist` | | copies of the files as installed, to tell your changes from NetMore's (below) |
| `/usr/local/share/netmore/installed-commit` | | the installed commit, for `make upgrade` |
| `/var/lib/netmore` | 0750 | `events.jsonl` (the event store), `doctor.json` (0640) |
| `/var/log/netmore` | 0750 | `bans.log` (0640), the ban log fail2ban's `netmore` jail watches |

`make install` also reloads systemd and, where an older version installed the unit in
`/etc/systemd/system`, re-enables the service for the new location.

**Layout.** `PREFIX`, `BINDIR`, `SYSCONFDIR` and `DATADIR` change the layout (paths in
the installed files follow; prefixes other than `/usr` and `/usr/local` put systemd files
under `/etc`), and `DESTDIR` stages a package root. `make upgrade` and `netmore-upgrade`
install new versions with the same layout.

```bash
sudo make install PREFIX=/usr
```

```bash
make install DESTDIR=/tmp/pkgroot
```

Steps that act on the running system (systemctl, `netmore doctor`, creating users) do
nothing while staging into `DESTDIR`, and the systemd ones do nothing on a host not
running systemd.

## Your changes are never overwritten

Every file the install targets put in place is handled like a package manager's
configuration file: a copy of what was installed is kept in
`/usr/local/share/netmore/dist`, and a later install replaces a file only if it is still
unchanged. A file you edited (or one that is a symlink, e.g. managed by Ansible or Puppet)
is kept, and the install says where the new version is:

```
netmore install: kept /etc/logrotate.d/netmore (changed locally); the new version is /usr/local/share/netmore/dist/etc/logrotate.d/netmore — compare with: diff -u /etc/logrotate.d/netmore /usr/local/share/netmore/dist/etc/logrotate.d/netmore
```

`netmore.yaml` and `netmore.env` are only ever created, never replaced. Change the units
with drop-ins (`sudo systemctl edit netmore`), which upgrades never touch, rather than by
editing the installed unit.

Installs made by earlier versions are recognised: a file installed before those copies
existed counts as unchanged if it matches a version of it in the checkout's git history
(a release tarball or shallow clone may lack that history; the file is then kept as if
changed). Their unit in `/etc/systemd/system` is removed if unchanged (and
`systemctl enable` is redone for the new location), otherwise kept with a note that it
now overrides the shipped unit. An older `netmore.local` jail installed by NetMore is
handled the same way (see [Banning](Banning#fail2ban)).

## Next steps

- Ban through fail2ban: `sudo make install-fail2ban` ([Banning](Banning#fail2ban)).
- Run without root: `sudo make install-unprivileged` ([Running without root](Running-unprivileged)).
- The web view of the events: `sudo make install-web` ([Web frontend](Web-frontend#with-systemd)).
- Unattended upgrades: `sudo systemctl enable --now netmore-upgrade.timer`
  ([Maintenance](Maintenance#unattended-upgrades)).
- What the service does and how to change it: [systemd services](Systemd-services).
