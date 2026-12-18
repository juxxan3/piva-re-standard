# 01 · Scope and normative framework

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/01-alcance-y-marco-normativo.md)

What PIVA-RE covers, how each institution adapts it and which ISO/IEC standards it builds on.

This document is a thematic view of the [full protocol](00-full-protocol.md). It keeps the original clause numbering so that cross-references match in both views.

### Drafting conventions

This standard uses the following verbal forms to indicate the level of obligation:

| Form | Meaning |
|---|---|
| **MUST / is mandatory / is prohibited** | Requirement. Failing to meet it is a nonconformity. |
| **SHOULD / is recommended** | Recommendation. A deviation is acceptable if it is justified and documented. |
| **MAY** | Permitted option, with no obligation. |

Sections marked *informative* (for example, Annexes A and D) provide examples and guidance; they add no requirements. References to commercial platforms (mBot, mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 and camera or AI extensions) are **reference implementations**: the controls apply equally to any equivalent kit or environment.

### Adaptation placeholders

When adopting the standard, the institution replaces the following placeholders in its internal copy. Real values **MUST NOT** be published in public repositories, issues or forums. The Spanish edition uses the equivalent placeholder shown in the last column.

| Placeholder | Meaning | Spanish edition |
|---|---|---|
| `[INSTITUTION]` | Legal name of the educational institution adopting the standard. | `[INSTITUCIÓN]` |
| `[ACADEMIC-LEADERSHIP]` | Body or person with authority to approve the protocol, Tier 2 extensions and AIIA assessments. | `[DIRECCIÓN-ACADÉMICA]` |
| `[PRIVACY-LEAD]` | Technical and privacy lead for the lab (assesses vendors, prepares the AIIA, investigates incidents). | `[RESPONSABLE-PRIVACIDAD]` |
| `[ISOLATED-LAB-NETWORK]` | Network (VLAN and/or SSID) dedicated to the lab and isolated from the rest of the institution. | `[RED-LAB-AISLADA]` |
| `[CLASSROOM-SUBNET]` | IP address range assigned to the classroom workstations and kits. | `[SUBRED-AULA]` |
| `[CLASSROOM-STATION-ACCOUNT]` | Generic, rotating institutional account assigned to each workstation (not to a student). | `[CUENTA-ESTACION-AULA]` |
| `[INSTITUTIONAL-DOMAIN]` | Institutional domain under which the generic station accounts are created. | `[DOMINIO-INSTITUCIONAL]` |

### Independence notice

PIVA-RE is an independent initiative. It is not affiliated with, sponsored by or endorsed by ISO, IEC, NIST, the U.S. Federal Trade Commission, the U.S. Department of Education or the manufacturers of the platforms mentioned. References to ISO/IEC clauses and controls indicate alignment and do not reproduce their text; audits and certifications MUST rely on the official edition of each standard. Adopting PIVA-RE is not a certification, and this document is not legal advice: each institution MUST check it against the data protection and child protection laws that apply in its jurisdiction. Trademarks belong to their respective owners.

## 1. Purpose, scope and ecosystem assessment

### 1.1 Purpose

This protocol sets out the mandatory technical, organizational and ethical controls for designing, operating and auditing artificial intelligence and computer vision activities in the educational robotics labs of `[INSTITUTION]`. Its aim is to ensure that teaching with programmable robotics kits and their programming environments is aligned with auditable international standards for cybersecurity, AI governance and the protection of children's data.

### 1.2 Scope

The protocol applies to K-12 school labs and related educational programs (regular courses, intensive courses and camps) that use any of the following:

- Programmable robotics kits and their controller boards (reference implementations: mBot, Bee-Bot, micro:bit, Arduino and ESP32).
- Block-based or text-based programming environments, web or desktop (reference: mBlock 5).
- AI and computer vision extensions or services that use the workstation camera or microphone (reference: Teachable Machine, Video Sensing, Cognitive Services and AI Service in mBlock 5).
- The lab network, workstations and access accounts.

The framework is **hardware-agnostic**: each control is written for a function (camera, wireless link, project file, motor) rather than for a product. Annex A (informative) shows how it applies to each reference platform.

### 1.3 Ecosystem assessment

In the typical architecture of a robotics course with an AI module, the risk surface concentrates on three critical vectors:

- **Biometric data and images of children.** AI and vision extensions (for example, Teachable Machine, Cognitive Services, AI Service and Video Sensing in mBlock 5) use the student's webcam. Without controls, facial or voice captures can be sent to external third-party servers or remain embedded in project files (for example, `.mblock`).
- **Security and integrity of AI models.** Live training of visual classifiers exposes the classroom to accidental or deliberate dataset poisoning, classification bias and erratic physical robot behavior caused by false-positive inferences.
- **Lab security and educational IoT.** Web-based programming environments, access accounts and the kits' wireless connectivity (Bluetooth or BLE, 2.4 GHz radio, Wi-Fi) introduce risks of in-class device hijacking, credential leakage and lateral movement across the local network.

## 2. International normative architecture (ISO/IEC baseline)

### 2.1 Architecture principles

The protocol adopts the ISO Harmonized Structure (HS) under a Plan-Do-Check-Act (PDCA) continual improvement cycle. It strictly distinguishes between **certifiable requirements standards**, from which the management system obligations derive, and **technical or methodological guidance**, used as supporting reference.

