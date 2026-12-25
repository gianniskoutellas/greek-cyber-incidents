# Greek Cyber Incidents
## Cybersecurity Governance, Institutional Resilience and Regulatory Accountability in Greece

**Project type:** Independent research and practical GRC / digital-governance portfolio  
**Geographic focus:** Greece  
**Release:** Initial research release, 25 December 2026  
**Author:** Ioannis Koutellas

This repository examines three distinct Greek cases through cybersecurity governance, institutional accountability, privacy, risk management and EU regulatory obligations.

## Research cases
1. [Predatorgate](cases/01-predatorgate/README.md) — commercial spyware, privacy, fundamental rights and institutional oversight.
2. [GSIS cyber incident](cases/02-gsis-incident/README.md) — vulnerability management, patch governance and public-sector cyber resilience.
3. [Ministry-related incidents and CrowdStrike reporting](cases/03-ministry-intrusions/README.md) — official reporting on attempts against two ministries and a separate threat-intelligence report concerning an unnamed Greek government entity.

## Case-study supporting analysis
- Predatorgate: [institutional accountability](cases/01-predatorgate/institutional-accountability.md)
- GSIS: [vulnerability management](cases/02-gsis-incident/vulnerability-management.md) and [NIS2 assessment](cases/02-gsis-incident/nis2-assessment.md)
- Ministries: [identity and access governance](cases/03-ministry-intrusions/identity-access-analysis.md) and [NIS2 assessment](cases/03-ministry-intrusions/nis2-assessment.md)

## Comparative and regulatory analysis
- [Comparative findings](comparative-analysis/findings.md)
- [Regulatory framework and Greek Law 5160/2024](comparative-analysis/regulatory-framework.md)
- [Consolidated risk register](risk-assessment/risk-register.md)

## Research methodology
- [Research methodology](methodology/research-methodology.md)
- [Evidence classification](methodology/evidence-classification.md)
- [Claim assessment register](methodology/claim-assessment-register.md)
- [Scope and limitations](methodology/limitations.md)
- [Source register and bibliography](references/bibliography.md)

## Key analytical safeguards
- Evidence labels are applied at claim level.
- Official statements, independent reporting, allegations and inferences are distinguished.
- The CrowdStrike report's Greek victim remains unnamed in the original publication. Media linkage to a named ministry is attributed, not treated as independently established.
- The National Cybersecurity Authority's 1 December 2026 statement on ministry attack attempts is included alongside independent reporting.
- The dedicated NCA Java4Shell advisory and CERT-EU describe CVE-2026-114938 as a Base64-decoding vulnerability. A separate NCA newsletter table appears to associate the identifier with an Oracle Java SE / GraalVM Compiler heap-based buffer overflow. The discrepancy is disclosed and not treated as resolved.
- The GSIS Java vulnerability remains an unverified hypothesis in the absence of public technical evidence identifying the affected product, version, exploit path and patch state.
- Greek Law 5160/2024 is analysed using its actual Greek article numbering, including the central-government scope and public-administration penalty provisions.
- No cyber incident is treated as automatic proof of a NIS2, GDPR or other legal infringement.

## Scope and integrity statement
This is an independent educational research project based on publicly available sources. It is not commissioned by a Greek public authority and is not an authorised security assessment, professional audit, legal opinion or regulatory investigation. No unauthorised systems were accessed. No non-public personal data, credentials, confidential information or sensitive operational details are reproduced. Identifiable individuals are mentioned only where necessary to summarise public proceedings and are attributed to published sources.

The risk register contains provisional analytical themes, not validated findings about internal systems or controls. Legal analysis is preliminary and does not determine liability. Only competent authorities and courts can make authoritative determinations within their jurisdiction.

## Research status
This release is a structured, source-led portfolio study. Some technical, judicial and regulatory questions remain unresolved because primary forensic evidence, internal control records and final decisions are not publicly available. Those limitations are stated rather than filled with speculation.

**Last reviewed:** 25 December 2026

**Publication status:** Research corrections are incorporated. Manual owner verification of all external sources and final legal review remain necessary before public release.  
**Repository visibility:** Private pending owner audit and publication decision.
