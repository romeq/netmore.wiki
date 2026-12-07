## Source layout

```
cmd/netmore         CLI: run, analyze, stats, show, test-notify, check-config, doctor
cmd/netmore-web     read-only web view of the event store (docker-compose.frontend.yml)
internal/packet     decoded packet model
internal/capture    libpcap live capture, pure-Go pcap/pcapng reader, decoder
internal/scan       probe classification, nmap signatures, sessions, report and rendering
internal/sshmon     sshd log parsing, brute-force tracking, file/journald followers
internal/followup   scanner timelines: entries, verdicts, watch timers, known indexers
internal/engine     correlation, severity, bans, enrichment, storage, notification
internal/ban        ban manager and the command backend
internal/netgroup   which source addresses count as one (an IPv6 /64)
internal/crowdsec   CrowdSec LAPI backend
internal/doctor     checks of the software around NetMore (`netmore doctor`)
internal/hostnet    default-route interfaces, virtual/VPN interface names, XDP detection
internal/notify     dispatcher and notifiers (ntfy, chat, push, incident tools, Apprise, command)
internal/jail       fail2ban backend and `fail2ban-client -d` parser
internal/origin     reverse DNS and MaxMind GeoIP/ASN lookup
internal/event      event model and JSONL store
internal/web        netmore-web's server, pages and their hardening
internal/config     YAML config with defaults and validation
internal/sdnotify   systemd readiness, status and watchdog notifications
contrib/            fail2ban jail, filter and action; systemd units, drop-in, tmpfiles, sysusers;
                    logrotate; Docker config; Podman Quadlet; Kubernetes DaemonSet; log shippers;
                    install/conffile.sh (keeps locally changed files on install and upgrade),
                    install/host.sh (systemctl, netmore doctor and other steps on the host),
                    install/upgrade.sh (make upgrade and netmore-upgrade)
```

## Building

Requirements are in [Installation](Installation#requirements). `make build` builds
`./netmore` (position-independent, `-trimpath`, stripped), `make build-web` builds
`./netmore-web` without cgo, `make dist` builds `linux-amd64` and `linux-arm64` binaries in
a Go container, and `make docker` the image. macOS works for development and offline
analysis.

## Tests

```bash
make test
```

`make test` runs the Go tests and the shell tests of the install and upgrade scripts. The
parsers of packets, pcap files, banners, sshd lines and `fail2ban-client -d` output have
fuzz targets; `go test` replays their seeds and any failing input saved under
`testdata/fuzz`, and this fuzzes one:

```bash
go test ./internal/sshmon -run '^$' -fuzz FuzzUserName -fuzztime 1m
```

The fuzz targets are `FuzzDecode`, `FuzzReadFile`, `FuzzTracker`, `FuzzParseBanner`,
`FuzzParseLine`, `FuzzUserName` and `FuzzParseDump`.

The scan tests in `internal/scan/scan_test.go` drive the tracker with synthetic packet
sequences shaped like nmap's; they are the quickest way to try a new detection. Real nmap
7.95 captures and nmap's own output are kept in `internal/scan/testdata` and replayed by
`TestRealNmapScans` ([Capabilities](Capabilities#verification)).

## CI

CI (`.github/workflows/ci.yml`, on pushes to `main` and on pull requests) runs gofmt,
`go vet`, golangci-lint, `go test -race`, shellcheck, govulncheck, each fuzz target for
30 s, the Docker builds of both images, and `contrib/install/e2e-upgrade.sh`: a real
install on the runner's systemd that is upgraded, rolled back, reverted to a commit older
than `make upgrade`, upgraded again by the timer's service and uninstalled. That run also
checks that the running service cannot read `/etc/shadow` and that the upgrade state
directory belongs to root alone. [Security](Security#build-and-ci) describes how CI
itself is locked down.

NetMore has three direct Go dependencies; adding one needs a maintainer's approval.
