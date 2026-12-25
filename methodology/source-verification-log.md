# Source verification log
## Verification status for the initial research release

**Review date:** 25 December 2026  
**Purpose:** record which important source records were opened and checked during the finalisation pass. This log is deliberately conservative. A working URL does not mean every proposition in the repository has been independently corroborated.

## Status definitions

- **OPENED AND CONTENT CHECKED:** the linked source was accessible and its relevant content was inspected.
- **OPENED, LIMITED CHECK:** the source was accessible but only selected content or metadata was checked.
- **SEARCH-RESULT CHECK:** the publisher, title or relevant extract was visible in a search result, but the full linked document was not inspected.
- **NOT VERIFIED IN THIS PASS:** no successful content check was completed.
- **CONFLICT REQUIRES FOLLOW-UP:** accessible sources provide materially different descriptions or accounts.

## High-priority sources checked

| Bibliography entry | Source | Status | What was checked |
|---|---|---|---|
| 1 | PACE Doc. 16470 | OPENED AND CONTENT CHECKED | Report identity and relevant section discussing Predator and democratic concerns. |
| 2 | PACE Resolution 2513 (2023) | OPENED, LIMITED CHECK | Official adopted-text page and document identity. |
| 3 | Reuters, 21 December 2026 | SEARCH-RESULT CHECK | Search result confirms the report's subject and that documents were presented by defence counsel. Full page could not be opened in this pass. |
| 5 | OCCRP / Inside Story, 22 December 2026 | OPENED AND CONTENT CHECKED | Reported contents of documents submitted by defence lawyers and attribution of claims to the defence. |
| 8 | To Vima, 23 December 2026 | SEARCH-RESULT CHECK | Reported request for a new prosecutorial appearance date and appeal adjournment. |
| 9 | National Cybersecurity Authority Java advisory | OPENED AND CONTENT CHECKED | Date, CVE identifier, Base64/JVM description, conditions and recommendations. |
| 10 | CERT-EU Advisory 2026-021 | OPENED AND CONTENT CHECKED | Date, CVE identifier, Base64 decoder description, affected product ranges and recommendations. |
| 16 | Ministry of Digital Governance press release, 10 December 2026 | NOT VERIFIED IN THIS PASS | Retained as an official source in the bibliography; full PDF content was not reopened in this pass. |
| 19 | National Cybersecurity Authority statement, 1 December 2026 | OPENED AND CONTENT CHECKED | Official statement acknowledging attempts against both ministries and reporting containment. |
| 20 | Reuters, 1 December 2026 | NOT VERIFIED IN THIS PASS | Retained as secondary reporting; full page was not reopened in this pass. |
| 21 | CrowdStrike, 29 October 2026 | OPENED, LIMITED CHECK | Original vendor report page and its identity as reporting about an unnamed Greek government entity. |
| 30 | Law 5160/2024, Government Gazette A' 195 | OPENED AND CONTENT CHECKED | Official Gazette PDF, law identity and text structure. Relevant provisions are cited in the regulatory analysis. |
| 38 | Law 5256/2025, Government Gazette A' 223 | SEARCH-RESULT CHECK | National Printing Office legislation search confirms Law 5256/2025, Gazette A' 223, dated 8 December 2025. The linked Gazette PDF could not be opened by the browser in this pass. Articles 30–31 were cross-checked against accessible legal-text reproductions. |

## CVE-2026-114938: unresolved source discrepancy

The finalisation review identified a wider discrepancy than the original NCA newsletter comparison alone:

- The National Cybersecurity Authority's dedicated 18 November advisory describes a Java Virtual Machine Base64-decoding memory-corruption issue.
- CERT-EU Advisory 2026-021 describes a Base64-decoder memory-corruption vulnerability and gives affected Java/OpenJDK product ranges.
- A vendor security advisory from dormakaba also describes the OpenJDK Base64-decoder issue under the same CVE identifier.
- The National Cybersecurity Authority's 18–20 November newsletter table describes an Oracle Java SE / GraalVM Compiler heap-based buffer overflow.
- The Cyber Security Agency of Singapore's 18 November advisory also describes the Java Compiler component and cites the same CVE identifier.

The last two descriptions are not simply a one-off newsletter typo. The available material does not allow this repository to determine whether the records reflect an upstream CVE data issue, distinct product-specific descriptions, a publication error or another explanation. The project therefore records the conflict without selecting a definitive technical interpretation. No source establishes that GSIS ran an affected deployment or that CVE-2026-114938 was exploited in the incident.

## Scope of this verification pass

This was a targeted check of high-impact legal, institutional and technical sources. It was **not** a complete re-opening and line-by-line validation of all 38 bibliography entries. Sources marked as not verified or search-result check must not be described as fully validated.

Before external publication:
1. Reopen every bibliography entry.
2. Confirm that the link resolves to the intended source.
3. Match each material claim to the exact supporting passage.
4. Record any correction, changed URL or source limitation.
5. Recheck procedural and incident status close to the date of publication.

## Publication control

The repository should remain private until the owner completes or approves the remaining source checks. This log records work performed; it does not certify the research as error-free, legally reviewed or professionally audited.
