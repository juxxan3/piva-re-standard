🌐 **English** | [Español](README.es.md)

# PIVA-RE 1.0 — Privacy, Cybersecurity & AI Governance Protocol for Educational Robotics

[![Version](https://img.shields.io/badge/version-v1.1.0-1f6feb)](CHANGELOG.md)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey)](LICENSE)
[![Aligned with ISO/IEC + NIST](https://img.shields.io/badge/aligned-ISO%2FIEC%20%2B%20NIST-0b7285)](docs/en/06-us-framework-crosswalk.md)
[![Languages: EN | ES](https://img.shields.io/badge/lang-EN%20%7C%20ES-c92a2a)](README.es.md)

**PIVA-RE 1.0** (Privacy, Cybersecurity & AI Governance Protocol for Educational Robotics) is an open, operational standard for K-12 schools that teach robotics with artificial intelligence and computer vision. Bilingual Edition (EN / ES) · document version 1.1.0 · December 2026.

**Download the PDFs** (attached to the [v1.1.0 release](https://github.com/juxxan3/piva-re-standard/releases/tag/v1.1.0)):
[PIVA-RE-1.0-Open-Standard-EN.pdf](https://github.com/juxxan3/piva-re-standard/releases/tag/v1.1.0) · [PIVA-RE-1.0-Open-Standard-ES.pdf](https://github.com/juxxan3/piva-re-standard/releases/tag/v1.1.0)

## Executive summary

K-12 robotics labs already use webcams, classifiers trained live in class and robots connected over Bluetooth or Wi-Fi. That creates three risks that most schools do not manage explicitly:

1. **Images and biometric data of children** that travel to cloud services or stay stored inside project files.
2. **Biased or poisoned AI models** that make a robot move unpredictably.
3. **Weak classroom networks and accounts**, with kits that can be hijacked and a path from the classroom to the administrative network.

PIVA-RE turns ISO/IEC standards for AI management, privacy and information security into **concrete classroom controls**: which extensions are allowed, how the network is set up, what the teacher does at the end of every session (Classroom Teardown), how to run Incident Response and which indicators prove that it all works. It is **hardware-agnostic**: mBot with mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 and camera or AI extensions appear only as reference implementations. An informative crosswalk maps every control to **NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA**.

## Layers of protection

```mermaid
flowchart TB
    subgraph L1["Layer 1 · Child privacy and AI"]
        direction LR
        P1["Verifiable parental consent"]
        P2["No biometrics by default"]
        P3["Tier 1 local / Tier 2 restricted extensions"]
        P4["Vendor governance"]
    end
    subgraph L2["Layer 2 · Physical and network security of the kits"]
        direction LR
        S1["Isolated lab network and DNS filtering"]
        S2["Generic accounts per workstation"]
        S3["Physical webcam shutters"]
        S4["USB or 1:1 dongle and inventory"]
        S5["Robot Fail-Safe"]
    end
    subgraph L3["Layer 3 · Classroom Teardown and incidents"]
        direction LR
        C1["Post-session sanitization"]
        C2["Take-home file check"]
        C3["Five-phase Incident Response"]
    end
    subgraph L4["Layer 4 · AIIA governance and KPIs"]
        direction LR
        G1["RACI roles and competence"]
        G2["AI Impact Assessment"]
        G3["Risk matrix"]
        G4["KPIs and quarterly audit"]
    end
    E(["K-12 students and their data"])
    L4 -->|"governs"| L1
    L1 -->|"is applied in"| L2
    L2 -->|"is verified in"| L3
    L3 -.->|"lessons learned: PDCA"| L4
    L1 ==>|"protects"| E
    L2 ==>|"protects"| E
    L3 ==>|"protects"| E
```

## Normative alignment

| Standard | Type | Purpose within PIVA-RE |
|---|---|---|
| ISO/IEC 42001:2023 | Requirements · certifiable | Governance of the AI module: policy, roles, human oversight, impact assessment and model traceability. |
| ISO/IEC 27701:2025 | Requirements · certifiable | Privacy of children's PII: PII Controller and Processor roles, consent, Data Minimization and cloud transfers. |
| ISO/IEC 27001:2022 | Requirements · certifiable | Baseline for security risk management, access control, hardening and continual improvement. |
| ISO/IEC 27090:2026 | Technical guidance | AI-specific threats: data poisoning, adversarial evasion and third-party API risks. |
| ISO/IEC 42005:2025 | Methodological guidance | Method for the AI Impact Assessment (AIIA) before each cohort. |
| ISO/IEC 23894:2023 | Methodological guidance | Identification, analysis and treatment of AI risks (risk matrix). |
| ISO/IEC 24745:2022 | Guidance / technical requirements | Biometric Template Protection in exceptional activities with faces or gestures. |
| ISO/IEC 27002:2022 | Controls guidance | Controls 5.9, 5.16, 8.10, 8.15, 8.19, 8.22 and 8.23 applied to the lab. |
| ISO/IEC 27035-1:2023 | Methodological guidance | Five-phase incident management cycle. |

Only the first three allow certification of a management system. PIVA-RE is not affiliated with ISO or IEC and does not reproduce the text of their standards.

**U.S. alignment (informative):** [NIST AI RMF 1.0 · NIST CSF 2.0 · COPPA · FERPA crosswalk](docs/en/06-us-framework-crosswalk.md). *Informative Crosswalk — Not Legal Advice.*

## Index

**Documentation**

| Document | Contents |
|---|---|
| [00 · Full protocol](docs/en/00-full-protocol.md) | The complete standard in a single document. |
| [01 · Scope and normative framework](docs/en/01-scope-and-normative-framework.md) | Purpose, scope, assessment, standards, placeholders and glossary. |
| [02 · Child privacy and AI](docs/en/02-child-privacy-and-ai.md) | Extension tiers, vendors, consent and no biometrics by default. |
| [03 · Lab technical security](docs/en/03-lab-technical-security.md) | Network, accounts, cameras, kits, software, *Fail-Safe* and reference implementations. |
| [04 · Operations, Teardown and incidents](docs/en/04-operations-teardown-and-incidents.md) | Classroom Teardown and Incident Response. |
| [05 · Governance, AIIA and KPIs](docs/en/05-governance-aiia-and-kpis.md) | RACI, impact assessment, risk matrix, KPIs and adoption. |
| [06 · U.S. framework crosswalk](docs/en/06-us-framework-crosswalk.md) | Mapping to NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA. |

**Templates**

| Template | Use |
|---|---|
| [AIIA assessment](templates/en/aiia-assessment-template.md) | AI Impact Assessment before each cohort (aligned with ISO/IEC 42005:2025). |
| [Classroom Teardown checklist](templates/en/classroom-teardown-checklist.md) | Checklist for the teacher at the end of every session. |
| [Quarterly KPIs matrix](templates/en/quarterly-kpis-matrix.csv) | Q1–Q4 tracking of the five indicators. |
| [Institutional adoption charter](templates/en/institutional-adoption-charter.md) | Approval and signatures of the adopting institution. |

**Project:** [CHANGELOG](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md) · [License](LICENSE) · [Citation](CITATION.cff) · [Español](README.es.md)

## Adopt PIVA-RE 1.0 in your school in 5 steps

1. **Name the roles and adapt the placeholders.** Appoint `[ACADEMIC-LEADERSHIP]`, `[PRIVACY-LEAD]`, instructors and an independent internal auditor (section 3). Replace the placeholders in your internal copy, never in a public repository.
2. **Assess before enrollment opens.** Classify each AI extension as Tier 1 or Tier 2, review vendors, and complete the [AIIA assessment](templates/en/aiia-assessment-template.md) and the risk matrix (sections 4.1 and 5). In the U.S., use the [crosswalk](docs/en/06-us-framework-crosswalk.md) to locate COPPA and FERPA evidence.
3. **Collect parental consent** and prepare a camera-free learning alternative for families who do not give it (section 4.1.4).
4. **Harden the lab and operate with method.** Isolated network, generic accounts, webcam shutters, kit inventory and a software allowlist (section 4.2). Use the [Classroom Teardown checklist](templates/en/classroom-teardown-checklist.md) at every session.
5. **Measure, sign and improve.** Record the [quarterly KPIs](templates/en/quarterly-kpis-matrix.csv), sign the [adoption charter](templates/en/institutional-adoption-charter.md), review the AIIA every semester and the protocol every year.

## How to Cite

GitHub shows the **Cite this repository** button from [`CITATION.cff`](CITATION.cff).

**APA (7th ed.)**

> Moreno Caceres, J. J. (2026). *PIVA-RE 1.0: Privacy, cybersecurity & AI governance protocol for educational robotics* (Version 1.1.0) [Open standard]. GitHub. https://github.com/juxxan3/piva-re-standard

**BibTeX**

```bibtex
@techreport{piva-re-2026,
  author      = {Moreno Caceres, Juan Jeremias},
  title       = {{PIVA-RE 1.0}: Privacy, Cybersecurity \& {AI} Governance Protocol for Educational Robotics},
  type        = {Open standard},
  number      = {Version 1.1.0},
  year        = {2026},
  month       = dec,
  url         = {https://github.com/juxxan3/piva-re-standard},
  note        = {Bilingual Edition (EN / ES). License CC BY-SA 4.0}
}
```

## License

This standard is published under the [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE) license. You may copy, adapt and use it, including commercially, as long as you give credit and share your adaptations under the same license. For attribution, use the citation above and state whether you made changes.

Trademarks mentioned (for example, mBot, mBlock, Bee-Bot, micro:bit, Arduino and ESP32) belong to their respective owners and are cited only as implementation examples.
