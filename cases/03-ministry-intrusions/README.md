# Case 03 — Reported cyber activity affecting Greek ministries
## Identity security, credential lifecycle and institutional resilience

### Executive summary
In late November and early December 2026, Greek authorities and media reported attempted cyber intrusions affecting the Ministries of Foreign Affairs and Justice. The National Cybersecurity Authority's public statement of **1 December 2026** said that the recent attempts had been handled by the competent cybersecurity teams, that critical information systems were effectively protected and that there had been no expansion of effects to other networks or infrastructure. Reuters separately reported that the Authority's chief said a known Chinese group **may** have been responsible. This was an attributed, qualified assessment, not an official public attribution finding. [20]

Separately, CrowdStrike's **29 October 2026** threat-intelligence report described an intrusion against an **unnamed Greek government entity**. The report's technical account raises questions about credential lifecycle and privileged access. The report does not name the victim. [21] Greek media subsequently linked it to the Foreign Ministry, but that identification remains secondary reporting and must not be presented as a CrowdStrike-confirmed fact.

These are two strands of public evidence. Their relationship is not established by the public primary reporting available for this review.

### Evidence and attribution
- **29 October 2026 — VENDOR-REPORTED:** CrowdStrike published its VAPOR PANDA / ARTEX report. For an unnamed Greek government entity, it described an operator-provided 2022 directory export containing authentication keys that CrowdStrike assessed were likely not rotated after export. Its report says the keys were used to forge an administrator token and access mailboxes. It also describes VPN configuration information recovered from sent mail and a VPN client key that the operator said originated from a May 2024 email leak. [21]
- **1 December 2026 — OFFICIALLY REPORTED:** The National Cybersecurity Authority stated that recent cyberattack attempts against the Ministries of Foreign Affairs and Justice had been addressed through operational readiness and prompt response. It said critical information systems were protected and the effects did not spread to other networks or infrastructure. [19]
- **1 December 2026 — INDEPENDENTLY REPORTED:** Reuters reported that the Authority's chief said a known Chinese hacking group may have been behind the attacks targeting the two ministries. Reuters also noted that the scope and motives were not fully known. [20]
- **1–2 December 2026 — INDEPENDENTLY REPORTED:** Greek media linked CrowdStrike's unnamed Greek government entity to the Foreign Ministry incident. This remains a secondary attribution. [22, 23] CrowdStrike does not identify the Greek entity in the report.
- **Justice Ministry:** The Authority's statement covers attempted attacks against the Ministry of Justice. The available CrowdStrike report does not establish that its unnamed victim was the Justice Ministry.

### What can and cannot be said
**Supported:** the Authority publicly acknowledged attempted attacks against both ministries and said they were contained without spread to other networks or infrastructure. CrowdStrike publicly described a separate, unnamed Greek government victim and provided a technical account of authentication-key and VPN-related access.

**Not established:** that the CrowdStrike victim was the Foreign Ministry; that the CrowdStrike intrusion was the same operation as the ministry attempts; that the Justice Ministry was the unnamed CrowdStrike victim; or that any ministry's internal controls failed. Attribution to a Chinese group remains qualified as “may have been responsible” in the cited Reuters report.

### Identity and access governance themes
The CrowdStrike case raises general control questions about:
- lifecycle management of authentication material and long-lived keys;
- rotation and revocation following directory exports, staff changes or suspected exposure;
- separation and monitoring of privileged identities;
- secure storage and transmission of VPN configuration material;
- logging of token issuance and unusual mailbox access;
- incident containment, credential invalidation and recovery.

These are control domains for analysis, not findings that either ministry failed to implement them.

### NIS2 relevance
Greek Law 5160/2024 expressly includes central-government bodies in its scope regardless of size, subject to statutory exclusions. The Ministries are central-government institutions, making the law a relevant framework for examination. The exact system, function, entity classification and any applicable exclusion must still be established. Article 3(6) contains exclusions for public-administration entities carrying out specified national-security, public-order, defence or law-enforcement activities.

Articles 14, 15 and 16 of Law 5160/2024 concern governance, risk-management measures and significant-incident reporting. Article 26(8) contains a specific fine provision for covered public-administration entities under Article 3(2)(f), including central-government bodies and local-government organisations. The repository does not conclude that a statutory threshold was met, a duty was breached or an administrative process has been opened.

### Preliminary GRC conclusion
The public statement by the National Cybersecurity Authority is relevant evidence of the official response and the Authority's account of containment. CrowdStrike's separate technical description illustrates why credential rotation, privileged identity governance and VPN secret management are important control domains. The available material does not justify collapsing the two reports into one incident or concluding that a ministry suffered the exact compromise described by CrowdStrike.

### Evidence gaps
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
