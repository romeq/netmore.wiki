## Routine checks

| Command | What it tells you |
|---|---|
| `systemctl status netmore` | whether it runs, and its status line (`capturing on eth0: … packets, … sessions, … dropped`) |
| `journalctl -u netmore` | its log, including what the hourly checks found |
| `sudo netmore doctor` | software and settings around NetMore that stop it from working ([Running alongside other software](Running-alongside-other-software)) |
| `sudo netmore stats -since 168h` | what it saw in the last week ([Commands](Commands#stats)) |
| `sudo netmore test-notify` | whether every notification target still delivers |

The service runs the doctor checks itself at startup and every hour, and notifies new
problems as `setup_warning` events, so a target that stops working, a jail someone
disabled or a failed upgrade reaches you without looking.

## Changing the configuration

```bash
sudoedit /etc/netmore/netmore.yaml
```

```bash
sudo netmore check-config && sudo systemctl restart netmore
```

Run `sudo netmore doctor` after changing the configuration or the software around
NetMore.

## Upgrading

In the checkout:

```bash
sudo make upgrade
```

This brings the install to the newest commit of the branch the checkout follows (normally
`main`). It fetches, builds the new version, has it check `/etc/netmore/netmore.yaml`
(with the variables from `netmore.env`) and prints its `netmore doctor` findings, installs
it with its own `make install` – plus `install-fail2ban`, `install-unprivileged` and
`install-web` where those are installed, keeping your changed files as always – reloads
fail2ban's `netmore` jail if its files changed, and restarts the service if it was
running. When the newest commit is already installed, nothing happens. Local changes to
tracked files, or local commits the branch's upstream does not have, stop it before
anything changes. A plain `git pull && sudo make install` still works; `make upgrade`
knows what is installed either way.

Fixes land on `main`; there are no release branches.

### Going back

`TO=` installs a specific commit or tag and pins the checkout there (it is left on that
commit, not on a branch); upgrades then leave it alone until you name a branch again:

```bash
sudo make upgrade TO=4268d13
```

```bash
sudo netmore-upgrade main
```

`netmore-upgrade [BRANCH|COMMIT|TAG]` is the same command, installed by `make install`
with the checkout's location and the install layout filled in: use it when the checkout
is pinned to a commit older than `make upgrade` itself. `TO=BRANCH` follows another branch
from then on. Every commit from `5c94c59` on can be installed (earlier versions'
`make install` overwrote changed files). A version that does not understand your current
configuration is refused by its own `check-config` before anything is installed.

`netmore-upgrade` exits 0 when it upgraded, was already up to date, is pinned, or skipped
a commit that failed before; 1 when the upgrade failed; 2 when it refused (usage, local
changes).

### When an upgrade fails

A version that fails to build, is rejected by `check-config`, fails to install, or whose
service does not start (or stops within 10 seconds) is rolled back: the checkout and the
previous version are put back and the service is restarted. The failure is recorded in
`/var/lib/netmore-upgrade/upgrade.state`; `netmore doctor` reports it as
`upgrade.failed`, so the running service notifies you, and `make upgrade` without `TO=`
skips that commit until a newer one appears. Naming the branch retries it:

```bash
sudo netmore-upgrade main
```

The web frontend only shows the events, so a frontend that fails to restart is reported,
not rolled back.

### Unattended upgrades

`netmore-upgrade.timer` runs `netmore-upgrade` once a day, at a random time in the four
hours after midnight. It is off until you enable it:

```bash
sudo systemctl enable --now netmore-upgrade.timer
```

```bash
journalctl -u netmore-upgrade
```

The upgrade service also finds Go in `/usr/local/go/bin`, where the official tarball puts
it. Git commands run as the checkout's owner, so root never leaves files in your `.git`
and fetches use that user's SSH keys; a checkout owned by root works the same way. Root
builds and installs whatever the checkout holds, so its owner, and anyone who can push to
the branch it follows, can run code as root on the host. Before enabling the timer, keep
the checkout owned by root or an admin.

### Signed upgrades

To install only commits you signed, set this in the checkout, as its owner:

```bash
git -C /srv/netmore config netmore.verifySignatures true
```

A commit `git verify-commit` does not accept, with the owner's GnuPG keyring or
`gpg.ssh.allowedSignersFile` for SSH signatures, is then not installed: it is recorded as
a failed upgrade (`netmore doctor` reports it) and skipped until a newer commit appears.
This covers `make upgrade TO=…` too, so a revert to a commit from before you signed needs
the setting removed for that run. With GnuPG any key in that keyring passes unless you set
`gpg.minTrustLevel` (see [Security](Security#upgrades)).

## Log rotation and the event store

| File | Rotation (`/etc/logrotate.d/netmore`) |
|---|---|
| `/var/lib/netmore/events.jsonl` | monthly, or at 100 MB when logrotate runs (daily); 12 kept, compressed from the second |
| `/var/log/netmore/bans.log` | monthly; 6 kept, compressed from the second |

The event store is append-only JSON lines. Both files are rotated with `copytruncate`:
NetMore keeps them open in append mode and needs no signal, and
fail2ban follows the truncation. `netmore stats`, `netmore show` and the web frontend read
the current `events.jsonl` and the most recent rotated one (`events.jsonl.1`, left
uncompressed by `delaycompress`).

Each report is a few KB. `maxsize 100M` applies only when logrotate runs, so a long flood
of forged scanners can fill the file system that holds `/var/lib/netmore` in between; a
separate file system or a quota for it contains that. If you change the rotation, keep one
config for these files: logrotate stops on duplicates, and `netmore doctor` checks.

What to keep in a backup: `/etc/netmore` (configuration, secrets, the web password) and,
if you want the history, `/var/lib/netmore`.

## Containers

**Docker.** The image is built from the checkout, so upgrading is a pull and a rebuild:

```bash
git pull && docker compose up -d --build
```

(with `-f compose.yaml -f docker-compose.frontend.yml` if you run the web frontend).
`docker compose logs netmore` shows NetMore's log and `docker compose exec netmore netmore
doctor` runs the checks.

**Podman.** Rebuild the image (`sudo podman build -t localhost/netmore:latest .`) and
`sudo systemctl restart netmore`.

**Kubernetes.** Push the new image under a new tag and set it in the DaemonSet; it rolls
out one node at a time. `kubectl -n netmore logs ds/netmore` shows a pod's log.

The image has no logrotate, so nothing rotates the event store in its volume or
`hostPath`, nor the ban log the containers write on the host (`make install-fail2ban`
installs no logrotate config; `make install` does). Rotate them from the host
(for example with a logrotate entry like the one above, pointed at the volume's path
from `docker volume inspect`), or remove old events from time to time.
