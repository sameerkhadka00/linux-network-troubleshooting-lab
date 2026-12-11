# Linux Network Troubleshooting Lab

A two-VM Ubuntu Server lab on an Apple Silicon Mac using UTM. The server hosts an Nginx page; the client tests HTTP, host reachability, and DNS resolution.

## Environment

| Machine | Address observed during lab | Role |
| --- | --- | --- |
| lab-server (UTM display name: Kab-server) | 192.168.64.2 | Nginx web server |
| lab-client | 192.168.64.3 | curl, ping, resolvectl, dig |

Both VMs use Ubuntu Server ARM64, 2 GB RAM, a 20 GB virtual disk, and UTM Shared Network. Both must be running simultaneously. Addresses are assigned automatically and may change.

```text
Mac / UTM Shared Network
  ├── lab-client (192.168.64.3)
  │       └── HTTP request on TCP port 80 ──┐
  └── lab-server (192.168.64.2) ◀───────────┘
          └── Nginx → /var/www/html/index.html
```

## Working HTTP check

On the client:

```bash
curl --max-time 5 http://192.168.64.2
```

Observed output:

```text
Samir's Linux troubleshooting lab
```

[Saved working-page output](lab-evidence/baseline.txt). This file was recreated after the exercises because the original baseline file was empty.

## Incident 1: Nginx service outage

**Symptom:** The client could reach the host but could not load its web page after Nginx was deliberately stopped on the server with `sudo systemctl stop nginx`.

**Diagnostic commands and observed output:**

```bash
ping -c 3 192.168.64.2
curl --max-time 5 http://192.168.64.2
```

The captured client screen showed 3 packets transmitted, 3 received, and 0% packet loss. curl returned error 7 and failed to connect on port 80. Host reachability alone does not establish that HTTP is available.

Server-side diagnostic commands for this exercise:

```bash
systemctl status nginx --no-pager
sudo journalctl -u nginx -n 30 --no-pager
```

The outage was repeated to retain server-side evidence. [Stopped-service status](lab-evidence/nginx-stopped.txt) shows `inactive (dead)`. The [service journal](lab-evidence/nginx-journal.txt) records a successful deactivation and stop at 10:16:37 UTC on December 11, 2026, consistent with the deliberate stop rather than a crash.

**Root cause:** Nginx was intentionally stopped for the exercise.

**Fix:** On lab-server:

```bash
sudo systemctl start nginx
```

**Verification:** The client HTTP request returned the lab page again. See [recovery output](lab-evidence/incident1-recovery.txt). During the later evidence-capture repeat, [restored-service status](lab-evidence/nginx-restored.txt) confirmed `active (running)` following a successful start at 10:18:20 UTC.

## Incident 2: Incorrect DNS configuration

**Symptom:** The client's lookup for example.com timed out while the Nginx page remained reachable by IP.

**Initial observation:** Pointing the client's DNS at `192.0.2.53` did not cause a failure. Even `dig @192.0.2.53 example.com +time=2 +tries=1` returned answers. Forwarding or interception is a possible explanation; its source was not established.

**Revised fault configuration:** An incorrect DNS port was configured on lab-client:

```bash
sudo resolvectl dns enp0s1 192.0.2.53:59999
sudo resolvectl domain enp0s1 '~example.com'
sudo resolvectl flush-caches
```

The client screen confirmed `192.0.2.53:59999` and the routing domain `~example.com` were active.

**Diagnostic procedure:**

```bash
timeout 10s resolvectl query example.com
echo $?
curl --max-time 5 http://192.168.64.2
```

**Observed output:** The lookup reached the 10-second limit and returned exit code `124`. The HTTP request returned `Samir's Linux troubleshooting lab`. See [DNS failure and HTTP evidence](lab-evidence/incident2-failure.txt).

The raw evidence also retains an unsuccessful curl invocation using `-s5`, followed by successful requests after correcting that typo. The option error was separate from the DNS fault.

**Root cause:** The client was deliberately configured to send example.com DNS queries to the incorrect endpoint `192.0.2.53:59999`. Name resolution timed out; direct HTTP access by IP continued working because that request did not require DNS.

**Fix:** Clear the temporary interface overrides and cached answers:

```bash
sudo resolvectl revert enp0s1
sudo resolvectl flush-caches
resolvectl query example.com
```

**Verification:** After reverting the interface overrides and flushing the cache, the lookup returned IPv4 and IPv6 addresses from the network in 29.8 ms. See [DNS recovery output](lab-evidence/incident2-recovery.txt).

## Additional troubleshooting observations

- Suspended VMs cannot serve requests. Both VMs were found suspended during initial connectivity troubleshooting; connectivity worked after both were resumed.
- `https://localhost` attempted port 443, but this lab only configured HTTP on port 80.
- Nginx commands belong on lab-server. An absent Nginx unit on lab-client is expected.
- SSH on lab-client had to be installed and started before evidence could be copied to the Mac using scp.

## Evidence coverage

- Both simulated incidents have observed failures and successful recoveries. The DNS failure and both recovery outputs are retained as text files.
- The Nginx failure was observed in the client screenshot during the original exercise. A later repeat added stopped-service status, journal entries, and restored-service status as linked text files.

Ubuntu installation media is excluded from version control. This repository contains documentation and lab evidence only.
