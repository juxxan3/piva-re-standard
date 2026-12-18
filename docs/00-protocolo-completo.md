# PIVA-RE 1.0 — Protocolo completo

> **PIVA-RE 1.0.0 · Edición Abierta · Diciembre 2026** · Licencia [CC BY-SA 4.0](../LICENSE)

**Estándar Abierto de Ciberseguridad, Privacidad y Gobernanza de IA para Laboratorios de Robótica Educativa**

Protocolo Internacional de Seguridad, Privacidad y Gobernanza para Inteligencia y Visión Artificial en Robótica Educativa (PIVA-RE 1.0). Versión 1.0.0, Edición Abierta.

## Contenido

- Prefacio
- 1. Objeto, alcance y diagnóstico del ecosistema
- 2. Arquitectura normativa internacional (base ISO/IEC)
- 3. Gobernanza, roles (RACI) y competencia del personal
- 4. Fases operativas del protocolo
- 5. Matriz de evaluación y tratamiento de riesgos
- 6. Respuesta a incidentes de seguridad y privacidad
- 7. Indicadores de desempeño (KPIs) y auditoría interna
- 8. Control de aprobación y adopción formal
- Anexo A (informativo). Implementaciones de referencia por plataforma
- Anexo B. Referencias normativas
- Anexo C. Glosario

## Prefacio

### Estado del documento

| Campo | Especificación |
|---|---|
| Identificador | PIVA-RE 1.0.0 |
| Título | PIVA-RE 1.0: Protocolo Abierto de Ciberseguridad, Privacidad y Gobernanza de IA para Laboratorios de Robótica Educativa |
| Edición | Edición Abierta (*Open Framework*) — Diciembre 2026 |
| Naturaleza | Estándar operativo de adopción voluntaria. Una vez adoptado y firmado por una institución, sus requisitos son de cumplimiento obligatorio para el personal dentro del alcance. |
| Alcance técnico | Prácticas de inteligencia y visión artificial en laboratorios escolares de robótica educativa (K-12), con marco agnóstico de hardware. |
| Marco de referencia | Normas de requisitos: ISO/IEC 42001:2023, ISO/IEC 27701:2025, ISO/IEC 27001:2022. Guías técnicas y metodológicas: ISO/IEC 27090:2026, ISO/IEC 42005:2025, ISO/IEC 23894:2023, ISO/IEC 24745:2022, ISO/IEC 27002:2022, ISO/IEC 27035-1:2023. |
| Código para la institución adoptante | `[INSTITUCIÓN]-PRO-IAV-001` (sugerido) |
| Vigencia | Versión 1.0.0. Revisión anual obligatoria, y extraordinaria ante cambios relevantes de normas, plataformas o proveedores. |
| Licencia | Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0) |

### Convenciones de redacción

Este estándar usa las siguientes formas verbales para distinguir el grado de exigencia:

| Forma | Significado |
|---|---|
| **DEBE / es obligatorio / queda prohibido** | Requisito. Su incumplimiento es una no conformidad. |
| **DEBERÍA / se recomienda** | Recomendación. Una desviación es aceptable si se justifica y documenta. |
| **PUEDE** | Opción permitida, sin obligación. |

Las secciones marcadas como *informativas* (por ejemplo, el Anexo A) ofrecen ejemplos y orientación; no agregan requisitos. Las referencias a plataformas comerciales (mBot, mBlock 5, Bee-Bot, micro:bit, Arduino, ESP32 y extensiones de cámara o IA) son **ejemplos de implementación de referencia**: los controles aplican por igual a cualquier kit o entorno equivalente.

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

PIVA-RE es una iniciativa independiente. No está afiliada, patrocinada ni avalada por ISO, IEC ni por los fabricantes de las plataformas citadas. Las referencias a cláusulas y controles de normas ISO/IEC indican alineación y no reproducen su texto; para auditorías y certificaciones se DEBE consultar la edición oficial de cada norma. Adoptar PIVA-RE no equivale a obtener una certificación, y este documento no constituye asesoría legal: cada institución DEBE contrastarlo con la legislación de protección de datos y de menores aplicable en su jurisdicción. Las marcas mencionadas pertenecen a sus respectivos titulares.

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

## 4. Fases operativas del protocolo

### 4.1 Fase 1: Gobernanza, proveedores y habilitación previa (pre-curso)

#### 4.1.1 Clasificación de extensiones de IA (principio de procesamiento local prioritario)

