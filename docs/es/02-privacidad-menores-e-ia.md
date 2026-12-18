# 02 · Privacidad de menores e IA

> **PIVA-RE 1.0 · v1.1.0 · Edición Bilingüe (EN / ES) · Diciembre 2026** · Licencia [CC BY-SA 4.0](../../LICENSE) · 🌐 [English](../en/02-child-privacy-and-ai.md) | Español

Controles que protegen la imagen, la voz y los datos personales de los estudiantes cuando se usan extensiones de IA y visión artificial.

Este documento es una vista temática del [protocolo completo](00-protocolo-completo.md). Conserva la numeración de cláusulas original para que las referencias cruzadas coincidan en ambas vistas.

## 4.1 Fase 1 (extracto): clasificación, terceros y consentimiento

#### 4.1.1 Clasificación de extensiones de IA (principio de procesamiento local prioritario)

- **Nivel 1 — Preferente (local / efímero).** Extensiones que procesan en la memoria local del navegador o de la aplicación de escritorio. Ejemplos de referencia: Video Sensing y Teachable Machine ejecutados localmente. Queda prohibido exportar los modelos entrenados a repositorios públicos en la nube.
- **Nivel 2 — Restringido (nube / APIs de terceros).** Extensiones que envían datos a servicios externos. Ejemplos de referencia: Cognitive Services o AI Service en mBlock 5, y cualquier API de visión, voz o IA en la nube. Solo se usan cuando el objetivo pedagógico lo justifique, previa aprobación de `[DIRECCIÓN-ACADÉMICA]` y bajo estricta prohibición de capturar rostros de menores.

> **Nota (informativa).** Una extensión cuyo flujo de datos no se haya verificado se trata como Nivel 2 hasta completar su evaluación.

#### 4.1.2 Gobernanza de terceros y roles de privacidad (ISO/IEC 42001 Anexo A.10 e ISO/IEC 27701:2025)

`[INSTITUCIÓN]` actúa como **Responsable del Tratamiento** (*PII Controller*) frente a estudiantes y familias, mientras que el fabricante de la plataforma (por ejemplo, Makeblock) y los proveedores de APIs en la nube actúan como **Encargados** (*PII Processors*) o terceros. Antes de habilitar cualquier extensión de Nivel 2, `[RESPONSABLE-PRIVACIDAD]` revisa y documenta sus términos de servicio para menores, sus políticas de retención cero y la ubicación de sus servidores.

#### 4.1.4 Consentimiento informado parental verificable (ISO/IEC 27701:2025)

Todo menor de edad DEBE contar con autorización firmada por padre, madre o tutor legal que especifique el uso educativo de cámaras web y herramientas de IA. Si un representante no autoriza el uso de cámara sobre el estudiante, `[INSTITUCIÓN]` provee una **alternativa pedagógica equivalente** (entrenamiento exclusivo con objetos físicos o *datasets* sintéticos precargados).

## 4.3 Fase 3 (extracto): prácticas de visión artificial

#### 4.3.1 Regla de oro de no-biometría por defecto (minimización, ISO/IEC 27701:2025)

Los ejercicios de entrenamiento (por ejemplo, en Teachable Machine) y de clasificación visual se diseñan por defecto con objetos inanimados: tarjetas de colores, señales de tránsito impresas, cubos, figuras geométricas, reciclaje simulado o siluetas. Así se evita generar datos biométricos innecesarios.

#### 4.3.2 Salvaguardas para prácticas excepcionales con gestos o rostros (ISO/IEC 27701:2025 e ISO/IEC 24745:2022)

Si una práctica avanzada involucra reconocimiento de gestos manuales o expresiones faciales:

- El ángulo de la cámara se enfoca estrictamente al área de trabajo individual (fondo neutro o pared), evitando capturar a otros estudiantes en segundo plano.
- Se exige procesamiento efímero en RAM, sin persistencia local ni envío a la nube. Si se generan representaciones temporales, se garantiza su no conservación y su desvinculación de la identidad del estudiante conforme a ISO/IEC 24745:2022.
- Queda prohibido tomar capturas de pantalla o fotografías del entrenamiento con rostros visibles para su publicación en redes sociales sin un consentimiento de imagen independiente.

---

<!-- nav -->
[← Anterior: Alcance y marco normativo](01-alcance-y-marco-normativo.md) | [Índice](../../README.es.md) | [Siguiente: Seguridad técnica del laboratorio →](03-seguridad-tecnica-laboratorio.md)