### 2.2 Requirements standards (certifiable)

| ISO/IEC standard | Nature | Domain | Specific role within PIVA-RE |
|---|---|---|---|
| ISO/IEC 42001:2023 | Requirements (certifiable) | AI Management System (AIMS) | Sets the governance of the module: responsible AI use policy, roles, competence, human oversight (*Human-in-the-Loop*), mandatory impact assessment (clauses 6.1.4 and 8.4) and model lifecycle traceability. |
| ISO/IEC 27701:2025 | Requirements (certifiable) | Privacy Information Management System (PIMS) | Governs the protection of Personally Identifiable Information (PII), privacy roles (PII Controller vs. PII Processor), verifiable parental consent, data minimization, storage limitation and transparency in cloud transfers. |
| ISO/IEC 27001:2022 | Requirements (certifiable) | Information Security Management System (ISMS) | Provides the baseline framework for information security risk management, access control, workstation hardening, asset management and continual improvement. |

### 2.3 Technical and methodological guidance

| ISO/IEC standard | Nature | Domain | Specific role within PIVA-RE |
|---|---|---|---|
| ISO/IEC 27090:2026 | Technical guidance | Cybersecurity of AI systems | Guides controls against AI-specific threats: training data poisoning, adversarial visual evasion and security risks in third-party extensions or APIs. |
| ISO/IEC 42005:2025 | Methodological guidance | AI System Impact Assessment (AIIA) | Provides the methodology to document, before each cohort, intensive course or camp, the ethical, safety and rights impact on students (a vulnerable group) of using computer vision. |
| ISO/IEC 23894:2023 | Methodological guidance | AI risk management | Defines the process to identify, analyze (likelihood and impact), evaluate and treat technical, pedagogical and operational safety risks arising from automated inference. |
| ISO/IEC 24745:2022 | Guidance / technical requirements (BTP) | Biometric information protection | Applies the principles of irreversibility, unlinkability, confidentiality, integrity and renewability or revocability whenever facial or biometric features are processed. |
| ISO/IEC 27002:2022 | Controls guidance | Information security controls | Provides concrete implementation controls: asset inventory (5.9), identity management (5.16), information deletion (8.10), logging (8.15), software installation (8.19), network segregation (8.22) and web/DNS filtering (8.23). |
| ISO/IEC 27035-1:2023 | Methodological guidance | Information security incident management | Structures the incident management cycle in five phases: preparation, detection and reporting, assessment and decision (*triage*), response and lessons learned. |

### 2.4 Note on certification

Only the standards in section 2.2 allow certification of a management system by an accredited body. The guidance in section 2.3 is not certifiable on its own; it is used to define and justify controls. Adopting PIVA-RE supports, but does not replace, a certification audit.

## Annex B. Normative references

| Reference | Type | Subject |
|---|---|---|
| ISO/IEC 42001:2023 | Requirements standard (certifiable) | Artificial intelligence management system |
| ISO/IEC 27701:2025 | Requirements standard (certifiable) | Privacy information management system |
| ISO/IEC 27001:2022 | Requirements standard (certifiable) | Information security management system |
| ISO/IEC 27090:2026 | Technical guidance | Cybersecurity of artificial intelligence systems |
| ISO/IEC 42005:2025 | Methodological guidance | AI system impact assessment |
| ISO/IEC 23894:2023 | Methodological guidance | Artificial intelligence risk management |
| ISO/IEC 24745:2022 | Guidance / technical requirements | Biometric information protection |
| ISO/IEC 27002:2022 | Controls guidance | Information security controls |
| ISO/IEC 27035-1:2023 | Methodological guidance | Information security incident management — Part 1: Principles and process |

## Annex C. Glossary

| Term | Definition in this standard |
|---|---|
| AIIA | AI Impact Assessment, documented in the AIIA assessment template. |
| Bluejacking | Unauthorized Bluetooth pairing or messaging to someone else's device; here, taking control of the robot at another table. |
| Classroom Teardown | Verified end-of-session procedure that closes cameras, purges data and restores the kits (section 4.4). |
| Data poisoning | Accidental or deliberate insertion of wrong examples into a dataset to degrade or manipulate a model. |
| *Fail-Safe* | Design that brings the robot to a safe (stopped) state after a failure or a doubtful inference. |
| *Human-in-the-Loop* | Direct, continuous human supervision of an AI system in operation. |
| PDCA | Plan-Do-Check-Act continual improvement cycle. |
| PII | Personally Identifiable Information. Includes students' images and voices. |
| PII Controller | Entity that decides the purposes and means of PII processing; here, the adopting institution. |
| PII Processor | Vendor that processes PII on behalf of the PII Controller. |
| RACI | Role matrix: Responsible, Accountable (approves), Consulted, Informed. |
| Sanitization | Verified deletion of images, models, cache and temporary projects at the end of each session. |
| Zero-Retention Policy | Vendor commitment not to store the data it receives beyond what is needed to return the result. |

---

<!-- nav -->
[← Previous: Full protocol](00-full-protocol.md) | [Index](../../README.md) | [Next: Child privacy and AI →](02-child-privacy-and-ai.md)