- **Nivel 1 — Preferente (local / efímero).** Extensiones que procesan en la memoria local del navegador o de la aplicación de escritorio. Ejemplos de referencia: Video Sensing y Teachable Machine ejecutados localmente. Queda prohibido exportar los modelos entrenados a repositorios públicos en la nube.
- **Nivel 2 — Restringido (nube / APIs de terceros).** Extensiones que envían datos a servicios externos. Ejemplos de referencia: Cognitive Services o AI Service en mBlock 5, y cualquier API de visión, voz o IA en la nube. Solo se usan cuando el objetivo pedagógico lo justifique, previa aprobación de `[DIRECCIÓN-ACADÉMICA]` y bajo estricta prohibición de capturar rostros de menores.

> **Nota (informativa).** Una extensión cuyo flujo de datos no se haya verificado se trata como Nivel 2 hasta completar su evaluación.

#### 4.1.2 Gobernanza de terceros y roles de privacidad (ISO/IEC 42001 Anexo A.10 e ISO/IEC 27701:2025)

`[INSTITUCIÓN]` actúa como **Responsable del Tratamiento** (*PII Controller*) frente a estudiantes y familias, mientras que el fabricante de la plataforma (por ejemplo, Makeblock) y los proveedores de APIs en la nube actúan como **Encargados** (*PII Processors*) o terceros. Antes de habilitar cualquier extensión de Nivel 2, `[RESPONSABLE-PRIVACIDAD]` revisa y documenta sus términos de servicio para menores, sus políticas de retención cero y la ubicación de sus servidores.

#### 4.1.3 Evaluación de Impacto de IA (AIIA — ISO/IEC 42001 cl. 6.1.4 / ISO/IEC 42005:2025)

Antes de abrir inscripciones (cursos regulares, cursos intensivos o campamentos), `[RESPONSABLE-PRIVACIDAD]` completa y somete a aprobación de `[DIRECCIÓN-ACADÉMICA]` una ficha AIIA que documente obligatoriamente:

1. Contexto y propósito pedagógico.
2. Partes interesadas afectadas, reconociendo a los menores como grupo vulnerable.
3. Extensiones y flujos de datos de cámara.
4. Usos indebidos previsibles.
5. Medidas de mitigación sobre derechos y seguridad.

Plantilla lista para usar: [`ficha-aiia-plantilla.md`](../templates/ficha-aiia-plantilla.md).

#### 4.1.4 Consentimiento informado parental verificable (ISO/IEC 27701:2025)

Todo menor de edad DEBE contar con autorización firmada por padre, madre o tutor legal que especifique el uso educativo de cámaras web y herramientas de IA. Si un representante no autoriza el uso de cámara sobre el estudiante, `[INSTITUCIÓN]` provee una **alternativa pedagógica equivalente** (entrenamiento exclusivo con objetos físicos o *datasets* sintéticos precargados).

### 4.2 Fase 2: Endurecimiento del laboratorio y de los kits

#### 4.2.1 Segmentación de red y filtrado web (ISO/IEC 27002, controles 8.22 y 8.23)

Los equipos y kits del aula operan en `[RED-LAB-AISLADA]`, una VLAN/SSID exclusiva del laboratorio con direccionamiento en `[SUBRED-AULA]`, aislada completamente de las redes administrativa, financiera y de cámaras CCTV de `[INSTITUCIÓN]` (control 8.22). La segmentación se complementa con filtrado DNS para bloquear sitios no educativos y destinos no autorizados (control 8.23).

#### 4.2.2 Identidades institucionales anonimizadas y control compensatorio (ISO/IEC 27002, controles 5.16 y 8.15)

Queda prohibido que los estudiantes inicien sesión en el entorno de programación (por ejemplo, mBlock 5) con correos personales o con cuentas propias de Google o de redes sociales. Cada estación utiliza una cuenta institucional genérica y rotativa `[CUENTA-ESTACION-AULA]` bajo `[DOMINIO-INSTITUCIONAL]`, con privilegios mínimos.

Como **control compensatorio de trazabilidad** ante cuentas compartidas, el instructor registra en una bitácora local interna la asignación estación–estudiante por bloque horario. Esto permite reconstruir incidentes sin exponer identidades de menores a la nube.

#### 4.2.3 Protección física de cámaras web

