🌐 [English](README.md) | **Español**

# PIVA-RE 1.0 — Estándar Abierto de Ciberseguridad, Privacidad y Gobernanza de IA para Laboratorios de Robótica Educativa

[![Versión](https://img.shields.io/badge/versi%C3%B3n-v1.1.0-1f6feb)](CHANGELOG.md)
[![Licencia: CC BY-SA 4.0](https://img.shields.io/badge/licencia-CC%20BY--SA%204.0-lightgrey)](LICENSE)
[![Alineado con ISO/IEC + NIST](https://img.shields.io/badge/alineado-ISO%2FIEC%20%2B%20NIST-0b7285)](docs/es/06-mapeo-marcos-eeuu.md)
[![Idiomas: EN | ES](https://img.shields.io/badge/idiomas-EN%20%7C%20ES-c92a2a)](README.md)

**PIVA-RE 1.0** (Protocolo de Privacidad, Ciberseguridad y Gobernanza de IA para Laboratorios de Robótica Educativa) es un estándar abierto y operativo para escuelas y colegios K-12 que enseñan robótica con inteligencia y visión artificial. Edición Bilingüe (EN / ES) · versión de documento 1.1.0 · diciembre de 2026.

**Descarga los PDF** (adjuntos al [release v1.1.0](https://github.com/juxxan3/piva-re-standard/releases/tag/v1.1.0)):
[PIVA-RE-1.0-Open-Standard-ES.pdf](https://github.com/juxxan3/piva-re-standard/releases/tag/v1.1.0) · [PIVA-RE-1.0-Open-Standard-EN.pdf](https://github.com/juxxan3/piva-re-standard/releases/tag/v1.1.0)

## Resumen ejecutivo

Los laboratorios escolares de robótica ya usan cámaras web, clasificadores visuales entrenados en vivo y robots conectados por Bluetooth o Wi-Fi. Eso crea tres riesgos que la mayoría de las escuelas no gestiona de forma explícita:

1. **Imágenes y datos biométricos de menores** que viajan a servicios en la nube o quedan guardados dentro de los archivos de proyecto.
2. **Modelos de IA sesgados o envenenados** que hacen que un robot se mueva de forma impredecible.
3. **Redes y cuentas de aula vulnerables**, con kits que pueden ser secuestrados y un camino desde el aula hacia la red administrativa.

PIVA-RE convierte las normas ISO/IEC de gestión de IA, privacidad y seguridad de la información en **controles concretos de aula**: qué extensiones se permiten, cómo se configura la red, qué hace el docente al cerrar cada sesión, cómo se responde a un incidente y qué indicadores demuestran que todo funciona. Es **agnóstico de hardware**: mBot con mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 y las extensiones de cámara o IA aparecen solo como implementaciones de referencia. Un mapeo informativo relaciona cada control con **NIST AI RMF 1.0, NIST CSF 2.0, COPPA y FERPA**.

## Capas de protección

```mermaid
flowchart TB
    subgraph L1["Capa 1 · Privacidad de menores e IA"]
        direction LR
        P1["Consentimiento parental verificable"]
        P2["No-biometría por defecto"]
        P3["Extensiones Nivel 1 local / Nivel 2 restringido"]
        P4["Gobernanza de proveedores"]
    end
    subgraph L2["Capa 2 · Seguridad física y de red de los kits"]
        direction LR
        S1["Red de laboratorio aislada y filtrado DNS"]
        S2["Cuentas genéricas por estación"]
        S3["Cubiertas físicas de cámara"]
        S4["USB o dongle 1 a 1 e inventario"]
        S5["Fail-Safe del robot"]
    end
    subgraph L3["Capa 3 · Cierre de aula e incidentes"]
        direction LR
        C1["Sanitización post-clase"]
        C2["Verificación de entregables"]
        C3["Respuesta a incidentes en 5 fases"]
    end
    subgraph L4["Capa 4 · Gobernanza AIIA y KPIs"]
        direction LR
        G1["Roles RACI y competencia"]
        G2["Ficha AIIA"]
        G3["Matriz de riesgos"]
        G4["KPIs y auditoría trimestral"]
    end
    E(["Estudiantes K-12 y sus datos"])
    L4 -->|"gobierna"| L1
    L1 -->|"se aplica en"| L2
    L2 -->|"se verifica en"| L3
    L3 -.->|"lecciones aprendidas: PHVA"| L4
    L1 ==>|"protege"| E
    L2 ==>|"protege"| E
    L3 ==>|"protege"| E
```

## Alineación normativa

| Norma | Tipo | Propósito dentro de PIVA-RE |
|---|---|---|
| ISO/IEC 42001:2023 | Requisitos · certificable | Gobernanza del módulo de IA: política, roles, supervisión humana, evaluación de impacto y trazabilidad de modelos. |
| ISO/IEC 27701:2025 | Requisitos · certificable | Privacidad de PII de menores: roles Responsable/Encargado, consentimiento, minimización y transferencias a la nube. |
| ISO/IEC 27001:2022 | Requisitos · certificable | Marco base de gestión de riesgos de seguridad, control de accesos, endurecimiento y mejora continua. |
| ISO/IEC 27090:2026 | Guía técnica | Amenazas propias de la IA: envenenamiento de datos, evasión adversarial y riesgos en APIs de terceros. |
| ISO/IEC 42005:2025 | Guía metodológica | Metodología de la ficha AIIA antes de cada cohorte. |
| ISO/IEC 23894:2023 | Guía metodológica | Identificación, análisis y tratamiento de riesgos de IA (matriz de riesgos). |
| ISO/IEC 24745:2022 | Guía / requisitos técnicos | Protección de información biométrica en prácticas excepcionales con rostros o gestos. |
| ISO/IEC 27002:2022 | Guía de controles | Controles 5.9, 5.16, 8.10, 8.15, 8.19, 8.22 y 8.23 aplicados al laboratorio. |
| ISO/IEC 27035-1:2023 | Guía metodológica | Ciclo de gestión de incidentes en cinco fases. |

Solo las tres primeras permiten certificar un sistema de gestión. PIVA-RE no está afiliado a ISO ni a IEC y no reproduce el texto de sus normas.

**Alineación con EE. UU. (informativa):** [mapeo a NIST AI RMF 1.0 · NIST CSF 2.0 · COPPA · FERPA](docs/es/06-mapeo-marcos-eeuu.md). *Mapeo informativo, no es asesoría legal.*

## Índice

**Documentación**

| Documento | Contenido |
|---|---|
| [00 · Protocolo completo](docs/es/00-protocolo-completo.md) | El estándar íntegro en un solo documento. |
| [01 · Alcance y marco normativo](docs/es/01-alcance-y-marco-normativo.md) | Objeto, alcance, diagnóstico, normas, marcadores y glosario. |
| [02 · Privacidad de menores e IA](docs/es/02-privacidad-menores-e-ia.md) | Clasificación de extensiones, proveedores, consentimiento y no-biometría. |
| [03 · Seguridad técnica del laboratorio](docs/es/03-seguridad-tecnica-laboratorio.md) | Red, cuentas, cámaras, kits, software, *Fail-Safe* e implementaciones de referencia. |
| [04 · Operación, cierre e incidentes](docs/es/04-operacion-cierre-e-incidentes.md) | Sanitización post-clase y respuesta a incidentes. |
| [05 · Gobernanza, AIIA y KPIs](docs/es/05-gobernanza-aiia-y-kpis.md) | RACI, evaluación de impacto, matriz de riesgos, KPIs y adopción. |
| [06 · Mapeo a marcos de EE. UU.](docs/es/06-mapeo-marcos-eeuu.md) | Relación con NIST AI RMF 1.0, NIST CSF 2.0, COPPA y FERPA. |

**Plantillas**

| Plantilla | Uso |
|---|---|
| [Ficha AIIA](templates/es/ficha-aiia-plantilla.md) | Evaluación de impacto de IA antes de cada cohorte (alineada a ISO/IEC 42005:2025). |
| [Checklist de cierre de aula](templates/es/checklist-cierre-aula.md) | Lista de verificación del docente al terminar cada sesión. |
| [Matriz de KPIs trimestral](templates/es/matriz-kpis-trimestral.csv) | Seguimiento Q1–Q4 de los cinco indicadores. |
| [Acta de adopción institucional](templates/es/acta-adopcion-institucional.md) | Aprobación y firmas de la institución adoptante. |

**Proyecto:** [CHANGELOG](CHANGELOG.md) · [Cómo contribuir](CONTRIBUTING.md#contribuir-en-espa%C3%B1ol) · [Política de seguridad](SECURITY.md#pol%C3%ADtica-de-seguridad-en-espa%C3%B1ol) · [Licencia](LICENSE) · [Cita](CITATION.cff) · [English](README.md)

## Cómo adoptar PIVA-RE 1.0 en tu colegio en 5 pasos

1. **Nombra los roles y adapta los marcadores.** Designa a `[DIRECCIÓN-ACADÉMICA]`, `[RESPONSABLE-PRIVACIDAD]`, instructores y un auditor interno independiente (sección 3). Reemplaza los marcadores en tu copia interna, nunca en un repositorio público.
2. **Evalúa antes de abrir inscripciones.** Clasifica cada extensión de IA en Nivel 1 o Nivel 2, revisa a los proveedores, completa la [ficha AIIA](templates/es/ficha-aiia-plantilla.md) y la matriz de riesgos (secciones 4.1 y 5). En EE. UU., usa el [mapeo](docs/es/06-mapeo-marcos-eeuu.md) para ubicar evidencias de COPPA y FERPA.
3. **Recoge el consentimiento parental** y prepara una alternativa pedagógica sin cámara para quien no lo otorgue (sección 4.1.4).
4. **Endurece el laboratorio y opera con método.** Red aislada, cuentas genéricas, cubiertas de cámara, inventario de kits y lista blanca de software (sección 4.2). Usa el [checklist de cierre](templates/es/checklist-cierre-aula.md) en cada sesión.
5. **Mide, firma y mejora.** Registra los [KPIs trimestrales](templates/es/matriz-kpis-trimestral.csv), firma el [acta de adopción](templates/es/acta-adopcion-institucional.md), revisa la ficha AIIA cada semestre y el protocolo cada año.

## Cómo citar este estándar

GitHub muestra el botón **Cite this repository** a partir de [`CITATION.cff`](CITATION.cff).

**APA (7.ª ed.)**

> Moreno Caceres, J. J. (2026). *PIVA-RE 1.0: Protocolo abierto de ciberseguridad, privacidad y gobernanza de IA para laboratorios de robótica educativa* (Versión 1.1.0) [Estándar abierto]. GitHub. https://github.com/juxxan3/piva-re-standard

**BibTeX**

```bibtex
@techreport{piva-re-2026-es,
  author      = {Moreno Caceres, Juan Jeremias},
  title       = {{PIVA-RE 1.0}: Protocolo Abierto de Ciberseguridad, Privacidad y Gobernanza de {IA} para Laboratorios de Rob{\'o}tica Educativa},
  type        = {Est{\'a}ndar abierto},
  number      = {Versi{\'o}n 1.1.0},
  year        = {2026},
  month       = dec,
  url         = {https://github.com/juxxan3/piva-re-standard},
  note        = {Edici{\'o}n Biling{\"u}e (EN / ES). Licencia CC BY-SA 4.0}
}
```

## Licencia

Este estándar se publica bajo la licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](LICENSE). Puedes copiarlo, adaptarlo y usarlo con fines comerciales, siempre que des crédito y compartas tus adaptaciones bajo la misma licencia. Para la atribución, usa la cita de arriba e indica si hiciste cambios.

Las marcas mencionadas (por ejemplo, mBot, mBlock, Bee-Bot, micro:bit, Arduino y ESP32) pertenecen a sus respectivos titulares y se citan solo como ejemplos de implementación.
