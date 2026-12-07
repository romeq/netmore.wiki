NetMore is built to run on top of whatever else the server runs – UFW, firewalld,
CrowdSec, Docker, Kubernetes, log shippers – and never edits another program's
configuration. It asks the blocking system the host already runs to ban
([Banning](Banning)), reads the logs sshd already writes, and leaves its own files where
log shippers can pick them up.

## `netmore doctor`

Instead of changing other software, `netmore doctor` (run by `make install`, at startup
and hourly by the service) checks the software around it and reports what stops NetMore
from working, naming the file or service responsible and the fix:

```bash
sudo netmore doctor
```

```
WARN  fail2ban   The netmore jail is disabled by /etc/fail2ban/jail.d/zz-local.local (enabled = false), so NetMore's bans fail.  [fail2ban.jail-missing]
      fix: Set enabled = true in the [netmore] section of /etc/fail2ban/jail.d/zz-local.local, or remove that line.
```

It exits 1 when it finds a problem (`-json` for machine-readable output). The service
logs each problem as a warning and sends one `setup_warning` notification for new ones;
an unchanged problem is notified again after a week at the earliest, and a network check
must fail twice in a row first. `doctor.enabled`, `doctor.interval` and `doctor.notify`
control the service's runs ([Configuration](Configuration#doctor)). It only reads.

What it checks:

| Software | Checks |
|---|---|
| fail2ban | installed and running; the netmore jail exists (or which file disables it); its log file exists (fail2ban will not start without it); `maxretry`, `logpath` and `backend` that ignore NetMore's ban log; actions that only notify; a ban action whose tool (iptables, nft) or service (UFW, firewalld) is missing; the socket hidden from the sandbox; a short `bantime`. `fail2ban-client -d` shows the effective jail, the INI files show who set what |
| UFW, firewalld, nftables, iptables, CSF, Shorewall | bans on a firewall that is off; `nftables.service` with `flush ruleset`, firewalld's iptables backend, CSF, Shorewall and saved iptables rules that wipe fail2ban's rules on reload; UFW's outgoing policy when alerts cannot get out |
| Docker, Podman, Kubernetes (kube-proxy iptables/IPVS, Cilium, Calico, k3s, RKE2, microk8s) | bans that do not reach forwarded traffic; XDP programs in front of packet capture; capture interfaces off the default route (`docker0`, `cni0`, `kube-ipvs0` are never picked automatically) |
| CrowdSec | the LAPI login; a bouncer that actually pulls decisions; the firewall bouncer's `iptables_chains`/`nftables_hooks` on forwarding hosts (`*.yaml.local` included); reuse of the agent's credentials |
| sshd, rsyslog, syslog-ng, journald | an auth log nobody writes any more (syslog removed, forwarding only); no log source at all; journal permissions and `Storage=none`; `LogLevel QUIET`; a `SyslogFacility` that writes elsewhere |
| Tailscale SSH, Teleport, Google Cloud IAP | SSH that bypasses sshd; IAP's shared source range missing from the allowlist |
| Outbound proxies and egress firewalls | every notifier endpoint is reachable (through `HTTPS_PROXY` when set; put it in `/etc/netmore/netmore.env`) |
| logrotate | another config that also rotates NetMore's files (logrotate stops on duplicates); NetMore's config removed |
| Log shippers | a shipper configured for NetMore's events whose service user cannot read them |
| systemd | a full copy of the unit in `/etc/systemd/system` that shadows the installed one |
| Web frontend (`make install-web`) | a missing `netmore-readers` group, or no ACL that lets it read `/var/lib/netmore` (`systemd-tmpfiles` did not run, or the file system has no POSIX ACLs) |
| NetMore's own files | `/etc/netmore`, `netmore.yaml` or `netmore.env` owned or writable by anyone but root (the configuration names commands root runs); `netmore.env` or `netmore.yaml` readable by other users; an upgrade that failed or was refused |

Inside a container (Docker, a Kubernetes pod) the host's services are out of sight, so
only capture, SSH sources, CrowdSec and notifier checks run; a system container that
boots systemd (LXC on Proxmox) is checked like a host.

Run `sudo netmore doctor` after changing the configuration or the software around
NetMore. `sudo netmore doctor` in a shell runs without the service's sandbox.

## Firewalls

