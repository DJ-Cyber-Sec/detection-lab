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
    subgraph PiB[Pi B — Target Segment]
        AD[Samba AD DC]
        JUICE[Juice Shop / DVWA containers]
        SSH[SSH / RDP targets]
    end
    subgraph PiA[Pi A — Network Sensor]
        SURICATA[Suricata IDS]
        ZEEK[Zeek]
        PIHOLE[Pi-hole DNS telemetry]
    end
    WIN[Windows VM<br/>Sysmon → Wazuh agent]
    subgraph WS[Workstation — SOC Backend]
        WAZUH[Wazuh manager + indexer]
    end

    AD --> PiA
    JUICE --> PiA
    SSH --> PiA
    PIHOLE --> SURICATA
    ZEEK --> WAZUH
    SURICATA --> WAZUH
    WIN --> WAZUH
```

Both Pis sit on their own bridge/VLAN and all telemetry is forced through Pi A.
The segmentation matters for two reasons: it lets me separate network-borne from
endpoint-borne detection, and it makes DNS a first-class detection source — where
C2 beaconing, tunneling, and exfiltration surface earliest.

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
├── README.md          # this file
├── LICENSE            # MIT — rules are meant to be reused
├── rules/             # Sigma detection rules, one technique per file
├── tests/             # Atomic Red Team execution logs proving each rule fires
├── coverage/          # Navigator layer JSON + coverage writeup
├── deploy/            # Ansible/docker-compose to rebuild the lab from zero
└── docs/              # architecture notes and tuning methodology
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
