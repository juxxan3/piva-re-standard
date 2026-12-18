# Ficha de Evaluación de Impacto de IA (AIIA)

> Plantilla de PIVA-RE 1.0 (versión de documento 1.1.0, cláusula 4.1.3), alineada a ISO/IEC 42001:2023 (cl. 6.1.4 y 8.4) e ISO/IEC 42005:2025. Licencia CC BY-SA 4.0.
>
> **Uso:** `[RESPONSABLE-PRIVACIDAD]` completa una ficha por cohorte, curso intensivo o campamento **antes de abrir inscripciones**, y la somete a aprobación de `[DIRECCIÓN-ACADÉMICA]`. Guarda las fichas completas en un repositorio interno, nunca en uno público. No incluyas nombres ni imágenes de estudiantes.

## 0. Control del documento

| Campo | Valor |
|---|---|
| Institución | `[INSTITUCIÓN]` |
| Código de la ficha | `[INSTITUCIÓN]-AIIA-AAAA-NN` |
| Programa / cohorte | |
| Nivel educativo y rango de edad | |
| Fechas del programa | |
| Elaborado por | `[RESPONSABLE-PRIVACIDAD]` |
| Fecha de elaboración | |
| Versión de la ficha | |
| Próxima revisión (máximo semestral) | |

## 1. Contexto y propósito pedagógico — campo (a)

| Campo | Respuesta |
|---|---|
| Objetivo de aprendizaje de la práctica con IA | |
| ¿Por qué se necesita IA o visión artificial para lograrlo? | |
| Kits y placas utilizados (ver Anexo A del protocolo) | |
| Entorno de programación y versión | |
| Número de sesiones con cámara activa | |
| Modalidad del entorno (web / escritorio) | |

## 2. Partes interesadas afectadas — campo (b)

| Parte interesada | Cómo se ve afectada | Vulnerabilidad | Observaciones |
|---|---|---|---|
| Estudiantes menores de edad | | **Alta: grupo vulnerable** | |
| Padres, madres y tutores | | | |
| Instructores | | | |
| Otros estudiantes que podrían aparecer en cámara | | | |
| Proveedores de plataforma y APIs | | | |

## 3. Extensiones y flujos de datos de cámara — campo (c)

| Extensión o servicio | Nivel (1 local / 2 nube) | Proveedor | Rol del proveedor (Encargado / tercero) | Datos que trata (imagen, voz, otros) | Dónde se procesa | Retención declarada | ¿Transferencia internacional? | ¿Aprobada? |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
| | | | | | | | | |

Para cada extensión de Nivel 2 adjunta la revisión de términos de servicio para menores, política de retención y ubicación de servidores (cláusula 4.1.2). En implementaciones en EE. UU., registra además si el proveedor actúa como operador COPPA y si recibe registros educativos según FERPA (ver Anexo D).

- [ ] Todas las extensiones usadas están en la lista blanca del curso.
- [ ] Las extensiones de Nivel 2 tienen aprobación escrita de `[DIRECCIÓN-ACADÉMICA]`.
- [ ] Ninguna práctica de Nivel 2 captura rostros de menores.

## 4. Usos indebidos previsibles — campo (d)

| Uso indebido previsible | Probabilidad (1–3) | Impacto (1–3) | Nivel (P × I) |
|---|---|---|---|
| Captura o publicación de rostros de compañeros | | | |
| Exportación del modelo o del *dataset* fuera del aula | | | |
| Envenenamiento intencional del *dataset* | | | |
| Uso del robot para perseguir o molestar a otra persona | | | |
| Inicio de sesión con cuentas personales | | | |
| Otro: | | | |

## 5. Evaluación de impactos

| Dimensión | Impacto potencial (beneficio o daño) | Probabilidad (1–3) | Impacto (1–3) | Nivel inherente |
|---|---|---|---|---|
| Privacidad e imagen de los menores | | | | |
| Seguridad física (movimiento del robot) | | | | |
| Equidad y sesgo del modelo | | | | |
| Bienestar y derechos del estudiante | | | | |
| Seguridad de la información y de la red | | | | |
| Beneficio pedagógico esperado | | — | — | — |

Escala: Bajo (1–2), Medio (3–4), Alto (6–9). Todo nivel Alto DEBE reducirse a Bajo o Medio antes de iniciar.

## 6. Medidas de mitigación sobre derechos y seguridad — campo (e)

| Riesgo o impacto | Medida (cláusula PIVA-RE) | Responsable | Evidencia | Nivel residual |
|---|---|---|---|---|
| | | | | |
| | | | | |

Medidas mínimas a confirmar:

- [ ] No-biometría por defecto con objetos inanimados (4.3.1).
- [ ] Salvaguardas para prácticas con gestos o rostros, si aplica (4.3.2).
- [ ] *Dataset* balanceado con clase Fondo/Neutro (4.3.3).
- [ ] Programa base *Fail-Safe* con tope de velocidad y parada de emergencia (4.3.4).
- [ ] Cierre y sanitización en cada sesión (4.4).

## 7. Supervisión humana

| Campo | Respuesta |
|---|---|
| Instructor responsable de la supervisión directa | |
| Proporción instructor / estudiantes en sesiones con cámara | |
| Condiciones en las que el instructor detiene la práctica | |

## 8. Consentimiento y alternativa pedagógica

| Campo | Respuesta |
|---|---|
| Formato de autorización parental utilizado (versión) | |
| Estudiantes con autorización / total | |
| Alternativa equivalente para quienes no autorizan la cámara | |

## 9. Impacto residual y decisión

| Campo | Valor |
|---|---|
| Nivel de riesgo residual global | Bajo / Medio |
| Decisión | ☐ Aprobada ☐ Aprobada con condiciones ☐ Rechazada |
| Condiciones | |

## 10. Seguimiento y revisión

Esta ficha se revisa como mínimo cada semestre y, además, ante: un cambio de versión del entorno de programación, una extensión o proveedor nuevo, un incidente (sección 6.5 del protocolo) o una revisión de las normas ISO/IEC de referencia.

| Fecha | Motivo de la revisión | Cambios | Responsable |
|---|---|---|---|
| | | | |

## 11. Aprobación

| Rol | Nombre completo | Firma | Fecha |
|---|---|---|---|
| Elaborado por: `[RESPONSABLE-PRIVACIDAD]` | | | |
| Verificado por: Auditor interno independiente | | | |
| Aprobado por: `[DIRECCIÓN-ACADÉMICA]` | | | |
