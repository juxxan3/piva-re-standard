# Changelog

All notable changes to this standard are documented in this file. 🌐 The Spanish summary of each release follows the English entry.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html), read as follows for a standard:

- **MAJOR**: changes that alter or remove requirements (MUST / MUST NOT) and require adopting institutions to review their implementation.
- **MINOR**: new requirements, annexes or language editions that are backward compatible.
- **PATCH**: fixes to wording, links or references with no effect on requirements.

## [Unreleased]

## [1.1.0] - 2026-12-18

Bilingual Edition (EN / ES). No requirement of version 1.0.0 was changed or removed.

### Added

- Full English edition: `README.md`, `docs/en/` (00 to 06) and `templates/en/`, using U.S. cybersecurity and GRC terminology (K-12 Educational Robotics, Data Minimization, Privacy by Design, Biometric Template Protection, Classroom Teardown, AI Impact Assessment, Incident Response, Zero-Retention Policy).
- Informative Annex D and documents `docs/en/06-us-framework-crosswalk.md` and `docs/es/06-mapeo-marcos-eeuu.md`: crosswalk of PIVA-RE controls to NIST AI RMF 1.0, NIST CSF 2.0, COPPA and FERPA, with an *Informative Crosswalk — Not Legal Advice* notice.
- English adaptation placeholders (`[INSTITUTION]`, `[ACADEMIC-LEADERSHIP]`, `[PRIVACY-LEAD]`, `[ISOLATED-LAB-NETWORK]`, `[CLASSROOM-SUBNET]`, `[CLASSROOM-STATION-ACCOUNT]`, `[INSTITUTIONAL-DOMAIN]`) with their Spanish equivalents.
- Two release PDFs: `PIVA-RE-1.0-Open-Standard-EN.pdf` and `PIVA-RE-1.0-Open-Standard-ES.pdf`, both including Annex D.
- Language selector on both READMEs and in every document header.

### Changed

- Spanish edition moved to `README.es.md`, `docs/es/` and `templates/es/`, with its full content kept. Its preface now states the document version, the languages and the U.S. alignment, and its independence notice also names NIST, the FTC and the U.S. Department of Education.
- `CITATION.cff` updated to version 1.1.0 with English title and keywords.
- `CONTRIBUTING.md` and `SECURITY.md` rewritten in English with a section in Spanish.
- `.gitignore` now ignores `release/*.pdf`: the PDFs are attached to the GitHub Release instead of being stored in Git history.

### Removed

- `release/PIVA-RE-1.0-Open-Standard.pdf` (single-language PDF of 1.0.0), replaced by the EN and ES PDFs.

**Resumen en español:** edición bilingüe EN / ES sin cambios en los requisitos de 1.0.0. Se añaden la edición completa en inglés, el Anexo D y el documento 06 de mapeo a NIST AI RMF 1.0, NIST CSF 2.0, COPPA y FERPA (informativo, no es asesoría legal), y los PDF en inglés y en español. La edición en español pasa a `README.es.md`, `docs/es/` y `templates/es/`.

## [1.0.0] - 2026-12-18

Initial Open Edition (*Open Framework*).

### Added

- Full PIVA-RE 1.0 protocol (`docs/00-protocolo-completo.md`) and five thematic views (`docs/01` to `docs/05`) with navigation between documents. In 1.1.0 these files moved to `docs/es/`.
- Normative architecture separating certifiable standards (ISO/IEC 42001:2023, 27701:2025, 27001:2022) from technical or methodological guidance (ISO/IEC 27090:2026, 42005:2025, 23894:2023, 24745:2022, 27002:2022, 27035-1:2023).
- RACI matrix, four operational phases, risk matrix R-01 to R-06, five-phase Incident Response and five KPIs.
- Informative Annex A with reference implementations for mBot/mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 and camera or AI extensions.
- Templates: AIIA assessment, classroom teardown checklist, quarterly KPI matrix (CSV) and institutional adoption charter.
- Edition PDF (`release/PIVA-RE-1.0-Open-Standard.pdf`).
- `CITATION.cff`, `CONTRIBUTING.md`, `SECURITY.md` and CC BY-SA 4.0 license.

### Changed

- Generalization of the original protocol, written for a specific institution, into a framework that any school lab can apply: institutional data replaced by adaptation placeholders (`[INSTITUCIÓN]`, `[RED-LAB-AISLADA]`, `[SUBRED-AULA]`, `[CUENTA-ESTACION-AULA]`, `[RESPONSABLE-PRIVACIDAD]`, `[DIRECCIÓN-ACADÉMICA]`, `[DOMINIO-INSTITUCIONAL]`).

**Resumen en español:** Edición Abierta Inicial. Protocolo completo y cinco vistas temáticas, arquitectura normativa ISO/IEC, RACI, fases operativas, matriz de riesgos, respuesta a incidentes, KPIs, Anexo A, plantillas, PDF y archivos del proyecto.

[Unreleased]: https://github.com/juxxan3/piva-re-standard/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/juxxan3/piva-re-standard/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/juxxan3/piva-re-standard/releases/tag/v1.0.0
