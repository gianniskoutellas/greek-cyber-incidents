# Regulatory framework and applicability

This document identifies potentially relevant instruments. It does not assert that every instrument applies to every case or that an infringement occurred.

## NIS2 — Directive (EU) 2022/2555
NIS2 establishes cybersecurity risk-management and incident-reporting duties for entities within its scope. Relevant provisions include:
- Article 20: management body responsibility and training.
- Article 21: cybersecurity risk-management measures, including incident handling, business continuity, supply-chain security, vulnerability handling, access control and asset management.
- Article 23: significant-incident reporting.
- Articles 32–34: supervision, enforcement and administrative fines.

The Greek transposition is Law 5160/2024. The exact Greek provisions, entity classification and any special public-administration treatment must be checked against the consolidated official Greek text before a case-specific legal conclusion.

**Applicability test:** identify the legal entity, sector, size or special designation, relevant service and applicable national designation. Do not infer NIS2 coverage merely because an incident affected a public-sector IT system.

## GDPR — Regulation (EU) 2016/679
Potentially relevant where personal data is processed within the GDPR's scope. Relevant provisions include:
- Article 5: processing principles.
- Articles 24 and 25: controller responsibility and data protection by design/default.
- Article 32: security of processing.
- Articles 33 and 34: personal-data breach notification and communication.
- Articles 82 and 83: compensation and administrative fines.

A security incident is not automatically a personal-data breach or GDPR infringement. Establish whether personal data was compromised, the role of the controller/processor, the processing context and the applicable legal regime. Processing by competent authorities for law-enforcement purposes may be governed by Directive (EU) 2016/680 and national implementing law rather than GDPR.

## ePrivacy and communications confidentiality
The ePrivacy Directive (2002/58/EC), as amended, and Greek laws protecting communications confidentiality may be relevant to interception, terminal equipment and communications data. The specific actor, conduct and national legal basis must be examined.

## Fundamental rights
- EU Charter of Fundamental Rights: Articles 7 and 8 (private life and personal data); Article 47 (effective remedy and fair trial).
- European Convention on Human Rights: Article 8 (private and family life) and Article 13 (effective remedy), as applicable.

## ISO/IEC 27001 and NIST SP 800-53
These are standards/frameworks, not legislation imposing automatic legal liability. They can support structured control analysis:
- ISO/IEC 27001:2022: information-security management system requirements and Annex A controls.
- NIST SP 800-53 Rev. 5: security and privacy control catalogue, useful for mapping identity, access, vulnerability and incident-management themes.

## Case mapping
| Case | Primary analytical lens | Potentially relevant frameworks |
|---|---|---|
| Predatorgate | Surveillance, privacy, lawful authority and oversight | GDPR where applicable; ePrivacy; Greek communications-confidentiality law; EU Charter; ECHR |
| GSIS | Vulnerability management, incident handling and public-service resilience | NIS2 / Law 5160/2024 if entity in scope; GDPR if personal data affected; ISO 27001 as benchmark |
| Ministry-related intrusions | Identity, credential lifecycle, incident handling and access control | NIS2 / Law 5160/2024 if entities in scope; GDPR if personal data affected; NIST SP 800-53 and ISO 27001 as benchmarks |

## Sanctions discipline
NIS2 and GDPR have distinct applicability tests, authorities, procedures and sanction regimes. Maximum statutory fines are not predictions of an actual penalty. No fine should be estimated without establishing the responsible entity, applicable provision, evidence, competent authority and procedural posture.