# seg-ubic-manual-r4 — sólo la nota de la central prueba que el pin manual es del vecino

Worktree `/home/cesar/ai-worktrees/seg-ubic-manual`, rama `bugfix/anonimizar-ubicacion-manual`, base = HEAD actual (`1d384461`). Sin push. Zona sensible: datos personales (Ley 21.719).

## Datos de cliente: no

Ronda acotada por las observaciones no bloqueantes de la revisión 3 de `seg-ubic-manual-r3`
(`~/.local/state/minimax-arquitecto/seg-ubic-manual-d2c05bb81cc1/seg-ubic-manual-r3/revision-1.md`,
puntos 1 y 2). El slug `seg-ubic-manual` quedó con `base = HEAD` (su revisión 3 es la compuerta
mecánica «no hay cambios desde la base»): el trabajo real de las rondas siguientes vive en
`seg-ubic-manual-r2` y `seg-ubic-manual-r3`, y esta es la cuarta.

## Diagnóstico

1. **La nota que prueba el pin `manual` se busca sólo por texto y por `user_id` nulo.**
   `Incidente::redondearPosicionDelAfectado()` (`app/Models/Incidente.php:849`) Arma la rama del
   pin manual con tres `OR`: incidente ciudadano, enlace de ubicación usado, o la nota automática.
   El tercero (`app/Models/Incidente.php:864-870`) es un `orWhereExists` sobre `incidente_notas`
   que filtra **sólo** `user_id IS NULL` y `nota = GestorEnlacesUbicacion::NOTA_AUTOMATICA`.
2. **El vecino también escribe notas sin `user_id`.** `Incidente::agregarNotaDelVecino()`
   (`app/Models/Incidente.php:430`) crea la nota con `user_id = null` y `origen = vecino`
   (`app/Enums/OrigenDeNota.php`). Es lo que escribe el propio denunciante desde `/consultar`
   con su folio. Si ese texto coincide con `NOTA_AUTOMATICA`, el `EXISTS` la toma por la prueba
   del sistema y el pin que puso un operador en un incidente de otro origen se redondea como si
   fuera la casa del vecino. Impacto bajo (se pierde precisión de un incidente ya cerrado y fuera
   de plazo; no hay fuga), pero el criterio está mal: la prueba es «la nota que escribió la
   central», no «una nota sin autor».
   - El `EXISTS` sí puede distinguirlo: `incidente_notas.origen` existe desde la migración
     `database/migrations/2026_09_22_150000_agregar_origen_a_incidente_notas.php:23`
     (`default('central')`, y todo lo anterior quedó en `central`). La nota automática la escribe
     el sistema (`app/Services/Ubicacion/GestorEnlacesUbicacion.php:169`) sin `origen`, así que
     toma el default `central` del modelo (`app/Models/IncidenteNota.php`, `$attributes`).
     Las notas del vecino llevan `origen = vecino` (`app/Models/Incidente.php:434`).
3. **Los comentarios quedaron desfasados.** `app/Console/Commands/AnonimizarDenunciantes.php:31`
   describe las tres pruebas del pin manual y nombra sólo dos (ciudadano y enlace usado); y
   `:155` afirma que el enlace usado es «la única evidencia» de que la posición `manual` la puso
   el vecino, cuando desde la ronda 3 la nota automática también lo prueba (y es la que sobrevive
   a la purga del enlace).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se agrega una condición a una consulta que ya existe y se ajustan
comentarios. No hay objetos, ni jerarquía, niStrategy que justifique.

## Tarea 1 — La nota que cuenta es la de la central

