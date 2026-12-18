# Security Policy

🌐 English | [Español](#política-de-seguridad-en-español)

PIVA-RE is a documentation standard, not software. Even so, a poorly written or outdated control can leave real students exposed, so we treat these findings as security issues.

## What to report

- **Flaws in recommended technical controls:** a control that does not mitigate the risk it claims to, can be bypassed, or introduces a new risk (for example, an insecure network or account configuration).
- **Outdated normative references:** a cited ISO/IEC standard or U.S. framework that has been revised, withdrawn or replaced, or an incorrect clause, control or category reference (including the crosswalk in Annex D).
- **Privacy findings:** a data flow in a reference platform or extension that contradicts what the standard assumes (for example, an extension classified as local that sends images to the cloud).
- **Data exposed in this repository:** any personal data or internal configuration published by mistake.

## How to report

1. Use GitHub private vulnerability reporting: **Security** tab → **Report a vulnerability**, at https://github.com/juxxan3/piva-re-standard/security/advisories/new
2. Describe the affected control (for example, 4.2.1), the risk scenario, the evidence or source and, if you have one, a proposed fix.
3. **Do not include personal data of minors or internal data of your institution.** Describe the scenario using the standard's placeholders.

For flaws in a vendor's product (for example, a kit's firmware), report them to the vendor first. You can report the impact on PIVA-RE controls here.

## What to expect

| Stage | Target time |
|---|---|
| Acknowledgment | 7 calendar days |
| Initial assessment and triage | 30 calendar days |
| Published fix (PATCH or MINOR version) | Depends on severity; the reporter is kept informed |

Confirmed findings are documented in [`CHANGELOG.md`](CHANGELOG.md) and, if the reporter wishes, credited.

## Supported versions

| Version | Supported |
|---|---|
| 1.1.x | Yes |
| 1.0.x | Yes, until the next MINOR release |

---

## Política de seguridad en español

PIVA-RE es un estándar documental, no un software, pero un control mal formulado o desactualizado puede dejar expuestos a estudiantes reales.

- **Qué reportar:** fallos en controles técnicos, normas o marcos citados que fueron revisados o retirados (incluido el mapeo del Anexo D), flujos de datos de plataformas que contradicen el estándar y datos personales publicados por error en este repositorio.
- **Cómo reportar:** usa el reporte privado de GitHub (pestaña **Security** → **Report a vulnerability**) en https://github.com/juxxan3/piva-re-standard/security/advisories/new, indicando el control afectado, el escenario, la evidencia y una propuesta si la tienes. **No incluyas datos personales de menores ni datos internos de tu institución**; usa los marcadores del estándar.
- **Plazos objetivo:** acuse de recibo en 7 días naturales y evaluación inicial en 30 días naturales; la corrección se publica según la severidad.
