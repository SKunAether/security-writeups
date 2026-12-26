# Security Writeups

[简体中文](./README.md) | English

> **Authorized security testing · Root-cause analysis · Risk assessment · Remediation**
>
> An independently authored collection of security research and assessment writeups. This repository presents sanitized public versions of my original work for technical exchange and research portfolio purposes.

## Research Areas

- **Web and business logic security:** authentication, consistency of business states, and access control.
- **Application security and code review:** frontend static assets, sensitive information exposure, API design, and the use of cryptography.
- **Authorized security assessments:** education-sector vulnerability disclosure (SRC) and security exercises.

## Report Index

| ID | Report | Research Area | Documented Outcome |
| --- | --- | --- | --- |
| SW-001 | [Education-sector SRC: Business State Synchronization Flaw in a Broadband Authentication System](./src_broadband_vuln.md) | Business logic, authentication and authorization, state consistency | Accepted as a valid report with SRC points awarded. The original report assessed the finding as High severity (CVSS 8.2). |
| SW-002 | [Provincial Education-sector Security Exercise: Security Risk Assessment](./exercise_attack_report.md) | Frontend resource exposure, API authorization, cryptographic usage | One finding was confirmed and scored by the exercise judges; two additional findings were submitted for assessment. The team received an Outstanding Attack Team distinction. |

The underlying reports are currently written in Chinese.

**Outcome clarification:** Results are distinguished according to the original submission and exercise records. A team distinction is not an individual award, and a finding submitted for assessment is not necessarily a confirmed or scored vulnerability.

## Report Structure

Each report aims to follow a consistent structure:

1. Background and authorized scope
2. Observed issue and root cause
3. Verification results, risk, and limitations
4. Remediation recommendations and conclusion

The reports retain the documented verification outcomes, distinguish unverified matters from confirmed facts, and do not present speculation as established evidence.

## Authorization and Sanitization

- All cases originate from authorized security testing in which I participated.
- The public documents omit real target domains, IP addresses, organization names, valid credentials, real personal data, raw HTTP messages, and original evidence screenshots.
- Original research records may be reviewed in appropriate private settings only when permitted by the authorizing parties.
- Do not use these documents as justification to test systems without authorization.

## Copyright and Terms of Use

**Copyright © 2026 KunSec. All rights reserved.**

This repository showcases independently authored security research. Public access does not grant an open-source license, and this repository does not adopt one. Unless otherwise permitted by law or by my prior written permission, the material may not be copied, republished, modified, distributed, or used commercially.

For permission to reproduce, quote, or otherwise use the material, please contact me.

## Contact

- GitHub: [KunSec](https://github.com/KunSec)
- For email inquiries, see the contact details in the [Chinese README](./README.md).
