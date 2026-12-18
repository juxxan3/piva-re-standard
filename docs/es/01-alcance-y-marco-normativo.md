# 01 · Alcance y marco normativo

> **PIVA-RE 1.0 · v1.1.0 · Edición Bilingüe (EN / ES) · Diciembre 2026** · Licencia [CC BY-SA 4.0](../../LICENSE) · 🌐 [English](../en/01-scope-and-normative-framework.md) | Español

Qué cubre PIVA-RE, cómo se adapta a cada institución y en qué normas ISO/IEC se apoya.

Este documento es una vista temática del [protocolo completo](00-protocolo-completo.md). Conserva la numeración de cláusulas original para que las referencias cruzadas coincidan en ambas vistas.

### Convenciones de redacción

Este estándar usa las siguientes formas verbales para distinguir el grado de exigencia:

| Forma | Significado |
|---|---|
| **DEBE / es obligatorio / queda prohibido** | Requisito. Su incumplimiento es una no conformidad. |
| **DEBERÍA / se recomienda** | Recomendación. Una desviación es aceptable si se justifica y documenta. |
| **PUEDE** | Opción permitida, sin obligación. |

Las secciones marcadas como *informativas* (por ejemplo, los Anexos A y D) ofrecen ejemplos y orientación; no agregan requisitos. Las referencias a plataformas comerciales (mBot, mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 y extensiones de cámara o IA) son **ejemplos de implementación de referencia**: los controles aplican por igual a cualquier kit o entorno equivalente.

### Marcadores de adaptación

Al adoptar el estándar, la institución reemplaza los siguientes marcadores en su copia interna. Los valores reales **no DEBEN** publicarse en repositorios, *issues* o foros públicos.

| Marcador | Significado |
|---|---|
| `[INSTITUCIÓN]` | Nombre legal de la institución educativa que adopta el estándar. |
| `[DIRECCIÓN-ACADÉMICA]` | Órgano o persona con autoridad para aprobar el protocolo, las extensiones de Nivel 2 y las fichas AIIA. |
| `[RESPONSABLE-PRIVACIDAD]` | Responsable técnico y de privacidad del laboratorio (evalúa proveedores, elabora la AIIA, investiga incidentes). |
| `[RED-LAB-AISLADA]` | Red (VLAN y/o SSID) exclusiva del laboratorio, aislada del resto de la institución. |
| `[SUBRED-AULA]` | Segmento de direccionamiento IP asignado a las estaciones y kits del aula. |
| `[CUENTA-ESTACION-AULA]` | Cuenta institucional genérica y rotativa asignada a cada estación de trabajo (no a un estudiante). |
| `[DOMINIO-INSTITUCIONAL]` | Dominio institucional bajo el que se crean las cuentas genéricas de estación. |

### Aviso de independencia

PIVA-RE es una iniciativa independiente. No está afiliada, patrocinada ni avalada por ISO, IEC, el NIST, la Comisión Federal de Comercio (FTC), el Departamento de Educación de EE. UU. ni por los fabricantes de las plataformas citadas. Las referencias a cláusulas y controles de normas ISO/IEC indican alineación y no reproducen su texto; para auditorías y certificaciones se DEBE consultar la edición oficial de cada norma. Adoptar PIVA-RE no equivale a obtener una certificación, y este documento no constituye asesoría legal: cada institución DEBE contrastarlo con la legislación de protección de datos y de menores aplicable en su jurisdicción. Las marcas mencionadas pertenecen a sus respectivos titulares.

## 1. Objeto, alcance y diagnóstico del ecosistema

### 1.1 Objeto

Este protocolo establece los controles técnicos, organizativos y éticos obligatorios para diseñar, operar y auditar las prácticas de inteligencia y visión artificial en laboratorios de robótica educativa de `[INSTITUCIÓN]`. Su propósito es garantizar que la enseñanza con kits de robótica programables y sus entornos de programación opere alineada a estándares internacionales auditables de ciberseguridad, gobernanza de IA y protección de datos de menores.

### 1.2 Alcance

El protocolo aplica a laboratorios escolares K-12 y a programas educativos asociados (cursos regulares, cursos intensivos y campamentos) que utilicen cualquiera de los siguientes elementos:

