# seg-ubic-manual-r2 — el enlace usado vive hasta que su incidente se redondea

Worktree `/home/cesar/ai-worktrees/seg-ubic-manual`, rama `bugfix/anonimizar-ubicacion-manual`, base = HEAD actual (tras `23c608e5` y este plan). Sin push. Zona sensible (Ley 21.719). Corrige los tres hallazgos de la revisión de Fable a `seg-ubic-manual` (`.superpowers/minimax/seg-ubic-manual/revision-*.md`, la última).

## Diagnóstico

La regla de la ronda anterior es: «`manual` se redondea si el incidente es ciudadano **o tiene un enlace de ubicación usado**». La segunda mitad nunca se cumple en ninguno de los dos caminos:

1. **Supresión.** `Persona::anonimizar()` (`app/Models/Persona.php:267-272`) borra los `EnlaceUbicacion` **antes** de llamar a `redondearPosicionDelAfectado()`, y el `whereExists` ya no encuentra nada.
2. **Anonimización por plazo.** `purgarEnlacesVencidos()` (`app/Console/Commands/AnonimizarDenunciantes.php:156-161`) borra **todo** enlace vencido hace más de 30 días. Pero el redondeo llega al cerrar el plazo `despacho.denuncia_conservacion_dias` (180 por defecto, `:59`). Para entonces el enlace usado ya no existe.
3. **Tests.** u2 y u4 (`tests/Feature/AnonimizarDenunciantesTest.php:541`, `:575`) crean el enlace con `usado_en` en el pasado y `expira_en` en el futuro, una combinación imposible. Como la purga nunca lo toca, salen verdes sin probar el caso real.

**Decisión del arquitecto (cambio mínimo de retención).** Un enlace **usado** se conserva, con `ip_hash = null` desde los 30 días, hasta que su incidente entra en `cerradosAntesDe($corte)`. Se borra en la **misma** corrida en que su incidente se redondea; la purga ya corre después del redondeo en `handle()`. Lo que se conserva es solo el vínculo al incidente y sus fechas, sin dato personal. Los enlaces **no usados** se purgan como hoy.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reordena una transacción y se acota una consulta de purga.

## Tarea 1 — Supresión: redondear antes de borrar los enlaces

1. **Test primero (rojo)**, en `tests/Feature/PersonaTitularDeDatosTest.php`, **(s1)**:
   - Una persona con un incidente `origen = llamada`, `origen_ubicacion = manual`, coordenadas de 7 decimales y cancelado.
   - Un `EnlaceUbicacion` de ese incidente, con `usado_en` y `expira_en` coherentes (`usado_en` = hace 2 días, `expira_en` = `usado_en` + 15 min).
   - Tras `anonimizar()`, latitud y longitud quedan en 3 decimales **y** el enlace ya no existe.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual-r2 1 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/PersonaTitularDeDatosTest.php'`

2. **Implementación.** En `Persona::anonimizar()`, mover la llamada a `Incidente::redondearPosicionDelAfectado(...)` y su comentario a **antes** del borrado de `EnlaceUbicacion`, dentro de la misma transacción. Ajustar los comentarios: el redondeo necesita los enlaces y el borrado viene después.

Verificación (verde): el mismo Pest sin `--rojo`.

Commit: `fix(privacidad): la supresión redondea la posición antes de borrar los enlaces de ubicación`.

## Tarea 2 — Plazo: el enlace usado no se purga antes de que su incidente se redondee

1. **Tests primero (rojo)**, en `tests/Feature/AnonimizarDenunciantesTest.php`:
   - **Corregir u2 y u4:** enlace con `usado_en = now()->subDays(200)` y `expira_en = usado_en + 15 min`.
   - **(p1)** En u2, el incidente `llamada`/`manual` está cerrado hace 200 días con el plazo por defecto. Primero se corre el comando con el reloj en un momento en que el incidente **todavía** estaba dentro de plazo pero el enlace ya tenía más de 30 días vencido (`travelTo`). Después se corre con el reloj de hoy.
     - Tras la primera corrida: el enlace **existe** y su `ip_hash` es `null`.
     - Tras la segunda: las coordenadas quedan redondeadas **y** el enlace fue borrado.
   - **(p2)** Un enlace **no usado** vencido hace más de 30 días se purga como hoy, sin importar el estado de su incidente.
   - **(p3)** Un enlace usado de un incidente **abierto** (sin cierre) no se borra, y su `ip_hash` queda en `null` pasados los 30 días.
   - Ajustar el test de purga existente (`:93-108`) **solo** si choca con lo anterior, y anotarlo en `reporte.md`.

   Rojo: `verificar.sh seg-ubic-manual-r2 2 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php'`

2. **Implementación** en `purgarEnlacesVencidos(Carbon $corte)`, con el mismo `$corte` de `handle()`:
   - **Borrar** los enlaces vencidos hace más de 30 días que cumplan una de dos: `usado_en IS NULL`, **o** su incidente está en `Incidente::withTrashed()->cerradosAntesDe($corte)` (`whereIn` con subconsulta, sin SQL crudo).
   - **Además**, a los enlaces usados vencidos hace más de 30 días que **no** se borran, ponerles `ip_hash = null` con un `update`.
   - Actualizar el docblock (`:147-155`): el enlace usado es la única evidencia de que la posición `manual` la puso el vecino, así que vive hasta el redondeo de su incidente, sin `ip_hash` desde los 30 días.
   - Confirmar que en `handle()` la purga corre **después** de `redondearPosicionDelAfectado()`. Si no es así, reordenar.

Verificación (verde), en un solo comando: `… seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php`. Esta rama **no** tiene `tests/Feature/Privacidad`: no lo incluyas.

Commit: `fix(privacidad): el enlace de ubicación usado vive, sin ip_hash, hasta que su incidente se redondea`.

## Tarea 3 — CHANGELOG y doc

- Ajustar la entrada de `CHANGELOG.md` de la ronda anterior para que diga también el cambio de retención: el enlace usado se conserva sin `ip_hash` hasta la anonimización de su incidente.
- Si `docs/` describe la purga de enlaces a 30 días (`grep -rn "enlaces de ubicación\|enlace de ubicación" docs`), corregir esa línea.

Verificación: `verificar.sh seg-ubic-manual-r2 3 '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(privacidad): retención del enlace de ubicación usado`.

## Verificación final

- `verificar.sh seg-ubic-manual-r2 final '<el Pest verde de la Tarea 2>'`
- `verificar.sh seg-ubic-manual-r2 final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-ubic-manual-r2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**.

## Fuera de alcance

Enum nuevo, columnas nuevas, otros flujos, la UI, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión, con una decisión de retención del arquitecto documentada; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
