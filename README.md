# soc-lab-wazuh

Project 2 of my home SOC lab: Wazuh 4.14.7 as SIEM and HIDS on top of the segmented network from [soc-lab-infrastructure](https://github.com/sonmez-ozan/soc-lab-infrastructure).

It adds three things to a stock install: a custom File Integrity Monitoring path, a correlation rule for SSH brute force (MITRE ATT&CK T1110), and an Active Response that blocks the attacking IP. All three were tested with a real attack from Kali.

## What happens when Kali brute-forces SSH

1. **Attack:** Kali runs Hydra against SSH on Ubuntu-Victim.
2. **Detect, default rule:** Wazuh's built-in rule 5760 logs each failed login.
3. **Detect, custom rule:** rule `100010` fires when 5 or more failures arrive from the same source IP within 120 seconds, tagged T1110.
4. **Respond:** Active Response runs `firewall-drop` on the victim, which adds an iptables DROP rule for Kali's IP.
5. **Confirm:** the next connection from Kali hangs, and `iptables -L -n` on the victim shows the rule. When the block expires, it is removed on its own.

![Custom rule 100010 firing](screenshots/05-custom-detection-rule/03-rule-triggered-alert.png)
![firewall-drop triggered](screenshots/06-active-response/03-firewall-drop-triggered.png)
![Kali locked out](screenshots/06-active-response/04-attacker-locked-out.png)

The full walkthrough with alert logs is in [`docs/07-attack-simulation.md`](docs/07-attack-simulation.md).

## Architecture

```
                    ┌──────────────────────┐
                    │   Wazuh-Manager      │
                    │  indexer + dashboard │
                    │      + manager       │
                    │    10.10.10.10       │
                    └──────────▲───────────┘
                               │ agents report events
                 ┌─────────────┴───────────────────┐
                 │                                 │
        ┌────────▼──────────┐             ┌────────▼──────────┐
        │  Kali-Attacker    │             │  Ubuntu-Victim    │
        │  10.10.10.150     │  attack     │  10.10.10.151     │
        │  (Attacker zone)  │ ────────▶   │  (Victims zone)   │
        └───────────────────┘   SSH       └───────────────────┘
```

pfSense sits between the zones (see Project 1). Outbound internet for both zones is limited to DNS, HTTP and HTTPS for package installs, not opened completely. Details in [`docs/02-network-firewall.md`](docs/02-network-firewall.md).

**About the IPs, if you're comparing with Project 1:** both hosts have two interfaces. `10.10.10.150` and `.151` are Kali's and Ubuntu's DHCP addresses on the untagged Management LAN. The Wazuh agents register and report with these, and every screenshot here shows them. Each host also has a tagged VLAN sub-interface (`10.10.30.10` for Kali, `10.10.20.10` for Ubuntu) used for the zone isolation tests in [soc-lab-infrastructure](https://github.com/sonmez-ozan/soc-lab-infrastructure). The reasoning is in that repo's [`docs/02-network-design.md`](https://github.com/sonmez-ozan/soc-lab-infrastructure/blob/main/docs/02-network-design.md).

The rendered diagram, including the detect and respond chain, is at [`diagrams/soc-lab-wazuh-architecture.png`](diagrams/soc-lab-wazuh-architecture.png).

## What's in here

| Area | Evidence | Docs |
|---|---|---|
| Manager (indexer, dashboard, manager) | [services active](screenshots/01-manager-setup/02-services-active.png) | [`01-manager-setup.md`](docs/01-manager-setup.md) |
| Firewall scoping for the agent zones | [Victims rules](screenshots/02-network-firewall/01-victims-firewall-rules.png), [Attacker rules](screenshots/02-network-firewall/02-attacker-firewall-rules.png) | [`02-network-firewall.md`](docs/02-network-firewall.md) |
| Agents on Kali and Ubuntu-Victim | [both agents active](screenshots/03-agent-deployment/01-both-agents-active.png) | [`03-agent-deployment.md`](docs/03-agent-deployment.md) |
| Custom File Integrity Monitoring | [FIM alert](screenshots/04-file-integrity-monitoring/02-fim-alert-detail.png) | [`04-file-integrity-monitoring.md`](docs/04-file-integrity-monitoring.md) |
| Custom rule 100010 (SSH brute force) | [rule fired](screenshots/05-custom-detection-rule/03-rule-triggered-alert.png) | [`05-custom-detection-rule.md`](docs/05-custom-detection-rule.md) |
| Active Response (auto-block and auto-unblock) | [blocked](screenshots/06-active-response/04-attacker-locked-out.png), [unblocked](screenshots/06-active-response/05-auto-unblock-expired.png) | [`06-active-response.md`](docs/06-active-response.md) |
| Full attack simulation | screenshots above | [`07-attack-simulation.md`](docs/07-attack-simulation.md) |
| Troubleshooting (disk full on the manager, fixed by resizing LVM) | [service failed](screenshots/08-troubleshooting/01-disk-full-service-failed.png), [LVM fix](screenshots/08-troubleshooting/02-lvm-resize-fix.png) | [`08-troubleshooting.md`](docs/08-troubleshooting.md) |

## Repo structure

```
soc-lab-wazuh/
├── README.md
├── docs/
│   ├── 01-manager-setup.md
│   ├── 02-network-firewall.md
│   ├── 03-agent-deployment.md
│   ├── 04-file-integrity-monitoring.md
│   ├── 05-custom-detection-rule.md
│   ├── 06-active-response.md
│   ├── 07-attack-simulation.md
│   └── 08-troubleshooting.md
├── configs/
│   ├── ossec.conf.fim-snippet.xml
│   ├── local_rules.xml
│   └── ossec.conf.active-response-snippet.xml
├── scripts/
│   └── trigger-fim-test.sh
├── screenshots/
│   ├── 01-manager-setup/
│   ├── 02-network-firewall/
│   ├── 03-agent-deployment/
│   ├── 04-file-integrity-monitoring/
│   ├── 05-custom-detection-rule/
│   ├── 06-active-response/
│   └── 08-troubleshooting/
└── diagrams/
    └── soc-lab-wazuh-architecture.png
```

## Stack

- **Wazuh 4.14.7:** manager, indexer, dashboard
- **pfSense:** firewall and routing between zones (from Project 1)
- **Kali Linux:** attacker VM with a Wazuh agent
- **Ubuntu Server 26.04:** victim VM with a Wazuh agent, SSH target
- **Hydra:** brute-force tool used for the simulation

## Related

- Project 1: [soc-lab-infrastructure](https://github.com/sonmez-ozan/soc-lab-infrastructure), network design, pfSense, VLAN segmentation
- Project 3: [soc-lab-suricata](https://github.com/sonmez-ozan/soc-lab-suricata), a network-side detection for the same SSH brute force, feeding this Wazuh server
