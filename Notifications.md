## Targets

ntfy is the default notifier type and `https://ntfy.sh` the default server; a topic is
the only required value. With no `notify.targets` configured, setting the
`NETMORE_NTFY_TOPIC` environment variable (plus optional `NETMORE_NTFY_URL`,
`NETMORE_NTFY_TOKEN`) is enough. ntfy topics are public by name, so use a long random
topic or a token-protected server.

```yaml
notify:
  targets:
    - type: ntfy
      topic: netmore-7f3c9a1e2b
      token: ${NTFY_TOKEN}            # or username/password; url for self-hosted
    - type: telegram
      token: ${TELEGRAM_BOT_TOKEN}
      chat_id: "123456789"
      kinds: [ssh_login, scan_report] # only these event kinds
      min_severity: high              # per-target threshold
```

Every target takes `kinds` (only these event kinds), `min_severity` (a per-target
threshold) and `compact` (see [Message format](#message-format)). Put tokens in
`/etc/netmore/netmore.env` and refer to them as `${VAR}` ([Configuration](Configuration#variables-and-secrets)).
After changing targets, `sudo netmore test-notify` sends a sample alert to every one.

| `type` | Required | Notes |
|---|---|---|
| `ntfy` | `topic` | priority 2–5 from severity, emoji tags, nmap output as a Markdown code block (`markdown: false` to disable), `click` URL |
| `webhook` | `url` | POSTs JSON `{title, message, details, severity, kind, event}` with the full event; optional `headers` |
| `slack` | `url` | incoming webhook |
| `discord` | `url` | webhook (2000-character limit respected) |
| `telegram` | `token`, `chat_id` | HTML message with `<pre>` block |
| `gotify` | `url`, `token` | Markdown display extra |
| `email` | `smtp_host`, `from`, `to` | port 587 STARTTLS by default (`smtp_port`), 465 implicit TLS, `username`/`password`; a server that does not offer STARTTLS is refused (anyone on the path can strip it), except on `localhost`; `starttls: false` sends without encryption |
| `pushover` | `token` (application), `user_key` | priority 1 for critical, −1 below medium; optional `device` |
| `pushbullet` | `token` (access token) | note push; optional `device` (device iden) or `channel` (channel tag) |
| `signal` | `url`, `from`, `to` | through a [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api) server; `to` takes numbers and `group.…` IDs |
| `matrix` | `url` (homeserver), `token` (access token), `room` | room ID (`!id:server`) or alias (`#name:server`, resolved once); HTML message with `<pre>` block |
| `teams` | `url` | Microsoft Teams Workflows webhook; Adaptive Card coloured by severity |
| `mattermost` | `url` | incoming webhook; optional `channel` override |
| `rocketchat` | `url` | incoming webhook; optional `channel` override |
| `googlechat` | `url` | space webhook (the full URL including `key` and `token`) |
| `zulip` | `url`, `username` (bot email), `token` (API key), `channel` or `to` | channel message under `topic` (default `netmore`), or a direct message to the `to` addresses |
| `pagerduty` | `routing_key` | Events API v2; severity critical/error/warning/info; one `dedup_key` per (host, scan, source), so a scan's alert and report land in one incident; the in-progress alert carries the full summary and the partial reconstruction, and the report joins the same incident |
| `opsgenie` | `token` (API key) | priority P1–P5 from severity, same grouping via `alias`: the in-progress alert carries the full summary and the partial reconstruction, and the report joins the same incident; `url: https://api.eu.opsgenie.com` for the EU region |
| `apprise` | `url`, and `key` or `urls` | an [Apprise API](https://github.com/caronc/apprise-api) server, which reaches 100+ further services; `key` uses its stored configuration, `urls` is stateless; optional `tag`, `markdown: true` |
| `command` | `command` | runs a program (no shell) with the `webhook` JSON on stdin and `NETMORE_TITLE`, `NETMORE_MESSAGE`, `NETMORE_DETAILS`, `NETMORE_SEVERITY`, `NETMORE_KIND`, `NETMORE_SOURCE`, `NETMORE_HOST`, `NETMORE_EVENT_ID` in the environment; a non-zero exit is a failed delivery |

Aliases: `smtp` = `email`, `msteams` = `teams`, `rocket.chat` = `rocketchat`, `google_chat` /
`gchat` = `googlechat`, `exec` = `command`. `url` also overrides the API endpoint of the
hosted services (Pushover, Pushbullet, Telegram, PagerDuty, Opsgenie), e.g. for a proxy.

More examples of every type are in
[`netmore.example.yaml`](https://github.com/romeq/netmore/blob/main/netmore.example.yaml):

```yaml
    - type: webhook                 # full event as JSON
      url: https://hooks.example.com/netmore
      headers: {Authorization: "Bearer ${HOOK_TOKEN}"}
    - type: email
      smtp_host: smtp.example.com
      smtp_port: 587                 # 465 = implicit TLS
      username: alerts@example.com
      password: ${SMTP_PASSWORD}
      from: alerts@example.com
      to: [ops@example.com]
    - type: matrix
      url: https://matrix.example.org
      token: ${MATRIX_ACCESS_TOKEN}
      room: "#security:example.org"
    - type: command                 # JSON on stdin, NETMORE_* env vars
      command: [/usr/local/bin/netmore-alert, --json]
```

## Message format

Every message is rendered from the event's data: the title says which host, who and what,
then comes whether the source is banned, and lines or sections without data are left out.
With `notify.compact` (or `compact: true` on a target) that is a few lines, e.g. the open
ports, the kinds of scan and command, the ban and what the source did before:

```
[HIGH] web1: 203.0.113.9 scanned 1000 ports, 2 open
22/tcp · 80/tcp
SYN, versions, OS detection · nmap -sS -sV -O · took 18s
Banned for 24h via CrowdSec
Previously: 2 scans (nmap, unidentified scanner), 2 SSH probes, 10 HTTP connections
```

When the source was already banned, the title and the ban line say so (`Already banned
before these attempts, at 06:18 for 24h via CrowdSec`), also after a restart; a ban from
while a scan ran reads `Banned during this scan`. fail2ban decides how long its bans last,
so they carry no duration, and one older than a day no longer counts. *Previously* counts
what the address did since its first scan, in the order first seen, for as long as it is
watched (`followup.window`); it needs `followup.enabled`.

Scans by an address that was banned before they began are stored with the action `not
notified: already banned before this scan` and not sent; the verdict lists them as `while
banned`. One that saw open ports is sent, since the ban is evidently not blocking: it may
have been lifted, have run out or cover only some ports.

`webhook` and `command` keep the full `event` JSON.

When a target delivered a scan's `scan_alert`, its `scan_report` follows silently, so the
phone buzzes once per scan: ntfy, Pushover, Gotify, Telegram, Discord and Matrix lower the
priority or suppress the sound, and PagerDuty and Opsgenie fold the follow-up into the same
incident. A target that filtered or failed the alert gets a normal report.

Without `compact`, a message has sections: what the scanner saw, the scan, where it came
from and what the source did before, or the timeline, or how to fix a setup problem. Lists
are capped and messages cut to each platform's limit. The raw nmap-style reconstruction is
delivered by `webhook`, `command`, `pagerduty` and `opsgenie` only; `netmore show` prints
it. A scan's in-progress alert is always short, except on PagerDuty and Opsgenie, whose
incident keeps the first event's body and so gets the full alert.

## Delivery

Delivery is asynchronous with three attempts. SSH logins and critical events have their
own queue and are delivered first, so a flood of other events (for example from forged
scanners, each with its own cooldown) cannot delay or drop them. One notification per
(kind, source) is sent per `notify.cooldown` (10m); logins are exempt.

Text the remote side chose (user names, requests) cannot mention a channel: mention syntax
is neutralised per platform. On targets that render Markdown (ntfy, Gotify, Discord,
Mattermost, Rocket.Chat, Zulip, Teams, Apprise with `markdown: true`) it cannot form a link
or image either, or close a code block: a word joiner goes into `](`, `][`, `]:`, after
`<` and between backticks. Redirects are followed only within the target's host (and from
`http` to `https` there), since the request carries the target's token in its URL, headers
or body. [Security](Security#notifications-and-secrets) has the details.

Notifications need the endpoints to be reachable: `netmore doctor` checks every one,
through `HTTPS_PROXY` when set (put it in `/etc/netmore/netmore.env`).

## The allowlist

For an address in `allowlist`, only `ssh_login` and critical events are sent, subject to
`min_severity`. Its other SSH events are still stored with the action `not notified: in
allowlist`, so `stats` and `show` list them; its scans are not recorded. The netmore jail's
`ignoreip` and CrowdSec parser whitelists do not affect notifications: stock configs exempt
whole private ranges, and a LAN host that brute-forces its way in must still be reported.

## Events and severities

| Kind | Severity | Sent by default |
|---|---|---|
| `scan_alert` – scan detected: short heads-up (source, ban; the full summary on PagerDuty and Opsgenie) | medium; high with `-O`/`-sV`/NSE | yes (`notify.scan_progress`) |
| `scan_report` – what the scan did and saw, when it ends | same | yes, unless its source was already banned and it saw no open port |
| `ssh_login` | low; high for root; critical after a brute force or a scan from the same address, at least high from a watched scanner | high and critical ones; low ones only if `min_severity` allows (`ssh.notify_logins: false` sends none) |
| `ssh_bruteforce` | high | yes |
| `ssh_probe` | low; medium if Nmap or part of a scan | stored only (verdicts list them) |
| `ssh_logout` | info | stored only |
| `ban` | that of the triggering event | stored only (the trigger's notification says "banned") |
| `setup_warning` – other software or settings stop NetMore from working | medium | yes, once per new problem |
| `scan_return` – a scanner came back and tried something (once per watch) | high for SSH attempts, medium otherwise; low for known indexers | stored only (the verdict tells it) |
| `scan_verdict` – what a scanner did after its scan: first after `followup.quiet`, then updates every `followup.update_interval` | highest of the entries reported; low for indexers that never tried to log in | yes (never held back by `notify.cooldown`) |
| `scan_followup` – a scanner's later connections (timeline record) | low | stored only |
| `ssh_failures` – failed SSH logins from one address (timeline record / roll-up) | low | stored only |

Every event, sent or not, is stored in the event store, where `netmore stats`,
`netmore show`, the web frontend and [log shippers](Running-alongside-other-software#log-shippers)
read it.
