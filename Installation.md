NetMore watches the host it runs on: it captures that host's traffic and reads that
host's sshd logs. Every way of running it below gives it the host's network stack and
logs; they differ in how it is packaged and how much privilege it holds.

## Requirements

- **Linux** for live capture. macOS works for development and offline analysis
  (`netmore analyze`).
- To build: **Go ≥ 1.27**, a **C compiler** and the **libpcap headers**:

  | Distribution | Packages |
  |---|---|
  | Debian, Ubuntu | `apt install build-essential libpcap-dev` |
  | Fedora, RHEL | `dnf install gcc libpcap-devel` |
  | Alpine | `apk add gcc musl-dev libpcap-dev` |

- At runtime the binary needs **libpcap**. Offline analysis of pcap files does not use
  libpcap.
- **Privileges**: capture needs root or `CAP_NET_RAW` + `CAP_NET_ADMIN`; reading auth logs
  needs root or the `adm` group (the journal: `systemd-journal`); fail2ban's `client` mode
  needs root. See [Running without root](Running-unprivileged).

The container images are built from the source tree (`make docker`, `docker compose
build`) and need neither Go nor libpcap on the host.

## Choosing an installation

| Installation | Runs as | Bans through | Page |
|---|---|---|---|
| On a host, systemd service | root, restricted to `CAP_NET_RAW`, `CAP_NET_ADMIN`, `CAP_DAC_READ_SEARCH` and a sandbox | fail2ban (`client`, `log` or `both`), CrowdSec, `ban.command` | [Install on a host](Install-on-a-host) |
| On a host, unprivileged | the `netmore` user with `CAP_NET_RAW` + `CAP_NET_ADMIN` only | fail2ban (`log`), CrowdSec, `ban.command` | [Running without root](Running-unprivileged) |
| Docker / Docker Compose | root in a container with `NET_RAW`, `NET_ADMIN`, `DAC_READ_SEARCH`, host network | the host's fail2ban (`log`), CrowdSec | [Docker](Docker) |
| Podman (Quadlet) | as Docker, rootful | the host's fail2ban (`log`), CrowdSec | [Podman](Podman) |
| Kubernetes (DaemonSet) | as Docker, one pod per node | the node's fail2ban (`log`), an in-cluster CrowdSec LAPI | [Kubernetes](Kubernetes) |
| Web frontend (optional) | an unprivileged user that can only read the event store | – | [Web frontend](Web-frontend) |

The unprivileged host install is the strongest setup (see [Security](Security#running-unprivileged)):
a flaw in a parser then gives an attacker a user that can capture packets and read logs,
not root. Use the root service when you need fail2ban's `client` mode.

Do not run two of these on one host: they would capture the same traffic, notify every
scan twice and, for the systemd service and the Podman Quadlet, both be called
`netmore.service`.

## Make targets

Everything on a host is done with `make` in the git checkout:

| Target | What it does |
|---|---|
| `make build` | builds `./netmore` (position-independent, stripped) |
| `make build-web` | builds `./netmore-web` without cgo |
| `sudo make install` | installs NetMore, its units and its configuration ([Install on a host](Install-on-a-host)) |
| `sudo make install-unprivileged` | runs the service as the `netmore` user ([Running without root](Running-unprivileged)) |
| `sudo make install-fail2ban` | installs the fail2ban jail, filter and action ([Banning](Banning#fail2ban)) |
| `sudo make install-web` | installs the web frontend with systemd socket activation ([Web frontend](Web-frontend#with-systemd)) |
| `sudo make upgrade [TO=REF]` | upgrades, or goes back, and rolls back a version that fails ([Maintenance](Maintenance#upgrading)) |
| `sudo make uninstall`, `uninstall-fail2ban`, `uninstall-web` | removes what the install targets put in place ([Uninstallation](Uninstallation)) |
| `make dist` | builds `linux-amd64` and `linux-arm64` binaries in a Go container |
| `make docker` | builds the image `netmore:<version>` |
| `make test` | Go tests and the shell tests of the install and upgrade scripts ([Development](Development)) |
| `make clean` | removes build output |

Several install targets can be given at once (`sudo make install install-fail2ban
install-unprivileged`); `netmore doctor` then runs after the last of them only.

## After installing

1. Set a notification target ([Notifications](Notifications)) and run
   `sudo netmore test-notify`.
2. Decide how sources are banned ([Banning](Banning)).
3. Put your own, monitoring and upstream addresses in `allowlist`
   ([Configuration](Configuration)).
4. Run `sudo netmore doctor` and fix what it reports
   ([Running alongside other software](Running-alongside-other-software)).
5. Read the [operator checklist](Security#checklist-for-operators).
