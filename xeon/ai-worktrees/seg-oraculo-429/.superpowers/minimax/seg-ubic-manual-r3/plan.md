# seg-ubic-manual-r3 — las filas cuyo enlace ya se purgó en producción también se redondean

Worktree `/home/cesar/ai-worktrees/seg-ubic-manual`, rama `bugfix/anonimizar-ubicacion-manual`, base = HEAD actual. Sin push. Zona sensible (Ley 21.719). Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-ubic-manual.md`) y observaciones de Fable a `seg-ubic-manual-r2`.

## Diagnóstico

1. **[ALTO para esta rama] Las filas de producción ya purgadas no se redondean nunca.** El enlace de ubicación ya está en `origin/main`, y producción viene borrando los enlaces usados a los 30 días.
   - Un incidente `llamada` o `radio` en que el vecino movió el pin por el enlace queda `manual`. Si su enlace ya se purgó, nunca cumple el `EXISTS` de `Incidente::redondearPosicionDelAfectado()` (`app/Models/Incidente.php` ~`:854`), así que no se redondea.
   - El CHANGELOG (`:18`) promete lo contrario.
   - **Rastro que sobrevive:** al aplicar la ubicación del enlace, `GestorEnlacesUbicacion.php:169` crea una nota del incidente con el texto fijo `NOTA_AUTOMATICA` (`:33`) y `user_id = null`. Esa nota no se purga.
2. **[Menor]** No hay test de que se borre el enlace usado de un incidente cerrado fuera de plazo que **no** se redondea (cámara o `geocodificada`). Lo correcto es borrarlo igual: en u4 (`tests/Feature/AnonimizarDenunciantesTest.php` ~`:576`) el enlace de cámara debe quedar borrado, y no se comprueba.
3. **[Menor]** Comentarios y título que contradicen la regla nueva:
   - el título del test en `AnonimizarDenunciantesTest.php:93`;
   - el comentario de `:85-92` («un enlace consumido no aporta nada»);
   - el docblock de `app/Models/Persona.php:245-246` («los borra igual, sólo que por vencimiento»).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se amplía la condición de una consulta y se ajustan comentarios.

## Tarea 1 — La nota automática del enlace cuenta como prueba

1. **Investigar primero.** Mirar cómo se guarda `incidente->notas()`: modelo, tabla y si la columna `nota` va cifrada (`EncryptedSeguro`, `CifradoCast` u otro cast).
   - **Si se puede consultar por texto:** la condición pasa a
     `manual AND (origen = ciudadano OR EXISTS enlace usado OR EXISTS nota del incidente con user_id IS NULL y nota = NOTA_AUTOMATICA)`.
     Para usar la constante sin duplicar el texto, hacerla `public const` en `GestorEnlacesUbicacion`, o moverla a un lugar común, y referenciarla.
   - **Si va cifrada y no se puede consultar:** **no** inventar otro criterio. Anotarlo en `reporte.md` y pasar a la Tarea 1b.
2. **Tests (rojo primero)**, en `tests/Feature/AnonimizarDenunciantesTest.php`:
   - **(n1)** Incidente `llamada`/`manual` cerrado fuera de plazo, **sin** enlace y con la nota automática (`user_id` null, texto exacto). Se redondea.
   - **(n2)** El mismo incidente con una nota de **operador** (`user_id` no nulo) con ese mismo texto. **No** se redondea: el texto lo pudo escribir un humano.
   - **(n3)** Lo mismo que n1 vía `Persona::anonimizar()`, en `tests/Feature/PersonaTitularDeDatosTest.php`.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual-r3 1 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php'`

**Tarea 1b, solo si la nota no se puede consultar.** Corregir el CHANGELOG y el docblock de `redondearPosicionDelAfectado()`. Deben declarar el residuo con exactitud: los incidentes `llamada`/`radio` con pin movido por enlace, cuyo enlace producción ya purgó, quedan sin redondear. Agregar un test que **documente** ese residuo, con el nombre «residuo declarado».

Verificación (verde): el mismo Pest sin `--rojo`.

Commit: `fix(privacidad): la nota automática del enlace también prueba que la posición manual es del vecino` (o, en 1b, `docs(privacidad): residuo declarado de posiciones manuales anteriores al arreglo`).

## Tarea 2 — Test del borrado y comentarios al día

- En u4, agregar `expect(EnlaceUbicacion::whereKey($enlace->id)->exists())->toBeFalse()` tras la corrida. Además, un test **(g1)**: un incidente `geocodificada` cerrado fuera de plazo con un enlace usado vencido hace más de 30 días. Las coordenadas **no** cambian y el enlace se borra.
- Retitular el test de `:93` y reescribir el comentario de `:85-92` y el docblock de `Persona.php:245-246` según la regla actual. Solo texto, sin cambiar aserciones.
- Ajustar la línea del CHANGELOG para que diga exactamente lo que hace la rama, incluida la nota automática si la Tarea 1 la usó.

Verificación: el Pest de la Tarea 1 más `tests/Feature/DocumentacionAlDiaTest.php`, en un solo comando, con `verificar.sh seg-ubic-manual-r3 2 '…'`.

Commit: `test(privacidad): el enlace usado de un incidente fuera de plazo se borra aunque no se redondee; comentarios al día`.

## Verificación final

- `verificar.sh seg-ubic-manual-r3 final '<el Pest de la Tarea 2>'`
- `verificar.sh seg-ubic-manual-r3 final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-ubic-manual-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Esta rama **no** tiene `tests/Feature/Privacidad`.

## Fuera de alcance

Corrección única de datos en producción, el RAT o `decisiones-del-municipio.md` (lo decide César), enum o columnas nuevas, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
