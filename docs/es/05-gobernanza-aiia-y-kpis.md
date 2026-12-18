# 05 · Gobernanza, AIIA y KPIs

> **PIVA-RE 1.0 · v1.1.0 · Edición Bilingüe (EN / ES) · Diciembre 2026** · Licencia [CC BY-SA 4.0](../../LICENSE) · 🌐 [English](../en/05-governance-aiia-and-kpis.md) | Español

Roles, evaluación de impacto, matriz de riesgos, indicadores y adopción formal del protocolo.

Este documento es una vista temática del [protocolo completo](00-protocolo-completo.md). Conserva la numeración de cláusulas original para que las referencias cruzadas coincidan en ambas vistas.

## 3. Gobernanza, roles (RACI) y competencia del personal

En cumplimiento de las cláusulas 5.3, 7.2, 7.3 y 9.2 de ISO/IEC 42001:2023 e ISO/IEC 27001:2022, `[INSTITUCIÓN]` asigna responsabilidades claras, exige capacitación anual documentada a sus instructores en privacidad de menores y seguridad de IA, y garantiza la independencia de la auditoría interna.

| Actividad crítica del protocolo | `[DIRECCIÓN-ACADÉMICA]` | `[RESPONSABLE-PRIVACIDAD]` | Instructor de laboratorio | Auditor interno independiente |
|---|---|---|---|---|
| Aprobación de extensiones de Nivel 2 y proveedores de IA | A (Aprueba) | R (Evalúa) | C (Consultado) | I (Informado) |
| Elaboración y actualización de la ficha AIIA | A (Aprueba) | R (Elabora) | C (Aporta caso) | I (Verifica) |
| Verificación de consentimiento parental y alternativas | A (Supervisa) | C (Asesora) | R (Verifica) | I (Audita) |
| Operación segura en aula, bitácora de cuentas y sanitización | I (Informado) | C (Soporta) | R/A (Ejecuta) | I (Muestrea) |
| Evaluación de incidentes y notificación a padres o tutores | A (Notifica) | R (Investiga) | R (Contiene) | I (Revisa) |
| Auditoría interna trimestral de cumplimiento y KPIs | I (Recibe) | C (Atiende) | C (Atiende) | R/A (Ejecuta) |

**Leyenda:** R = Responsable de ejecutar; A = Aprueba y rinde cuentas; C = Consultado; I = Informado.

**Competencia.** Todo instructor de laboratorio DEBE recibir capacitación anual documentada en privacidad de menores y seguridad de IA antes de impartir prácticas de visión artificial.

**Independencia.** El auditor interno no DEBE auditar actividades que él mismo ejecuta o aprueba.

> **Nota (informativa).** En instituciones pequeñas, el rol de auditor interno independiente puede cubrirlo un evaluador externo o personal de otra institución adoptante, siempre que se mantenga la independencia descrita.

## 4.1 Fase 1 (extracto): evaluación de impacto

#### 4.1.3 Evaluación de Impacto de IA (AIIA — ISO/IEC 42001 cl. 6.1.4 / ISO/IEC 42005:2025)

Antes de abrir inscripciones (cursos regulares, cursos intensivos o campamentos), `[RESPONSABLE-PRIVACIDAD]` completa y somete a aprobación de `[DIRECCIÓN-ACADÉMICA]` una ficha AIIA que documente obligatoriamente:

1. Contexto y propósito pedagógico.
2. Partes interesadas afectadas, reconociendo a los menores como grupo vulnerable.
3. Extensiones y flujos de datos de cámara.
4. Usos indebidos previsibles.
5. Medidas de mitigación sobre derechos y seguridad.

Plantilla lista para usar: [`ficha-aiia-plantilla.md`](../../templates/es/ficha-aiia-plantilla.md).

## 5. Matriz de evaluación y tratamiento de riesgos (ISO/IEC 23894:2023)

Los riesgos se califican mediante una escala de **Probabilidad (1–3) × Impacto (1–3)**: Bajo (1–2), Medio (3–4) y Alto (6–9). Todo riesgo inherente Alto DEBE reducirse a un nivel residual Bajo o Medio aceptable antes de iniciar el módulo.

