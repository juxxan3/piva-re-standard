# PIVA-RE 1.0 — Full protocol

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/00-protocolo-completo.md)

**Privacy, Cybersecurity & AI Governance Protocol for Educational Robotics**

Open standard for artificial intelligence and computer vision in K-12 educational robotics labs. Document version 1.1.0, Bilingual Edition (EN / ES).

## Contents

- Preface
- 1. Purpose, scope and ecosystem assessment
- 2. International normative architecture (ISO/IEC baseline)
- 3. Governance, roles (RACI) and staff competence
- 4. Operational phases of the protocol
- 5. Risk assessment and treatment matrix
- 6. Security and privacy Incident Response
- 7. Key performance indicators (KPIs) and internal audit
- 8. Approval control and formal adoption
- Annex A (informative). Reference implementations by platform
- Annex B. Normative references
- Annex C. Glossary
- Annex D (informative). U.S. framework crosswalk

## Preface

### Document status

| Field | Specification |
|---|---|
| Identifier | PIVA-RE 1.0 · document version 1.1.0 |
| Title | PIVA-RE 1.0: Privacy, Cybersecurity & AI Governance Protocol for Educational Robotics |
| Edition | Bilingual Edition (EN / ES) of the Open Framework · December 2026 |
| Nature | Voluntary operational standard. Once an institution adopts and signs it, its requirements are mandatory for all staff within scope. |
| Technical scope | Artificial intelligence and computer vision activities in K-12 educational robotics labs, under a hardware-agnostic framework. |
| Reference framework | Requirements standards: ISO/IEC 42001:2023, ISO/IEC 27701:2025, ISO/IEC 27001:2022. Technical and methodological guidance: ISO/IEC 27090:2026, ISO/IEC 42005:2025, ISO/IEC 23894:2023, ISO/IEC 24745:2022, ISO/IEC 27002:2022, ISO/IEC 27035-1:2023. U.S. alignment (informative, Annex D): NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA. |
| Suggested code for the adopting institution | `[INSTITUTION]-PRO-IAV-001` |
| Validity | Document version 1.1.0. Mandatory annual review, and extraordinary review whenever relevant standards, platforms or vendors change. |
| Languages | English and Spanish. Both editions are equivalent; if they diverge, the Spanish text, the source language of the standard, prevails. |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |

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

## 4. Operational phases of the protocol

### 4.1 Phase 1: Governance, vendors and pre-course enablement

#### 4.1.1 Classification of AI extensions (local-processing-first principle)

- **Tier 1 — Preferred (local / ephemeral).** Extensions that process data in the local memory of the browser or desktop application. Reference examples: Video Sensing and Teachable Machine run locally. Exporting trained models to public cloud repositories is prohibited.
- **Tier 2 — Restricted (cloud / third-party APIs).** Extensions that send data to external services. Reference examples: Cognitive Services or AI Service in mBlock 5, and any cloud vision, voice or AI API. They are used only when the learning objective justifies it, with prior approval from `[ACADEMIC-LEADERSHIP]` and under a strict prohibition on capturing children's faces.

> **Note (informative).** An extension whose data flow has not been verified is treated as Tier 2 until its assessment is complete.

#### 4.1.2 Third-party governance and privacy roles (ISO/IEC 42001 Annex A.10 and ISO/IEC 27701:2025)

`[INSTITUTION]` acts as **PII Controller** toward students and families, while the platform manufacturer (for example, Makeblock) and cloud API providers act as **PII Processors** or third parties. Before enabling any Tier 2 extension, `[PRIVACY-LEAD]` reviews and documents its terms of service for minors, its Zero-Retention Policy commitments and the location of its servers.

#### 4.1.3 AI Impact Assessment (AIIA — ISO/IEC 42001 cl. 6.1.4 / ISO/IEC 42005:2025)

