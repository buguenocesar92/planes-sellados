Ya revisé el diff, los seis documentos, dos portadas de PDF, `ESTADO.md` y `verificacion.txt`. Dos puntos del plan no se cumplen.

## Lo que está bien
- **Pendiente de la revisión 1, resuelto:** la tarea 6 ya tiene sus verificaciones registradas con salida 0: el test completo, `red-team-fuzzer` y `universal-pattern-detector`.
- **Tarea 1:** `.github/workflows/instrumentos.yml` coincide con el plan, con `checkout` fijado por SHA. El script del repo es el mismo test de aceptación.
- **DRP:**
  - La tabla 4.2 coincide exactamente con el plan y la renumeración aparece en todos los textos que el plan fija: nota de la categoría 9, 5.3, 7.4, la tabla de oleadas y la nota de la oleada 5.
  - Las secciones 5.5 y 5.6 traen la frase de «distinto del sitio del servidor» y las metas se mantienen, con sus diferencias anotadas como brechas.
  - Están la clave de descifrado, las restauraciones en entorno aislado, la frase «el cifrado local puede continuar», la lección 13.1 sobre retención de versiones y quién gestiona la crisis (punto T4).
- **PCO:** la columna «Categoría DRP» sigue el mapeo fijo, la fila 20 está corregida y están la sección 5.6, «no recomienda el pago», la remisión a la sección 6.2 de la Política y la decisión sobre los RPO.
- **Riesgos:** R-11 a R-15 tienen sus celdas exactas y aparecen en 14.1 y 14.2. La agrupación de 14.3, el párrafo de prioridades, el texto sobre ejemplos genéricos y hallazgos reales, la sección 7.2 y su decisión pendiente cumplen el plan.
- **Inventario:** RED-07, HW-07 y NUB-06 dado de baja están bien, igual que las filas de 7.3, las siete celdas que pasan a «Crítica», las cifras de referencia y los textos de borrado seguro.
- **Política e Incidentes:** cumplen el plan. La Política no nombra el sistema financiero heredado.
- **PDF:** las portadas del PCO («Reservado / confidencial») y del Inventario («Uso interno») tienen la clasificación correcta.
- **Seguridad:** no aparecen IP, productos ni secretos, y no hay cambios fuera de alcance.

## CAMBIOS

1. **`instrumentos/3-plan-continuidad/documento.md:234`: el directorio sigue con revisión semestral (punto T6).** El bullet «**Semestral:** revisión del plan, roles, suplentes, directorio y kits» choca con la línea 228, que pide actualizarlo trimestralmente, y con el indicador de la línea 248, «directorio revisado en el último trimestre». El test no lo detecta porque ya no dice «cada seis meses», pero la incoherencia que T6 debía eliminar sigue ahí.
   **Corrección:** sacar «directorio» de ese bullet, que queda como «**Semestral:** revisión del plan, roles, suplentes y kits (Coordinador/a y Direcciones).», y agregar «**Trimestral:** revisión del directorio de contingencia y ante cada cambio de personal clave (Coordinador/a de Continuidad).». Después, regenerar el PDF del PCO con el comando del plan.

2. **`instrumentos/6-inventario-activos/documento.md:25`: la fila «Clasificación» no se reemplazó completa.** Hoy dice «Uso interno. El registro detallado (con identificadores reales) es un registro aparte, de clasificación reservada». El plan exige reemplazar el valor completo por «Uso interno».
   **Corrección:** dejar `| Clasificación | Uso interno |`. La aclaración sobre el registro detallado ya está en 7.1 (línea 111), así que no se pierde nada. Después, regenerar el PDF del Inventario con `--clasificacion "Uso interno"` y actualizar en `instrumentos/ESTADO.md` las palabras y páginas que cambien en ambos documentos.

VEREDICTO: CAMBIOS
