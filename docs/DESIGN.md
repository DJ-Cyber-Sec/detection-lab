# Design Document — Detection Lab

**Master design document.** This file is the single source of truth for what this
lab is, what has been built, and what is being built next. `docs/phaseN-*.md` files
record phase-level execution notes; this document records intent, architecture,
and decisions. Where they disagree with each other, this document wins — fix the
drift, don't paper over it.

---

## 1. Purpose

A detection engineering lab that produces reviewable, testable, measurable
detection content. Two Raspberry Pi 4s form a segmented network with a sensor
chokepoint; a virtualized Windows host provides endpoint telemetry; Atomic Red
Team simulates adversary techniques; Sigma rules in version control capture the
detections; MITRE ATT&CK maps them to technique IDs; measured false-positive
rates make the results defensible.

The lab exists to answer one interview question with artifacts instead of claims:
*"Show me what you've been building."* Every phase produces a committed deliverable,
so the repo's commit history IS the gap narrative.

### Success criteria (how we know it works)

1. Telemetry flows end-to-end from every source into one indexed pipeline
2. Every published rule has a matching ART test proving it fires
3. Every rule carries an ATT&CK technique ID and a measured FP rate
4. The entire environment rebuilds from `deploy/` with no manual console config
5. `coverage.md` names what IS and ISN'T detected — gaps stated, not hidden

---

## 2. As-Built Architecture (Phases 0–2 complete)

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
        ZEEK[Zeek eth0, unit WorkingDirectory=/opt/zeek/logs]
        PIHOLE[Pi-hole DNS :53 on 192.168.56.1]
    end
    WIN[Windows Server 2025 VM<br/>WIN-9UADL7S1REJ, 10.0.0.86<br/>Sysmon + SwiftOnSecurity config]
    TP[TP-Link switch / home network 10.0.0.0/24]
    WS[Arch workstation<br/>RTX 4070, 64GB RAM<br/>Wazuh — Phase 3]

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

### Node inventory and addressing

| Node | Role | Addressing | Stack |
|---|---|---|---|
| **Pi A** (Pi 4, 8GB) | Sensor + gateway | eth0 = 10.0.0.60/24 (home) + 192.168.56.1/24 (target gw); wlan0 disabled | Suricata (af-packet, eth0), Zeek (eth0), Pi-hole (DNS :53) |
| **Pi B** (Pi 4, 8GB) | Target segment | eth0 = 192.168.56.2/24, gw 192.168.56.1, DNS 192.168.56.1 | Docker: Juice Shop :3000, DVWA :80; host sshd (labuser) |
| **Windows VM** | Endpoint telemetry | 10.0.0.86 bridged on home network (VirtualBox) | Windows Server 2025 Eval, Sysmon + SwiftOnSecurity, Invoke-AtomicRedTeam |
| **Workstation** | SOC backend (planned) | Host on 10.0.0.0/24 | Arch Linux, Docker Compose → Wazuh manager/indexer (Phase 3) |

### Segmentation model — routing-based, not link isolation

Pi A holds a second address (`192.168.56.1/24`) on its single Ethernet port and
runs `net.ipv4.ip_forward=1` (persisted via `/etc/sysctl.d/99-lab-forward.conf`).
Pi B's default route points at Pi A, so every target-segment packet transits the
sensor before reaching the home network. This is routing-based segmentation: one
wire, two subnets, Pi A as chokepoint. The hardware constraint is real — Pi 4 has
one NIC and the TP-Link switch is unmanaged — so this was chosen deliberately over
buying a VLAN-capable switch. Tradeoff acknowledged: all traffic shares one physical
wire; rules filter by subnet (`192.168.56.0/24` vs `10.0.0.0/24`) to reconstruct
boundary crossings. Upgrade path if ever purchased: VLAN-capable switch gives true
link isolation without changing Pi B's config.

### Two telemetry paths

