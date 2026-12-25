# Case 03 — Reported cyber activity affecting Greek ministries
## Identity security, credential lifecycle and institutional resilience

### Overview
In late November and early December 2026, Greek authorities and media reported attempted cyber intrusions affecting the Ministries of Foreign Affairs and Justice. In a public statement on **1 December 2026**, the National Cybersecurity Authority said the attempts had been handled by the competent cybersecurity teams, critical information systems had been protected and the effects had not spread to other networks or infrastructure. Reuters separately reported the Authority chief's assessment that a known Chinese group **may** have been responsible. That was a qualified assessment, not a definitive public attribution. [19, 20]

A separate report published by CrowdStrike on **29 October 2026** described an intrusion against an **unnamed Greek government entity**. Its account raises questions about credential lifecycle, privileged access and VPN security. CrowdStrike did not identify the victim. Greek media later linked the report to the Foreign Ministry, but that identification remains secondary reporting. [21–23]

The two strands should not be merged. The public primary reporting reviewed here does not establish that they describe the same operation.

### What the sources report
- **29 October 2026 — VENDOR-REPORTED:** CrowdStrike published its VAPOR PANDA / ARTEX report. For an unnamed Greek government entity, it described an operator-provided 2022 directory export containing authentication keys that CrowdStrike assessed were likely not rotated after export. Its report says the keys were used to forge an administrator token and access mailboxes. It also describes VPN configuration information recovered from sent mail and a VPN client key that the operator said originated from a May 2024 email leak. [21]
- **1 December 2026 — OFFICIALLY REPORTED:** The National Cybersecurity Authority stated that recent cyberattack attempts against the Ministries of Foreign Affairs and Justice had been addressed through operational readiness and prompt response. It said critical information systems were protected and the effects did not spread to other networks or infrastructure. [19]
- **1 December 2026 — INDEPENDENTLY REPORTED:** Reuters reported that the Authority's chief said a known Chinese hacking group may have been behind the attacks targeting the two ministries. Reuters also noted that the scope and motives were not fully known. [20]
- **1–2 December 2026 — INDEPENDENTLY REPORTED:** Greek media linked CrowdStrike's unnamed Greek government entity to the Foreign Ministry incident. This remains a secondary attribution. [22, 23] CrowdStrike does not identify the Greek entity in the report.
- **Justice Ministry:** The Authority's statement covers attempted attacks against the Ministry of Justice. The available CrowdStrike report does not establish that its unnamed victim was the Justice Ministry.

### What can be concluded, and what cannot
The Authority's statement supports the conclusion that it publicly acknowledged attempts against both ministries and reported that they were contained without spread to other networks or infrastructure. CrowdStrike's report independently documents the vendor's account of credential and VPN-related access at an unnamed Greek government entity.

The available material does **not** establish that the CrowdStrike victim was the Foreign Ministry, that the intrusion was the same operation as the ministry attempts, that the Justice Ministry was the unnamed victim or that either ministry's internal controls failed. The possible Chinese attribution also remains qualified in the cited Reuters report.

### Identity and access governance
CrowdStrike's account makes credential lifecycle a useful area for analysis. The control questions include:
- How long authentication material remains valid after a directory export.
- Whether keys are rotated or revoked after suspected exposure or changes in personnel and systems.
- How privileged identities are separated and monitored.
- How VPN configuration and client credentials are stored and transmitted.
- Whether token issuance and unusual mailbox access are logged and investigated.
- How incident responders contain access and verify that exposed credentials are no longer usable.

These are general control questions drawn from the vendor's account. They are not findings about either ministry's internal environment.

### NIS2 relevance
Greek Law 5160/2024 includes central-government bodies, as defined by Law 4270/2014, within the relevant Annex I or II sectors regardless of size, subject to statutory exclusions and the entity-specific scope test. The Ministries are central-government institutions, so the law is relevant to the analysis. The precise system, function, responsible legal entity and any applicable exclusion still need to be established. Article 3(6) contains exclusions for public-administration entities carrying out specified national-security, public-order, defence or law-enforcement activities.

Articles 14, 15 and 16 concern governance, cybersecurity risk-management measures and significant-incident reporting. Article 26(8) contains a specific fine provision for covered public-administration entities under Article 3(2)(στ), including central-government bodies and local-government organisations. The repository does not conclude that a statutory threshold was met, a duty was breached or an administrative process has been opened.

### Assessment
The two evidence strands point to different analytical questions. The Authority's statement is relevant to the official account of the response to attempts against the two ministries. CrowdStrike's report provides a separate technical account that can inform analysis of credential rotation, privileged identity governance and VPN secret management.

The available sources do not justify treating the reports as one incident or attributing CrowdStrike's technical findings to either ministry. Any stronger conclusion would require an authoritative identification of the unnamed victim and access to evidence beyond the public reporting reviewed here.

### Evidence still needed
- Official incident reports identifying affected systems and the scope of the ministry attempts.
- Any authoritative attribution assessment and its evidentiary basis.
- Confirmation or denial that the CrowdStrike victim was a named ministry.
- Forensic evidence, credential validity and rotation/revocation records for the CrowdStrike case.
- Entity/system classification and any statutory scope exclusion under Law 5160/2024.
- Any published supervisory findings or enforcement decision.

### Sources
See [bibliography](../../references/bibliography.md), particularly the National Cybersecurity Authority statement of 1 December, Reuters and CrowdStrike's original report.

### Supporting assessments
- [Identity and access governance analysis](identity-access-analysis.md)
- [NIS2 / Law 5160/2024 applicability assessment](nis2-assessment.md)