- Kits de robótica programables y sus placas controladoras (implementaciones de referencia: mBot, Bee-Bot, micro:bit, Arduino y ESP32).
- Entornos de programación por bloques o por texto, en modalidad web o de escritorio (referencia: mBlock 5).
- Extensiones o servicios de inteligencia y visión artificial que usan la cámara o el micrófono de la estación (referencia: Teachable Machine, Video Sensing, Cognitive Services y AI Service en mBlock 5).
- La red, las estaciones de trabajo y las cuentas de acceso del laboratorio.

El marco es **agnóstico de hardware**: cada control se formula sobre la función (cámara, enlace inalámbrico, archivo de proyecto, motor) y no sobre un producto. El Anexo A (informativo) muestra cómo se aplica a cada plataforma de referencia.

### 1.3 Diagnóstico del ecosistema

Al analizar la arquitectura típica de un curso de robótica con módulo de IA, la superficie de riesgo se concentra en tres vectores críticos:

- **Datos biométricos e imágenes de menores.** Las extensiones de IA y visión (por ejemplo, Teachable Machine, Cognitive Services, AI Service y Video Sensing en mBlock 5) utilizan la cámara web del estudiante. Sin controles, las capturas faciales o de voz pueden transmitirse a servidores externos de terceros o quedar incrustadas dentro de los archivos de proyecto (por ejemplo, `.mblock`).
- **Seguridad e integridad de modelos de IA.** El entrenamiento en vivo de clasificadores visuales expone el aula a envenenamiento accidental o intencional de *datasets* (*data poisoning*), sesgos de clasificación y comportamientos físicos erráticos del robot por falsos positivos de inferencia.
- **Seguridad del laboratorio e IoT educativo.** El uso de entornos de programación en modalidad web, las cuentas de acceso y la conectividad inalámbrica de los kits (Bluetooth o BLE, radio de 2.4 GHz, Wi-Fi) introducen riesgos de secuestro de dispositivos en aula, fuga de credenciales y movimiento lateral en la red local.

## 2. Arquitectura normativa internacional (base ISO/IEC)

### 2.1 Principios de la arquitectura

El protocolo adopta la Estructura Armonizada (HS, *Harmonized Structure*) de ISO bajo un ciclo de mejora continua PHVA (Planificar, Hacer, Verificar, Actuar). Se diferencia estrictamente entre las **normas de requisitos certificables**, de las cuales emanan las obligaciones del sistema de gestión, y las **guías técnicas o metodológicas**, empleadas como referencia de apoyo.

### 2.2 Normas de requisitos (certificables)

| Estándar ISO/IEC | Naturaleza | Dominio | Rol específico dentro de PIVA-RE |
|---|---|---|---|
| ISO/IEC 42001:2023 | Requisitos (certificable) | Sistema de Gestión de IA (AIMS) | Establece la gobernanza del módulo: política de uso responsable de IA, roles, competencia, supervisión humana (*Human-in-the-Loop*), evaluación de impacto obligatoria (cláusulas 6.1.4 y 8.4) y trazabilidad del ciclo de vida de los modelos. |
| ISO/IEC 27701:2025 | Requisitos (certificable) | Sistema de Gestión de Privacidad (PIMS) | Regula la protección de Información Personal Identificable (PII), roles de privacidad (Responsable frente a Encargado), consentimiento parental verificable, minimización, limitación de almacenamiento y transparencia en transferencias a la nube. |
| ISO/IEC 27001:2022 | Requisitos (certificable) | Seguridad de la Información (SGSI) | Proporciona el marco base de gestión de riesgos de seguridad de la información, control de accesos, endurecimiento de estaciones de trabajo, gestión de activos y mejora continua. |

### 2.3 Guías técnicas y metodológicas

