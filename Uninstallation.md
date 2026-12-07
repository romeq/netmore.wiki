## From a host

In the checkout:

```bash
sudo make uninstall
```

`make uninstall` stops and removes the service and the files it installed, but keeps
the configuration, the event store, the ban log, the `netmore` user and every file you
changed. In detail, it:

- removes the [web frontend](#web-frontend) first (`make uninstall-web`);
- stops and disables `netmore.service` and `netmore-upgrade.timer`;
- removes `/usr/local/bin/netmore`, `/usr/local/bin/netmore-upgrade` and
  `installed-commit`;
- removes the units, the tmpfiles.d entry, the logrotate config, the sysusers.d entry,
  the unprivileged drop-in and its tmpfiles.d entry, and the documentation in
  `/usr/local/share/doc/netmore`, each only if you did not change it (a changed file, or a
  symlink managed elsewhere, is kept and the uninstall says so);
- keeps the tmpfiles.d entry that recreates the ban log while fail2ban's netmore jail is
  installed, since fail2ban will not start without the jail's log file;
- reloads systemd.

It keeps:

| Kept | Path |
|---|---|
| the configuration and secrets | `/etc/netmore` (`netmore.yaml`, `netmore.env`, `crowdsec.yaml`, `web-password`) |
| the event store | `/var/lib/netmore` |
| the ban log | `/var/log/netmore` |
| upgrade state | `/var/lib/netmore-upgrade` |
| install records the fail2ban integration still needs (otherwise an empty directory) | `/usr/local/share/netmore` |
| the `netmore` user and `netmore-readers` group | |
| every file you changed, your drop-ins | e.g. `/etc/systemd/system/netmore.service.d/override.conf` |
| the fail2ban integration | until `make uninstall-fail2ban` (below) |
| the checkout | `/srv/netmore` |

### fail2ban

The fail2ban integration stays until:

```bash
sudo make uninstall-fail2ban
```

It removes the jail, filter and action, but keeps them too while
`/etc/fail2ban/jail.d/netmore.local` exists (removing the filter would stop fail2ban from
loading your jail), and finishes with `fail2ban-client -t`. Delete `netmore.local` first if
you are done with it, and then reload fail2ban:

```bash
sudo fail2ban-client reload
```

The tmpfiles.d entry for the ban log goes with whichever of `make uninstall` and
`make uninstall-fail2ban` runs last.

### Web frontend

```bash
sudo make uninstall-web
```

stops and disables `netmore-web.socket` and `netmore-web.service`, removes the binary,
the units, the sysusers.d and tmpfiles.d entries and the marker that keeps the frontend
on upgrades, and takes the `netmore-readers` group's read access to the event store away
again (with `setfacl`, from the `acl` package; without it, it prints the commands). It
keeps the password (`/etc/netmore/web-password`) and the `netmore-readers` group.
`make uninstall` runs it too.

### CrowdSec

NetMore's decisions stay in CrowdSec until they expire (`ban.duration`, 24h by default);
`cscli decisions list` shows them as scenario `netmore/<kind>`. Remove NetMore's machine:

```bash
sudo cscli machines delete netmore
```

### Removing everything

After `make uninstall` and `make uninstall-fail2ban`, what is left is yours to delete.
This deletes the configuration, the event history and the ban log for good:

```bash
sudo rm -rf /etc/netmore /var/lib/netmore /var/log/netmore /var/lib/netmore-upgrade /usr/local/share/netmore
```

```bash
sudo rm -rf /etc/systemd/system/netmore.service.d /etc/systemd/system/netmore-web.service.d /etc/systemd/system/netmore-web.socket.d && sudo systemctl daemon-reload
```

```bash
sudo userdel netmore
```

```bash
sudo groupdel netmore-readers
```

```bash
sudo rm -rf /srv/netmore
```

`userdel` applies after `make install-unprivileged`, `groupdel` after `make
install-web`. Also delete any file the uninstall reported as kept (changed locally), and
`/etc/fail2ban/jail.d/netmore.local` if you wrote one.

## Docker

In the source tree:

```bash
docker compose -f compose.yaml -f docker-compose.frontend.yml down
```

(plain `docker compose down` without the web frontend). `down -v` also removes the `data`
volume, which holds the event store. Then remove the images, the settings files and, on
the host, the ban log:

```bash
docker image rm netmore netmore-web
```

```bash
rm -f netmore.env netmore-web.env && sudo rm -rf /var/log/netmore
```

If the host's fail2ban banned for the container, run `sudo make uninstall-fail2ban` in a
checkout on the host ([above](#fail2ban)).

## Podman

```bash
sudo systemctl stop netmore
```

```bash
sudo rm /etc/containers/systemd/netmore.container && sudo systemctl daemon-reload
```

```bash
sudo podman volume rm netmore-data && sudo podman image rm localhost/netmore:latest
```

`/etc/netmore/netmore.env` and `/var/log/netmore` remain on the host until you delete
them; the host's fail2ban integration until `sudo make uninstall-fail2ban`.

## Kubernetes

```bash
kubectl delete -f netmore.yaml
```

This deletes the namespace, with the ConfigMap, the `netmore-env` Secret and the
DaemonSet. The event store and ban log stay on each node in `/var/lib/netmore` and
`/var/log/netmore` (`hostPath`); delete them there, and NetMore's jail from nodes that ran
fail2ban for it. Remove its machine from an in-cluster CrowdSec:

```bash
kubectl -n crowdsec exec deploy/crowdsec-lapi -- cscli machines delete netmore
```