NetMore does not add firewall rules; fail2ban, CrowdSec's bouncers or your
`ban.command` do ([Banning](Banning)). Packet capture sees inbound packets before
netfilter and outbound packets after it, so the firewall does not hide scans from NetMore,
and only replies that actually left the host count in a reconstruction
([Capabilities](Capabilities#how-it-works)).

What goes wrong in practice, and what the doctor reports, is a firewall that undoes the
bans: `nftables.service` with `flush ruleset`, firewalld on its iptables backend, CSF,
Shorewall or saved iptables rules that wipe fail2ban's rules on reload, and a ban action
for a firewall that is not running. Under the systemd unit, firewall tools that write
state (CSF) need `ReadWritePaths=` in a drop-in.

## Docker, Podman and Kubernetes hosts

- **Bans and forwarded traffic.** A ban in `INPUT` (or nftables' `input` hook, UFW,
  firewalld) does not stop traffic forwarded to published ports and NodePorts. The doctor
  prints the override for the netmore jail; see
  [Banning](Banning#bans-on-container-hosts). Kubernetes in IPVS mode needs none; Cilium
  handles service traffic in eBPF before netfilter, so block there.
- **Capture interfaces.** The default is the first up, non-loopback interface;
  `docker0`, `cni0` and `kube-ipvs0` are never picked automatically. Avoid `any`: it also
  captures every container bridge, veth and CNI bridge.
- **XDP.** Programs attached in XDP drop packets before packet capture sees them; the
  doctor warns.
- **Ports Docker publishes** bypass UFW and firewalld, which matters for the
  [web frontend](Web-frontend#with-docker-compose): keep it on `127.0.0.1`.
- **Pod and service networks** that probe nodes legitimately (Prometheus, health checks)
  belong in the allowlist; MetalLB or kube-vip addresses that are not on an interface in
  `local_addresses` ([Kubernetes](Kubernetes#settings)).

NetMore itself can run in a container on such hosts: [Docker](Docker), [Podman](Podman),
[Kubernetes](Kubernetes).

## CrowdSec

NetMore is a CrowdSec machine of its own that posts decisions; CrowdSec's bouncers
enforce them, on this host and, with a shared LAPI, across the fleet. Register a separate
machine rather than reusing the agent's `local_api_credentials.yaml`, and make sure a
bouncer pulls decisions; the doctor checks both and, on forwarding hosts, the firewall
bouncer's `iptables_chains` / `nftables_hooks`. CrowdSec's parser whitelists are honoured.
See [Banning](Banning#crowdsec).

## sshd and its logs

NetMore reads what sshd already logs: `/var/log/auth.log`, `/var/log/secure` or the
journal (`ssh.source: auto` picks existing files, else journald). It needs `LogLevel` of
at least `INFO` (not `QUIET`) and a `SyslogFacility` that reaches those files. The doctor
reports an auth log nobody writes any more (syslog removed, or forwarding only), no log
source at all, journal permissions and `Storage=none`.

SSH that bypasses sshd (Tailscale SSH, Teleport) is not seen. Google Cloud IAP connects
from a shared source range; put it in the allowlist.

On hosts with untrusted local users prefer `ssh.source: journald`: any local user can
write lines as `sshd` to the syslog files ([Restrictions](Restrictions)).

## Log shippers

`/var/lib/netmore/events.jsonl` holds every event as one JSON object per line (`id`,
`time`, `kind`, `severity`, `host`, `source`, `title`, `summary`, `details`, `origin`,
`actions`, `scan`, `ssh`, `followup`, `ban`, `past`, `scanned`; a few KB each).
[`contrib/logging`](https://github.com/romeq/netmore/tree/main/contrib/logging) has ready
configurations – each validated with the shipper itself where it has a checker; `make
install` copies them to `/usr/local/share/doc/netmore/logging`:

| Shipper | File |
|---|---|
| Filebeat, Elastic Agent | `filebeat.yml` |
| Fluent Bit | `fluent-bit.yaml` |
| Fluentd, fluent-package, td-agent | `fluentd.conf` |
| Vector | `vector.yaml` |
| Grafana Alloy (Promtail's successor), Loki | `config.alloy` |
| OpenTelemetry Collector | `otelcol.yaml` |
| Splunk Universal Forwarder | `splunk-inputs.conf`, `splunk-props.conf` |
| Datadog Agent | `datadog.yaml` |
| Wazuh / OSSEC | `wazuh-ossec.conf`, `wazuh-rules.xml` |
| rsyslog, syslog-ng (to a SIEM) | `rsyslog.conf`, `syslog-ng.conf` |
| Amazon CloudWatch agent | `cloudwatch.json` |
| Google Cloud Ops Agent | `google-ops-agent.yaml` |

Vector, Alloy, the OpenTelemetry Collector, Fluentd, the Datadog Agent, Splunk UF and
Ubuntu's rsyslog run as their own users, which cannot read `/var/lib/netmore` (mode
0750). `netmore doctor` notices a shipper configured for NetMore's events that cannot read
them and prints the `setfacl` commands that grant it access (including a default ACL, so
rotated files stay readable). With `log.format: json` NetMore's own log lines in the
journal are JSON too, for shippers that read the journal.

## logrotate

`/etc/logrotate.d/netmore` rotates the event store and the ban log with `copytruncate`
([Maintenance](Maintenance#log-rotation-and-the-event-store)). Another config that also
rotates these files makes logrotate stop; the doctor reports it, and a removed NetMore
config.

## Outbound proxies and egress firewalls

Notifications and CrowdSec need outbound connections. The doctor checks that every
notifier endpoint is reachable, through `HTTPS_PROXY` when set; put it in
`/etc/netmore/netmore.env`. With UFW, it reports an outgoing policy that keeps alerts in.
