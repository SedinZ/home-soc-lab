# Home SOC Lab

A self-built Security Operations Center lab simulating real-world attacks and
building detection, monitoring, and incident response capability around them.

## Why this project exists

I built this lab to go beyond coursework and get hands-on experience with the
full security monitoring pipeline: infrastructure setup, log collection, IDS
tuning, detection engineering, and incident response documentation — the same
workflow used in a real SOC.

## Architecture

![Lab Architecture](docs/architecture/diagram.png)

**Components:**
- **Firewall/Router:** pfSense
- **Victim host(s):** Windows 10/11 VM (with Sysmon), Ubuntu VM
- **Attacker host:** Kali Linux
- **SIEM:** Splunk (Free) / ELK Stack
- **IDS:** Suricata

See [`docs/architecture/`](docs/architecture/) for network diagrams and setup notes.

## Project structure

```
home-soc-lab/
├── docs/
│   ├── architecture/        # network diagrams, VM specs, setup notes
│   ├── attack-scenarios/    # one file per simulated attack + detection built for it
│   └── incident-reports/    # full IR writeups for select scenarios
├── detections/              # exported Suricata rules, Splunk searches/dashboards
├── scripts/                 # any automation (log forwarding, parsing, setup scripts)
└── screenshots/             # supporting evidence for each phase
```

## Progress log

| Phase | Focus | Status |
|-------|-------|--------|
| 1 | Infrastructure — VMs, network, log forwarding to SIEM | 🔲 Not started |
| 2 | Baseline IDS + first detection rules | 🔲 Not started |
| 3 | Attack simulation + detection engineering (4-6 scenarios) | 🔲 Not started |
| 4 | Incident response reports | 🔲 Not started |
| 5 | Polish, documentation, writeup | 🔲 Not started |

_(Update this table as you complete each phase — it doubles as a visible progress
tracker for anyone viewing the repo, including recruiters.)_

## Attack scenarios covered

_(Fill in as you go — one line per scenario, linking to its writeup)_

- [ ] Nmap reconnaissance / port scan detection
- [ ] SSH/RDP brute-force detection (Hydra)
- [ ] Metasploit exploitation + post-exploitation detection
- [ ] Malicious file execution (Atomic Red Team / EICAR test)
- [ ] (Add your own as the project develops)

## Tools used

Python, Splunk, Suricata, pfSense, Kali Linux, Sysmon, Metasploit, Nmap, Wireshark

## Author

[Your Name] — Cybersecurity student, Le Moyne College
[LinkedIn] · [Email]