- **Network-borne:** Pi B targets → Pi A (Suricata signatures, Zeek protocol
  reconstruction, Pi-hole DNS logs). Verified: all three sensors log cross-boundary
  traffic and Pi B DNS queries.
- **Endpoint-borne:** Windows VM → Sysmon Event IDs 1 (process create), 22 (DNS
  query), 3 (network connection) → Wazuh agent (Phase 3). Verified locally on the
  VM event log; VM DNS visibility confirmed via Pi-hole cross-check.

### Validation workflow (proven in Phase 2)

ART loop on the VM, elevated PowerShell:
`Invoke-AtomicTest <technique> -ShowDetailsBrief` → `-CheckPrereqs` → `-GetPrereqs`
→ execute with `-TimeoutSeconds` → capture via `Get-WinEvent ... | Export-Csv Z:\tests\`
→ `-Cleanup`. Test artifacts are committed CSVs — proof-of-fire evidence, not claims.

### Validated tests to date

| Test | Result | Artifact |
|---|---|---|
| T1059.001 #1 | PASS — full PowerSploit Invoke-Mimikatz `-DumpCreds` chain captured (Event ID 1), incl. child processes and SHA256/IMPHASH hashes | `tests/t1059_001_test1_events.csv` |
| T1071 #1 | PASS w/ caveat — Event IDs 22 + 3 captured payload-download traffic (DNS query raw.githubusercontent.com, TCP/443 to GitHub); **telnet C2 channel on loopback :23 not captured** — Phase 5 re-validation item | `tests/t1071_test1_dns_events.csv`, `tests/t1071_test1_net_events.csv` |

---

## 3. Planned Build-Out (Phases 3–7)

### Phase 3 — Wazuh ingestion (NEXT)

Wazuh manager + indexer on the workstation via Docker Compose. Agents registered
from Pi A, Pi B, and the Windows VM. All telemetry converges into one indexed
pipeline; one saved search per data source committed to `deploy/`. Deliverable:
`docs/phase3-wazuh.md` + dashboard verification evidence. **Gate:** Phase 4 does not
start until all three sources are ingesting — rules get written against real
ingested data, not local event logs.

### Phase 4 — Detection authoring (Sigma)

Rules authored as Sigma YAML in `rules/`, each with UUID, ATT&CK technique ID in
tags, and a matching ART test reference. Sigma is the source of truth; each rule
ships a rendered Wazuh equivalent in `deploy/wazuh/rules/`. Backlog of five drafted
rules (pending commit after Phase 3 telemetry exists):

| Rule | Technique | Tactic | Validation target |
|---|---|---|---|
| Suspicious PowerShell execution | T1059.001 | Execution | ART T1059.001 #1 (already captured) |
| LSASS access / comsvcs MiniDump | T1003.001 | Credential Access | ART T1003.001 — the Mimikatz chain in Test A is a ready-made target |
| Scheduled task persistence | T1053.005 | Persistence | ART T1053.005 |
| DNS beaconing (statistical) | T1571 / T1071 | Command & Control | Needs Pi B periodic-query simulation; render deferred until Zeek log format confirmed in Phase 3 |
| Domain account discovery | T1087.002 | Discovery | **Blocked on Samba AD DC** (ARM64 gap — see §5) |

### Phase 5 — Adversary simulation & validation

Run each rule's ART test, confirm the Wazuh alert fires, commit execution logs to
`tests/`. Fill field-gap notes: which Sysmon fields arrived, which were missing.
Re-validate the T1071 telnet C2 channel here (open item from Phase 2).

### Phase 6 — Tuning & FP measurement

Generate benign noise (browsing, installs, scheduled tasks, AD auth from Pi B).
Measure baseline FP rate per rule, tune (narrow filters, exclusions, thresholds),
re-measure. Record before/after numbers in `tuning.md`. Policy: **measured numbers
only — if a run wasn't timed, it isn't claimed.**

### Phase 7 — Coverage map & README close-out

Populate `coverage/layer.json` with validated technique IDs; render the ATT&CK
Navigator heatmap. Write `coverage.md`: covered techniques, uncovered techniques,
and why (telemetry unavailable vs. deliberately skipped). Update README Results
table and Honest Limitations. Final commit closes Project 1.

### Roadmap beyond Project 1 (not yet scheduled)

- **Project 2 — Vulnerability management pipeline:** Nessus/OpenVAS scanning the target
  segment + VM, findings into TheHive or ServiceNow dev instance, ranked by EPSS +
  asset criticality, SLA metrics across simulated patch cycles. Starts only after
  Project 1's Phase 7 commit exists.
- **Project 3 — AI security wedge:** (a) LLM-assisted alert triage via Ollama on the
  RTX 4070, measured against manual baseline; (b) LLM proxy logging/classifying
  prompts against OWASP LLM Top 10 + MITRE ATLAS, shadow-AI detection. Maps to
  SecAI+ domains.

---

## 4. Design Decisions & Rationale

| Decision | Choice | Why |
|---|---|---|
| Segmentation | Routing-based (Pi A gateway), not bridge/VLAN | Pi 4 has one NIC; switch is unmanaged. Chokepoint behavior preserved in software |
| Sensor interface | eth0 on Pi A, subnet filtering in rules | Single wire carries both segments; avoids bridge complexity on ARM |
| Pi-hole placement | On Pi A, serving target segment DNS | DNS is the first detection source for C2/exfil; telemetry belongs with the sensor stack |
| VM network | Bridged on home network (10.0.0.x), not target segment | Endpoint telemetry flows agent→Wazuh directly; doesn't need Pi A's packet path. DNS cross-visibility via Pi-hole confirmed |
| Detection format | Sigma YAML source of truth + Wazuh renders | Decouples detection intent from SIEM implementation — reviewable in PRs, portable across backends |
| Simulation | Atomic Red Team (Invoke-AtomicRedTeam framework) | MITRE-mapped tests; prereq/cleanup handling; the validate-detect loop |
| Evidence policy | Committed CSV artifacts + measured metrics | Proof-of-fire evidence survives scrutiny; adjectives don't |
| Hypervisor | VirtualBox (not KVM/virt-manager) | Already configured; bridged adapter puts VM on 10.0.0.x where Pi-hole sees its DNS |

---

## 5. Known Gaps & Open Items

| Item | Status | Resolution path |
|---|---|---|
| Samba AD DC container | Deferred — ARM64 pull failure | Phase 4: find arm64 build or substitute; needed for T1087.002 rule |
| T1071 telnet C2 channel | Uncaptured in Phase 2 window | Phase 5 re-validation with isolated capture window |
| VM IPv6 (SLAAC) | Outbound traffic is IPv6 | Packet-capture assumptions must account for it; Pi-hole DNS visibility confirmed regardless |
| Windows eval expiry | ~180 days from install | Rearm cycle (`slmgr /rearm`); script Sysmon deploy so re-image is minutes |
| Zeek log path | Fixed via WorkingDirectory in unit file | Documented; don't regress — bare `zeek` invocation writes to CWD |
| Sysmon config | SwiftOnSecurity baseline, untuned | Phase 4/6: narrow for lab-specific rules |

---

## 6. Conventions

- **Rule files:** `rules/tXXXX_XXX_<name>.yml` — Sigma header with UUID, technique ID tag, ART test reference. Renders in `deploy/wazuh/rules/`.
- **Test artifacts:** `tests/t<technique>_test<N>_<type>_events.csv` — captured via Get-WinEvent Export-Csv from `Z:\tests\`.
- **Commit discipline:** every phase closes with a dated commit + `docs/phaseN-*.md`. The history is the artifact.
- **Metrics policy:** measured only. Untimed runs are not claimed. FP rates recorded pre/post tuning in `tuning.md`.
- **Honesty rules:** lab work labeled "Independent Lab / Personal Project" — never employment. Limitations named, not hidden. Reproducibility over console config: everything rebuilds from `deploy/`.
