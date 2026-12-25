# Case 03 — Reported intrusions affecting Greek ministries
## Identity security, credential lifecycle and institutional resilience

### Executive summary
In late November and early December 2026, Greek authorities and media reported cyber activity affecting the Ministries of Foreign Affairs and Justice. Reuters reported that the National Cybersecurity Authority chief said a known Chinese group may have been responsible for an attack targeting the two ministries. Separately, CrowdStrike described an intrusion at an unnamed Greek government entity involving authentication material from a 2022 directory export and VPN information. Media reporting linked the CrowdStrike case to the Foreign Ministry incident, but CrowdStrike did not name the victim.

### Evidence and attribution
- **1 December 2026 — OFFICIALLY REPORTED / INDEPENDENTLY REPORTED:** Reuters reported the National Cybersecurity Authority chief's statement that a known Chinese group may have been responsible for cyber activity targeting the Foreign Affairs and Justice ministries. Reuters also reported that the scope and motives were not fully known.
- **CrowdStrike report — INDEPENDENTLY REPORTED:** CrowdStrike described an intrusion against an unnamed Greek government entity. It reported that an operator supplied an agent with a 2022 directory export containing authentication keys that were likely not rotated since export; the keys were used to forge an administrator token and access mailboxes. The report also described VPN configuration information and a VPN client key said by the operator to originate from a May 2024 email leak.
- **2 December 2026 — INDEPENDENTLY REPORTED:** Greek media described similarities between CrowdStrike's unnamed case and the Foreign Ministry incident. This is a reported linkage, not independent confirmation that both sources describe the same victim.
- **Justice Ministry:** Public reporting connected the ministry to the broader investigation, but the available public evidence does not establish that the specific CrowdStrike intrusion affected its systems.

### Identity and access governance themes
The public reporting raises general control questions about:
- lifecycle management of authentication material;
- rotation and revocation of long-lived credentials and keys;
- privileged access and token issuance;
- separation of administrative identities;
- secure storage and transmission of VPN configuration material;
- monitoring of unusual mailbox and identity-provider activity;
- incident containment, credential invalidation and recovery.

These are control domains for analysis, not findings that a particular ministry failed to implement them.

### NIS2 relevance
NIS2 risk-management measures include policies on risk analysis and information-system security, incident handling, business continuity, supply-chain security, access control and asset management, subject to applicability. Greek Law 5160/2024 transposes NIS2 in Greece. The responsible entity's legal identity, scope and classification must be established before assigning specific obligations.

### Preliminary GRC conclusion
If the reported credential material was valid and remained usable over an extended period, it would raise material questions about credential lifecycle governance, privileged access and exposure management. Public reporting does not provide the underlying forensic evidence, exact credential type, control records or complete scope required to conclude a specific control failure or regulatory infringement.

### Sources
See [bibliography](../../references/bibliography.md), particularly CrowdStrike, Reuters and contemporaneous Greek reporting.