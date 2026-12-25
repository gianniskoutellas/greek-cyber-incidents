# Regulatory framework and applicability

**Purpose:** identify the legal tests and control benchmarks relevant to the three cases. This is an educational screening analysis, not legal advice or a finding of infringement.

## 1. NIS2 and Greek Law 5160/2024

Directive (EU) 2022/2555 (NIS2) is transposed in Greece by **Law 5160/2024, Government Gazette A' 195, 27 November 2024**, as amended. The relevant subsequent amendment for this analysis is **Law 5256/2025, Government Gazette A' 223, 8 December 2025**. The current Greek implementation framework also includes the National Cybersecurity Requirements Framework (Joint Ministerial Decision 1689/2025), Ministerial Decision 1899/2025 on Information Systems and Communications Security Officers, the registration-platform decision 1381/2025 as amended by 1645/2025, NCA Circular 20718/8 June 2026 on priority public-sector measures, NCA Circular 28427/30 July 2026 on vulnerability management by essential entities and Decision 37895 ΕΞ 2026 on significant-incident classification and reporting [41–48]. The original Law 5160/2024 text is available through the [National Cybersecurity Authority's legislation page](https://cyber.gov.gr/nomothesia/elliniki-nomothesia-gia-tin-kyvernoasfaleia/) and the [official Gazette PDF](https://www.adae.gov.gr/images/nomothetiko-plaisio/N.5160-2024.pdf). Law 5256/2025, Articles 30–31, is available in the [Government Gazette PDF](https://ia37rg02wpsa01.blob.core.windows.net/fek/01/2025/20250100223.pdf).

### Current-law note

Law 5256/2025, Article 30, added Article 3(8A) to Law 5160/2024, excluding Higher Education Institutions from Part A's scope. Article 31 corrected Article 24(9) and Article 26(4) and (9). In Article 26(4), it corrected the reference from an important entity to a basic entity for the €10 million / 2% maximum fine provision. This correction matters when reading the consolidated text. The 2025 amendment also corrected the wording of a specific fine provision in Article 26(9). These amendments are relevant when using the consolidated law. The Higher Education Institution exclusion does not apply to the two Ministries examined here, but it should not be omitted from a general description of the current statutory scope. The analysis below uses the Greek lettering of the relevant subparagraphs.

### Relevant Greek provisions

| Greek Law 5160/2024 | Subject | Analytical relevance |
|---|---|---|
| Article 3 | Scope | Determines whether a public or private entity is covered and identifies exclusions. |
| Article 4 | Essential and important entities | Classifies entities within scope. Central-government entities are included in Article 4(1)(δ), by reference to Article 3(2)(στ)(στα). |
| Article 14 | Governance | Management approval, oversight and cybersecurity training duties for essential and important entities. |
| Article 15 | Cybersecurity risk-management measures | Appropriate and proportionate technical, operational and organisational measures. |
| Article 16 | Incident reporting | Reporting of significant incidents and related notifications. |
| Articles 24–25 | Supervision and enforcement | Different supervisory and enforcement measures for essential and important entities. |
| Article 26 | Administrative fines and sanctions | General penalty framework, including a distinct public-administration provision in paragraph 8. |
| Article 27 | Personal-data breach coordination | Coordination between the National Cybersecurity Authority and the Hellenic Data Protection Authority where a NIS2 breach may also involve a GDPR personal-data breach. |

### Public-administration scope is a specific legal question

Article 3(2)(στ)(στα) of Law 5160/2024 includes **central-government bodies**, as defined by reference to Law 4270/2014, within the relevant sectors and subsectors listed in Annexes I or II, regardless of size. Article 4(1)(δ) classifies entities referred to in that subparagraph as essential entities. The sector and entity tests should be read together, not as a claim that every public body or every system is automatically in scope. Article 4(1)(δ) classifies the entities referred to in that provision as essential entities. The National Registry procedure published on the Greek Government's Mitos portal also expressly includes central-government bodies in the registration process. The National Cybersecurity Authority's legislation portal lists implementing instruments that should be read alongside the statute, including Joint Ministerial Decision 1381/2025 on the registration platform, Joint Ministerial Decision 1899/2025 on Information Systems and Communications Security Officers and Circular 20718/8 June 2026 on implementation of cybersecurity measures by public-sector services within the law's scope. These instruments provide implementation context; their existence does not establish that a specific control was implemented by a case-study entity.

Article 3(6), however, excludes public-administration entities carrying out activities in national security, public order, defence or law enforcement, including specified criminal-law activities. Article 30(2)(β) allows a joint ministerial decision to exempt specified entities from Articles 15 or 16 for listed national-security, public-order, defence or law-enforcement activities, including specified criminal-law activities, or for services provided exclusively to public-administration entities referred to in Article 3(6). Where an entity carries out or provides only those activities or services, the provision also allows specified exemptions from Articles 4 and 19, subject to the statutory conditions. It is not a blanket exemption for government bodies. The precise entity, function and any applicable decision must therefore be checked. The existence of a cyber incident does not itself settle this scope analysis.

For the Ministries of Foreign Affairs and Justice, their status as central-government bodies makes NIS2 a relevant legal framework to examine. This repository does **not** claim to have established their precise registration, system-level scope, any applicable exclusion or formal supervisory designation. Those matters require authoritative entity-level evidence.

### Risk-management and reporting duties

Article 14 concerns governance by management bodies. Article 15 requires appropriate and proportionate risk-management measures. Article 16 requires essential and important entities to report significant incidents to the competent CSIRT in accordance with statutory criteria and timelines. Decision 37895 ΕΞ 2026, dated 11 December and published on 16 December 2026, specifies the national significance criteria and reporting procedure under Law 5160/2024 and Implementing Regulation (EU) 2024/2690 [47]. Criteria include specified direct financial loss, exposure of trade secrets or classified information, death or serious harm to a person, successful malicious unauthorised access capable of causing serious operational disruption and defined service-availability impacts. For public-sector entities without annual turnover, the decision directs attention to direct financial loss and effects on operational continuity and services to citizens. For covered entities, the procedure requires an early-warning report without undue delay and within 24 hours of awareness, an incident-notification report within 72 hours and a final report within one month after the incident notification. Trust-service providers have a shorter 24-hour notification period. The NCA may request an interim report. A reported incident does not prove that the incident met the statutory significance threshold or that a reporting duty was breached.

The NIS2 measures provide a suitable framework for examining vulnerability management, incident handling, business continuity, supply-chain security, access control, asset management and cryptography. NCA Circular 28427/30 July 2026 provides operational guidance to essential entities on risk-based vulnerability prioritisation, patch testing, automated updates, scanning, remediation and documented compensating measures. Its annex recommends maximum remediation periods based on exposure, active exploitation, automation and technical impact, including three days in the highest-risk combinations. The addressee list includes the Ministries of Foreign Affairs and Justice [45]. Circular 20718/8 June 2026 sets priority measures for public-sector services within Law 5160/2024. These include MFA, registration, email infrastructure safeguards and central logging. It sets deadlines of 90 days for MFA on administrative and supplier accounts and 180 days for other covered accounts. It also calls for security updates within 48 hours for critical vulnerabilities on existing on-premises servers during transition. Its addressee list includes the Ministries of Foreign Affairs and Justice. The circular expressly states that these priority measures do not by themselves constitute full compliance with the law and the National Cybersecurity Requirements Framework [44]. The corresponding analysis should identify the exact control, evidence of operation and responsible entity rather than infer a failure from the incident alone.

### Public-administration fines and due process

Article 26(8) of Law 5160/2024 provides a specific administrative-fine range of **€20,000 to €500,000** for covered public-administration entities referred to in Article 3(2)(στ), including central-government bodies and first- and second-degree local-government organisations, subject to the statutory conditions and the obligations in Part A. This is distinct from the general NIS2 fine ceilings applicable to other essential and important entities under Article 26(4) and (5).

Article 26(2) requires a specifically reasoned decision by the Governor of the National Cybersecurity Authority after the affected party has been called to a hearing. Article 26(3) provides for notification, publication and judicial challenge. The statutory range is not a prediction that a fine will be imposed. A penalty requires an established infringement, correct entity and legal classification, competent procedure and an individual assessment.

Article 27 coordinates cases where a NIS2 obligation breach may also entail a personal-data breach. Article 27(2) prevents a second NIS2 administrative fine for the same conduct where the GDPR supervisory authority has imposed a GDPR fine, while preserving specified enforcement measures.

**Analytical rule:** do not apply the €10 million / 2% or €7 million / 1.4% ceilings to a Greek ministry without first examining the special public-administration provision and all scope qualifications.

## 2. GDPR — Regulation (EU) 2016/679

Potentially relevant where personal data is processed within the GDPR's material and territorial scope. Key provisions include:
- Article 5: processing principles.
- Articles 24 and 25: controller responsibility and data protection by design and default.
- Article 32: security of processing.
- Articles 33 and 34: personal-data breach notification and communication.
- Articles 82 and 83: compensation and administrative fines.

A cybersecurity incident is not automatically a personal-data breach or GDPR infringement. Establish whether personal data was compromised, the relevant controller/processor, the processing context and the applicable legal regime. Processing by competent authorities for law-enforcement purposes may instead fall under Directive (EU) 2016/680 and national implementing law.

## 3. ePrivacy and communications confidentiality

Directive 2002/58/EC (ePrivacy), as amended, and Greek laws protecting communications confidentiality may be relevant to interception, terminal equipment and communications data. The specific actor, conduct, purpose and national legal basis must be examined. These are particularly relevant to the Predatorgate case, not a generic basis for treating every government cyber incident as an ePrivacy infringement.

## 4. Fundamental rights

- EU Charter of Fundamental Rights: Articles 7 and 8 (private life and personal data) and Article 47 (effective remedy and fair trial).
- European Convention on Human Rights: Article 8 (private and family life) and Article 13 (effective remedy), as applicable.

## 5. Standards and control frameworks

ISO/IEC 27001:2022 and NIST SP 800-53 Rev. 5 are standards/frameworks, not legislation imposing automatic legal liability. They can support control-oriented analysis:
- **ISO/IEC 27001:2022:** information-security management-system requirements and Annex A controls.
- **NIST SP 800-53 Rev. 5:** security and privacy control catalogue, useful for identity, access, vulnerability and incident-management themes.

Use them as analytical benchmarks. Do not describe a control as a legal requirement unless the applicable legal instrument or binding national framework makes it one.

## 6. Case mapping

| Case | Primary analytical lens | Potentially relevant framework |
|---|---|---|
| Predatorgate | Surveillance, privacy, lawful authority and oversight | EU Charter; ECHR; GDPR where applicable; ePrivacy; Greek communications-confidentiality law; Law Enforcement Directive where applicable |
| GSIS | Vulnerability management, incident handling and public-service resilience | Law 5160/2024 if the responsible entity and activity fall within scope; GDPR if personal data was affected; ISO 27001 as a benchmark |
| Ministry-related intrusions | Identity, credential lifecycle, incident handling and access control | Law 5160/2024, including central-government provisions and exclusions; GDPR if personal data was affected; NIST SP 800-53 and ISO 27001 as benchmarks |

## 7. Enforcement discipline

NIS2, GDPR, ePrivacy and communications-confidentiality rules have different scopes, authorities, procedures and remedies. Maximum statutory fines are not estimates of likely penalties. No infringement or fine is concluded in this repository. Before making a case-specific legal conclusion, establish the responsible entity, relevant service/system, scope and exclusions, exact duty, evidence, competent authority and procedural status.

## Primary legal sources
- [Directive (EU) 2022/2555 (NIS2)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)
- [Greek Law 5160/2024, official Gazette PDF](https://www.adae.gov.gr/images/nomothetiko-plaisio/N.5160-2024.pdf)
- [Law 5256/2025, Articles 30–31, Government Gazette A' 223/2025](https://ia37rg02wpsa01.blob.core.windows.net/fek/01/2025/20250100223.pdf) [38]
- [National Cybersecurity Authority: Greek cybersecurity legislation](https://cyber.gov.gr/nomothesia/elliniki-nomothesia-gia-tin-kyvernoasfaleia/)
- [Joint Ministerial Decision 1381/2025, official Gazette PDF](https://api.et.gr/apiFEK/2/2025/463/pdf) [42]
- [Joint Ministerial Decision 1645/2025, official Gazette PDF](https://api.et.gr/apiFEK/2/2025/1882/pdf) [48]
- [National Cybersecurity Requirements Framework, Joint Ministerial Decision 1689/2025](https://cyber.gov.gr/wp-content/uploads/2025/05/20250202186.pdf) [46]
- [Ministerial Decision 1899/2025 on security officers](https://cyber.gov.gr/wp-content/uploads/2025/08/%CE%91%CE%A0%CE%9F%CE%A6%CE%91%CE%A3%CE%97_%CE%A5%CE%A0%CE%9F%CE%A5%CE%A1%CE%93%CE%9F%CE%A5_1899_20250204250.pdf) [43]
- [NCA Circular 28427/30 July 2026: vulnerability management](https://cyber.gov.gr/wp-content/uploads/2026/09/%CE%94%CE%B9%CE%B1%CF%87%CE%B5%CE%AF%CF%81%CE%B9%CF%83%CE%B7-%CE%B5%CF%85%CF%80%CE%B1%CE%B8%CE%B5%CE%B9%CF%8E%CE%BD-%CE%B1%CF%80%CF%8C-%CF%84%CE%B9%CF%82-%CE%B2%CE%B1%CF%83%CE%B9%CE%BA%CE%AD%CF%82-%CE%BF%CE%BD%CF%84%CF%8C%CF%84%CE%B7%CF%84%CE%B5%CF%82-%CF%84%CE%BF%CF%85-%CE%BD.-5160-2024.pdf)
- [NCA Circular 20718/8 June 2026: public-sector cybersecurity measures](https://cyber.gov.gr/wp-content/uploads/2026/09/%CE%A5%CE%BB%CE%BF%CF%80%CE%BF%CE%AF%CE%B7%CF%83%CE%B7-%CE%BC%CE%AD%CF%84%CF%81%CF%89%CE%BD-%CE%BA%CF%85%CE%B2%CE%B5%CF%81%CE%BD%CE%BF%CE%B1%CF%83%CF%86%CE%AC%CE%BB%CE%B5%CE%B9%CE%B1%CF%82-%CE%B1%CF%80%CF%8C-%CF%84%CE%BF%CE%BD-%CE%B4%CE%B7%CE%BC%CF%8C%CF%83%CE%B9%CE%BF-%CF%84%CE%BF%CE%BC%CE%AD%CE%B1.pdf)
- [Decision 37895 ΕΞ 2026: significant-incident classification and reporting] [47](https://cyber.gov.gr/wp-content/uploads/2026/12/161216_%CE%A6%CE%95%CE%9A_%CE%A4%CE%95%CE%A5%CE%A7%CE%9F%CE%A3-%CE%92_%CE%91%CF%81-%CE%A6%CE%A5%CE%9B%CE%9B%CE%9F%CE%A5_7601_%CE%91%CE%A0%CE%9F%CE%A6%CE%91%CE%A3%CE%97_20260207601-1.pdf)
- [Mitos: registration of essential and important entities under Law 5160/2024](https://mitos.gov.gr/index.php/%CE%94%CE%94:%CE%95%CE%B3%CE%B3%CF%81%CE%B1%CF%86%CE%AE_%CE%B2%CE%B1%CF%83%CE%B9%CE%BA%CF%8E%CE%BD_%CE%BA%CE%B1%CE%B9_%CF%83%CE%B7%CE%BC%CE%B1%CE%BD%CF%84%CE%B9%CE%BA%CF%8E%CE%BD_%CE%BF%CE%BD%CF%84%CE%BF%CF%84%CE%AE%CF%84%CF%89%CE%BD_%CF%84%CE%BF%CF%85_%CE%BD._5160%2F2024_%28%CE%91%CE%84_195%29)
- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Law Enforcement Directive, Directive (EU) 2016/680](https://eur-lex.europa.eu/eli/dir/2016/680/oj)
- [ePrivacy Directive 2002/58/EC](https://eur-lex.europa.eu/eli/dir/2002/58/oj)
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
