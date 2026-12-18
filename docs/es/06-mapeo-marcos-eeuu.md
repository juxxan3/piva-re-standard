# 06 · Mapeo a marcos de EE. UU.

> **PIVA-RE 1.0 · v1.1.0 · Edición Bilingüe (EN / ES) · Diciembre 2026** · Licencia [CC BY-SA 4.0](../../LICENSE) · 🌐 [English](../en/06-us-framework-crosswalk.md) | Español

Mapeo informativo de los controles de PIVA-RE 1.0 con NIST AI RMF 1.0, NIST CSF 2.0, COPPA y FERPA.

Este documento es una vista temática del [protocolo completo](00-protocolo-completo.md). Conserva la numeración de cláusulas original para que las referencias cruzadas coincidan en ambas vistas.

## Anexo D (informativo). Mapeo a marcos de EE. UU.: NIST AI RMF 1.0, NIST CSF 2.0, COPPA y FERPA

> **Mapeo informativo, no es asesoría legal (*Informative Crosswalk — Not Legal Advice*).** Este anexo es una guía técnica de alineación. Muestra dónde los controles de PIVA-RE 1.0 apoyan resultados descritos en marcos y leyes de Estados Unidos. No es asesoría legal, no determina si una institución o un proveedor cumple COPPA o FERPA, y no es una certificación, atestación ni aval oficial del NIST, de la Comisión Federal de Comercio (FTC) ni del Departamento de Educación de EE. UU. Cada institución DEBE confirmar sus obligaciones con asesoría legal calificada, incluidas las leyes estatales que pueden ser más estrictas.

### D.1 Cómo leer este mapeo

- **NIST AI RMF 1.0** (NIST AI 100-1, enero de 2023) organiza la gestión de riesgos de IA en cuatro funciones: GOVERN, MAP, MEASURE y MANAGE. La tabla cita la función y la categoría (por ejemplo, GOVERN 6, riesgos de terceros).
- **NIST CSF 2.0** (febrero de 2024) organiza los resultados de ciberseguridad en seis funciones: Gobernar (GV), Identificar (ID), Proteger (PR), Detectar (DE), Responder (RS) y Recuperar (RC). La tabla cita la categoría (por ejemplo, PR.AA, gestión de identidades, autenticación y control de acceso).
- **COPPA** (15 U.S.C. §§ 6501–6506; regla de la FTC en 16 CFR Part 312) aplica a los *operadores* de servicios en línea dirigidos a menores de 13 años, o que recogen a sabiendas sus datos personales. No aplica a la escuela como tal, pero rige a los proveedores cuyas extensiones y servicios en la nube usa el laboratorio. La regla enmendada por la FTC, publicada el 22 de abril de 2025 (fecha de cumplimiento: 22 de abril de 2026), añade los identificadores biométricos a la definición de información personal; las fotos, videos y audios con la imagen o la voz de un menor ya estaban cubiertos. En el contexto escolar, la guía de la FTC permite que la escuela autorice la recolección en nombre de los padres solo para el fin educativo y nunca para un uso comercial.
- **FERPA** (20 U.S.C. § 1232g; 34 CFR Part 99) aplica a las agencias e instituciones educativas que reciben fondos del Departamento de Educación de EE. UU. Protege los *registros educativos* (*education records*), es decir, los registros directamente relacionados con un estudiante que mantiene la institución o alguien que actúa en su nombre. Su divulgación requiere consentimiento escrito de los padres salvo que aplique una excepción, como la de *funcionario escolar* (*school official*) para proveedores bajo el control directo de la institución.
- Un guion (—) indica que el marco no tiene un equivalente directo para ese control.

### D.2 Tabla de mapeo

