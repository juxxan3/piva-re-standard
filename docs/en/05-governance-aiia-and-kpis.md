# 05 · Governance, AIIA and KPIs

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/05-gobernanza-aiia-y-kpis.md)

Roles, impact assessment, risk matrix, indicators and formal adoption of the protocol.

This document is a thematic view of the [full protocol](00-full-protocol.md). It keeps the original clause numbering so that cross-references match in both views.

## 3. Governance, roles (RACI) and staff competence

In line with clauses 5.3, 7.2, 7.3 and 9.2 of ISO/IEC 42001:2023 and ISO/IEC 27001:2022, `[INSTITUTION]` assigns clear responsibilities, requires documented annual training for its instructors on child privacy and AI security, and guarantees the independence of internal audit.

| Critical protocol activity | `[ACADEMIC-LEADERSHIP]` | `[PRIVACY-LEAD]` | Lab instructor | Independent internal auditor |
|---|---|---|---|---|
| Approval of Tier 2 extensions and AI vendors | A (Approves) | R (Assesses) | C (Consulted) | I (Informed) |
| Preparing and updating the AIIA assessment | A (Approves) | R (Prepares) | C (Provides use case) | I (Verifies) |
| Verifying parental consent and alternatives | A (Oversees) | C (Advises) | R (Verifies) | I (Audits) |
| Secure classroom operation, account log and sanitization | I (Informed) | C (Supports) | R/A (Executes) | I (Samples) |
| Incident assessment and notification to parents or guardians | A (Notifies) | R (Investigates) | R (Contains) | I (Reviews) |
| Quarterly internal audit of compliance and KPIs | I (Receives) | C (Responds) | C (Responds) | R/A (Executes) |

**Legend:** R = Responsible for doing the work; A = Approves and is accountable; C = Consulted; I = Informed.

**Competence.** Every lab instructor MUST receive documented annual training on child privacy and AI security before leading computer vision activities.

**Independence.** The internal auditor MUST NOT audit activities that they perform or approve.

> **Note (informative).** In small institutions, the independent internal auditor role may be filled by an external assessor or by staff from another adopting institution, as long as the independence described above is preserved.

## 4.1 Phase 1 (excerpt): impact assessment

#### 4.1.3 AI Impact Assessment (AIIA — ISO/IEC 42001 cl. 6.1.4 / ISO/IEC 42005:2025)

Before opening enrollment (regular courses, intensive courses or camps), `[PRIVACY-LEAD]` completes an AIIA assessment and submits it for approval by `[ACADEMIC-LEADERSHIP]`. It MUST document:

1. Context and learning purpose.
2. Affected stakeholders, recognizing children as a vulnerable group.
3. Extensions and camera data flows.
4. Reasonably foreseeable misuse.
5. Mitigation measures for rights and safety.

Ready-to-use template: [`aiia-assessment-template.md`](../../templates/en/aiia-assessment-template.md).

## 5. Risk assessment and treatment matrix (ISO/IEC 23894:2023)

Risks are rated on a **Likelihood (1–3) × Impact (1–3)** scale: Low (1–2), Medium (3–4) and High (6–9). Every High inherent risk MUST be reduced to an acceptable Low or Medium residual level before the module starts.

