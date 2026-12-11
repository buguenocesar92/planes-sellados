# ferias-api-graneros: el antiabuso ya no descarta a quien tiene el reloj del teléfono adelantado (9-nov-2026)

Rama `hotfix/claude-antiabuso-reloj-20261109`, PR muni-graneros/ferias-api-graneros#57, merge `1474a9e` (18:24Z = 15:24 Chile).
Worktree `~/Dev/muni/.worktrees/api-antiabuso-reloj-20261109`. Plan sellado `.superpowers/minimax/antiabuso-reloj/plan.md` (1 tarea).
Veredicto del arquitecto (Codex): **APROBADO**.

## Qué se pidió
Daniel Torrealba reportó (14:07) que varias personas dicen inscribirse y no reciben correo ni aparecen en el registro.
El diagnóstico de las 14:29 encontró 10 descartes del filtro antibots que responden «Inscripción recibida» sin guardar nada.

## Diagnóstico
- `app/Http/Controllers/Ferias/InscripcionController.php:178-182`: si `pareceBoton($datos)` registra `descartada` y responde `exito()` (201 fingido).
- `InscripcionController.php:948-961` `pareceBoton`: honeypot `sitioWeb` no vacío, o `now()->getTimestampMs() - abiertoEn < ferias.tiempo_minimo_ms` (4000, `config/ferias.php:138`).
  `abiertoEn` es `Date.now()` del teléfono y se restaba del reloj del servidor: un teléfono adelantado daba diferencia negativa o pequeña y se descartaba a una persona real.
- `InscripcionController.php:1023-1036` `registrar(...)`: el log no decía el motivo del descarte.
- Caddy y Firestore cuadraban: no se perdieron escrituras; lo perdido es lo descartado (10 casos ese día).

## Qué se cambió
- `motivoDeDescarte()` reemplaza a `pareceBoton()`: decide la duración del llenado (`duracionMs`, medida por el formulario con `performance.now()`); sin ella se usa `abiertoEn`, pero una diferencia negativa ya no es sospechosa.
- El log `ferias.inscripcion` de un descarte lleva `motivo` (`honeypot` | `tiempo`), sin datos personales.
- `duracionMs` no se guarda en la inscripción. Compatible con el formulario anterior (sin `duracionMs`), por eso se despliega antes que el del formulario.
- Diff: 2 archivos, +96 -9 (`InscripcionController.php`, `tests/Feature/Ferias/InscripcionesApiTest.php`).

## Verificación (`verificacion.txt` del plan)
- Tests nuevos en `InscripcionesApiTest`: reloj adelantado, duración, duración inválida, motivo en el log; rojo antes, verde después.
- Suite completa: 3022 passed, 59 skipped. PHPStan nivel 8 sin errores. Pint OK.
- red-team-fuzzer y universal-pattern-detector: sin hallazgos altos (solo olores BAJO preexistentes).
- Nota de la revisión: `duracionMs` la manda el cliente y un bot podría mandar una enorme; no es riesgo nuevo (`abiertoEn` ya lo decidía el cliente). Las compuertas reales (App Check, honeypot, límite por IP) no se tocaron; rediseñar el antiabuso con un testigo emitido por el servidor quedó fuera de alcance.

## Estado en producción
- La CI de `main` falló sin causa en los jobs (run de Despliegue 42674930356 quedó `skipped`); se relanzó la CI y el Despliegue 42676594645 terminó `success` (4m42s, iniciado 15:43 Chile). Desplegado ~15:49 con salud 200.
- El formulario con `duracionMs` salió después (ver `venta-puestos-antiabuso-reloj.md`).

## Pendientes
- Rediseño del antiabuso con testigo emitido por el servidor (fuera de alcance).
- Medir en los próximos días cuántos descartes quedan en el log por `motivo`.