| ID | Vector y escenario | Norma ISO/IEC | Riesgo inh. | Control obligatorio | Riesgo res. | Dueño y evidencia auditable |
|---|---|---|---|---|---|---|
| R-01 | **Exposición biométrica en la nube:** un estudiante usa una extensión de Nivel 2 (por ejemplo, Cognitive Services) frente a su rostro y la imagen viaja a APIs externas sin consentimiento. | 27701:2025 / 24745:2022 | Alto (9) | Regla de no-biometría por defecto (objetos físicos), consentimiento parental verificable, revisión de proveedores y prioridad de Nivel 1 local. | Bajo (2) | `[RESPONSABLE-PRIVACIDAD]`: registro de consentimientos y lista blanca de extensiones. |
| R-02 | **Persistencia oculta de imágenes:** un archivo de proyecto (por ejemplo, `.mblock`) guardado en disco o en la nube contiene capturas fotográficas de niños. | 27701:2025 / 27002 (8.10) | Alto (6) | Inspección técnica previa a la exportación (sin *dataset*) y purga automatizada de perfiles y caché al final de cada clase. | Bajo (2) | Instructor: bitácora diaria de sanitización de estaciones. |
| R-03 | **Envenenamiento y sesgo de modelo:** un estudiante introduce imágenes erróneas o desbalanceadas (por ejemplo, en Teachable Machine) y causa inferencias impredecibles. | 27090:2026 / 23894:2023 | Medio (4) | Curación supervisada del *dataset*, pruebas con clase Fondo/Neutro y evaluación de precisión mínima antes de conectar motores. | Bajo (2) | Instructor: rúbrica de validación del modelo en clase. |
| R-04 | **Secuestro inalámbrico (*Bluejacking*):** un estudiante o un externo se empareja por Bluetooth con el robot de otro compañero y altera sus movimientos. | 27002:2022 (5.9) | Medio (4) | Uso prioritario de USB o *dongle* de 2.4 GHz dedicado, inventario físico por estación y Bluetooth deshabilitado salvo práctica controlada. | Bajo (1) | `[RESPONSABLE-PRIVACIDAD]`: inventario de hardware y configuración de aula. |
| R-05 | **Movimiento físico errático por falso positivo:** un cambio de luz o una evasión visual provoca una falsa detección y el robot acelera fuera de la mesa. | 42001:2023 / 23894:2023 (seguridad física) y 27090:2026 | Alto (6) | Tope de velocidad en el código, parada obligatoria por sensor de distancia (< 15 cm) o botón pulsador y zona de pruebas acotada. | Bajo (2) | Instructor: plantilla base de bloques *Fail-Safe* obligatoria. |
| R-06 | **Compromiso de cuentas o de la red del centro:** uso de correos personales en computadoras compartidas o salto desde la red inalámbrica del aula a la red administrativa. | 27001:2022 / 27002 (5.16, 8.15, 8.19, 8.22, 8.23) | Alto (9) | Cuentas genéricas con bitácora local estación–estudiante, `[RED-LAB-AISLADA]`, filtrado DNS y cuentas de sistema operativo sin permisos de administrador. | Bajo (2) | `[RESPONSABLE-PRIVACIDAD]`: diagrama de red (VLAN/DNS), política de cuentas y bitácora de aula. |

## 7. Indicadores de desempeño (KPIs) y auditoría interna

Para demostrar la eficacia operativa del protocolo ante padres de familia, instituciones aliadas y auditores externos o evaluadores independientes, el auditor interno independiente evalúa trimestralmente cinco indicadores medibles:

| KPI | Métrica | Meta obligatoria | Frecuencia |
|---|---|---|---|
| Cobertura de consentimiento | % de estudiantes menores con autorización parental verificada previa al módulo de IA | 100 % | Por cohorte |
| Cumplimiento de sanitización | % de sesiones con cierre de cámara, bitácora de estación y borrado de caché y proyectos verificado | 100 % | Diaria / semanal |
| Uso de prácticas no biométricas | % de ejercicios de visión artificial ejecutados con objetos físicos o *datasets* sintéticos | ≥ 90 % | Por módulo |
| Incidentes de fuga de datos de menores | Número de exposiciones no autorizadas de imágenes o PII | 0 | Continua |
| Actualización de ficha AIIA y controles | Revisión formal frente a cambios de versión del entorno de programación, de proveedores o de normas ISO/IEC | 1 revisión por semestre | Semestral |

El seguimiento trimestral se registra en [`matriz-kpis-trimestral.csv`](../../templates/es/matriz-kpis-trimestral.csv). Todo KPI por debajo de su meta genera una acción correctiva conforme a la sección 6.5.

## 8. Control de aprobación y adopción formal

El presente protocolo entra en vigor a partir de su firma y aprobación por `[DIRECCIÓN-ACADÉMICA]` de `[INSTITUCIÓN]`, siendo de cumplimiento obligatorio para todo el personal docente, técnico y administrativo involucrado en el módulo de inteligencia y visión artificial.

| Rol / Responsable | Nombre completo | Firma | Fecha |
|---|---|---|---|
| **Elaborado por:** `[RESPONSABLE-PRIVACIDAD]` (Responsable técnico / privacidad) | | | |
| **Revisado por:** Auditor interno independiente | | | |
| **Aprobado por:** `[DIRECCIÓN-ACADÉMICA]` — `[INSTITUCIÓN]` | | | |

Acta lista para usar: [`acta-adopcion-institucional.md`](../../templates/es/acta-adopcion-institucional.md).

---

<!-- nav -->
[← Anterior: Operación, cierre e incidentes](04-operacion-cierre-e-incidentes.md) | [Índice](../../README.es.md) | [Siguiente: Mapeo a marcos de EE. UU. →](06-mapeo-marcos-eeuu.md)
