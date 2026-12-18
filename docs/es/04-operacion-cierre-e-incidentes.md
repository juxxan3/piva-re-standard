# 04 · Operación, cierre e incidentes

> **PIVA-RE 1.0 · v1.1.0 · Edición Bilingüe (EN / ES) · Diciembre 2026** · Licencia [CC BY-SA 4.0](../../LICENSE) · 🌐 [English](../en/04-operations-teardown-and-incidents.md) | Español

Lo que hace el instructor al terminar cada sesión y cómo responde la institución ante un incidente.

Este documento es una vista temática del [protocolo completo](00-protocolo-completo.md). Conserva la numeración de cláusulas original para que las referencias cruzadas coincidan en ambas vistas.

## 4.4 Fase 4: Cierre de sesión y sanitización post-clase (ISO/IEC 27002, control 8.10)

Dado que los archivos de proyecto (por ejemplo, `.mblock`) y la caché del navegador pueden retener muestras de imágenes utilizadas durante el entrenamiento, al finalizar cada sesión el instructor ejecuta obligatoriamente el siguiente procedimiento de sanitización (ver [`checklist-cierre-aula.md`](../../templates/es/checklist-cierre-aula.md)):

#### 4.4.1 Cierre físico de cámaras

Deslizar la cubierta física de privacidad en el 100 % de las estaciones.

#### 4.4.2 Purga de artefactos y proyectos temporales

Eliminar los proyectos locales de prueba en las carpetas temporales y cerrar sesión, limpiando caché y datos locales del navegador o de la aplicación (por ejemplo, mBlock 5 web o de escritorio), mediante un *script* automatizado de cierre o un perfil de invitado o congelado (software de congelamiento de disco o cuenta estándar reiniciable).

#### 4.4.3 Verificación técnica de entregables

Si el estudiante desea llevarse su archivo de proyecto a casa, el instructor aplica un control verificable antes de exportarlo: comprueba la ausencia de bloques o modelos de imagen incrustados en el paquete del proyecto (o exporta únicamente la plantilla lógica de bloques, sin *dataset*), confirmando cero imágenes de rostros de compañeros.

#### 4.4.4 Restauración del hardware

Apagar los kits, desconectar baterías y cables USB, y confirmar el restablecimiento del *firmware* de fábrica al cierre de cada ciclo del curso.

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

---

<!-- nav -->
[← Anterior: Seguridad técnica del laboratorio](03-seguridad-tecnica-laboratorio.md) | [Índice](../../README.es.md) | [Siguiente: Gobernanza, AIIA y KPIs →](05-gobernanza-aiia-y-kpis.md)
