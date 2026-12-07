`netmore-web` is an optional, read-only web view of the event store: counts, an activity
chart and the busiest sources for a time window, the events grouped by day with filters
by kind and severity, each event with its reconstruction, and each source's verdict,
timeline and latest scan – what `netmore stats` and `netmore show` print. It works on a
phone and follows the system's dark mode.

It is a separate static Go binary that reads the event store and nothing else. Every
request needs a password (HTTP basic auth, any user name) of at least 16 characters;
`netmore-web` does not start without one. It speaks plain HTTP: keep it on loopback and
reach it through an SSH tunnel or a TLS reverse proxy. [Security](Security#web-frontend)
lists how it is hardened.

There are three ways to run it.

## With Docker Compose

[`docker-compose.frontend.yml`](https://github.com/romeq/netmore/blob/main/docker-compose.frontend.yml)
runs it next to the [Docker](Docker) service. It needs a password:

```bash
echo "NETMORE_WEB_PASSWORD=$(openssl rand -base64 24)" > netmore-web.env && chmod 600 netmore-web.env
```

```bash
docker compose -f compose.yaml -f docker-compose.frontend.yml up -d
```

(Or put `COMPOSE_FILE=compose.yaml:docker-compose.frontend.yml` in `.env` and use plain
`docker compose`.) It listens on the host's `127.0.0.1:9180` only. From your own machine,
tunnel to it and open http://127.0.0.1:9180 (any user name, the password from
`netmore-web.env`):

```bash
ssh -N -L 9180:127.0.0.1:9180 your-server
```

The container runs unprivileged (UID 65532 in group 0, which can read the store the
netmore container writes as root), with no capabilities, on a bridge network, and reads
the data volume read-only: it cannot change anything, and its pages carry no JavaScript.
It is limited to 256 MB of memory, 64 processes and one CPU, and gets only
`netmore-web.env`; `netmore.env`, with notifier and CrowdSec tokens, stays with the
netmore container. The image (`docker build --target web`) holds only the binary: no
shell, libraries or package manager.

To reach it without a tunnel, keep it on loopback behind a TLS reverse proxy (Caddy,
nginx, Traefik), or set `NETMORE_WEB_ADDR` (in `.env` or the shell) to a VPN address
such as `100.64.0.7:9180` for Tailscale – never `0.0.0.0`, since Docker publishes ports
past UFW and firewalld, and the password would cross the network in the clear.

## With systemd

On a host installed with `make install`, in the checkout:

```bash
sudo make install-web
```

This builds `netmore-web` (without cgo) and installs:

| Path | What |
|---|---|
| `/usr/local/bin/netmore-web` | the binary |
| `/usr/local/lib/systemd/system/netmore-web.socket` | listens on `127.0.0.1:9180` and starts the service on the first connection |
| `/usr/local/lib/systemd/system/netmore-web.service` | the frontend, sandboxed (below) |
| `/usr/local/lib/sysusers.d/netmore-web.conf` | the `netmore-readers` group |
| `/usr/local/lib/tmpfiles.d/netmore-web.conf` | an ACL that lets `netmore-readers` read the event store, whether NetMore runs as root or as the `netmore` user |
| `/etc/netmore/web-password` | a generated password (mode 0600), only if none exists |
| `/usr/local/share/netmore/web-installed` | marks that `make install-web` ran, so upgrades keep the frontend |

It then enables and starts the socket and prints how to reach it. The password:

```bash
sudo cat /etc/netmore/web-password
```

From your own machine, tunnel to the host and open http://127.0.0.1:9180:

```bash
ssh -N -L 9180:127.0.0.1:9180 your-server
```

**The service.** systemd listens on the socket and hands it to the service on the first
connection, so the service has no network access at all (`PrivateNetwork=yes`, only
`AF_UNIX`). Root reads the password when the service starts and hands it over as a
credential (`LoadCredential=password:/etc/netmore/web-password`). It runs as a user that
exists only while the service runs (`DynamicUser=yes`) in the `netmore-readers` group,
with no capabilities, sees `/var/lib/netmore` read-only and nothing else of `/var`, cannot
read `/etc/netmore`, and is limited to 256 MB of memory and 64 tasks. It also hides other
processes, denies writable-executable memory and filters system calls.

**ACLs.** The event store's file system needs POSIX ACLs: ext4, xfs and btrfs have them;
ZFS needs `zfs set acltype=posixacl`. Without them `make install-web` says it could not
grant access, the frontend shows no events, and `netmore doctor` warns. Add an admin to
`netmore-readers` to let them read the store without `sudo`.

**Serving on a VPN address** as well:

```bash
sudo systemctl edit netmore-web.socket
```

```ini
[Socket]
ListenStream=
ListenStream=100.64.0.7:9180
IPAddressAllow=100.64.0.0/10
```

Whatever `ListenStream=` says, only clients in `IPAddressAllow=` get through
(`IPAddressDeny=any`, `IPAddressAllow=localhost` by default). Never a public address: the
password would cross the network in the clear.

**Other settings** go in a drop-in (`sudo systemctl edit netmore-web`): a `store.path`
other than the default (override `ExecStart=` with `-store`, and add `BindReadOnlyPaths=`
for its directory), and `-session-idle` when NetMore's `detection.session_idle` is not
90s.

**Upgrades.** `make upgrade` and `netmore-upgrade` reinstall the frontend only where
`make install-web` ran, leave the socket enabled or disabled as you left it, and restart
a running frontend on the new version. The frontend only shows the events, so one that
fails to restart is reported, not rolled back.

**Stopping it** without uninstalling:

```bash
sudo systemctl disable --now netmore-web.socket && sudo systemctl stop netmore-web.service
```

`systemctl enable netmore-web` enables the socket, which starts the service. Removing
it: [Uninstallation](Uninstallation#web-frontend).

## By hand

```bash
make build-web
```

(or `CGO_ENABLED=0 go build ./cmd/netmore-web`). Run it as a user that can read
`/var/lib/netmore` but not write it, with `-store`, `-listen` and `-password-file`:

| Flag | Default | Meaning |
|---|---|---|
| `-listen` | `127.0.0.1:9180` | address to serve on; ignored when systemd passes a socket |
| `-store` | `/var/lib/netmore/events.jsonl` | NetMore's event store (`store.path`) |
| `-password-file` | – | read the password from this file |
| `-session-idle` | `90s` | `detection.session_idle` of the NetMore that writes the store |
| `-version` | | print the version and exit |

The password comes from `-password-file`, else `NETMORE_WEB_PASSWORD`, else the systemd
credential named `password`; a file's final line break is not part of it. `netmore-web`
refuses to start when the store exists but cannot be read (a missing store is fine:
NetMore has not written an event yet).
