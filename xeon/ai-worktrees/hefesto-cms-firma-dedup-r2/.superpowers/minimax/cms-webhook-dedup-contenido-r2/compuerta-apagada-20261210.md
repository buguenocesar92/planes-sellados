# Compuerta de entrega apagada (10-dic-2026, arquitecto Opus)

`revisar` (revision-1) salió 2 solo por dos pares mecánicos: los «motivo» LITERALES de las Tareas 1 y 5 (exit 1).
Causa: error de forma del plan sellado. La salida de Pest capturada trae colores ANSI (entre `Tests:` y `1 failed`) y
recorta el nombre del caso en la línea `FAILED` (diagnóstico en `bloqueo-1-resuelto.md`, medido con `cat -v`).
La causa del rojo SÍ era la prevista: las variantes corregidas (`--colors=never`, `COLUMNS=300`, sin ANSI, mismo
patrón) quedaron registradas en verde (`cfd2-firma-develop-motivo-2`, `cfd2-astro5-motivo-2`), según
`instruccion-arquitecto-20261210.md`. El resto de la evidencia está en verde. Se repite `revisar` con
`ARQ_COMPUERTA_ENTREGA=0` para la revisión de fondo de Opus.