Todas las computadoras del laboratorio cuentan con cubiertas físicas deslizables (*privacy shutters*). La cámara permanece físicamente tapada durante toda la clase, excepto durante la ventana exacta de práctica de visión artificial autorizada por el instructor.

#### 4.2.4 Seguridad inalámbrica e inventario de kits (ISO/IEC 27002, control 5.9)

- Para programación y carga de código, se prioriza la conexión por cable USB o por *dongle* inalámbrico de 2.4 GHz dedicado (emparejado 1 a 1) frente al Bluetooth abierto, reduciendo el riesgo de emparejamiento cruzado o secuestro de robots (*Bluejacking*) entre mesas.
- Cada placa controladora (por ejemplo, mCore del mBot, micro:bit, Arduino o ESP32) se inventaría con un identificador visible en el chasis vinculado a su estación de trabajo, para evitar cruces de dispositivos y asegurar la trazabilidad de mantenimiento.

#### 4.2.5 Control de integridad de software (ISO/IEC 27002, control 8.19)

Se instala exclusivamente la versión oficial verificada del entorno de programación desde la fuente oficial del fabricante (por ejemplo, mBlock 5 desde el sitio oficial de Makeblock). A nivel de sistema operativo, las estaciones usan cuentas estándar sin permisos de administrador, de modo que quede bloqueada la instalación de software o extensiones fuera de la lista blanca aprobada del curso.

### 4.3 Fase 3: Ejecución segura en el aula (prácticas de visión artificial)

#### 4.3.1 Regla de oro de no-biometría por defecto (minimización, ISO/IEC 27701:2025)

Los ejercicios de entrenamiento (por ejemplo, en Teachable Machine) y de clasificación visual se diseñan por defecto con objetos inanimados: tarjetas de colores, señales de tránsito impresas, cubos, figuras geométricas, reciclaje simulado o siluetas. Así se evita generar datos biométricos innecesarios.

#### 4.3.2 Salvaguardas para prácticas excepcionales con gestos o rostros (ISO/IEC 27701:2025 e ISO/IEC 24745:2022)

Si una práctica avanzada involucra reconocimiento de gestos manuales o expresiones faciales:

- El ángulo de la cámara se enfoca estrictamente al área de trabajo individual (fondo neutro o pared), evitando capturar a otros estudiantes en segundo plano.
- Se exige procesamiento efímero en RAM, sin persistencia local ni envío a la nube. Si se generan representaciones temporales, se garantiza su no conservación y su desvinculación de la identidad del estudiante conforme a ISO/IEC 24745:2022.
- Queda prohibido tomar capturas de pantalla o fotografías del entrenamiento con rostros visibles para su publicación en redes sociales sin un consentimiento de imagen independiente.

#### 4.3.3 Mitigación de amenazas de IA (ISO/IEC 27090:2026)

**Validación contra sesgos y envenenamiento.** El instructor enseña y verifica que los *datasets* de prueba sean balanceados (distinta iluminación, ángulos y una clase Fondo/Neutro) para demostrar cómo falla un modelo sesgado o manipulado.

#### 4.3.4 Límites físicos de seguridad operativa (*Fail-Safe* — tratamiento de riesgo físico, ISO/IEC 42001 / 23894)

Toda rutina en la que una inferencia visual controle los motores del robot DEBE incluir en su programa:

- un límite máximo de potencia o velocidad;
- una condición de parada de emergencia mediante el botón pulsador integrado o un sensor de distancia (referencia: sensor ultrasónico del mBot, con detención automática ante obstáculos a menos de 15 cm);
- pruebas en una superficie delimitada (pista en el suelo o mesa con barrera).

#### 4.3.5 Supervisión humana continua (*Human-in-the-Loop* — ISO/IEC 42001:2023)

Ningún sistema de visión artificial opera de forma autónoma sin la supervisión visual directa del instructor.

### 4.4 Fase 4: Cierre de sesión y sanitización post-clase (ISO/IEC 27002, control 8.10)

Dado que los archivos de proyecto (por ejemplo, `.mblock`) y la caché del navegador pueden retener muestras de imágenes utilizadas durante el entrenamiento, al finalizar cada sesión el instructor ejecuta obligatoriamente el siguiente procedimiento de sanitización (ver [`checklist-cierre-aula.md`](../templates/checklist-cierre-aula.md)):

#### 4.4.1 Cierre físico de cámaras

Deslizar la cubierta física de privacidad en el 100 % de las estaciones.

