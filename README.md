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
sudo journalctl -u nginx -n 20 --no-pager
```

The server status and journal output have not been retained in this repository.

**Root cause:** Nginx was intentionally stopped for the exercise.

**Fix:** On lab-server:

```bash
sudo systemctl start nginx
```

**Verification:** The client HTTP request returned the lab page again. See [recovery output](lab-evidence/incident1-recovery.txt).

## Incident 2: Incorrect DNS configuration

**Exercise objective:** Demonstrate a failed name lookup while the web page remains reachable by IP, then restore DNS.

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

Expected behavior is a failed lookup or timeout (exit code 124 for timeout), while HTTP by IP succeeds. **The failure output and exit code were not captured in the supplied evidence, so this part remains unverified.**

**Intended root cause:** An incorrect DNS endpoint for example.com. This is the injected configuration, not a confirmed diagnosis of an observed failure.

**Fix:** Clear the temporary interface overrides and cached answers:

```bash
sudo resolvectl revert enp0s1
sudo resolvectl flush-caches
resolvectl query example.com
```

**Verification:** The recovery lookup returned IPv4 and IPv6 addresses from the network. See [DNS recovery output](lab-evidence/incident2-recovery.txt). A later screenshot also confirmed successful resolution after explicitly flushing the cache.

## Additional troubleshooting observations

- Suspended VMs cannot serve requests. Both VMs were found suspended during initial connectivity troubleshooting; connectivity worked after both were resumed.
- `https://localhost` attempted port 443, but this lab only configured HTTP on port 80.
- Nginx commands belong on lab-server. An absent Nginx unit on lab-client is expected.
- SSH on lab-client had to be installed and started before evidence could be copied to the Mac using scp.

## Evidence remaining

- Capture the revised DNS failure, its exit code, and successful HTTP-by-IP request in the same test window; restore DNS afterward.
- Retain Nginx status and journal output from a repeated service-outage exercise if a complete server-side diagnostic record is desired.

Ubuntu installation media is excluded from version control. This repository contains documentation and lab evidence only.
