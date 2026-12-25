# Ministry-related reporting — Identity and access governance analysis

## 1. Scope
This note considers the identity and access management implications of CrowdStrike's October 2026 report about an unnamed Greek government entity. It does not assume that the entity was the Ministry of Foreign Affairs or the Ministry of Justice. CrowdStrike's report is also kept separate from the National Cybersecurity Authority's statement about attempts against the two ministries.

## 2. The CrowdStrike account
CrowdStrike described an intrusion at an unnamed Greek government entity. According to the report, the operator supplied an agent with a 2022 directory export containing authentication keys. CrowdStrike assessed that the keys were likely not rotated after the export. The report says they were later used to forge an administrator token and access mailboxes.

CrowdStrike also described VPN configuration information recovered from sent mail and a VPN client key that the operator said originated from a May 2024 email leak.

These are findings as reported by the vendor. The original article does not identify the affected entity, and the repository has no independent access to the underlying logs or forensic material.

## 3. Control areas raised by the report

| Control area | Governance question | Evidence required |
|---|---|---|
| Credential lifecycle | Are authentication secrets tracked from creation through rotation, revocation and disposal? | Credential inventory, ownership, age and revocation evidence. |
| Export governance | Are directory exports and backups controlled, protected and securely disposed of? | Data-export policy, access logs, retention and deletion records. |
| Privileged access | Are privileged identities limited, separately governed and periodically reviewed? | Privileged-account inventory, role approvals and access reviews. |
| Token governance | Are token issuance and privileged authentication events monitored? | Identity-provider logs, signing-key governance and alert records. |
| VPN secret management | Are VPN keys and configuration materials stored and transmitted securely? | Secret-management policy, rotation records and access logs. |
| Exposure response | Are leaked or suspected credentials promptly invalidated and investigated? | Incident tickets, revocation evidence and exposure-response records. |
| Mailbox security | Are unusual access patterns and administrative mailbox access detected? | Audit logs, alert coverage and investigation records. |
| Monitoring and response | Are identity, endpoint and remote-access events correlated and investigated? | Logging architecture, detection coverage and incident-response records. |

## 4. Mapping to control frameworks
The issues can be mapped to established control frameworks as a way of organising further assessment:

- **NIST SP 800-53 Rev. 5:** AC (Access Control), IA (Identification and Authentication), AU (Audit and Accountability), CM (Configuration Management), IR (Incident Response), MP (Media Protection), and SC (System and Communications Protection).
- **ISO/IEC 27001:2022 Annex A:** organisational and technological controls relating to access control, identity management, authentication information, access rights, logging, monitoring, configuration management, information deletion and incident management.

This is a thematic mapping, not a formal statement of conformity. The relevant control set would depend on the system, risk and chosen baseline.

## 5. Greek public-sector implementation context

NCA Circular 20718/8 June 2026 sets priority cybersecurity measures for public-sector services within the scope of Law 5160/2024. It calls for MFA on all accounts within scope, with implementation deadlines of 90 days for administrative and supplier accounts and 180 days for other covered accounts. It also addresses registration, email infrastructure and interim technical safeguards. The circular's addressee list includes the Ministries of Foreign Affairs and Justice [44].

This provides relevant national implementation context for the IAM themes discussed above. Separately, NCA Circular 28427/30 July 2026 on vulnerability management was addressed to security officers of essential entities and included both the Ministries of Foreign Affairs and Justice in its distribution list. It calls for risk-based patch prioritisation, testing, vulnerability scans and documented compensating measures where remediation is delayed [45]. The circular's addressee lists do not prove that every ministry system or function was within scope, nor do they establish whether the measures were implemented. The circular itself states that the listed priority actions do not amount to full compliance with the law and the National Cybersecurity Requirements Framework.

## 6. Assessment
If the report accurately describes authentication material remaining usable after a long period and being used to obtain privileged access, it raises significant questions about credential lifecycle, privileged identity and secret-management governance.

That remains a conditional assessment. The public evidence is a vendor report about an unnamed victim. This repository cannot test the underlying logs, confirm the victim's identity or establish how the affected organisation's internal controls were designed or operated.

## 7. Evidence needed for a defensible finding
- Authoritative confirmation of the victim's identity and incident scope.
- Forensic evidence linking the reported authentication material to the access.
- Relevant access, token and mailbox audit records.
- Evidence of credential age, rotation, revocation and ownership.
- VPN key validity, provenance and revocation history.
- Control design documents and evidence of control operation.
- Incident-response and remediation records.

## 8. Sources
CrowdStrike's original report and the NCA's public-sector implementation circular are listed in the [bibliography](../../references/bibliography.md), entries 21, 44 and 45. Reporting about the ministry attempts is documented separately in the [case overview](README.md).