| Estándar ISO/IEC | Naturaleza | Dominio | Rol específico dentro de PIVA-RE |
|---|---|---|---|
| ISO/IEC 27090:2026 | Guía técnica | Ciberseguridad de sistemas de IA | Orienta los controles frente a amenazas propias de la IA: envenenamiento de datos de entrenamiento, evasión visual adversarial y riesgos de seguridad en extensiones o APIs de terceros. |
| ISO/IEC 42005:2025 | Guía metodológica | Evaluación de Impacto de Sistemas de IA (AIIA) | Provee la metodología para documentar, antes de cada cohorte, curso intensivo o campamento, el impacto ético, de seguridad y sobre los derechos de los estudiantes (grupo vulnerable) al emplear visión artificial. |
| ISO/IEC 23894:2023 | Guía metodológica | Gestión de riesgos de IA | Define el proceso para identificar, analizar (probabilidad e impacto), calificar y tratar riesgos técnicos, pedagógicos y de seguridad operativa derivados de la inferencia automatizada. |
| ISO/IEC 24745:2022 | Guía / requisitos técnicos BTP | Protección de información biométrica | Aplica los principios de irreversibilidad, desvinculación (*unlinkability*), confidencialidad, integridad y renovabilidad o revocabilidad en caso de procesarse rasgos faciales o biométricos. |
| ISO/IEC 27002:2022 | Guía de controles | Controles de seguridad de la información | Aporta controles concretos de implementación: inventario de activos (5.9), gestión de identidades (5.16), eliminación de información (8.10), registros (8.15), instalación de software (8.19), segmentación de red (8.22) y filtrado web/DNS (8.23). |
| ISO/IEC 27035-1:2023 | Guía metodológica | Gestión de incidentes de seguridad | Estructura el ciclo de gestión de incidentes en cinco fases: preparación, detección y reporte, evaluación y decisión (*triage*), respuesta integral y lecciones aprendidas. |

### 2.4 Nota sobre certificación

Solo las normas de la sección 2.2 permiten la certificación de un sistema de gestión por un organismo acreditado. Las guías de la sección 2.3 no son certificables por sí mismas; se usan para definir y justificar los controles. La adopción de PIVA-RE facilita, pero no sustituye, una auditoría de certificación.

## Anexo B. Referencias normativas

| Referencia | Tipo | Tema |
|---|---|---|
| ISO/IEC 42001:2023 | Norma de requisitos (certificable) | Sistema de gestión de inteligencia artificial |
| ISO/IEC 27701:2025 | Norma de requisitos (certificable) | Sistema de gestión de información de privacidad |
| ISO/IEC 27001:2022 | Norma de requisitos (certificable) | Sistema de gestión de seguridad de la información |
| ISO/IEC 27090:2026 | Guía técnica | Ciberseguridad de sistemas de inteligencia artificial |
| ISO/IEC 42005:2025 | Guía metodológica | Evaluación de impacto de sistemas de IA |
| ISO/IEC 23894:2023 | Guía metodológica | Gestión de riesgos de inteligencia artificial |
| ISO/IEC 24745:2022 | Guía / requisitos técnicos | Protección de información biométrica |
| ISO/IEC 27002:2022 | Guía de controles | Controles de seguridad de la información |
| ISO/IEC 27035-1:2023 | Guía metodológica | Gestión de incidentes de seguridad de la información — Parte 1: principios y proceso |

## Anexo C. Glosario

| Término | Definición en este estándar |
|---|---|
| AIIA | Evaluación de Impacto de Sistemas de IA (*AI Impact Assessment*), documentada en la ficha AIIA. |
| Bluejacking | Emparejamiento o envío no autorizado por Bluetooth a un dispositivo ajeno; aquí, tomar el control del robot de otra mesa. |
| Encargado del tratamiento | Proveedor que trata PII por cuenta del Responsable (*PII Processor*). |
| Envenenamiento de datos | Introducción accidental o intencional de ejemplos erróneos en un *dataset* para degradar o manipular un modelo (*data poisoning*). |
| *Fail-Safe* | Diseño que lleva el robot a un estado seguro (detenido) ante un fallo o una inferencia dudosa. |
| *Human-in-the-Loop* | Supervisión humana directa y continua sobre un sistema de IA en operación. |
| PHVA | Ciclo Planificar–Hacer–Verificar–Actuar de mejora continua. |
| PII | Información Personal Identificable. Incluye imágenes y voz de estudiantes. |
| RACI | Matriz de roles: Responsable, Aprueba, Consultado, Informado. |
| Responsable del tratamiento | Entidad que decide los fines y medios del tratamiento de PII (*PII Controller*); aquí, la institución adoptante. |
| Sanitización | Eliminación verificada de imágenes, modelos, caché y proyectos temporales al cierre de cada sesión. |

---

<!-- nav -->
[← Anterior: Protocolo completo](00-protocolo-completo.md) | [Índice](../../README.es.md) | [Siguiente: Privacidad de menores e IA →](02-privacidad-menores-e-ia.md)
