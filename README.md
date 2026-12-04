<div align="center">
  <img src="https://img.shields.io/badge/cases-7-informational?style=for-the-badge" alt="7 investigations"/>
  <img src="https://img.shields.io/badge/evidence-PCAP%20%C2%B7%20Windows%20logs%20%C2%B7%20host%20artefacts-4B5563?style=for-the-badge" alt="PCAP, Windows logs and host artefacts"/>
  <img src="https://img.shields.io/badge/ATT%26CK-mapped-critical?style=for-the-badge&amp;logo=mitre&amp;logoColor=white" alt="MITRE ATT&amp;CK"/>
  <br/>
  <img src="https://img.shields.io/badge/license-CC--BY--4.0-lightgrey?style=for-the-badge" alt="CC BY 4.0"/>
  <img src="https://img.shields.io/badge/level-Tier%201%20%2F%202-blue?style=for-the-badge" alt="Tier 1 and Tier 2"/>
</div>

<br/>

<div align="center">
  <h1>🔎 SOC Investigation Portfolio</h1>
  <p><strong>Seven end-to-end SOC investigations, written the way an analyst actually works.</strong><br/>
  Triage → pivot → timeline → IOCs → ATT&amp;CK → report, with the evidence and the limits stated.</p>
</div>

<table align="center">
<tr>
<td align="center" width="33%"><b>📄 7 reports</b><br/><sub>One folder, one <code>report.md</code></sub></td>
<td align="center" width="33%"><b>🧭 7 scenarios</b><br/><sub>Phishing, AD, web, Linux, OSINT</sub></td>
<td align="center" width="33%"><b>⚔️ ATT&amp;CK mapped</b><br/><sub>Techniques tied to evidence</sub></td>
</tr>
</table>

---

## Start here

| # | Case | Scenario | Primary evidence |
|:--:|---|---|---|
| 1 | [Phishing Email Incident — PhishNet](Phishing%20Email%20Investigation/report.md) | Vendor-impersonation email delivering a malicious attachment | Mail headers, attachment analysis |
| 2 | [Backup Server Compromise — Telly](Linux%20Server%20Investigation/report.md) | Telnet-vulnerable backup server → root → customer database exfiltration | PCAP, Linux logs, command history |
| 3 | [LLMNR Poisoning — Noxious](LLMNR%20Poisoning%20Investigation/report.md) | Rogue host poisoning LLMNR in Active Directory to capture NTLM authentication | PCAP, NTLM challenge/response |
| 4 | [Web Exploitation & Privilege Escalation — Packet Puzzle](Network%20Intrusion%20Investigation/report.md) | PHP RCE, payload staging, GodPotato privilege escalation | PCAP, payload analysis |
| 5 | [BonitaSoft Exploitation — Meerkat](Bonitasoft%20Compromise%20Investigation/report.md) | Credential stuffing plus CVE-2022-25237 auth bypass → RCE, SSH key persistence | Web logs, host artefacts |
| 6 | [Web Shell & Java Exploitation — JustSomePages](Web%20Shell%20%26%20Java%20Exploitation%20Investigation/report.md) | JSP web shell deployment with WAF evasion and PowerShell lateral movement | PCAP, WAF/EDR telemetry |
| 7 | [Zorvyn FinTech Internship Campaign — Evasive PDF Analysis](Zorvyn%20FinTech%20Remote%20Internship%20Campaign%20%E2%80%94%20Evasive%20PDF%20Analysis/report.md) | Live fraud campaign aimed at Indian students; offer-letter PDF with evasive behaviour | OSINT, sandbox output, PDF internals |

## Report structure

Every folder holds a single `report.md` with the same sequence:

- Case overview and scoping
- Investigation steps, including the queries and filters actually used
- Findings with the supporting evidence
- Reconstructed timeline
- Indicators of compromise
- MITRE ATT&CK mapping
- Conclusion, including what the telemetry did not show

## Tools

Wireshark, tcpdump, Windows Event Viewer, Sysmon (case dependent), VirusTotal and public threat-intelligence sources.

## Scope and limits

- These are reconstructions from provided captures and lab telemetry, not live enterprise incidents. Where a capture is ambiguous, the report says so instead of asserting a verdict.
- Timestamps appear as they do in the source evidence and are not normalised across cases.
- Case 7 covers a real, publicly reported campaign. It contains only what the actors published themselves; no victim identities are included.
- Screenshots appear where they carry evidential value. Some steps are described in text only.

Reports written by Manichand Gupta. AI assistants were used for editing and formatting; the analysis, pivots and conclusions are my own.

Part of my [SOC and detection portfolio](https://github.com/EclipseManic) — the profile README maps the lab, investigation, OSINT and tooling work.