#### 4.4.2 Purga de artefactos y proyectos temporales

Eliminar los proyectos locales de prueba en las carpetas temporales y cerrar sesión, limpiando caché y datos locales del navegador o de la aplicación (por ejemplo, mBlock 5 web o de escritorio), mediante un *script* automatizado de cierre o un perfil de invitado o congelado (software de congelamiento de disco o cuenta estándar reiniciable).

#### 4.4.3 Verificación técnica de entregables

Si el estudiante desea llevarse su archivo de proyecto a casa, el instructor aplica un control verificable antes de exportarlo: comprueba la ausencia de bloques o modelos de imagen incrustados en el paquete del proyecto (o exporta únicamente la plantilla lógica de bloques, sin *dataset*), confirmando cero imágenes de rostros de compañeros.

#### 4.4.4 Restauración del hardware

Apagar los kits, desconectar baterías y cables USB, y confirmar el restablecimiento del *firmware* de fábrica al cierre de cada ciclo del curso.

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

## 6. Respuesta a incidentes de seguridad y privacidad (ISO/IEC 27035-1:2023)

En concordancia con ISO/IEC 27001:2022 y el ciclo de cinco fases de ISO/IEC 27035-1:2023, ante cualquier evento anómalo (captura no autorizada de un menor, carga accidental de imágenes personales a la nube, acceso indebido a una cuenta del entorno de programación o comportamiento irregular de la red) se ejecuta el siguiente flujo:

### 6.1 Planificación y preparación

Mantener actualizados los contactos de emergencia (`[DIRECCIÓN-ACADÉMICA]`, `[RESPONSABLE-PRIVACIDAD]` y padres o tutores), la bitácora de asignación estación–estudiante y los *scripts* de purga rápida antes de cada cohorte.

### 6.2 Detección y reporte inmediato

El instructor o cualquier miembro del personal reporta de inmediato a `[RESPONSABLE-PRIVACIDAD]` cualquier sospecha de captura indebida, exportación anómala o fallo de red, sin ocultar ni minimizar el evento.

### 6.3 Evaluación y decisión (*triage*)

`[RESPONSABLE-PRIVACIDAD]` clasifica en menos de 15 minutos la severidad del evento (operativo, seguridad de red o brecha de privacidad de menores) y decide la activación formal del incidente.

### 6.4 Respuesta integral (contención, erradicación, recuperación y notificación)

- **Contención (primeros 15 minutos):** tapar la cámara, desconectar el equipo afectado de la red, cerrar las sesiones activas en el entorno de programación y aislar el archivo de proyecto involucrado.
- **Registro y preservación:** documentar en la bitácora de incidentes la fecha, hora, estación, cuenta genérica, estudiante asignado (referencia interna), extensión activa y acción ocurrida, sin duplicar ni distribuir imágenes sensibles.
- **Erradicación y recuperación verificada:** ejecutar o solicitar el borrado definitivo local o en la nube, rotar las credenciales de la cuenta afectada y verificar la integridad del equipo antes de reincorporarlo al laboratorio.
- **Notificación transparente:** si el incidente involucra datos personales o imágenes de un menor, `[DIRECCIÓN-ACADÉMICA]` notifica a los padres o tutores en un plazo máximo de 24 a 72 horas (adoptado como buena práctica inspirada en estándares internacionales, en complemento a la legislación nacional aplicable), detallando lo ocurrido y las medidas de contención.

### 6.5 Lecciones aprendidas y acción correctiva (cláusula 10 de ISO/IEC 42001:2023)

Actualizar la ficha AIIA, ajustar los permisos de red o el guion pedagógico y validar la eficacia del cambio antes de impartir la siguiente sesión.

## 7. Indicadores de desempeño (KPIs) y auditoría interna

Para demostrar la eficacia operativa del protocolo ante padres de familia, instituciones aliadas y auditores externos o evaluadores independientes, el auditor interno independiente evalúa trimestralmente cinco indicadores medibles:

| KPI | Métrica | Meta obligatoria | Frecuencia |
|---|---|---|---|
| Cobertura de consentimiento | % de estudiantes menores con autorización parental verificada previa al módulo de IA | 100 % | Por cohorte |
| Cumplimiento de sanitización | % de sesiones con cierre de cámara, bitácora de estación y borrado de caché y proyectos verificado | 100 % | Diaria / semanal |
| Uso de prácticas no biométricas | % de ejercicios de visión artificial ejecutados con objetos físicos o *datasets* sintéticos | ≥ 90 % | Por módulo |
| Incidentes de fuga de datos de menores | Número de exposiciones no autorizadas de imágenes o PII | 0 | Continua |
| Actualización de ficha AIIA y controles | Revisión formal frente a cambios de versión del entorno de programación, de proveedores o de normas ISO/IEC | 1 revisión por semestre | Semestral |

