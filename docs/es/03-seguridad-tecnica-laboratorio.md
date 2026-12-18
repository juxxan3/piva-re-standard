# 03 · Seguridad técnica del laboratorio

> **PIVA-RE 1.0 · v1.1.0 · Edición Bilingüe (EN / ES) · Diciembre 2026** · Licencia [CC BY-SA 4.0](../../LICENSE) · 🌐 [English](../en/03-lab-technical-security.md) | Español

Endurecimiento de red, cuentas, cámaras, kits y software, y seguridad física de los robots controlados por IA.

Este documento es una vista temática del [protocolo completo](00-protocolo-completo.md). Conserva la numeración de cláusulas original para que las referencias cruzadas coincidan en ambas vistas.

## 4.2 Fase 2: Endurecimiento del laboratorio y de los kits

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

## 4.3 Fase 3 (extracto): amenazas de IA y seguridad física del robot

#### 4.3.3 Mitigación de amenazas de IA (ISO/IEC 27090:2026)

**Validación contra sesgos y envenenamiento.** El instructor enseña y verifica que los *datasets* de prueba sean balanceados (distinta iluminación, ángulos y una clase Fondo/Neutro) para demostrar cómo falla un modelo sesgado o manipulado.

#### 4.3.4 Límites físicos de seguridad operativa (*Fail-Safe* — tratamiento de riesgo físico, ISO/IEC 42001 / 23894)

Toda rutina en la que una inferencia visual controle los motores del robot DEBE incluir en su programa:

- un límite máximo de potencia o velocidad;
- una condición de parada de emergencia mediante el botón pulsador integrado o un sensor de distancia (referencia: sensor ultrasónico del mBot, con detención automática ante obstáculos a menos de 15 cm);
- pruebas en una superficie delimitada (pista en el suelo o mesa con barrera).

#### 4.3.5 Supervisión humana continua (*Human-in-the-Loop* — ISO/IEC 42001:2023)

Ningún sistema de visión artificial opera de forma autónoma sin la supervisión visual directa del instructor.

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

---

<!-- nav -->
[← Anterior: Privacidad de menores e IA](02-privacidad-menores-e-ia.md) | [Índice](../../README.es.md) | [Siguiente: Operación, cierre e incidentes →](04-operacion-cierre-e-incidentes.md)