| Control de PIVA-RE 1.0 | NIST AI RMF 1.0 | NIST CSF 2.0 | COPPA (16 CFR Part 312) | FERPA (34 CFR Part 99) |
|---|---|---|---|---|
| §3 Gobernanza, RACI y competencia | GOVERN 1 (políticas), GOVERN 2 (rendición de cuentas, roles y capacitación) | GV.RR (roles y responsabilidades), GV.PO (política), PR.AT (concienciación y capacitación) | — (obligación del operador; apoya la supervisión de proveedores por la escuela) | Acceso del personal limitado a *funcionarios escolares* con interés educativo legítimo (§ 99.31(a)(1)) |
| 4.1.1 Clasificación de extensiones Nivel 1 / Nivel 2 | MAP 4 (componentes de terceros), GOVERN 6 (políticas sobre terceros) | ID.AM (gestión de activos), GV.SC (gestión de riesgos de la cadena de suministro) | El procesamiento local de Nivel 1 mantiene las imágenes de los menores fuera del operador; los servicios de Nivel 2 son operadores COPPA cuando recogen información personal | Los proveedores de Nivel 2 que reciban datos de estudiantes DEBEN encajar en una excepción, como la de funcionario escolar |
| 4.1.2 Gobernanza de proveedores, roles Responsable y Encargado, retención cero | GOVERN 6, MANAGE 3 (riesgos de terceros gestionados) | GV.SC, GV.OC (contexto organizacional, requisitos legales) | Aviso del operador, retención limitada a lo razonablemente necesario y política escrita de retención (§ 312.10); autorización escolar limitada al fin educativo | Excepción de funcionario escolar: proveedor bajo control directo que usa los datos solo para el fin autorizado (§ 99.31(a)(1)(i)(B), § 99.33(a)) |
| 4.1.3 Evaluación de Impacto de IA (AIIA) | MAP 1 (contexto), MAP 3 (beneficios y costos), MAP 5 (impactos en personas y grupos) | ID.RA (evaluación de riesgos), GV.OC | Documenta qué datos cubiertos por COPPA recogería cada servicio | Documenta si se crea o divulga algún registro educativo |
| 4.1.4 Consentimiento parental verificable y alternativa equivalente | GOVERN 5 (relación con las partes afectadas), MAP 5 | GV.OC | Consentimiento parental verificable antes de recoger información personal (§ 312.5), o autorización escolar solo para el fin educativo | Consentimiento previo por escrito para divulgaciones no cubiertas por una excepción (§ 99.30) |
| 4.2.1 Segmentación de red y filtrado DNS | MANAGE 2 (tratamiento del riesgo) | PR.IR (resiliencia de la infraestructura tecnológica), PR.PS (seguridad de plataformas), DE.CM (monitoreo continuo) | Apoya la seguridad razonable de los datos de menores (§ 312.8) | Apoya los *métodos razonables* para proteger los registros educativos (§ 99.31(a)(1)(ii)) |
| 4.2.2 Cuentas genéricas de estación y bitácora local estación–estudiante | MANAGE 2 | PR.AA (gestión de identidades, autenticación y control de acceso), DE.AE (análisis de eventos adversos) | Las cuentas genéricas evitan enviar al operador el correo u otro dato de contacto en línea del menor | La segregación de cuentas de aula mantiene la identidad de los estudiantes fuera de los sistemas del proveedor; la bitácora local es un registro educativo y su acceso DEBE restringirse |
| 4.2.3 Cubiertas físicas de cámara | MANAGE 2 | PR.PS, PR.DS (seguridad de los datos) | Limita la recolección de fotos y videos de menores | Limita la creación de grabaciones que podrían convertirse en registros educativos |
| 4.2.4 Seguridad inalámbrica e inventario de kits | — | ID.AM, PR.PS | — | — |
| 4.2.5 Integridad de software y lista blanca | GOVERN 6 | PR.PS, GV.SC | — | — |
| 4.3.1 No-biometría por defecto (minimización de datos) | MEASURE 2 (privacidad, seguridad y equidad evaluadas), MANAGE 2 | PR.DS | Evita recoger imágenes, voz e identificadores biométricos; es más estricto que COPPA, que permite recogerlos con consentimiento parental verificable | Evita crear registros educativos con imágenes de estudiantes |
| 4.3.2 Prácticas excepcionales con gestos o rostros (protección de plantillas biométricas) | MEASURE 2, MANAGE 2 | PR.DS | Los identificadores biométricos son información personal según la regla enmendada; el procesamiento se mantiene efímero y local | Si se conserva una grabación directamente relacionada con un estudiante, es un registro educativo |
| 4.3.3 Validación contra sesgos y envenenamiento | MEASURE 2 (equidad, seguridad y resiliencia) | ID.RA | — | — |
| 4.3.4 Límites físicos *Fail-Safe* | MEASURE 2 (seguridad física), MANAGE 1 (riesgos prioritarios tratados) | PR.PS | — | — |
| 4.3.5 Supervisión humana *Human-in-the-Loop* | MAP 3 (supervisión humana), MANAGE 2 | GV.RR | — | — |
| 4.4 Cierre de aula y sanitización | MANAGE 2 | PR.DS | Eliminación de la información personal del menor cuando ya no se necesita (§ 312.10) | Reduce los datos de estudiantes que mantienen la institución y sus proveedores |
| §5 Matriz de riesgos R-01 a R-06 | MAP 5, MEASURE 1 (métodos), MANAGE 1 | ID.RA, GV.RM (estrategia de gestión de riesgos) | — | — |
| §6 Respuesta a incidentes (cinco fases) | MANAGE 4 (respuesta, recuperación y comunicación) | DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO | Programa escrito de seguridad para la información personal de menores (§ 312.8) | Registro de divulgaciones (§ 99.32); la notificación de brechas sigue la ley estatal y la política de la institución |
| §7 KPIs y auditoría interna | MEASURE 3 (seguimiento de riesgos), MEASURE 4 (retroalimentación), GOVERN 1 | GV.OV (supervisión), ID.IM (mejora) | — | — |
| §8 Adopción formal y aprobación | GOVERN 1, GOVERN 2 | GV.PO, GV.RR | — | La notificación anual de los derechos FERPA sigue siendo deber propio de la institución (§ 99.7) |