El seguimiento trimestral se registra en [`matriz-kpis-trimestral.csv`](../templates/matriz-kpis-trimestral.csv). Todo KPI por debajo de su meta genera una acción correctiva conforme a la sección 6.5.

## 8. Control de aprobación y adopción formal

El presente protocolo entra en vigor a partir de su firma y aprobación por `[DIRECCIÓN-ACADÉMICA]` de `[INSTITUCIÓN]`, siendo de cumplimiento obligatorio para todo el personal docente, técnico y administrativo involucrado en el módulo de inteligencia y visión artificial.

| Rol / Responsable | Nombre completo | Firma | Fecha |
|---|---|---|---|
| **Elaborado por:** `[RESPONSABLE-PRIVACIDAD]` (Responsable técnico / privacidad) | | | |
| **Revisado por:** Auditor interno independiente | | | |
| **Aprobado por:** `[DIRECCIÓN-ACADÉMICA]` — `[INSTITUCIÓN]` | | | |

Acta lista para usar: [`acta-adopcion-institucional.md`](../templates/acta-adopcion-institucional.md).

## Anexo A (informativo). Implementaciones de referencia por plataforma

Este anexo muestra cómo se aplican los controles a plataformas frecuentes en laboratorios escolares. No agrega requisitos y no constituye un aval de ningún producto. Las capacidades indicadas son las habituales de cada familia de productos; la institución DEBE verificarlas con la documentación del fabricante del modelo que utiliza.

| Plataforma de referencia | Conectividad y sensores habituales | Riesgos principales | Controles PIVA-RE más relevantes |
|---|---|---|---|
| mBot (placa mCore) con mBlock 5 | USB, Bluetooth, *dongle* de 2.4 GHz; extensiones de IA y visión con la cámara de la estación (Teachable Machine, Video Sensing, Cognitive Services, AI Service) | Imágenes de menores en la nube o en archivos `.mblock`; emparejamiento cruzado; movimiento errático por falsos positivos | 4.1.1, 4.1.2, 4.2.4, 4.3.1, 4.3.4, 4.4.3 |
| Bee-Bot | Programación por botones en el propio robot; sin cámara ni conexión inalámbrica (las variantes con Bluetooth, como Blue-Bot, se tratan como kit inalámbrico) | Riesgo de datos mínimo; trazabilidad de equipos y seguridad física en edades tempranas | 4.2.4 (inventario), 4.3.4 (zona acotada), 4.4.4 |
| micro:bit | USB; radio y Bluetooth de bajo consumo (BLE) | Mensajes de radio entre mesas si comparten canal o grupo; emparejamiento no controlado | 4.2.4 (asignar un grupo de radio distinto por estación y priorizar USB), 4.2.5, 4.4.4 |
| Arduino (placas con USB) | USB serie; módulos externos opcionales (Bluetooth, cámara) | Bibliotecas o *firmware* de terceros sin verificar; módulos inalámbricos añadidos sin inventario | 4.2.4, 4.2.5 (IDE oficial y lista blanca de bibliotecas), 4.4.4 |
| ESP32 (incluidas variantes con cámara) | Wi-Fi y Bluetooth/BLE integrados; cámara en algunas variantes | Punto de acceso abierto o *streaming* de video sin autenticación; credenciales de red escritas en el código; actualización remota (OTA) sin contraseña | 4.2.1 (solo en `[RED-LAB-AISLADA]`), 4.2.2, 4.3.2, 4.4.2 (no dejar credenciales de red en proyectos que se exportan) |
| Extensiones y sensores de cámara o IA (genéricos) | Cámara web de la estación o cámara con IA integrada; procesamiento local o en la nube | Captura biométrica; envío a terceros; persistencia de muestras | 4.1.1 (clasificar Nivel 1 / Nivel 2), 4.1.3, 4.3.1–4.3.3, 4.4.2 |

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
[Índice](../README.md) | [Siguiente: Alcance y marco normativo →](01-alcance-y-marco-normativo.md)
