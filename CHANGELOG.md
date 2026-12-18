# Registro de cambios

Todos los cambios relevantes de este estándar se documentan en este archivo.

El formato se basa en [Keep a Changelog 1.1.0](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico 2.0.0](https://semver.org/lang/es/), interpretado así para un estándar:

- **MAYOR**: cambios que alteran o eliminan requisitos (DEBE / NO DEBE) y obligan a las instituciones adoptantes a revisar su implementación.
- **MENOR**: requisitos o anexos nuevos compatibles con la versión anterior.
- **PARCHE**: correcciones de redacción, enlaces o referencias sin efecto en los requisitos.

## [Sin publicar]

## [1.0.0] - 2026-12-18

Edición Abierta Inicial (*Open Framework*).

### Añadido

- Protocolo completo PIVA-RE 1.0 (`docs/00-protocolo-completo.md`) y cinco vistas temáticas (`docs/01` a `docs/05`) con navegación entre documentos.
- Arquitectura normativa que separa normas certificables (ISO/IEC 42001:2023, 27701:2025, 27001:2022) y guías técnicas o metodológicas (ISO/IEC 27090:2026, 42005:2025, 23894:2023, 24745:2022, 27002:2022, 27035-1:2023).
- Matriz RACI, cuatro fases operativas, matriz de riesgos R-01 a R-06, respuesta a incidentes en cinco fases y cinco KPIs.
- Anexo A (informativo) con implementaciones de referencia para mBot/mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 y extensiones de cámara o IA.
- Plantillas: ficha AIIA, checklist de cierre de aula, matriz de KPIs trimestral (CSV) y acta de adopción institucional.
- PDF oficial de la edición (`release/PIVA-RE-1.0-Open-Standard.pdf`).
- `CITATION.cff`, `CONTRIBUTING.md`, `SECURITY.md` y licencia CC BY-SA 4.0.

### Cambiado

- Generalización del protocolo original, redactado para una institución concreta, a un marco aplicable a cualquier laboratorio escolar: datos de la institución sustituidos por marcadores de adaptación (`[INSTITUCIÓN]`, `[RED-LAB-AISLADA]`, `[SUBRED-AULA]`, `[CUENTA-ESTACION-AULA]`, `[RESPONSABLE-PRIVACIDAD]`, `[DIRECCIÓN-ACADÉMICA]`, `[DOMINIO-INSTITUCIONAL]`).

[Sin publicar]: https://github.com/juxxan3/piva-re-standard/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/juxxan3/piva-re-standard/releases/tag/v1.0.0