Before opening enrollment (regular courses, intensive courses or camps), `[PRIVACY-LEAD]` completes an AIIA assessment and submits it for approval by `[ACADEMIC-LEADERSHIP]`. It MUST document:

1. Context and learning purpose.
2. Affected stakeholders, recognizing children as a vulnerable group.
3. Extensions and camera data flows.
4. Reasonably foreseeable misuse.
5. Mitigation measures for rights and safety.

Ready-to-use template: [`aiia-assessment-template.md`](../../templates/en/aiia-assessment-template.md).

#### 4.1.4 Verifiable informed parental consent (ISO/IEC 27701:2025)

Every minor MUST have written authorization signed by a parent or legal guardian that specifies the educational use of webcams and AI tools. If a parent or guardian does not authorize camera use for the student, `[INSTITUTION]` provides an **equivalent learning alternative** (training exclusively with physical objects or preloaded synthetic datasets).

### 4.2 Phase 2: Hardening the lab and the kits

#### 4.2.1 Network segregation and web filtering (ISO/IEC 27002, controls 8.22 and 8.23)

Classroom workstations and kits operate on `[ISOLATED-LAB-NETWORK]`, a VLAN/SSID dedicated to the lab and addressed within `[CLASSROOM-SUBNET]`, fully isolated from the administrative, financial and CCTV networks of `[INSTITUTION]` (control 8.22). Segregation is complemented by DNS filtering that blocks non-educational sites and unauthorized destinations (control 8.23).

#### 4.2.2 Anonymized institutional identities and compensating control (ISO/IEC 27002, controls 5.16 and 8.15)

Students are prohibited from signing in to the programming environment (for example, mBlock 5) with personal email addresses or with their own Google or social media accounts. Each workstation uses a generic, rotating institutional account `[CLASSROOM-STATION-ACCOUNT]` under `[INSTITUTIONAL-DOMAIN]`, with least privilege.

As a **compensating traceability control** for shared accounts, the instructor records the station-to-student assignment for each time block in an internal local log. This makes it possible to reconstruct incidents without exposing children's identities to the cloud.

#### 4.2.3 Physical webcam protection

Every lab computer has a sliding physical cover (*privacy shutter*). The camera stays physically covered for the whole class, except during the exact computer vision activity window authorized by the instructor.

#### 4.2.4 Wireless security and kit inventory (ISO/IEC 27002, control 5.9)

- For programming and uploading code, a USB cable or a dedicated 2.4 GHz wireless dongle (paired 1:1) is preferred over open Bluetooth, reducing the risk of cross-pairing or robot hijacking (*Bluejacking*) between tables.
- Every controller board (for example, the mBot's mCore, micro:bit, Arduino or ESP32) is inventoried with a visible ID on the chassis linked to its workstation, to prevent device mix-ups and ensure maintenance traceability.

#### 4.2.5 Software integrity control (ISO/IEC 27002, control 8.19)

Only the verified official version of the programming environment is installed, from the manufacturer's official source (for example, mBlock 5 from Makeblock's official website). At operating system level, workstations use standard accounts without administrator rights, so that installing software or extensions outside the course's approved allowlist is blocked.

### 4.3 Phase 3: Secure classroom execution (computer vision activities)

#### 4.3.1 Golden rule: no biometrics by default (Data Minimization, ISO/IEC 27701:2025)

Training exercises (for example, in Teachable Machine) and visual classification exercises are designed by default with inanimate objects: colored cards, printed traffic signs, cubes, geometric shapes, simulated recycling items or silhouettes. This avoids generating unnecessary biometric data.

#### 4.3.2 Safeguards for exceptional activities with gestures or faces (ISO/IEC 27701:2025 and ISO/IEC 24745:2022)

If an advanced activity involves recognizing hand gestures or facial expressions:

- The camera angle is aimed strictly at the individual work area (neutral background or wall), avoiding capturing other students in the background.
- Ephemeral in-memory (RAM) processing is required, with no local persistence and no cloud upload. If temporary representations are generated, they are not retained and are unlinked from the student's identity in line with ISO/IEC 24745:2022 (Biometric Template Protection).
- Taking screenshots or photos of training with visible faces for publication on social media is prohibited without a separate image consent.

