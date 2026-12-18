# Contributing to PIVA-RE

🌐 English | [Español](#contribuir-en-español)

Thank you for helping improve this standard. PIVA-RE is only useful if it works in real classrooms, so contributions from teachers, IT staff, privacy specialists and cybersecurity students are welcome.

## Before you write: zero personal data rule

> **Do not publish personal data of minors or internal configurations of your institution** in issues, pull requests, discussions or attachments.

This includes, without exception:

- names, photos, voices, screenshots or project files of students;
- real names of schools, staff or families;
- Wi-Fi or VLAN names, IP addresses, network ranges, internal domains, station accounts or passwords;
- real classroom or incident logs.

Always use the standard's placeholders (`[INSTITUTION]`, `[ISOLATED-LAB-NETWORK]`, `[CLASSROOM-SUBNET]`, `[CLASSROOM-STATION-ACCOUNT]`, `[PRIVACY-LEAD]`, `[ACADEMIC-LEADERSHIP]`, `[INSTITUTIONAL-DOMAIN]`, or their Spanish equivalents). A contribution containing real data will be closed and its removal requested.

To report a weakness in a control, do not open a public issue: follow the [security policy](SECURITY.md).

## What we accept

| Type | What to include |
|---|---|
| **Technical improvements** | The affected control or clause (for example, 4.2.4), the problem, the proposal and the standard or source that supports it. |
| **Country or legal adaptations** | A new annex mapping PIVA-RE requirements to the applicable data protection or child protection law, citing the official legal text and its date. It does not change the base text. Annex D (U.S.) is the model. |
| **Translations** | One folder per language (for example, `docs/fr/`) that keeps the clause numbering. |
| **Case studies** | Fully anonymized adoption experiences: type of institution, grade level, kits used, what worked and what did not. |
| **Reference platforms** | New rows for Annex A, with a link to the manufacturer's official documentation. |

## Process

1. Open an issue describing the proposal before working on large changes.
2. Fork the repository, create a descriptive branch (for example, `improve/4.2.4-ble`) and open a pull request.
3. If you change a requirement, update **both language editions** in the same pull request: the full protocol (`docs/en/00-full-protocol.md` and `docs/es/00-protocolo-completo.md`) and the thematic view that contains it, so the text matches everywhere. If you can only write one language, say so and a maintainer will help with the other.
4. Add an entry under `[Unreleased]` in [`CHANGELOG.md`](CHANGELOG.md).
5. Check that relative links work and that there is no personal data.

## Style

- Technical English (U.S.) or neutral technical Spanish, in UTF-8.
- Use MUST, SHOULD and MAY (DEBE, DEBERÍA and PUEDE) as defined in the protocol's preface.
- Cite standards with their exact number and year (for example, ISO/IEC 27002:2022, control 8.22) and do not copy text from ISO/IEC standards: summarize in your own words.
- Keep the framework hardware-agnostic: describe the function (camera, wireless link, project file) and use products only as examples.
- Both editions are equivalent; if they diverge, the Spanish text prevails.

## License of contributions

By submitting a contribution you agree that it is published under the project's license, [CC BY-SA 4.0](LICENSE).

---

## Contribuir en español

Gracias por ayudar a mejorar este estándar. Las reglas son las mismas que arriba; este es el resumen:

- **Regla de cero datos personales:** no publiques datos personales de menores ni configuraciones internas de tu institución (nombres, fotos, voces, archivos de proyecto, nombres reales de colegios, redes Wi-Fi o VLAN, direcciones IP, dominios internos, cuentas o contraseñas, bitácoras reales) en *issues*, *pull requests*, discusiones ni adjuntos. Usa siempre los marcadores del estándar (`[INSTITUCIÓN]`, `[RED-LAB-AISLADA]`, `[SUBRED-AULA]`, `[CUENTA-ESTACION-AULA]`, `[RESPONSABLE-PRIVACIDAD]`, `[DIRECCIÓN-ACADÉMICA]`, `[DOMINIO-INSTITUCIONAL]`).
- **Debilidades en un control:** no abras un *issue* público; sigue la [política de seguridad](SECURITY.md#política-de-seguridad-en-español).
- **Qué aceptamos:** mejoras técnicas, adaptaciones por país o legislación (con el Anexo D como modelo), traducciones, casos de estudio anonimizados y nuevas plataformas de referencia para el Anexo A.
- **Proceso:** abre un *issue* antes de cambios grandes, trabaja en una rama propia y, si cambias un requisito, actualiza **las dos ediciones** (inglés y español) en el mismo *pull request*. Si solo puedes escribir en un idioma, indícalo y te ayudamos con el otro. Añade una entrada en `[Unreleased]` del [CHANGELOG](CHANGELOG.md).
- **Estilo:** usa DEBE, DEBERÍA y PUEDE según el prefacio, cita las normas con número y año exactos y no copies texto de normas ISO/IEC. Ambas ediciones son equivalentes; si difieren, prevalece el texto en español.
- **Licencia:** al contribuir aceptas publicar tu aporte bajo [CC BY-SA 4.0](LICENSE).
