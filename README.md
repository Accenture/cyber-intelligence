<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/accenture-logo-white.svg">
    <img src="assets/accenture-logo.svg" alt="Accenture" width="200">
  </picture>
</p>

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/apex-labs-title-dark.svg">
    <img src="assets/apex-labs-title-light.svg" alt="APEX Labs" height="78">
  </picture>
</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/apex-tagline-dark.svg">
    <img src="assets/apex-tagline-light.svg" alt="Adversary Pursuit, Engagement, and Exploitation" height="25">
  </picture>
</p>

---

This repository hosts the threat intelligence reports that Accenture APEX Labs publishes from Accenture Cyber Intelligence (CI) research into active threats. Each report gives defenders what they need to detect and respond to the threat: indicators of compromise (IOCs), detection rules, network fingerprints and mitigation guidance.

The reports are published as web pages at **[accenture.github.io/cyber-intelligence](https://accenture.github.io/cyber-intelligence/)**. All content is **TLP:CLEAR** and free to use in your defensive stack.


## What reports include

<table>
  <tr>
    <td align="center" width="20%"><img src="assets/icons/report.svg" width="48" alt=""><br><b>Threat analysis</b><br><sub>Technical findings on malware and attacker tooling</sub></td>
    <td align="center" width="20%"><img src="assets/icons/ioc.svg" width="48" alt=""><br><b>Indicators</b><br><sub>File hashes and IP addresses of known threat activity</sub></td>
    <td align="center" width="20%"><img src="assets/icons/detection.svg" width="48" alt=""><br><b>Detection rules</b><br><sub>YARA rules for files and memory on Windows and Linux</sub></td>
    <td align="center" width="20%"><img src="assets/icons/network.svg" width="48" alt=""><br><b>Network fingerprints</b><br><sub>JA4 and JA3 TLS fingerprints and protocol indicators</sub></td>
    <td align="center" width="20%"><img src="assets/icons/mitigation.svg" width="48" alt=""><br><b>Mitigation</b><br><sub>Practical guidance for detection and response</sub></td>
  </tr>
</table>

## Contents

- [Published reports](#published-reports)
- [Using this intelligence](#using-this-intelligence)
- [Traffic Light Protocol](#traffic-light-protocol)
- [Feedback](#feedback)
- [Disclaimer](#disclaimer)
- [About](#about)

## Published reports

| Report | Published | Platform |
| --- | --- | --- |
| [**Following UNC6671 from domain to helpdesk call**](https://accenture.github.io/cyber-intelligence/unc6671-work-panel/)<br>New suspected UNC6671 domains, a shared Work Panel vishing console build, and detections that pair infrastructure hunts with identity signals | December 2026 | Identity and cloud (Microsoft 365, Okta) |
| [**Same techniques, machine speed**](https://accenture.github.io/cyber-intelligence/artex-intrusion/)<br>Lessons from an intrusion at a US financial sector organization where the attacker’s behavior matched published ARTEX tradecraft: identity abuse, API key and SAS token misuse, and data theft at machine speed | December 2026 | Identity, API and cloud storage (Azure) |
| [**When patch day comes too late**](https://accenture.github.io/cyber-intelligence/micollab-exploitation/)<br>MiCollab flaws exploited before disclosure: a threat actor used the MISA-2026-0012 vulnerabilities before Mitel published the patch, then moved from the MiCollab server to Active Directory in under an hour | November 2026 | Mitel MiCollab (AWV component) |
| [**Disposable domains, durable code**](https://accenture.github.io/cyber-intelligence/apt43-dimshost/)<br>APT43-linked cluster pairing a Korean-language script chain with the DimsHost HTTPS backdoor, delivered through fake security-software installers | November 2026 | Windows |
| [**AI agents weaponizing stolen source code**](https://accenture.github.io/cyber-intelligence/ai-agents-stolen-source-code/)<br>Active, AI-enabled campaign that steals private source code through compromised GitHub Personal Access Tokens and uses AI agents to find and chain novel vulnerabilities | September 2026 | Any (via GitHub access) |
| [**Trusted infrastructure, untrusted payloads**](https://accenture.github.io/cyber-intelligence/trusted-infrastructure/)<br>How threat actors abuse content delivery networks, package mirrors and edge platforms to host malware, phishing and command-and-control, with a case study of the UNC5342 OtterCookie and OtterCandy npm campaign | September 2026 | Any (CDNs, package mirrors, edge platforms) |
| [**Settra Blinder**](https://accenture.github.io/cyber-intelligence/settra-blinder/)<br>64-bit Windows EDR evasion toolkit that abuses vulnerable kernel drivers (BYOVD) to blind endpoint defenses | July 2026 | Windows x64 |
| [**RustyRocket**](https://accenture.github.io/cyber-intelligence/rustyrocket/)<br>Implant family covering Windows and Linux agents, proxies and the RocketLaunch service installer | March 2026, updated July 2026 | Windows, Linux |

## Using this intelligence

<img align="right" width="64" src="assets/icons/hunt.svg" alt="">

**Indicators.** Add the sample hashes to EDR blocklists and SIEM watchlists, and search historical endpoint telemetry for earlier executions. Add IP addresses to firewall and proxy blocklists, and search network and authentication logs for past connections. IP addresses are published defanged (for example, `23.95.119[.]178`): replace `[.]` with `.` before loading them.

**YARA rules.** Copy a rule from its report page, save it as a `.yar` file and run it with the [YARA](https://virustotal.github.io/yara/) command-line tool. You can also load it into any EDR, sandbox or file-scanning pipeline that accepts YARA rules.

```bash
# Scan a directory recursively and print the matching strings
yara -r -s rule.yar /path/to/scan

# Scan the memory of a running process (usually needs administrator or root rights)
yara -s rule.yar <PID>
```

Some rules import YARA modules such as `pe` or `elf`, which are included in standard YARA builds.

**Network fingerprints.** Alert on the JA4 and JA3 fingerprints in your NDR or SIEM pipeline, and prefer JA4 where your tooling supports it. Other software built on the same TLS library can share a fingerprint, so check destination, SNI and host context before blocking.

**Mitigation guidance.** Each report ends with recommendations specific to the threat. Use them to prioritize hardening and monitoring work.

**Test before you block.** Run new rules in alert-only mode first to measure false positives in your environment.

## Traffic Light Protocol

<img align="right" width="64" src="assets/icons/share.svg" alt="">

All content in this repository is marked **TLP:CLEAR** under [FIRST TLP 2.0](https://www.first.org/tlp/). Recipients may share it without restriction, subject to standard copyright rules.

You are welcome to load the indicators and rules into your own tools and to redistribute them. Please credit Accenture APEX Labs. Keep the rule metadata (author, date, version) intact so others can trace updates.

## Feedback

<img align="right" width="64" src="assets/icons/feedback.svg" alt="">

If a rule produces false positives, misses a sample it should catch, or a report contains an error, please [open an issue](https://github.com/Accenture/cyber-intelligence/issues). Include the report and rule name, the rule version, your YARA version, and the SHA-256 of any file involved.

Do not attach malware samples to issues, and do not post client, personal or other sensitive data.

## Disclaimer

Given the inherent nature of threat intelligence, the content contained in this alert is based on information gathered and understood at the time of its creation. It is subject to change. All information and content is provided on an ‘as-is’ basis without representation or warranty and the reader is responsible for determining whether or not to follow any of the suggestions or potential mitigations entirely at their own discretion. Accenture accepts no liability for any action or failure to act in response to the information contained or referenced in this alert.

Copyright © 2026 Accenture. All rights reserved.

## About

<img align="right" width="64" src="assets/icons/about.svg" alt="">

Accenture APEX Labs (Adversary Pursuit, Engagement, and Exploitation) publishes the reports in this repository. They share indicators, detection rules and mitigation guidance from Accenture Cyber Intelligence research with the wider defender community.

Accenture Cyber Intelligence (CI) provides advanced threat intelligence, adversary research and detection capabilities to help organizations stay ahead of emerging threats.

For more about Accenture's security services, visit [Accenture Cybersecurity](https://www.accenture.com/us-en/services/cybersecurity).
