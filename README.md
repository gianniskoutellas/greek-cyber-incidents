# Greek Cybersecurity Governance & Accountability
## Institutional resilience, surveillance and regulatory oversight in Greece

**Project:** Independent research portfolio on cybersecurity governance, digital regulation and institutional accountability  
**Geographic focus:** Greece  
**Release:** Initial research release, 25 December 2026  
**Author:** Ioannis Koutellas

## Executive brief
A concise overview of the research question, case selection, principal findings and limitations is available in the [Executive Research Brief](EXECUTIVE_BRIEF.md). The [source verification log](methodology/source-verification-log.md) records the status of the finalisation checks. The [claim assessment register](methodology/claim-assessment-register.md) maps material incident and legal claims to their supporting sources.

## Why this research
This project examines three Greek cases that raise different questions about the relationship between cybersecurity, public institutions and accountability.

Predatorgate concerns commercial spyware, surveillance safeguards and institutional oversight. The GSIS incident raises questions about vulnerability management and the resilience of public digital services. Reporting on attacks against two ministries, considered alongside CrowdStrike's separate report about an unnamed Greek government entity, provides a basis for examining identity security and credential governance.

The cases are analysed separately. Similarities in the public reporting are not treated as proof of shared actors, infrastructure or operations.

## The three cases
1. [Predatorgate](cases/01-predatorgate/README.md) — commercial spyware, privacy, fundamental rights and institutional oversight.
2. [GSIS cyber incident](cases/02-gsis-incident/README.md) — vulnerability management, patch governance and public-sector cyber resilience.
3. [Reported cyber activity affecting Greek ministries](cases/03-ministry-intrusions/README.md) — official reporting on attempts against two ministries and a separate threat-intelligence report concerning an unnamed Greek government entity.

## Case-study analysis
- Predatorgate: [institutional accountability](cases/01-predatorgate/institutional-accountability.md)
- GSIS: [vulnerability management](cases/02-gsis-incident/vulnerability-management.md) and [NIS2 assessment](cases/02-gsis-incident/nis2-assessment.md)
- Ministry-related reporting: [identity and access governance](cases/03-ministry-intrusions/identity-access-analysis.md) and [NIS2 assessment](cases/03-ministry-intrusions/nis2-assessment.md)

## Comparative and regulatory analysis
- [Comparative findings](comparative-analysis/findings.md)
- [Regulatory framework and Greek Law 5160/2024](comparative-analysis/regulatory-framework.md)
- [Consolidated risk register](risk-assessment/risk-register.md)

## Method and evidence
- [Research methodology](methodology/research-methodology.md)
- [Evidence classification](methodology/evidence-classification.md)
- [Claim assessment register](methodology/claim-assessment-register.md)
- [Scope and limitations](methodology/limitations.md)
- [Bibliography and source register](references/bibliography.md)

## Important distinctions in the evidence
Several issues in these cases could easily be overstated. This repository takes care to keep them separate:

- CrowdStrike's original report does not name its Greek government victim. Media reporting that links the victim to a named ministry is attributed as secondary reporting.
- The National Cybersecurity Authority's statement of 1 December 2026 about attempts against the Ministries of Foreign Affairs and Justice is treated separately from CrowdStrike's report.
- The dedicated NCA Java4Shell advisory, CERT-EU, CISA and vendor advisory describe CVE-2026-114938 as a Base64-decoding memory-corruption vulnerability. The NCA newsletter table and Singapore CSA advisory instead describe a Java Compiler component issue under the same identifier. The latter is an outlier against the stronger technical evidence. The repository records the discrepancy and explains why the Base64-decoder description is treated as best supported.
- The GSIS Java theory remains a reported hypothesis. Public sources do not identify the affected product and version, establish the exploit path or confirm the patch state.
- Greek Law 5160/2024 is considered using its Greek article numbering, including the central-government scope and public-administration penalty provisions. The analysis incorporates the National Cybersecurity Requirements Framework, the public-sector and vulnerability-management circulars and the December 2026 significant-incident reporting decision.
- None of the cases is treated as automatic proof of a NIS2, GDPR or other legal infringement.

## Scope and integrity
This is independent educational research based on publicly available sources. It was not commissioned by a Greek public authority. It is not an authorised security assessment, professional audit, legal opinion or regulatory investigation. No unauthorised systems were accessed. The repository does not reproduce non-public personal data, credentials, confidential information or sensitive operational details. Identifiable individuals are mentioned only where necessary to describe public proceedings and are attributed to published sources.

The risk register records provisional analytical themes, not verified findings about internal systems or controls. The legal analysis is preliminary and does not determine liability. Those determinations belong to the competent authorities and courts.

## Research status
This is a structured, source-led portfolio study based on public material available at the review date. The source-verification log records the documents inspected and identifies remaining limits. Some technical, judicial and regulatory questions remain unresolved because the relevant forensic evidence, internal control records or final decisions are not public. Those gaps are identified rather than filled with speculation.

**Last reviewed:** 25 December 2026

**Release status:** Initial research release. Material sources and legal instruments have been checked to the extent recorded in the verification log. This is not a peer-reviewed publication or professional audit. The repository owner should recheck time-sensitive proceedings and source updates before relying on the analysis.