#### 4.3.3 AI threat mitigation (ISO/IEC 27090:2026)

**Validation against bias and poisoning.** The instructor teaches and verifies that test datasets are balanced (different lighting, angles and a Background/Neutral class) to show how a biased or manipulated model fails.

#### 4.3.4 Physical operational safety limits (*Fail-Safe* — physical risk treatment, ISO/IEC 42001 / 23894)

Every routine in which a visual inference controls the robot's motors MUST include in its program:

- a maximum power or speed limit;
- an emergency stop condition using the built-in push button or a distance sensor (reference: the mBot's ultrasonic sensor, stopping automatically when an obstacle is closer than 15 cm);
- testing on a bounded surface (floor track or table with a barrier).

#### 4.3.5 Continuous human oversight (*Human-in-the-Loop* — ISO/IEC 42001:2023)

No computer vision system operates autonomously without the instructor's direct visual supervision.

### 4.4 Phase 4: Classroom Teardown and post-session sanitization (ISO/IEC 27002, control 8.10)

Because project files (for example, `.mblock`) and the browser cache can retain image samples used during training, at the end of every session the instructor MUST carry out the following sanitization procedure (see [`classroom-teardown-checklist.md`](../../templates/en/classroom-teardown-checklist.md)):

#### 4.4.1 Physical camera closure

Slide the physical privacy cover closed on 100% of workstations.

#### 4.4.2 Purging temporary artifacts and projects

Delete local test projects from temporary folders and sign out, clearing the cache and local data of the browser or application (for example, mBlock 5 web or desktop), using an automated teardown script or a guest or frozen profile (disk-freeze software or a resettable standard account).

#### 4.4.3 Technical verification of take-home files

If a student wants to take their project file home, the instructor applies a verifiable check before exporting it: confirm that no image blocks or image models are embedded in the project package (or export only the logical block template, without the dataset), confirming zero images of classmates' faces.

#### 4.4.4 Hardware restoration

Power off the kits, disconnect batteries and USB cables, and confirm the factory firmware has been restored at the end of each course cycle.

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

## 6. Security and privacy Incident Response (ISO/IEC 27035-1:2023)

In line with ISO/IEC 27001:2022 and the five-phase cycle of ISO/IEC 27035-1:2023, any anomalous event (unauthorized capture of a child, accidental upload of personal images to the cloud, improper access to a programming environment account, or irregular network behavior) triggers the following flow:

### 6.1 Planning and preparation

Before each cohort, keep the emergency contacts (`[ACADEMIC-LEADERSHIP]`, `[PRIVACY-LEAD]` and parents or guardians), the station-to-student assignment log and the rapid purge scripts up to date.

### 6.2 Detection and immediate reporting

The instructor or any staff member immediately reports to `[PRIVACY-LEAD]` any suspected improper capture, anomalous export or network failure, without hiding or downplaying the event.

### 6.3 Assessment and decision (*triage*)

Within 15 minutes, `[PRIVACY-LEAD]` classifies the severity of the event (operational, network security or child privacy breach) and decides whether to formally declare an incident.

### 6.4 Response (containment, eradication, recovery and notification)

- **Containment (first 15 minutes):** cover the camera, disconnect the affected device from the network, close active sessions in the programming environment and isolate the project file involved.
- **Recording and preservation:** record in the incident log the date, time, workstation, generic account, assigned student (internal reference), active extension and what happened, without copying or distributing sensitive images.
- **Eradication and verified recovery:** carry out or request permanent local or cloud deletion, rotate the credentials of the affected account and verify the integrity of the device before returning it to the lab.
- **Transparent notification:** if the incident involves personal data or images of a child, `[ACADEMIC-LEADERSHIP]` notifies the parents or guardians within 24 to 72 hours at most (adopted as good practice inspired by international standards, in addition to the applicable national law), describing what happened and the containment measures.

### 6.5 Lessons learned and corrective action (clause 10 of ISO/IEC 42001:2023)

Update the AIIA assessment, adjust network permissions or the lesson plan, and validate that the change is effective before the next session.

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

## Annex A (informative). Reference implementations by platform

This annex shows how the controls apply to platforms commonly found in school labs. It adds no requirements and does not endorse any product. The capabilities listed are typical for each product family; the institution MUST verify them against the manufacturer's documentation for the model it uses.

| Reference platform | Typical connectivity and sensors | Main risks | Most relevant PIVA-RE controls |
|---|---|---|---|
| mBot (mCore board) with mBlock 5 | USB, Bluetooth, 2.4 GHz dongle; AI and vision extensions using the workstation camera (Teachable Machine, Video Sensing, Cognitive Services, AI Service) | Images of children in the cloud or in `.mblock` files; cross-pairing; erratic motion from false positives | 4.1.1, 4.1.2, 4.2.4, 4.3.1, 4.3.4, 4.4.3 |
| Bee-Bot | Button programming on the robot itself; no camera or wireless connection (Bluetooth variants, such as Blue-Bot, are treated as wireless kits) | Minimal data risk; device traceability and physical safety for young children | 4.2.4 (inventory), 4.3.4 (bounded area), 4.4.4 |
| micro:bit | USB; radio and Bluetooth Low Energy (BLE) | Radio messages between tables that share a channel or group; uncontrolled pairing | 4.2.4 (assign a different radio group per station and prefer USB), 4.2.5, 4.4.4 |
| Arduino (USB boards) | USB serial; optional external modules (Bluetooth, camera) | Unverified third-party libraries or firmware; wireless modules added without inventory | 4.2.4, 4.2.5 (official IDE and library allowlist), 4.4.4 |
| ESP32 (including camera variants) | Built-in Wi-Fi and Bluetooth/BLE; camera on some variants | Open access point or unauthenticated video streaming; network credentials hard-coded in sketches; over-the-air (OTA) updates without a password | 4.2.1 (only on `[ISOLATED-LAB-NETWORK]`), 4.2.2, 4.3.2, 4.4.2 (no network credentials left in exported projects) |
| Camera or AI extensions and sensors (generic) | Workstation webcam or camera with built-in AI; local or cloud processing | Biometric capture; transfer to third parties; persistence of samples | 4.1.1 (classify as Tier 1 / Tier 2), 4.1.3, 4.3.1–4.3.3, 4.4.2 |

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

## Annex D (informative). U.S. framework crosswalk: NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA

> **Informative Crosswalk — Not Legal Advice.** This annex is a technical alignment guide. It shows where PIVA-RE 1.0 controls support outcomes described in U.S. frameworks and laws. It is not legal advice, does not determine whether an institution or vendor complies with COPPA or FERPA, and is not an official certification, attestation or endorsement by NIST, the Federal Trade Commission (FTC) or the U.S. Department of Education. Each institution MUST confirm its obligations with qualified counsel, including state laws that may be stricter.

### D.1 How to read this crosswalk

- **NIST AI RMF 1.0** (NIST AI 100-1, January 2023) organizes AI risk management into four functions: GOVERN, MAP, MEASURE and MANAGE. The table cites the function and category (for example, GOVERN 6, third-party risks).
- **NIST CSF 2.0** (February 2024) organizes cybersecurity outcomes into six functions: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS) and Recover (RC). The table cites the category (for example, PR.AA, identity management, authentication and access control).
- **COPPA** (15 U.S.C. §§ 6501–6506; FTC rule at 16 CFR Part 312) applies to *operators* of online services directed to children under 13, or that knowingly collect their personal information. It does not apply to the school itself, but it governs the vendors whose extensions and cloud services the lab uses. The FTC's amended rule, published on April 22, 2025 (compliance date April 22, 2026), adds biometric identifiers to the definition of personal information; photos, videos and audio files that contain a child's image or voice were already covered. In the school context, FTC guidance allows a school to authorize collection on the parents' behalf only for the educational purpose and not for any commercial use.
- **FERPA** (20 U.S.C. § 1232g; 34 CFR Part 99) applies to educational agencies and institutions that receive funds from the U.S. Department of Education. It protects *education records*, meaning records directly related to a student and maintained by the institution or by a party acting for it. Disclosure needs written parental consent unless an exception applies, such as the *school official* exception for vendors under the institution's direct control.
- A dash (—) means the framework has no direct counterpart for that control.

