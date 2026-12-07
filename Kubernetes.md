[`contrib/kubernetes/netmore.yaml`](https://github.com/romeq/netmore/blob/main/contrib/kubernetes/netmore.yaml)
runs NetMore as a DaemonSet on every node (control plane included), each pod watching
the node it runs on.

## Install

Build and push the image first (`make docker`, then tag it for your registry) and change
`image:` in the manifest. Then:

```bash
kubectl apply -f netmore.yaml
```

```bash
kubectl -n netmore create secret generic netmore-env --from-literal=NETMORE_NTFY_TOPIC=netmore-$(openssl rand -hex 8)
```

```bash
kubectl -n netmore exec ds/netmore -- netmore stats
```

Pods read the Secret and the ConfigMap when they start: after changing either, restart
them with `kubectl -n netmore rollout restart ds/netmore`.

## What the manifest sets up

- **Namespace** `netmore`, labelled for privileged pods (Pod Security Admission):
  `hostNetwork` and `hostPath` are rejected under the baseline profile.
- **DaemonSet**: `hostNetwork`, `dnsPolicy: ClusterFirstWithHostNet` (to resolve an
  in-cluster CrowdSec LAPI), tolerations for every node, rolling updates one node at a
  time, a 30-second termination grace period, no service account token and no service
  links.
- **Security context**: root, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`,
  all capabilities dropped but `NET_RAW`, `NET_ADMIN` and `DAC_READ_SEARCH`, and the
  runtime's default seccomp profile (kubelet runs pods unconfined unless told otherwise).
- **Mounts** from the node: `/var/log` (read-only), `/var/log/netmore`,
  `/var/lib/netmore`, the journal machine ID and the time zone; an `emptyDir` for `/tmp`.
  Nodes whose journal is only in memory need the commented-out `/run/log/journal` mount.
- **Resources**: requests `50m` CPU and `64Mi`, a `512Mi` memory limit.

## Settings

Settings come from the `netmore-settings` ConfigMap and an optional `netmore-env` Secret
with the same `NETMORE_*` variables as the [Docker image](Docker#settings);
`NETMORE_HOSTNAME` is the node's name. The ConfigMap's defaults: each node's default-route
interface (avoid `[any]`: it also captures every pod veth and the CNI bridge), no
allowlist, `NETMORE_SSH_SOURCE: auto`, `NETMORE_NOTIFY_MIN_SEVERITY: medium`,
`NETMORE_FAIL2BAN: "false"` and `NETMORE_LOG_FORMAT: json`. The Secret holds notification
tokens and CrowdSec machine credentials; the pods start without it.

Pod and service networks that probe nodes legitimately (Prometheus scrapes, health
checks) belong in `NETMORE_ALLOWLIST`, e.g. `[10.42.0.0/16]`. MetalLB or kube-vip
addresses that are not on an interface belong in `local_addresses`, which needs a
configuration file of your own mounted over `/etc/netmore/netmore.yaml`
([Configuration](Configuration)).

## Banning

Bans go to the node's fail2ban in `log` mode, or to an in-cluster CrowdSec LAPI:

- **fail2ban**: run fail2ban on the nodes with NetMore's jail (`make install-fail2ban`)
  and set `NETMORE_FAIL2BAN=true`; the pods write `/var/log/netmore/bans.log` on the node.
- **CrowdSec**: register a machine and put its credentials in the Secret:

  ```bash
  kubectl -n crowdsec exec deploy/crowdsec-lapi -- cscli machines add netmore --auto -f -
  ```

  with `NETMORE_CROWDSEC=true`,
  `NETMORE_CROWDSEC_URL=http://crowdsec-service.crowdsec.svc.cluster.local:8080`,
  `NETMORE_CROWDSEC_LOGIN` and `NETMORE_CROWDSEC_PASSWORD`.

A ban in `INPUT` does not stop traffic kube-proxy forwards to NodePorts; see
[Banning](Banning#bans-on-container-hosts). Kubernetes in IPVS mode needs no change; on
Cilium clusters NodePort traffic is handled in eBPF before netfilter, so block there.

Upgrading: [Maintenance](Maintenance#containers). Removing: [Uninstallation](Uninstallation#kubernetes).
