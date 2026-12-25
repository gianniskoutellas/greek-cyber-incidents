# Comparative findings
## Three cases, distinct governance dimensions and evidence limitations

### 1. Comparative overview

| Dimension | Predatorgate | GSIS incident | Ministry-related incidents and CrowdStrike report |
|---|---|---|---|
| Core issue | Commercial spyware and surveillance | Reported cyber incident and suspected software vulnerability | Officially acknowledged ministry attack attempts; separate CrowdStrike intrusion at an unnamed Greek government entity |
| Primary governance lens | Rights, legality and oversight | Vulnerability and incident management | Incident response, identity and access governance |
| Strongest public sources | Court reporting, PACE monitoring and investigative reporting | Ministry/authority-related reporting and media | National Cybersecurity Authority statement, Reuters and original CrowdStrike report |
| Key uncertainty | Final appeal outcome and judicial evaluation of alleged EYP procurement evidence | Exact vulnerability, exploitation path, patch status and data impact | Whether CrowdStrike's unnamed victim is the Foreign Ministry; relationship to ministry attack attempts |
| Relevant law | GDPR where applicable, ePrivacy, communications confidentiality, EU Charter and ECHR | Law 5160/2024 if entity/activity in scope; GDPR if personal data affected | Law 5160/2024 including central-government scope and statutory exclusions; GDPR if personal data affected |

### 2. Cross-case observations

**Accountability depends on traceable evidence.** Each case presents a different evidentiary problem: surveillance authorisation and oversight; technical incident causation and patch status; and attribution between an anonymised threat-intelligence case and named institutions.

**Official communications and independent technical reporting answer different questions.** The National Cybersecurity Authority's 1 December statement describes its account of containment of attempts against the Ministries of Foreign Affairs and Justice. CrowdStrike's 29 October report describes a separate intrusion against an unnamed Greek government entity. The public record reviewed here does not establish that these are the same incident.

**Regulatory applicability must be tested.** Greek Law 5160/2024 includes central-government bodies regardless of size, subject to statutory exclusions. Its public-administration penalty provision differs from the general penalty ceilings for other essential or important entities. GDPR and communications-confidentiality rules require their own separate tests.

**Resilience is socio-technical.** Effective governance involves technology controls, institutional mandates, accountability, incident reporting, independent oversight and remedies.

### 3. What cannot be concluded
- The three cases are not shown to be part of one coordinated campaign.
- Public evidence does not establish that the GSIS incident was caused by an unpatched CVE-2026-114938 deployment. The National Cybersecurity Authority issued the Java4Shell advisory before the incident, media later reported system access and possible ARTEX use, and the Ministry said no personal-data leak had been identified to date while services remained operational. This still does not establish a CVE-specific cause or a CrowdStrike VAPOR PANDA link.
- The available public statement says the ministry attack attempts were handled and critical systems protected; it does not disclose forensic detail sufficient to independently validate the full scope.
- CrowdStrike's unnamed Greek victim cannot be identified as the Foreign Ministry solely from media linkage.
- The available material does not establish that the CrowdStrike intrusion affected the Justice Ministry.
- The December 2026 Predator dossier has not been finally assessed by a court in the sources reviewed.
- No NIS2 infringement or fine is established by this portfolio analysis.

### 4. Policy and governance recommendations
1. Publish timely incident summaries that are technically meaningful while protecting sensitive operational details.
2. Maintain auditable software inventories and risk-based vulnerability and patch processes.
3. Strengthen privileged-identity governance, credential rotation, key revocation and monitoring.
4. Ensure incident reporting and cross-authority coordination are clear and tested.
5. Preserve independent oversight and effective remedies in surveillance matters.
6. Publish reasoned regulatory or judicial outcomes when legally possible.
7. Improve public-sector accountability through evidence retention, clear ownership and documented remediation.

### 5. Overall conclusion
The cases illuminate distinct dimensions of digital governance in Greece: protection of fundamental rights against intrusive surveillance; operational resilience of public digital services; and identity-security governance in government environments. The strongest conclusion is methodological: credible accountability depends on traceable evidence, clearly assigned legal duties and transparent treatment of uncertainty. The repository therefore avoids treating a reported incident as proof of a control failure or legal violation.