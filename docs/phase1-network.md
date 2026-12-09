# Phase 1 — Network Segmentation & Sensor Stack

## Topology
- Pi A (sensor): eth0 = 10.0.0.60/24 (home) + 192.168.56.1/24 (target segment gateway)
- Pi B (targets): eth0 = 192.168.56.2/24, gateway 192.168.56.1, DNS 192.168.56.1
- Segmentation: routing-based (Pi A as router via ip_forward), not link isolation
- wlan0 disabled on Pi A to eliminate capture-path ambiguity

## Sensor stack on Pi A
- Suricata: af-packet on eth0, /etc/suricata/suricata.yaml
- Zeek: interface eth0, systemd unit with WorkingDirectory=/opt/zeek/logs
- Pi-hole: DNS resolver on 192.168.56.1, query logging to /var/log/pihole

## Target containers on Pi B
- Juice Shop (web), DVWA (web) — running
- SSH target = Pi B host sshd, user labuser (container image was amd64-only)
- Samba AD DC — deferred (ARM64 pull failure; revisit in Phase 4 for T1087.002)

## Verification
- Ping from Pi B -> Pi A -> router: all three sensors logged
- DNS query from Pi B -> Pi-hole: logged in /var/log/pihole/pihole.log
- Suricata fast.log, Zeek conn.log/dns.log, Pi-hole query log: all confirmed