1. **Tests primero (rojo)**, en `tests/Feature/AnonimizarDenunciantesTest.php` y
   `tests/Feature/PersonaTitularDeDatosTest.php`:
   - **(n4)** Incidente `llamada`, `origen_ubicacion = manual`, 7 decimales, cerrado fuera de
     plazo, con una nota **del vecino** (`agregarNotaDelVecino()`, o sea `user_id` nulo y
     `origen = vecino`) cuyo texto es exactamente `GestorEnlacesUbicacion::NOTA_AUTOMATICA`.
     Al correr `AnonimizarDenunciantes`, la latitud y la longitud **no** cambian.
   - **(n5)** Lo mismo por `Persona::anonimizar()` (supresión): persona con incidente `llamada`,
     `manual`, 7 decimales, cancelado, con la nota del vecino. Tras `anonimizar()`, la latitud y
     la longitud **no** cambian.
   - Deben fallar con el código de hoy (redondean de más) y pasar con el arreglo.

   Test n4 COMPLETO (en `tests/Feature/AnonimizarDenunciantesTest.php`, después de n2):

   ```php
   it('conserva el pin manual si la nota que lo prueba la escribió el vecino (n4)', function () {
       config(['despacho.denuncia_conservacion_dias' => 30]);

       $incidente = Incidente::factory()->create([
           'origen' => OrigenIncidente::Llamada, 'origen_ubicacion' => ProcedenciaUbicacion::Manual,
           'latitud' => -34.0664321, 'longitud' => -70.7297654, 'resuelto_en' => now()->subDays(31),
       ]);
       $incidente->agregarNotaDelVecino(GestorEnlacesUbicacion::NOTA_AUTOMATICA);

       $this->artisan('incidentes:anonimizar-denunciantes')->assertSuccessful();

       expect($incidente->refresh()->latitud)->toBe(-34.0664321)
           ->and($incidente->longitud)->toBe(-70.7297654);
   });
   ```

   Test n5 COMPLETO (en `tests/Feature/PersonaTitularDeDatosTest.php`, después de n3):

   ```php
   it('anonimizar conserva el pin manual si la nota la escribió el vecino (n5)', function () {
       $persona = Persona::factory()->create();
       $incidente = Incidente::factory()->for($persona)->create([
           'origen' => OrigenIncidente::Llamada, 'origen_ubicacion' => ProcedenciaUbicacion::Manual,
           'latitud' => -34.0664321, 'longitud' => -70.7297654,
           'estado' => EstadoIncidente::Cancelado, 'cancelado_en' => now()->subDay(),
       ]);
       $incidente->agregarNotaDelVecino(GestorEnlacesUbicacion::NOTA_AUTOMATICA);

       $persona->anonimizar();

       expect($incidente->refresh()->latitud)->toBe(-34.0664321)
           ->and($incidente->longitud)->toBe(-70.7297654);
   });
   ```

   Rojo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual-r4 1 --rojo '<PEST>'`
   Deben fallar n4 y n5.

2. **Implementación** en `app/Models/Incidente.php`, dentro del `orWhereExists` de las notas
   (`app/Models/Incidente.php:864-870`): agregar la condición de origen.

   ```php
   ->orWhereExists(
       fn ($nota) => $nota->selectRaw('1')
           ->from('incidente_notas')
           ->whereColumn('incidente_notas.incidente_id', 'incidentes.id')
           ->whereNull('incidente_notas.user_id')
           ->where('incidente_notas.origen', OrigenDeNota::Central)
           ->where('incidente_notas.nota', GestorEnlacesUbicacion::NOTA_AUTOMATICA),
   );
   ```

   - Con **query builder** y parámetro ligado; **sin** SQL crudo interpolado (lo exige el
     docblock de `redondearPosicionDelAfectado()`).
   - `OrigenDeNota::Central` es un enum con cast de string (`app/Enums/OrigenDeNota.php`), así que
     Laravel lo liga como `'central'`: el mismo valor que usa el resto del código
     (`app/Models/Incidente.php:625-631`, `app/Models/IncidenteNota.php:92`, que es el
     `scopeDeLaCentral()`).
   - Actualizar el docblock de `redondearPosicionDelAfectado()`: la nota que prueba el pin es la
     que escribe **la central** (la automática del enlace), no la del vecino.
   - **No** tocar `GestorEnlacesUbicacion`, ni el enum, ni la tabla, ni los flujos que crean notas.

Verificación (verde), en un solo comando: el Pest de arriba, sin `--rojo`.

Commit: `fix(privacidad): sólo la nota de la central prueba que el pin manual es del vecino`.

## Tarea 2 — Comentarios y CHANGELOG al día

- `app/Console/Commands/AnonimizarDenunciantes.php:31` (docblock de la clase): la lista de las
  tres pruebas del pin manual incluye la nota automática.
- `app/Console/Commands/AnonimizarDenunciantes.php:155` (docblock de `purgarEnlacesVencidos()`):
  el enlace usado ya no es «la única evidencia»; la nota automática de la central también lo es
  y es la que sobrevive a la purga.
- `CHANGELOG.md`, «Sin publicar → Seguridad», la viñeta «El pin que movió el propio vecino
  también se redondea al anonimizar»: aclarar que la nota que cuenta es la de la central.
- Sólo texto: no cambia ninguna aserción ni ninguna consulta.

Verificación: el Pest de la Tarea 1 más `tests/Feature/DocumentacionAlDiaTest.php`, en un solo
comando, con `verificar.sh seg-ubic-manual-r4 2 '<PEST + DocumentacionAlDiaTest>'`.

Commit: `docs(privacidad): la nota que prueba el pin manual es la de la central`.

## Verificación final

- `verificar.sh seg-ubic-manual-r4 final '<el Pest de la Tarea 2>'`
- `verificar.sh seg-ubic-manual-r4 final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-ubic-manual-r4 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

