A scan answers what someone learned about the host; what they do with it answers whether
they are after it. Every address that scans the host stays **watched** for
`followup.window` (7 days) after its latest activity, also across restarts, and everything
it does goes on its **timeline**:

- **SSH:** every failed login (users, methods), from the scan alert on, any successful
  login, and probes that never got to a login.
- **Connections to any port** after the scan ended, with what was sent first: the HTTP
  request line with `Host` and `User-Agent`, a TLS ClientHello with its server name, an
  SSH client ident (`SSH-2.0-libssh_0.9.6`), or the first bytes; connections that sent
  nothing; refused ones (closed ports).
- **UDP datagrams**, answered or not.
- **Attempts that got no reply**, listed as *blocked* after a NetMore ban: capture sees
  packets before the firewall drops them.
- **Further scans**, and NetMore's own bans.

Connections that turn out to be part of a new (slow) scan are reported as that scan. A
scan split by `detection.session_max` counts as one.

## Notifications

The first time a scanner comes back and *tries* something (an SSH login attempt, or data
a service on this host answered), a `scan_return` event is stored, and bans it if
`ban.on` says so. It is not sent: brute force and logins are notified at once by their own
events, and everything else by the verdict.

Once the address has 2 or more timeline entries (the scan is one) and has been quiet for
`followup.quiet` (10m), a `scan_verdict` notification sends the whole timeline and a
verdict. After that, every `followup.update_interval` (24h) a verdict update sends
whatever is new, if anything; until then it is stored every `followup.interval` (10m), so
`show` has it. (Before `update_interval` existed, `interval` set how often updates were
sent.) An address that never pauses gets its first verdict `followup.max_wait` (1h) after
its second entry at the latest.

```
[HIGH] web1: 203.0.113.50 came back and tried to log in
→ Banned via fail2ban at 10:18, 15 min after its scan

What it did
• 10:02  Scan (nmap): -sS -sV, 1000 ports; saw 22/tcp ssh, 80/tcp http
• 10:14  14 failures in 3m: root×9, admin×3, ubuntu×2 (password)
• 10:18  80/tcp  GET /wp-login.php HTTP/1.1 (Host: example.org; UA: Mozilla/5.0)
• 10:18  Banned via fail2ban
• 11:30  22/tcp  40 attempts, blocked
```

## Verdicts

The verdict is the first that applies of:

1. *came back and tried to log in*
2. *came back* (anything this host answered)
3. *came back, blocked* / *came back, no reply*
4. *scanned again*
5. *scanned and left*

A verdict notification's severity is the highest of the entries it reports, so updates
made only of blocked attempts are low and stored, not sent, with the default
`notify.min_severity`. Scans by an address that was already banned when they began are
listed as `while banned`.

## Known indexers

Addresses of internet indexers (Shodan, Censys, Shadowserver, Stretchoid) are labelled
`known indexer (<name>)`, by AS number (needs the GeoIP ASN database) or by reverse DNS
under the service's own domain that **resolves back to the address**: anyone can set
their PTR record to `scanner.shodan.io`, only Shodan can make it resolve back. Their
returns and verdicts are low unless they try to log in. `followup.indexers.reverse_dns`
and `followup.indexers.asn` add more, e.g. domains seen in your logs such as
`censys-scanner.com` or `binaryedge.ninja`. With `origin.reverse_dns: false`, only AS
numbers are used.

```yaml
followup:
  indexers:
    reverse_dns: [censys-scanner.com, binaryedge.ninja]
    asn: [64496]
```

## Watch first, ban later

By default a scanner is banned when its scan ends (`ban.on` includes `scan_report`), if it
completed a TCP handshake (see [Banning](Banning#only-proven-sources)), so you see that it
came back, not what it would have tried. To see it, ban on the return instead; the
scanner then gets one attempt before the ban:

```yaml
ban:
  on: [scan_return, ssh_bruteforce]
```

## Looking it up

Failed SSH logins from addresses that never scanned are stored too (`ssh_failures`, one
record per burst, not notified), so `show` and `stats` see them below the brute-force
threshold. `netmore show <ip>` prints any address's timeline and verdict:

```bash
sudo netmore show 203.0.113.50
```

`netmore stats` includes what scanners did next, and the [web frontend](Web-frontend)
shows each source's verdict and timeline.

## Settings

| Key | Default | Meaning |
|---|---|---|
| `followup.enabled` | true | watch scanners after their scan |
| `followup.window` | 168h | how long a scanner stays watched after its latest activity |
| `followup.quiet` | 10m | silence before an address with 2+ entries gets its first verdict |
| `followup.update_interval` | 24h | after that, how often a verdict update sends new entries (if any) |
| `followup.interval` | 10m | how often new entries are stored |
| `followup.max_wait` | 1h | first verdict at the latest this long after the second entry |
| `followup.max_watched` | 50000 | watched addresses kept; the least recently active is dropped first |
| `followup.indexers` | – | extra `reverse_dns` suffixes and `asn` numbers of known indexers |

Follow-ups are matched by exact address: an attacker who scans from one address and
attacks from another gets two unrelated timelines ([Restrictions](Restrictions)).
