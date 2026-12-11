# Plan: correcciones de copilot-review (voucher + aviso v2), ronda 1

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD, commit por
tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push, sin tocar `.claude/`.
Verificación con `2>&1 | tee -a .superpowers/minimax/copilot-voucher-r1/verificacion.txt`: `make test`, PHPStan en el
contenedor, Pint, `PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`, `npm run test:js`, `composer audit`.

## Tarea 1 — Normas con introducción vacía
`app/Ferias/NormasComprobante.php:81-100,112-133`: si la intro está vacía, `aTexto()` omite esa línea y `desde()`
descarta siempre las dos primeras, perdiendo la primera norma. `desde()` debe tratar la 2ª línea como ítem si está
numerada (`^\d+\.`) y no como intro. Test de regresión en `tests/Unit/Ferias/NormasComprobanteTest.php`: ida y vuelta
`desde(aTexto(normas con intro ''))` conserva todos los ítems y la intro queda ''. Revisar si
`/tmp/ai-worktrees/venta-puestos-clon-firebase/app/src/lib/normasComprobante.js` tiene el mismo defecto y anotarlo en
la verificación (NO tocar ese repo).

## Tarea 2 — El contenido del PDF, probado
`tests/Feature/Ferias/VoucherCorreoTest.php:110-117` y `tests/Unit/Ferias/GeneradorPdfTest.php`: además de `%PDF-`,
verificar el TEXTO del PDF. Generar con compresión de streams desactivada (opción de dompdf, solo en el test o vía un
parámetro del generador) y buscar en los bytes, o agregar `smalot/pdfparser` como `require-dev` (versión fija sin
avisos en `composer audit`) y extraer el texto. Ambos tipos: contienen número, nombre de la feria y RUT parcial; NO
contienen el RUT completo, el teléfono ni el correo de la inscripción de prueba; el de puesto contiene sector y monto.

## Tarea 3 — Aviso v2 sin ambigüedad sobre terceros
`resources/aviso-privacidad-v2.txt` y `docs/aviso-privacidad-v2.txt` (idénticos): reemplazar el párrafo
«Destinatarios» por este, EXACTO:
`Destinatarios: no cedemos tus datos a terceros para fines propios. Se almacenan en servicios de Google (Firebase) y los correos se envían mediante Microsoft 365; ambos proveedores actúan solo como encargados del tratamiento, por cuenta y bajo instrucciones de la municipalidad.`
Recalcular `HASH_V2` (v2 aún no se publicó). Ajustar `tests/Unit/Ferias/AvisoPrivacidadTest.php:92` a la frase nueva.

## Fuera de alcance
Todo lo demás.

PLAN_LISTO
