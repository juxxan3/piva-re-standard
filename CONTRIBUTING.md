# Cómo contribuir a PIVA-RE

Gracias por ayudar a mejorar este estándar. PIVA-RE es útil solo si funciona en aulas reales, así que las contribuciones de docentes, responsables de TI, especialistas en privacidad y estudiantes de ciberseguridad son bienvenidas.

## Antes de escribir: regla de cero datos personales

> **No publiques datos personales de menores ni configuraciones internas de tu institución** en *issues*, *pull requests*, discusiones ni archivos adjuntos.

Esto incluye, sin excepción:

- nombres, fotos, voces, capturas de pantalla o archivos de proyecto de estudiantes;
- nombres reales de colegios, del personal o de familias;
- nombres de redes Wi-Fi o VLAN, direcciones IP, segmentos de red, dominios internos, cuentas de estación o contraseñas;
- bitácoras reales de aula o de incidentes.

Usa siempre los marcadores del estándar (`[INSTITUCIÓN]`, `[RED-LAB-AISLADA]`, `[SUBRED-AULA]`, `[CUENTA-ESTACION-AULA]`, `[RESPONSABLE-PRIVACIDAD]`, `[DIRECCIÓN-ACADÉMICA]`, `[DOMINIO-INSTITUCIONAL]`). Si una contribución contiene datos reales, se cerrará y se pedirá su eliminación.

Para reportar una debilidad en un control, no abras un *issue* público: sigue la [política de seguridad](SECURITY.md).

## Qué tipo de contribuciones aceptamos

| Tipo | Qué incluir |
|---|---|
| **Mejoras técnicas** | El control o la cláusula afectada (por ejemplo, 4.2.4), el problema, la propuesta y la norma o fuente que la respalda. |
| **Adaptaciones por país o legislación** | Un anexo nuevo que relacione los requisitos de PIVA-RE con la ley de protección de datos o de menores aplicable, citando la norma legal oficial y su fecha. No modifica el texto base. |
| **Traducciones** | Una carpeta por idioma (por ejemplo, `docs/en/`) que mantenga la numeración de cláusulas. El texto en español es la versión de referencia. |
| **Casos de estudio** | Experiencias de adopción totalmente anonimizadas: tipo de institución, nivel educativo, kits usados, qué funcionó y qué no. |
| **Plataformas de referencia** | Nuevas filas para el Anexo A, con enlace a la documentación oficial del fabricante. |

## Proceso

1. Abre un *issue* que describa la propuesta antes de trabajar en cambios grandes.
2. Haz un *fork*, crea una rama descriptiva (por ejemplo, `mejora/4.2.4-ble`) y envía un *pull request*.
3. Si cambias un requisito, actualiza a la vez `docs/00-protocolo-completo.md` y la vista temática que lo contiene, para que el texto sea idéntico en ambos.
4. Añade una entrada en la sección `[Sin publicar]` de [`CHANGELOG.md`](CHANGELOG.md).
5. Verifica que los enlaces relativos funcionan y que no hay datos personales.

## Estilo

- Español neutro técnico, en UTF-8.
- Usa DEBE, DEBERÍA y PUEDE con el significado definido en el prefacio del protocolo.
- Cita las normas con su número y año exactos (por ejemplo, ISO/IEC 27002:2022, control 8.22) y no copies texto de normas ISO/IEC: resume con tus palabras.
- Mantén el marco agnóstico de hardware: describe la función (cámara, enlace inalámbrico, archivo de proyecto) y usa los productos solo como ejemplos.

## Licencia de las contribuciones

Al enviar una contribución aceptas que se publique bajo la licencia del proyecto, [CC BY-SA 4.0](LICENSE).