### D.2 Crosswalk table

| PIVA-RE 1.0 control | NIST AI RMF 1.0 | NIST CSF 2.0 | COPPA (16 CFR Part 312) | FERPA (34 CFR Part 99) |
|---|---|---|---|---|
| §3 Governance, RACI and competence | GOVERN 1 (policies), GOVERN 2 (accountability, roles and training) | GV.RR (roles and responsibilities), GV.PO (policy), PR.AT (awareness and training) | — (operator obligation; supports the school's oversight of vendors) | Staff access limited to *school officials* with a legitimate educational interest (§ 99.31(a)(1)) |
| 4.1.1 Tier 1 / Tier 2 extension classification | MAP 4 (third-party components), GOVERN 6 (third-party policies) | ID.AM (asset management), GV.SC (supply chain risk management) | Tier 1 local processing keeps children's images away from the operator; Tier 2 services are COPPA operators when they collect personal information | Tier 2 vendors that receive student data MUST qualify under an exception, such as the school official exception |
| 4.1.2 Vendor governance, PII Controller and Processor roles, Zero-Retention Policy | GOVERN 6, MANAGE 3 (third-party risks managed) | GV.SC, GV.OC (organizational context, legal requirements) | Operator notice, data retention limited to what is reasonably necessary, and a written data retention policy (§ 312.10); school authorization limited to the educational purpose | School official exception: vendor under direct control, using data only for the authorized purpose (§ 99.31(a)(1)(i)(B), § 99.33(a)) |
| 4.1.3 AI Impact Assessment (AIIA) | MAP 1 (context), MAP 3 (benefits and costs), MAP 5 (impacts on individuals and groups) | ID.RA (risk assessment), GV.OC | Documents which COPPA-covered data each service would collect | Documents whether any education record is created or disclosed |
| 4.1.4 Verifiable parental consent and equivalent alternative | GOVERN 5 (engagement with affected parties), MAP 5 | GV.OC | Verifiable parental consent before collecting personal information (§ 312.5), or school authorization for the educational purpose only | Prior written consent for disclosures not covered by an exception (§ 99.30) |
| 4.2.1 Network segregation and DNS filtering | MANAGE 2 (risk treatment) | PR.IR (technology infrastructure resilience), PR.PS (platform security), DE.CM (continuous monitoring) | Supports reasonable security for children's data (§ 312.8) | Supports *reasonable methods* to protect education records (§ 99.31(a)(1)(ii)) |
| 4.2.2 Generic station accounts and local station-to-student log | MANAGE 2 | PR.AA (identity management, authentication and access control), DE.AE (adverse event analysis) | Generic accounts avoid sending a child's email address or other online contact information to the operator | Classroom account segregation keeps student identities out of vendor systems; the local log is an education record and MUST be access-restricted |
| 4.2.3 Physical webcam shutters | MANAGE 2 | PR.PS, PR.DS (data security) | Limits collection of photos and videos of children | Limits the creation of recordings that could become education records |
| 4.2.4 Wireless security and kit inventory | — | ID.AM, PR.PS | — | — |
| 4.2.5 Software integrity and allowlist | GOVERN 6 | PR.PS, GV.SC | — | — |
| 4.3.1 No biometrics by default (Data Minimization) | MEASURE 2 (privacy, safety and fairness evaluated), MANAGE 2 | PR.DS | Avoids collecting images, voice and biometric identifiers; stricter than COPPA, which permits collection with verifiable parental consent | Avoids creating education records that contain student images |
| 4.3.2 Exceptional gestures or faces (Biometric Template Protection) | MEASURE 2, MANAGE 2 | PR.DS | Biometric identifiers are personal information under the amended rule; processing stays ephemeral and local | If a recording is kept and is directly related to a student, it is an education record |
| 4.3.3 Bias and data poisoning validation | MEASURE 2 (fairness, security and resilience) | ID.RA | — | — |
| 4.3.4 Fail-Safe physical limits | MEASURE 2 (safety), MANAGE 1 (high-priority risks treated) | PR.PS | — | — |
| 4.3.5 Human-in-the-Loop oversight | MAP 3 (human oversight), MANAGE 2 | GV.RR | — | — |
| 4.4 Classroom Teardown and sanitization | MANAGE 2 | PR.DS | Deletion of children's personal information once it is no longer needed (§ 312.10) | Reduces the student data that the institution and its vendors maintain |
| §5 Risk matrix R-01 to R-06 | MAP 5, MEASURE 1 (methods), MANAGE 1 | ID.RA, GV.RM (risk management strategy) | — | — |
| §6 Incident Response (five phases) | MANAGE 4 (response, recovery and communication) | DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO | Written information security program for children's personal information (§ 312.8) | Record of disclosures (§ 99.32); breach notification follows state law and the institution's policy |
| §7 KPIs and internal audit | MEASURE 3 (risk tracking), MEASURE 4 (feedback), GOVERN 1 | GV.OV (oversight), ID.IM (improvement) | — | — |
| §8 Formal adoption and approval | GOVERN 1, GOVERN 2 | GV.PO, GV.RR | — | Annual notification of FERPA rights remains the institution's own duty (§ 99.7) |

### D.3 Notes on scope

1. **COPPA and the 13-year threshold.** COPPA protects children under 13. PIVA-RE applies its child privacy controls to every K-12 student, so for students aged 13 to 17 it goes beyond COPPA.
2. **COPPA does not ban images or biometrics.** It requires notice, verifiable parental consent (or school authorization for the educational purpose) and limits on retention and use. The PIVA-RE rule of no biometrics by default (4.3.1) is a design choice that is stricter than COPPA.
3. **FERPA applies to the institution.** FERPA binds institutions that receive U.S. Department of Education funds. Private schools without such funds may fall outside FERPA but still be subject to state law.
4. **State laws.** Many states have student privacy laws and biometric privacy laws (for example, the Illinois Biometric Information Privacy Act) that can be stricter than federal law. They are outside the scope of this crosswalk.
5. **Not a compliance determination.** Implementing a PIVA-RE control does not by itself make an institution or vendor compliant with COPPA or FERPA. Use this table to locate evidence and gaps, not as a legal conclusion.

### D.4 Informative references (United States)

| Reference | Issuer | Subject |
|---|---|---|
| NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), 2023 | National Institute of Standards and Technology | AI risk management |
| NIST CSWP 29, The NIST Cybersecurity Framework (CSF) 2.0, 2024 | National Institute of Standards and Technology | Cybersecurity risk management |
| Children's Online Privacy Protection Act, 15 U.S.C. §§ 6501–6506; Children's Online Privacy Protection Rule, 16 CFR Part 312 (amended rule published April 22, 2025) | Federal Trade Commission | Online privacy of children under 13 |
| Family Educational Rights and Privacy Act, 20 U.S.C. § 1232g; 34 CFR Part 99 | U.S. Department of Education | Privacy of student education records |

---

<!-- nav -->
[Index](../../README.md) | [Next: Scope and normative framework →](01-scope-and-normative-framework.md)