### Base de datos de los tests

**Sin Docker.** La MaríaDB local de este equipo (`127.0.0.1:3307`, `sistema_test`) corre el Pest:

```
<PEST> = ~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock env DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=3307 DB_DATABASE=sistema_test DB_USERNAME=root DB_PASSWORD= REDIS_HOST=127.0.0.1 REDIS_PASSWORD= APP_KEY='base64:+A0IapKPysnyJW1OnqAv4M04yBa1ztJGPm1iQZ7yXYs=' ./vendor/bin/pest tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php
```

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**.

## Fuera de alcance

Corregir datos en producción, el RAT o `decisiones-del-municipio.md` (lo decide César), el enum
`OrigenDeNota`, la tabla `incidente_notas`, el flujo de `/consultar`, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión. Crítico: Antigravity directo (cuenta 2, `agy2`, modelo
`gemini-4-neon-high`, bajo `flock ~/.cache/agy1.turno`); Copilot no está disponible en repos
municipales (cuota propia) y Codex no se usa como segunda casa.

**Por qué `ARQ_CRITICA_PLAN=0`:** la cadena de críticos por defecto (`copilot,deepseek,opus`) no
respondió: Copilot está vetado en repos municipales, DeepSeek también está vetado ahí (402 sin
saldo) y Opus no se llama desde una sesión MiniMax; `sellar` salió con «PLAN SIN CRÍTICA»
(rc=6). Con la autorización de César (10-dic-2026) para este carril, el plan se sella con
`ARQ_CRITICA_PLAN=0` y la crítica de otra casa (Antigravity directo) queda escrita abajo y en
`anexo-critica-r4.md`.

**Veredicto del crítico (Antigravity, `agy2` / `gemini-4-neon-high`, 11-dic-2026):**
`CRITICA: SIN_OBJECIONES`. Verificó contra el código real las rutas y líneas citadas, que la
columna `origen` está en `NOT NULL DEFAULT 'central'` (migración `2026_09_22_150000`), que las
notas automáticas —históricas y nuevas— quedan en `central` y por lo tanto el filtro no omite
ningún pin legítimo, que el enum se liga como parámetro preparado (`castBinding()`/`enum_value()`)
en Laravel 13, que n4 y n5 fallan en rojo hoy y que n1/n2/n3 impiden un falso verde. Único apunte
menor, corregido: la cita de `OrigenDeNota::Central` apuntaba a `IncidenteNota.php:86` (que usa
`Vecino`); la línea correcta es `:92` (`scopeDeLaCentral()`). La crítica completa queda en
`anexo-critica-r4.md`.

PLAN_LISTO
