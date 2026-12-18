# 02 · Child privacy and AI

> **PIVA-RE 1.0 · v1.1.0 · Bilingual Edition (EN / ES) · December 2026** · License [CC BY-SA 4.0](../../LICENSE) · 🌐 English | [Español](../es/02-privacidad-menores-e-ia.md)

Controls that protect students' images, voices and personal data when AI and computer vision extensions are used.

This document is a thematic view of the [full protocol](00-full-protocol.md). It keeps the original clause numbering so that cross-references match in both views.

## 4.1 Phase 1 (excerpt): classification, third parties and consent

#### 4.1.1 Classification of AI extensions (local-processing-first principle)

- **Tier 1 — Preferred (local / ephemeral).** Extensions that process data in the local memory of the browser or desktop application. Reference examples: Video Sensing and Teachable Machine run locally. Exporting trained models to public cloud repositories is prohibited.
- **Tier 2 — Restricted (cloud / third-party APIs).** Extensions that send data to external services. Reference examples: Cognitive Services or AI Service in mBlock 5, and any cloud vision, voice or AI API. They are used only when the learning objective justifies it, with prior approval from `[ACADEMIC-LEADERSHIP]` and under a strict prohibition on capturing children's faces.

> **Note (informative).** An extension whose data flow has not been verified is treated as Tier 2 until its assessment is complete.

#### 4.1.2 Third-party governance and privacy roles (ISO/IEC 42001 Annex A.10 and ISO/IEC 27701:2025)

`[INSTITUTION]` acts as **PII Controller** toward students and families, while the platform manufacturer (for example, Makeblock) and cloud API providers act as **PII Processors** or third parties. Before enabling any Tier 2 extension, `[PRIVACY-LEAD]` reviews and documents its terms of service for minors, its Zero-Retention Policy commitments and the location of its servers.

#### 4.1.4 Verifiable informed parental consent (ISO/IEC 27701:2025)

Every minor MUST have written authorization signed by a parent or legal guardian that specifies the educational use of webcams and AI tools. If a parent or guardian does not authorize camera use for the student, `[INSTITUTION]` provides an **equivalent learning alternative** (training exclusively with physical objects or preloaded synthetic datasets).

## 4.3 Phase 3 (excerpt): computer vision activities

#### 4.3.1 Golden rule: no biometrics by default (Data Minimization, ISO/IEC 27701:2025)

Training exercises (for example, in Teachable Machine) and visual classification exercises are designed by default with inanimate objects: colored cards, printed traffic signs, cubes, geometric shapes, simulated recycling items or silhouettes. This avoids generating unnecessary biometric data.

#### 4.3.2 Safeguards for exceptional activities with gestures or faces (ISO/IEC 27701:2025 and ISO/IEC 24745:2022)

If an advanced activity involves recognizing hand gestures or facial expressions:

- The camera angle is aimed strictly at the individual work area (neutral background or wall), avoiding capturing other students in the background.
- Ephemeral in-memory (RAM) processing is required, with no local persistence and no cloud upload. If temporary representations are generated, they are not retained and are unlinked from the student's identity in line with ISO/IEC 24745:2022 (Biometric Template Protection).
- Taking screenshots or photos of training with visible faces for publication on social media is prohibited without a separate image consent.

---

<!-- nav -->
[← Previous: Scope and normative framework](01-scope-and-normative-framework.md) | [Index](../../README.md) | [Next: Lab technical security →](03-lab-technical-security.md)
