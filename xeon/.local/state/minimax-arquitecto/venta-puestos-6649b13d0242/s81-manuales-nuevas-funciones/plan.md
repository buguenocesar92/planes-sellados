# s81 — Manuales en PDF con las funcionalidades nuevas, lo más detallado posible

## Diagnóstico

César pidió **manuales nuevos en PDF** que incluyan todas las funcionalidades nuevas, **lo más
detallado posible**. Los manuales que existen (`tutorial/manuales/`, y el paquete
`~/Dev/reports/muni/manuales-ferias-2026-11-04/`) son de la etapa anterior: no incluyen la matriz
de precios con procedencia, ni la exportación del historial en CSV, ni las exportaciones y
estadísticas que dejaron de fallar con los índices nuevos, ni el pago en línea.

**Lo que hay que documentar, y dónde va cada cosa:**

| Funcionalidad | Manual que le toca |
|---|---|
| La matriz de precios por sector, rango y procedencia; cómo se configura; los puestos sin precio | encargado, superadmin, vendedor, guía de cambios |
| La exportación del historial en CSV (quién puede, qué sale, qué NO sale) | superadmin, encargado, administración de la API, guía de cambios |
| Las exportaciones de padrón, recaudación y consolidado, y las estadísticas de la feria | superadmin, encargado, administración de la API, guía de cambios |
| La purga automática de las inscripciones que nadie confirmó | encargado, administración de la API, guía de cambios |
| El recordatorio previo por correo (apagado hasta que Jurídica apruebe el texto) | encargado, administración de la API, guía de cambios |
| El pago en línea con Webpay Plus (sandbox) | encargado, vendedor, vecino, administración de la API, guía de cambios |
| La lista de ferias del panel: las activas primero y el interruptor de las desactivadas | encargado, superadmin, vendedor |
| El aviso de que borrar un usuario no borra su cuenta de correo | superadmin, administración de la API |

**Los documentos son Markdown y se convierten a PDF** con el mismo método que los actuales: el
conversor `md2html.py` (Python, librería `markdown` 3.5.2) más la hoja de estilos, y después
`google-chrome --headless=new --no-sandbox --disable-gpu --no-pdf-header-footer
--allow-file-access-from-files --print-to-pdf=…`. El script recuperado está en
`/tmp/claude-1000/-home-cesar-Dev/cca7c72b-676c-407a-bff6-3e8f565437f4/scratchpad/md2html-manuales.py`.

## Patrones de diseño (Refactoring Guru)

**No.** Es documentación. Regla: un patrón sólo cuando resuelve un problema presente.
https://refactoring.guru/es/design-patterns

## Tarea 1: El contenido nuevo, en los manuales que le corresponden

Archivos: `demo/../tutorial/manuales/*.md` del worktree del tutorial
(`/home/cesar/Dev/muni/.worktrees/vp-s57-20261102/tutorial/manuales/`).

Para cada manual, **una sección nueva** (o ampliar la existente) con:

- **Qué es** y **para qué sirve**, en una frase.
- **Quién la usa**: los roles que la ven y los que no.
- **Paso a paso**, con los botones y las pantallas tal como se llaman en la aplicación.
- **Qué datos deja y cuáles no**: qué se guarda, qué se exporta y qué **no** sale nunca (RUT
  completo, datos del comprador).
- **Los errores que se pueden dar** y qué hacer en cada uno.
- **La diferencia con el sistema anterior**, cuando la haya (es lo que más le sirve a quien viene
  del otro).

La **guía de cambios** lleva además una tabla resumen de todo lo nuevo, con la sección donde está
detallado.

## Tarea 2: Los PDF

Los `.md` se convierten con el método de siempre (Tarea 0 de la guía).

- Los PDF se regeneran **sólo** de los manuales que cambiaron.
- Se comprueba con `pdfinfo` (páginas, A4) y `pdftotext` (que aparezcan las palabras clave del
  contenido nuevo y **no** aparezcan marcas internas como `POR PUBLICAR`).
- El aspecto debe ser el mismo que los PDF actuales: se abre una página al azar y se compara.

## Tarea 3: El paquete de entrega

- Se actualizan los `.md` y `.pdf` en `~/Dev/reports/muni/manuales-ferias-2026-11-04/`.
- Se regenera `~/Dev/reports/muni/manuales-ferias-2026-11-04.zip`.
- Se copia también a `~/Descargas/informes-ferias/`.

## Tarea 4: Verificación final

- Cada PDF abre, tiene páginas y su texto contiene lo nuevo.
- `unzip -t` del zip: sin errores.
- El `INDICE.md` del paquete nombra los manuales y lo que trae cada uno.

## Fuera de alcance

- No se cambian los manuales que no tienen nada nuevo.
- No se inventa comportamiento: lo que se documenta es lo que el código hace, y se cita el archivo.
- No se hace push ni despliegue en esta tarea.
- Commits sin atribución a IA.

PLAN_LISTO
