The image watches the host it runs on, so it shares the host's network stack and reads
the host's logs. In the source tree:

```bash
echo "NETMORE_NTFY_TOPIC=netmore-$(openssl rand -hex 8)" > netmore.env
```

```bash
docker compose up -d
```

```bash
docker compose exec netmore netmore stats
```

`docker compose up` builds the image from the checkout (`build:` in `compose.yaml`);
`NETMORE_VERSION` in the shell or `.env` sets its version and tag. Without `netmore.env`
NetMore runs but sends no alerts.

## What `compose.yaml` sets up

[`compose.yaml`](https://github.com/romeq/netmore/blob/main/compose.yaml) runs it with
`network_mode: host`, a read-only root file system with a tmpfs `/tmp`, `cap_drop: [ALL]`
plus only `NET_RAW`, `NET_ADMIN` and `DAC_READ_SEARCH`, `no-new-privileges`,
`restart: unless-stopped` and a 30-second stop grace period (to flush scan reports and
deliver pending notifications), and mounts:

| Host | Container | Why |
|---|---|---|
| `/var/log` (read-only) | `/var/log` | `auth.log` / `secure`, or the journal in `/var/log/journal` |
| `/etc/machine-id` (read-only) | `/etc/machine-id` | `journalctl` finds the host's journal by its machine ID; without it, journald hosts show no SSH activity |
| `/etc/localtime` (read-only) | `/etc/localtime` | syslog and ban-log timestamps are local time, and fail2ban ignores ban lines that look older than its `findtime` |
| `/var/log/netmore` | `/var/log/netmore` | the ban log for the host's fail2ban (created on the host if missing) |
| volume `data` | `/var/lib/netmore` | the event store |

Hosts with only a volatile journal (`/run/log/journal`), MaxMind databases and your own
config file have commented-out mounts in `compose.yaml`; remove the `/etc/machine-id`
mount on hosts without systemd.

On SELinux hosts the compose file disables labelling for the container
(`label=disable`) rather than relabelling `/var/log`, whose labels other services depend
on.

## Settings

The image's default config
([`contrib/docker/netmore.yaml`](https://github.com/romeq/netmore/blob/main/contrib/docker/netmore.yaml))
takes its settings from `netmore.env`:

| Variable | Default | Meaning |
|---|---|---|
| `NETMORE_NTFY_TOPIC`, `NETMORE_NTFY_URL`, `NETMORE_NTFY_TOKEN` | – | ntfy alerts |
| `NETMORE_INTERFACES` | default-route interface | YAML list, e.g. `[eth0]`. Avoid `[any]`: it also captures every container bridge and veth |
| `NETMORE_ALLOWLIST` | – | YAML list, e.g. `[192.0.2.0/24, 203.0.113.7]` |
| `NETMORE_FAIL2BAN` | `false` | `true` writes bans to `/var/log/netmore/bans.log` |
| `NETMORE_CROWDSEC`, `NETMORE_CROWDSEC_URL`, `NETMORE_CROWDSEC_LOGIN`, `NETMORE_CROWDSEC_PASSWORD` | `false`, `http://127.0.0.1:8080` | bans through a CrowdSec LAPI |
| `NETMORE_HOSTNAME` | host's name | name in notifications |
| `NETMORE_SSH_SOURCE` | `auto` | `auto`, `file` or `journald` |
| `NETMORE_NOTIFY_MIN_SEVERITY` | `medium` | |
| `NETMORE_GEOIP_CITY_DB`, `NETMORE_GEOIP_ASN_DB` | – | paths under a mounted `/usr/share/GeoIP` |
| `NETMORE_LOG_LEVEL`, `NETMORE_LOG_FORMAT` | `info`, `text` | |

Lists are YAML flow lists: `NETMORE_INTERFACES='[eth0]'`. CrowdSec's parser whitelists
are on the host, not in the image, so the image's config ignores them
(`crowdsec.whitelists: "-"`).

For anything else (other notifiers, detection tuning, `local_addresses`) mount your own
file over `/etc/netmore/netmore.yaml`; it can still reference variables from
`netmore.env`. Every key is documented in [Configuration](Configuration) and in the
image's `/usr/share/doc/netmore/netmore.example.yaml`.

## Banning

The image has no `fail2ban-client`, so fail2ban runs on the host in `log` mode: run
`sudo make install-fail2ban` there, set `NETMORE_FAIL2BAN=true`, and the host's `netmore`
jail bans whatever the container writes to `/var/log/netmore/bans.log`. Bans can also go
to a CrowdSec LAPI (`NETMORE_CROWDSEC=true` and the machine's credentials; see
[Banning](Banning#crowdsec)).

A ban in `INPUT` does not stop traffic Docker forwards to published ports;
[Banning](Banning#bans-on-container-hosts) shows how to make the jail block it.

## The image

`make docker` builds `netmore:<version>` (and `netmore:latest`). The image is Debian slim
with only `ca-certificates`, libpcap, systemd (for `journalctl`), `tini` and `tzdata`; a
PIE binary; an empty `/etc/machine-id`, so containers never share one; `tini` reaps the
child processes NetMore starts (`journalctl`, `command` notifiers). The event store is a
volume at `/var/lib/netmore`.

The image also runs the other commands, e.g. offline analysis:

```bash
docker run --rm -v "$PWD:/data:ro" netmore analyze -r /data/capture.pcap --summary
```

and the checks:

```bash
docker compose exec netmore netmore doctor
```

Inside a container the host's services are out of sight, so `netmore doctor` checks only
capture, SSH sources, CrowdSec and notifiers.

## Web frontend

`docker-compose.frontend.yml` adds the optional read-only web view of the events; see
[Web frontend](Web-frontend#with-docker-compose).

## Maintenance and removal

Upgrading, logs and rotation of the event store: [Maintenance](Maintenance#containers).
Removing it: [Uninstallation](Uninstallation#docker).
