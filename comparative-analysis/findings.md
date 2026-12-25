# Comparative findings
## Three cases and three different accountability problems

### 1. At a glance

| Dimension | Predatorgate | GSIS incident | Ministry-related incidents and CrowdStrike report |
|---|---|---|---|
| Core issue | Commercial spyware and surveillance | Reported cyber incident and suspected software vulnerability | Officially acknowledged ministry attack attempts; separate CrowdStrike intrusion at an unnamed Greek government entity |
| Main analytical lens | Rights, legality and oversight | Vulnerability and incident management | Incident response, identity and access governance |
| Principal public sources | Court reporting, PACE monitoring and investigative reporting [1–8, 35, 37] | Ministry/authority-related reporting and media [9–18, 36, 39, 40] | National Cybersecurity Authority statement, Reuters and original CrowdStrike report [19–23] |
| Main uncertainty | Final appeal outcome and judicial evaluation of alleged EYP procurement evidence | Exact vulnerability, exploitation path, patch status and data impact | Identity of CrowdStrike's unnamed victim and its relationship, if any, to the ministry attempts |
| Relevant law | GDPR where applicable, ePrivacy, communications confidentiality, EU Charter and ECHR | Law 5160/2024 if entity/activity in scope; GDPR if personal data affected | Law 5160/2024 including central-government scope and statutory exclusions; GDPR if personal data affected |

### 2. What the cases show together

**Accountability depends on evidence that can be traced and tested.** The difficult question differs in each case. Predatorgate requires scrutiny of surveillance authorisation and oversight. The GSIS case requires evidence about technical causation, exposure and patch status. The ministry reporting raises a separate attribution problem because a vendor report anonymises its Greek victim while media accounts identify a possible ministry [19–23].

**Different sources answer different questions.** The National Cybersecurity Authority's 1 December statement gives the Authority's account of attempts against the Ministries of Foreign Affairs and Justice [19]. CrowdStrike's 29 October report describes an intrusion against an unnamed Greek government entity [21]. Neither source establishes that these were the same incident.

**Legal scope cannot be inferred from the incident alone.** Greek Law 5160/2024 includes central-government bodies, as defined by reference to Law 4270/2014, within the relevant Annex I or II sectors regardless of size, subject to statutory exclusions [30, 38, 41, 42]. Its public-administration penalty provision differs from the general penalty ceilings for other essential or important entities. GDPR and communications-confidentiality rules require separate analysis of the actors, activities and data involved.

**Resilience is not only a technical matter.** It also depends on institutional mandates, ownership of controls, incident reporting, independent oversight and access to remedies.

### 3. Limits of the available evidence
- The three cases are not shown to be part of one coordinated campaign.
- Public evidence does not establish that the GSIS incident was caused by an unpatched CVE-2026-114938 deployment. The National Cybersecurity Authority issued the Java4Shell advisory before the incident [9]. Media later reported system access and possible ARTEX use [12, 14, 18]. Officials said no personal-data leak had been identified to date while services remained operational [15–18]. The 14 December reconstruction records differing accounts about whether data copying was attempted [18]. This does not establish a CVE-specific cause or a CrowdStrike VAPOR PANDA link.
- The Authority's public statement says the ministry attack attempts were handled and critical systems protected [19]. It does not disclose enough forensic detail for independent validation of the full scope.
- CrowdStrike's unnamed Greek victim cannot be identified as the Foreign Ministry solely on the basis of media linkage [21–23].
- The available material does not establish that the CrowdStrike intrusion affected the Justice Ministry.
- The December 2026 Predator dossier had not been finally assessed by a court in the sources reviewed [3, 5–8, 37].
- This research establishes no NIS2 infringement or administrative fine [30, 38, 41–44].

### 4. Governance implications
1. Publish incident summaries that are technically meaningful while protecting sensitive operational details.
2. Maintain auditable software inventories and risk-based vulnerability and patch processes.
3. Strengthen privileged-identity governance, credential rotation, key revocation and monitoring.
4. Make incident-reporting responsibilities and cross-authority coordination clear and test them.
5. Preserve independent oversight and effective remedies in surveillance matters.
6. Publish reasoned regulatory or judicial outcomes when legally possible.
7. Improve public-sector accountability through evidence retention, clear ownership and documented remediation.

### 5. Conclusion
The cases concern different parts of Greece's digital-governance landscape: protection of fundamental rights in the use of surveillance technology, resilience of public digital services and identity security in government environments.

They do not support one overarching claim about a common threat or a general failure of public-sector cybersecurity. Their shared lesson is narrower and more useful: accountability depends on evidence that can be traced, legal duties assigned to the correct entity and uncertainty stated openly. A reported incident is a reason to investigate, not proof of a control failure or legal violation.
