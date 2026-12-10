# Detection Lab

A detection engineering lab built on two Raspberry Pi 4s and a virtualized
Windows host. It simulates adversary techniques with Atomic Red Team, captures
telemetry across network and endpoint sources (Suricata, Zeek, Sysmon, DNS),
and publishes detections as **Sigma rules** validated against those simulations.

The point of the lab is not to "look busy." It is to produce detection content
that can be reviewed, tested, and measured — rules in version control instead
of living inside a SIEM console nobody can audit. Every rule here carries its
MITRE ATT&CK technique ID, a matching simulation test that proves it fires, and
a recorded false-positive rate from tuning.

## Architecture

```mermaid
graph LR
    subgraph PiB[Pi B — Target Segment 192.168.56.2]
        JUICE[Juice Shop :3000]
        DVWA[DVWA :80]
        SSH[host sshd, user labuser]
    end
    subgraph PiA[Pi A — Sensor / Gateway]
        GW[eth0: 10.0.0.60 + 192.168.56.1<br/>ip_forward=1, wlan0 off]
        SURICATA[Suricata af-packet eth0]
        ZEEK[Zeek eth0]
        PIHOLE[Pi-hole DNS :53]
    end
    WIN[Windows Server 2025 VM<br/>WIN-9UADL7S1REJ, 10.0.0.86<br/>Sysmon + SwiftOnSecurity config]
    TP[TP-Link switch / home network 10.0.0.0/24]
    subgraph WS[Workstation — SOC Backend]
        WAZUH[Wazuh manager + indexer — Phase 3]
    end

    JUICE --> PiA
    DVWA --> PiA
    SSH --> PiA
    PIHOLE --> GW
    SURICATA --> GW
    ZEEK --> GW
    WIN -->|DNS via Pi-hole| PIHOLE
    WIN --> TP
    GW --> TP
    TP -.->|Phase 3: agent ingestion| WS
```

Pi A holds a second address on its single Ethernet port and routes for the
target segment (192.168.56.0/24) via `ip_forward` — routing-based segmentation
rather than link isolation, since the Pi 4 has one NIC and the switch is
unmanaged. All target-segment telemetry transits Pi A by routing. Samba AD DC is
deferred (ARM64 image gap) and revisited in Phase 4. The segmentation matters
for two reasons: it lets me separate network-borne from endpoint-borne
detection, and it makes DNS a first-class detection source — where C2 beaconing,
tunneling, and exfiltration surface earliest.

The full design document — as-built architecture, planned build-out, design
decisions, known gaps, and conventions — lives in [`docs/DESIGN.md`](docs/DESIGN.md).

## Detection Coverage

| Technique | ID | Rule file | Validated |
|---|---|---|---|
| _Phase 7 — populated as rules ship_ | | | |

Each row corresponds to a Sigma rule in `rules/` and an Atomic Red Team test in
`tests/`. The full heatmap lives in `coverage/layer.json` (load it at the free
MITRE ATT&CK Navigator: mitre-attack.github.io/attack-navigator).

## Results

| Metric | Value |
|---|---|
| Detections published | 0 |
| ATT&CK techniques covered | 0 |
| Simulation runs executed | 0 |
| False-positive rate (baseline) | not measured |
| False-positive rate (post-tuning) | not measured |

Only measured numbers are recorded. If a run wasn't timed, it isn't claimed.

## Repository Layout

```
detection-lab/
├── README.md           # this file
├── LICENSE             # MIT — rules are meant to be reused
├── rules/              # Sigma detection rules, one technique per file
├── tests/              # Atomic Red Team execution logs proving each rule fires
├── coverage/           # Navigator layer JSON + coverage writeup
├── deploy/             # Ansible/docker-compose to rebuild the lab from zero
└── docs/               # DESIGN.md (master design doc), phase notes, tuning methodology
```

## Honest Limitations

Filled out at Phase 7. The short version: this lab covers network-borne and
Windows endpoint telemetry on a segmented home network. It does **not** cover
macOS or Linux endpoints, cloud audit logs (M365/GCP/AWS), identity-provider
telemetry, or production-scale log volume. Some ATT&CK techniques are simply
undetectable from the sources available here — those are named rather than hidden.

## Reproducibility

Everything is rebuilt from `deploy/`. Wipe any node and re-provision it from the
playbook; no manual console configuration survives outside version control. That
constraint is deliberate — it's what makes the detections reviewable in a pull
request instead of trapped in one person's head.
