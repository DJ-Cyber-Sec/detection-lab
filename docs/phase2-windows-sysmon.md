# Phase 2 — Windows VM, Sysmon & ART Validation Loop

## VM setup
- Windows Server 2025 Eval VM on the Arch workstation (VirtualBox), hostname WIN-9UADL7S1REJ
- Bridged adapter on the home network: 10.0.0.86 — endpoint telemetry flows agent→Wazuh directly (Phase 3), doesn't need Pi A's packet path
- DNS cross-visibility: VM DNS queries confirmed via Pi-hole cross-check
- Shared folder `Z:\tests\` on the VM for Export-Csv artifact capture

## Sysmon
- SwiftOnSecurity baseline config (untuned — Phase 4/6 narrowing item)
- Event IDs in scope: 1 (process create), 3 (network connection), 22 (DNS query)
- Verified locally on the VM event log via Get-WinEvent

## ART validation loop (elevated PowerShell)
- `Invoke-AtomicTest <technique> -ShowDetailsBrief` → `-CheckPrereqs` → `-GetPrereqs`
- Execute with `-TimeoutSeconds` → capture via `Get-WinEvent ... | Export-Csv Z:\tests\` → `-Cleanup`
- Test artifacts are committed CSVs — proof-of-fire evidence, not claims

## Validated tests
| Test | Result | Artifact |
|---|---|---|
| T1059.001 #1 | PASS — full PowerSploit Invoke-Mimikatz `-DumpCreds` chain captured (Event ID 1), incl. child processes and SHA256/IMPHASH hashes | `tests/t1059_001_test1_events.csv` (817 lines) |
| T1071 #1 | PASS w/ caveat — Event IDs 22 + 3 captured payload-download traffic (DNS query raw.githubusercontent.com, TCP/443 to GitHub); telnet C2 channel on loopback :23 not captured | `tests/t1071_test1_dns_events.csv`, `tests/t1071_test1_net_events.csv` |

## Caveats & open items
- VM outbound traffic is IPv6 (SLAAC) — packet-capture assumptions must account for it; Pi-hole DNS visibility confirmed regardless
- T1071 telnet C2 channel uncaptured in the Phase 2 window — Phase 5 re-validation with isolated capture window
- Windows eval expiry ~180 days from install — rearm cycle (`slmgr /rearm`); script Sysmon deploy so re-image is minutes
