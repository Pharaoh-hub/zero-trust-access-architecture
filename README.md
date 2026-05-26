# Zero-Trust Infrastructure Access Control & Compliance Architecture

An enterprise security engineering project demonstrating the implementation of a comprehensive Zero-Trust framework across public cloud perimeters. This project maps abstract security compliance controls (SOC2, ISO 27001, NDPR) directly into hard, automated technical guardrails governing network entry and credential management.

## 🛡️ Zero-Trust Access Lifecycle

[ Requestor Identity ] ──► [ FIDO2 Hardware MFA ] ──► [ Ephemeral Access Token ] ──► [ Micro-Segmented Perimeter Only ]


## ⚡ Core Technical Implementations
* **Identity Perimeter Hardening:** Designed rigid AWS IAM execution perimeters utilizing cryptographic **OIDC Providers** to ensure programmatic service access keys are completely ephemeral and non-persistent.
* **Network Micro-Segmentation:** Configured secure, isolated network perimeters using granular security groups and Network Access Control Lists (NACLs) to eliminate all broad, sweeping trust zones within internal networks.
* **Secure Mail Routing Defense:** Engineered defensive configuration frameworks establishing absolute **SPF, DKIM, and DMARC** domain validation records to eradicate email spoofing and corporate phishing attack vectors.
* **Enforced Credential Hardening:** Configured execution controls mandating the use of **FIDO2-compliant physical hardware authentication** for administrative user domains, eliminating vulnerabilities related to standard session hijacking.

## 🕵️ Implemented Security & Compliance Playbooks
1. **Automated Compliance-As-Code Auditing:** Engineered a suite of custom Python compliance scanners that audit production infrastructure configurations against strict ISO 27001 and SOC2 access benchmarks every 24 hours.
2. **Automated Incident Containment:** Wrote event-driven incident containment blueprints that instantly capture authentication errors from unexpected external IPs and completely revoke those identities in real-time.

## 📁 Repository Structure
```text
zero-trust-access-architecture/
├── automation/
│   ├── compliance_scanner.py       # Python script auditing infrastructure access states
│   └── credential_enforcer.py      # Automated script monitoring IAM credential ages
├── dns-records/
│   └── enterprise_email_sec.txt    # Production-ready SPF, DKIM, and DMARC security records
├── threat-models/
│   └── fintech_migration_stride.md # Extensive architectural threat assessment report
└── README.md
👤 Maintainer
Oladoye Toyeeb

Role: Cybersecurity Analyst & DevSecOps Engineer

Location: Lagos, Nigeria