### D.3 Notas de alcance

1. **COPPA y el umbral de 13 años.** COPPA protege a menores de 13 años. PIVA-RE aplica sus controles de privacidad a todo estudiante K-12, por lo que para estudiantes de 13 a 17 años va más allá de COPPA.
2. **COPPA no prohíbe imágenes ni biometría.** Exige aviso, consentimiento parental verificable (o autorización escolar para el fin educativo) y límites de retención y uso. La regla de no-biometría por defecto de PIVA-RE (4.3.1) es una decisión de diseño más estricta que COPPA.
3. **FERPA aplica a la institución.** FERPA obliga a las instituciones que reciben fondos del Departamento de Educación de EE. UU. Una escuela privada sin esos fondos puede quedar fuera de FERPA y seguir sujeta a la ley estatal.
4. **Leyes estatales.** Muchos estados tienen leyes de privacidad estudiantil y de privacidad biométrica (por ejemplo, la *Biometric Information Privacy Act* de Illinois) que pueden ser más estrictas que la ley federal. Quedan fuera del alcance de este mapeo.
5. **No es una determinación de cumplimiento.** Aplicar un control de PIVA-RE no hace por sí solo que una institución o un proveedor cumpla COPPA o FERPA. Usa esta tabla para ubicar evidencias y brechas, no como conclusión legal.

### D.4 Referencias informativas (Estados Unidos)

| Referencia | Emisor | Tema |
|---|---|---|
| NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), 2023 | National Institute of Standards and Technology | Gestión de riesgos de IA |
| NIST CSWP 29, The NIST Cybersecurity Framework (CSF) 2.0, 2024 | National Institute of Standards and Technology | Gestión de riesgos de ciberseguridad |
| Children's Online Privacy Protection Act, 15 U.S.C. §§ 6501–6506; Children's Online Privacy Protection Rule, 16 CFR Part 312 (regla enmendada publicada el 22 de abril de 2025) | Federal Trade Commission | Privacidad en línea de menores de 13 años |
| Family Educational Rights and Privacy Act, 20 U.S.C. § 1232g; 34 CFR Part 99 | U.S. Department of Education | Privacidad de los registros educativos de los estudiantes |

---

<!-- nav -->
[← Anterior: Gobernanza, AIIA y KPIs](05-gobernanza-aiia-y-kpis.md) | [Índice](../../README.es.md) | [Siguiente: Plantillas →](../../templates/es/ficha-aiia-plantilla.md)
