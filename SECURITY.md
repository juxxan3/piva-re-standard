# Política de seguridad

PIVA-RE es un estándar documental, no un software. Aun así, un control mal formulado o desactualizado puede dejar expuestos a estudiantes reales. Por eso tratamos estos hallazgos como asuntos de seguridad.

## Qué reportar

- **Fallos en controles técnicos recomendados:** un control que no mitiga el riesgo que declara, que puede eludirse o que introduce un riesgo nuevo (por ejemplo, una configuración de red o de cuentas insegura).
- **Desactualizaciones normativas:** una norma ISO/IEC citada que fue revisada, retirada o reemplazada, o una referencia de cláusula o control incorrecta.
- **Hallazgos de privacidad:** un flujo de datos de una plataforma o extensión de referencia que contradice lo que el estándar supone (por ejemplo, una extensión clasificada como local que envía imágenes a la nube).
- **Datos expuestos en este repositorio:** cualquier dato personal o configuración interna que se haya publicado por error.

## Cómo reportar

1. Usa el reporte privado de GitHub: pestaña **Security** → **Report a vulnerability** en https://github.com/juxxan3/piva-re-standard/security/advisories/new
2. Describe el control afectado (por ejemplo, 4.2.1), el escenario de riesgo, la evidencia o fuente y, si la tienes, una propuesta de corrección.
3. **No incluyas datos personales de menores ni datos internos de tu institución.** Describe el escenario con los marcadores del estándar.

Para fallos en un producto de un fabricante (por ejemplo, el *firmware* de un kit), repórtalo primero al fabricante. Aquí puedes reportar el impacto sobre los controles de PIVA-RE.

## Qué esperar

| Etapa | Plazo objetivo |
|---|---|
| Acuse de recibo | 7 días naturales |
| Evaluación inicial y clasificación | 30 días naturales |
| Corrección publicada (versión PARCHE o MENOR) | Según severidad; se informa al reportante |

Los hallazgos confirmados se documentan en [`CHANGELOG.md`](CHANGELOG.md) y, si el reportante lo desea, se le da crédito.

## Versiones con soporte

| Versión | Soporte |
|---|---|
| 1.0.x | Sí |
