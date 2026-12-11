# ESTADO dte-redactor-lista-blanca (abierto el 2026-12-09, sin prioridad)

- **Origen:** decisión de dev-8e (9-dic), al cerrar `dte-redactor-datos-personales`. Las rondas 10 a 14 de crítica encontraron una codificación nueva cada vez (base64 suelto, partido en líneas, Base64URL…). Este slug cierra ese ciclo por diseño.
- **Objetivo:** cambiar el redactor del spike DTE D0 de una lista negra a una lista blanca. Las fixtures de `out/` guardan solo los campos permitidos, y todo lo demás se guarda como resumen con su hash (`[RESUMEN sha256=… bytes=…]`). Así, una codificación que no se previó ya no puede filtrar datos.
- **Zona sensible:** sí. Son datos personales (Ley 21.719) y las fixtures se publican como artefacto.
- **Depende de** `dte-d0-ci` y de `dte-redactor-datos-personales`.
- **Estado:** solo abierto. No hay plan. Falta definir la lista de campos permitidos por respuesta de OpenFactura (estado, folio, TrackID, códigos de error…) y cómo se resume lo demás.
