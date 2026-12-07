[`contrib/podman/netmore.container`](https://github.com/romeq/netmore/blob/main/contrib/podman/netmore.container)
is a Quadlet unit for RHEL, Fedora, AlmaLinux, Rocky, openSUSE and other Podman hosts:
the same host network, capabilities and mounts as the [Docker](Docker) compose file,
`SecurityLabelDisable=true`, and settings from `/etc/netmore/netmore.env`. Run it rootful:
it watches the host's traffic and logs.

## Install

In the source tree, build the image:

```bash
sudo podman build -t localhost/netmore:latest .
```

Create the settings file; Podman refuses to start the container without it:

```bash
sudo install -d -m 0750 /etc/netmore && sudo install -m 0600 /dev/null /etc/netmore/netmore.env
```

```bash
echo NETMORE_NTFY_TOPIC=netmore-$(openssl rand -hex 8) | sudo tee -a /etc/netmore/netmore.env
```

Install the unit and start it:

```bash
sudo cp contrib/podman/netmore.container /etc/containers/systemd/
```

```bash
sudo systemctl daemon-reload && sudo systemctl start netmore
```

Quadlet generates `netmore.service` from the file, and its `[Install]` section starts it
at boot. The settings are the `NETMORE_*` variables of the [Docker](Docker#settings)
image.

## What the unit sets up

- `Network=host`, `DropCapability=ALL`, `AddCapability=NET_RAW NET_ADMIN DAC_READ_SEARCH`,
  `NoNewPrivileges=true`, `ReadOnly=true`.
- `SecurityLabelDisable=true`: never relabel `/var/log` for the container (`:z`/`:Z`
  would change the SELinux labels other services depend on); the container runs
  unconfined instead.
- Mounts: `/var/log` (read-only), `/var/log/netmore`, `/etc/machine-id` and
  `/etc/localtime` (read-only), and the volume `netmore-data` at `/var/lib/netmore`. Hosts
  whose journal is only in memory need the commented-out `/run/log/journal` mount.
- `Restart=always`, `TimeoutStopSec=40` to flush scan reports and deliver pending
  notifications, and `/var/log/netmore` created before start.

Bans go to the host's fail2ban in `log` mode (`sudo make install-fail2ban` on the host and
`NETMORE_FAIL2BAN=true`) or to CrowdSec, as with [Docker](Docker#banning). On rootful
Podman hosts a ban in `INPUT` does not reach forwarded traffic; see
[Banning](Banning#bans-on-container-hosts).

The unit is also installed by `make install` as
`/usr/local/share/doc/netmore/podman/netmore.container`. Do not use it on a host where
`make install` set up the systemd service: both are `netmore.service`.

Upgrading: [Maintenance](Maintenance#containers). Removing: [Uninstallation](Uninstallation#podman).
