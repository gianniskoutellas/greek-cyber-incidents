# GSIS incident — NIS2 / Law 5160/2024 applicability assessment

## 1. Purpose and caution
This is a preliminary applicability screen. The public material reviewed does not identify every affected legal entity, system owner, service or formal NIS2 designation. It therefore does not conclude that a particular NIS2 duty was breached.

## 2. Scope analysis
Law 5160/2024 transposes NIS2 in Greece. Article 3 sets the scope; Article 4 distinguishes essential and important entities. The legal entity responsible for the affected GSIS service and infrastructure must be identified before assigning an entity classification. Where the entity is a central-government body, Article 3(2)(στ)(στα) and Article 4(1)(δ) are particularly relevant, subject to statutory exclusions and any applicable exemption.

The fact that a government system was affected does not alone identify the responsible legal person or settle whether a particular activity or system falls within the law.

## 3. Relevant obligations and evidence tests

| Provision | Legal subject | Evidence question for this incident | Current public evidence |
|---|---|---|---|
| Article 14 | Governance by management bodies of essential/important entities | Were risk measures approved and implementation overseen? | Not publicly established. |
| Article 15 | Cybersecurity risk-management measures | Were appropriate and proportionate technical, operational and organisational measures in place? | Not publicly established. |
| Article 16 | Reporting of significant incidents | Did the incident meet statutory significance criteria and were reporting obligations triggered and fulfilled? | The Ministry reported continued investigation and external attempts. Actual CSIRT reporting records and the statutory threshold assessment are unavailable. |
| Article 24 or 25 | Supervision/enforcement based on entity type | Has the competent authority opened a supervisory process or made findings? | No relevant public finding identified in this research pass. |
| Article 26 | Administrative fines and sanctions | Has an infringement been established through the required procedure? | No NIS2 fine identified in the sources reviewed. |
| Article 27 | Personal-data breach coordination | Did a NIS2 duty breach also involve a GDPR personal-data breach requiring authority coordination? | No confirmed personal-data breach identified in the sources reviewed. |

## 4. Specific issue: reported Java hypothesis
Article 15 may be relevant to vulnerability handling and risk management if the responsible entity and service fall within scope. The legal question is not simply whether a vulnerability existed. It is whether the entity had an applicable duty, what risk was reasonably identifiable, what measures were proportionate, what was implemented and whether a failure can be evidenced.

The public sources do not identify the Java product/version, CVE, exploit route, vendor-fix availability or the system's actual patch state. No Article 15 breach can be concluded from the available material.

## 5. Incident reporting
Article 16 applies to significant incidents as defined by the law and sets reporting obligations for covered entities. Decision 37895 ΕΞ 2026 (Government Gazette B' 7601/16 December 2026) specifies national criteria and the reporting procedure. For covered entities, it includes an early-warning report without undue delay and within 24 hours of awareness, an incident-notification report within 72 hours, and a final report within one month after the incident notification. It also sets significance criteria including specified direct financial loss, exposure of trade secrets or classified information, serious health consequences, successful malicious unauthorised access capable of causing serious operational disruption, and defined service-availability impacts. Public-sector entities without annual turnover are assessed with regard to direct financial loss and effects on continuity and services to citizens [47]. Public reporting of a serious incident is not enough to determine whether the statutory threshold was met or whether the entity complied with the applicable reporting timeline. The Minister said on 8 December that services had not been taken offline and no data breach had been identified at that point. On 10 December the Ministry said no personal-data leak had been identified to date, while external attempts continued and analysis remained ongoing. Those statements are relevant but do not alone determine whether the incident met the NIS2 significance criteria. The entity's incident classification and CSIRT notification record are not public in the sources reviewed. The public evidence does not establish whether any threshold in Decision 37895 ΕΞ 2026 was met. The reported operational continuity and lack of an identified personal-data leak are relevant facts but do not alone resolve the significance assessment.

## 6. Sanctions
The statutory fine framework and due-process requirements are set out in the [central regulatory analysis](../../comparative-analysis/regulatory-framework.md). Article 26(8) may be relevant only if the responsible entity falls within Article 3(2)(στ) and is subject to the applicable Part A obligations. No infringement or fine is established or predicted here.

## 7. Provisional conclusion
Law 5160/2024 provides a relevant framework for reviewing the GSIS incident if the responsible entity and activity fall within scope. The available public record supports questions about vulnerability management, incident handling and reporting. It does not establish an unpatched Java4Shell deployment, a CVE-specific exploit, a control failure, a breach of Article 15 or 16, a personal-data breach or an enforcement outcome.

## Sources
See [bibliography](../../references/bibliography.md) and [Regulatory framework](../../comparative-analysis/regulatory-framework.md).
