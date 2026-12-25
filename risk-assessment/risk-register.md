# Consolidated risk register
## Public-information-based analytical register

**Important:** These are provisional risk themes inferred from public reporting. They are not verified findings about internal controls or actual system configurations.

| ID | Case | Risk theme | Public evidence basis | Potential impact | Provisional priority | Evidence needed |
|---|---|---|---|---|---|---|
| P-01 | Predatorgate | Insufficient independent oversight of intrusive surveillance | Documented controversy, court proceedings and Council of Europe scrutiny [1, 2, 3, 5, 8, 35, 37] | Fundamental-rights harm, loss of trust, weak remedy | High | Full oversight records, legal authorisations, final judicial findings |
| P-02 | Predatorgate | Limited transparency and remedy for affected persons | Publicly documented disputes over investigation scope and accountability [1, 35, 37] | Delayed detection, inadequate redress | High | Complete case files, regulator decisions, victim notification/remedy records |
| G-01 | GSIS | Potential vulnerability/patch governance weakness | NCA advisory identified CVE-2026-114938 on 18 November; media later reported a possible Java route. GSIS exposure and CVE-specific exploitation remain unconfirmed [9, 10, 12, 14, 18, 36, 39, 40]. NCA Circular 28427 provides current vulnerability-management guidance for essential entities [45]. | System compromise, data exposure, service disruption | Unrated pending evidence | Asset inventory, product/version, exposure, patch records and forensic linkage |
| G-02 | GSIS | System access and uncertain data impact | Media reported access to at least one system segment and attempts elsewhere. Officials said no personal-data leak had been identified to date while investigation continued. Later reporting records differing accounts about whether data-copying was attempted [14, 15, 16, 17, 18]. | Unauthorised access, data compromise, disruption and continuing incident response | Unrated pending evidence | Forensic access scope, data classification, exfiltration analysis, controller assessment and incident records |
| M-01 | Ministry-related | Potential persistence of authentication material | CrowdStrike report describes keys from a 2022 directory export used in an intrusion against an unnamed Greek entity [21] | Privileged access, mailbox compromise, lateral movement | High if linkage and facts are confirmed | Authenticated logs, key metadata, rotation/revocation records, identity-provider telemetry |
| M-02 | Ministry-related | Exposure of VPN configuration or client credentials | CrowdStrike report describes VPN details and a key reportedly associated with a prior leak [21] | Unauthorised remote access | High if valid credential use is confirmed | VPN logs, key validity, revocation history, incident-response evidence |
| M-03 | Ministry-related | Attribution uncertainty across separate reporting | CrowdStrike anonymised victim; media linked it to Foreign Ministry; Justice Ministry scope unclear [19, 20, 21, 22, 23] | Misattribution and flawed accountability analysis | High research-integrity risk | Official attribution, full forensic report, judicial or regulator documents |
| E-01 | Cross-case | Source-record inconsistency for CVE-2026-114938 | The NCA newsletter table and Singapore CSA advisory give a Compiler description that conflicts with the dedicated NCA advisory, CERT-EU, CISA and vendor advisory evidence supporting the Base64-decoder description [9, 10, 36, 39, 40, 49]. | Residual risk of readers encountering conflicting source records | Low, discrepancy disclosed and evidence weighted | Monitor for correction by the NCA and Singapore CSA; retain transparent source note |
| E-02 | Cross-case | Incomplete claim-level traceability | Material incident, legal and technical claims are cross-referenced in the case studies and claim register. Some methodological and contextual statements cite the relevant source register rather than repeating numbered references in every paragraph [methodology/claim-assessment-register.md, references/bibliography.md]. | Minor additional navigation for readers following methodological context | Low | Maintain the claim register and update source references when new claims or sources are added |

## Evidence-quality risks

E-01 and E-02 concern the quality and traceability of this research, not a cybersecurity weakness in any public institution. They should not be combined with operational risk ratings or presented as findings about the organisations discussed.

## Assessment conventions
- “High” indicates potentially serious consequences if the described condition is confirmed. It is not a measured likelihood or official risk rating.
- “Unrated pending evidence” means available public material is insufficient for a defensible likelihood/impact score.
- No control deficiency should be recorded as confirmed without control design/operation evidence.
- Remediation suggestions are generic control recommendations, not instructions about any specific live government system.

## Generic control recommendations
- Maintain asset and software inventories with accountable owners.
- Use risk-based vulnerability triage, patch testing, deployment tracking and documented exceptions.
- Rotate, revoke and monitor credentials and cryptographic keys according to risk and lifecycle events.
- Apply least privilege, privileged-access separation and strong authentication.
- Retain security logs and test incident detection, response and recovery.
- Establish clear incident classification, reporting and communications responsibilities.