| ID | Vector and scenario | ISO/IEC standard | Inherent risk | Mandatory control | Residual risk | Owner and auditable evidence |
|---|---|---|---|---|---|---|
| R-01 | **Biometric exposure in the cloud:** a student uses a Tier 2 extension (for example, Cognitive Services) in front of their face and the image travels to external APIs without consent. | 27701:2025 / 24745:2022 | High (9) | No-biometrics-by-default rule (physical objects), verifiable parental consent, vendor review and Tier 1 local processing first. | Low (2) | `[PRIVACY-LEAD]`: consent register and extension allowlist. |
| R-02 | **Hidden image persistence:** a project file (for example, `.mblock`) saved to disk or to the cloud contains photographs of children. | 27701:2025 / 27002 (8.10) | High (6) | Technical inspection before export (no dataset) and automated purge of profiles and cache at the end of every class. | Low (2) | Instructor: daily workstation sanitization log. |
| R-03 | **Model poisoning and bias:** a student adds wrong or unbalanced images (for example, in Teachable Machine) and causes unpredictable inferences. | 27090:2026 / 23894:2023 | Medium (4) | Supervised dataset curation, tests with a Background/Neutral class and a minimum accuracy check before connecting motors. | Low (2) | Instructor: in-class model validation rubric. |
| R-04 | **Wireless hijacking (*Bluejacking*):** a student or an outsider pairs over Bluetooth with another student's robot and alters its movements. | 27002:2022 (5.9) | Medium (4) | USB or dedicated 2.4 GHz dongle first, physical inventory by station, and Bluetooth disabled except in controlled activities. | Low (1) | `[PRIVACY-LEAD]`: hardware inventory and classroom configuration. |
| R-05 | **Erratic physical motion from a false positive:** a lighting change or a visual evasion causes a false detection and the robot speeds off the table. | 42001:2023 / 23894:2023 (physical safety) and 27090:2026 | High (6) | Speed cap in code, mandatory stop by distance sensor (< 15 cm) or push button, and a bounded test area. | Low (2) | Instructor: mandatory *Fail-Safe* base block template. |
| R-06 | **Compromise of accounts or the school network:** personal email accounts used on shared computers, or a pivot from the classroom wireless network to the administrative network. | 27001:2022 / 27002 (5.16, 8.15, 8.19, 8.22, 8.23) | High (9) | Generic accounts with a local station-to-student log, `[ISOLATED-LAB-NETWORK]`, DNS filtering and operating system accounts without administrator rights. | Low (2) | `[PRIVACY-LEAD]`: network diagram (VLAN/DNS), account policy and classroom log. |

## 7. Key performance indicators (KPIs) and internal audit

To demonstrate the protocol's operational effectiveness to parents, partner institutions and external auditors or independent assessors, the independent internal auditor evaluates five measurable indicators every quarter:

| KPI | Metric | Mandatory target | Frequency |
|---|---|---|---|
| Consent coverage | % of minor students with verified parental authorization before the AI module | 100% | Per cohort |
| Sanitization compliance | % of sessions with verified camera closure, station log and deletion of cache and projects | 100% | Daily / weekly |
| Use of non-biometric activities | % of computer vision exercises carried out with physical objects or synthetic datasets | ≥ 90% | Per module |
| Children's data leakage incidents | Number of unauthorized exposures of images or PII | 0 | Continuous |
| AIIA and controls update | Formal review against version changes in the programming environment, vendors or ISO/IEC standards | 1 review per semester | Semiannual |

Quarterly tracking is recorded in [`quarterly-kpis-matrix.csv`](../../templates/en/quarterly-kpis-matrix.csv). Any KPI below target triggers a corrective action under section 6.5.

## 8. Approval control and formal adoption

This protocol takes effect when signed and approved by `[ACADEMIC-LEADERSHIP]` of `[INSTITUTION]`, and is mandatory for all teaching, technical and administrative staff involved in the artificial intelligence and computer vision module.

| Role / Responsible party | Full name | Signature | Date |
|---|---|---|---|
| **Prepared by:** `[PRIVACY-LEAD]` (technical / privacy lead) | | | |
| **Reviewed by:** Independent internal auditor | | | |
| **Approved by:** `[ACADEMIC-LEADERSHIP]` — `[INSTITUTION]` | | | |

Ready-to-use charter: [`institutional-adoption-charter.md`](../../templates/en/institutional-adoption-charter.md).

---

<!-- nav -->
[← Previous: Operations, Teardown and incidents](04-operations-teardown-and-incidents.md) | [Index](../../README.md) | [Next: U.S. framework crosswalk →](06-us-framework-crosswalk.md)
