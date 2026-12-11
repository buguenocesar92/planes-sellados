# seg-tel-f5b-r7 — La marca de la bitácora solo existe si la auditoría quedó escrita, y el candado de rutas prueba el MFA real

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. Sin push.

## Diagnóstico (Codex, segunda casa sobre `f1185047...HEAD`)

1. **Carrera en la bitácora (alta).** `app/Http/Controllers/Consola/TranscripcionDeLlamadaEnSalaController.php:53` hace `Cache::add($llave)` **antes** del INSERT de `activity_log`. Una petición B concurrente ve la marca, omite la auditoría y devuelve el texto; si el INSERT de A falla después, el `Cache::forget` llega tarde: B expuso la transcripción sin registro. El test de `tests/Feature/Telefonia/TranscripcionEnLaSalaTest.php:256` es secuencial y no detecta la carrera.
2. **El candado no prueba el MFA de frontera (media).** El test de `TranscripcionEnLaSalaTest.php:171` comprueba `Authenticate` y `ExigirMetodoFuerte`, pero no `Muni\Mfa\Http\Middleware\ExigirSegundoFactor` (alias `mfa`, `routes/consola.php:76`). `ExigirMetodoFuerte` deja pasar una sesión sin segundo factor verificado (`app/Http/Middleware/ExigirMetodoFuerte.php:102`), así que un `withoutMiddleware('mfa')` accidental dejaría el test verde.

**Decisiones del arquitecto:**
- **(a)** Invariante: *si la marca existe, la auditoría ya está escrita*. El controlador hace: si `Cache::has($llave)` → no audita; si no → escribe `activity_log` y **solo después** `Cache::put($llave, true, 10 min)`. Si el INSERT lanza, no hay marca (nada que soltar) y la excepción sube: no se entrega texto. Bajo concurrencia dos peticiones pueden auditar las dos (filas duplicadas): se acepta, la bitácora sobra antes que falte. No se usa `Cache::lock` (agrega una espera en una ruta que se consulta cada segundo).
- **(b)** El test de rutas exige `ExigirSegundoFactor::class` en el middleware efectivo, y se agrega una prueba de comportamiento: un operador con MFA activo y sesión **sin** segundo factor verificado no recibe el texto.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es reordenar dos sentencias y endurecer tests.

## Tarea 1 — La marca solo tras la auditoría

1. En el controlador: reemplazar el bloque `Cache::add … try/catch` por `if (! Cache::has($llave)) { activity(...)->log(...); Cache::put($llave, true, now()->addMinutes(self::MINUTOS_ENTRE_BITACORAS)); }`. Sin `try/catch` (ya no hay marca que soltar). Comentario corto con la invariante.
2. **Tests** en `TranscripcionEnLaSalaTest.php`:
   - **invariante (determinista, reproduce la carrera):** registrar `Activity::creating(function () use ($llave) { expect(Cache::has($llave))->toBeFalse(); })` (o capturar el valor en una variable y asertar después) y hacer el GET: durante el INSERT la marca **no** existe. Con el código actual (add antes del INSERT) este test **falla**.
   - **concurrencia simulada:** poner en caché la marca de otro operador no afecta; y con la marca ausente, dos GET seguidos del mismo operador dejan exactamente **1** fila (la segunda ve la marca ya puesta tras la primera auditoría).
   - el test existente de fallo del INSERT (500, sin texto, y la siguiente consulta sí audita) sigue en verde; añadirle `expect(Cache::has($llave))->toBeFalse()` tras el 500.

**Rojo primero:** escribir el test de invariante, registrar con `--rojo` el comando de abajo; después el arreglo y verde con el comando idéntico.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r7 1 [--rojo] '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia'`

Commit: `fix(sala): la marca de la bitácora de la transcripción se pone solo después de escribir la auditoría`.

## Tarea 2 — El candado prueba el MFA de frontera

1. En el test `la ruta pasa por su propio limitador …` agregar `->and($middleware)->toContain(\Muni\Mfa\Http\Middleware\ExigirSegundoFactor::class)` (verificar el FQCN real en `vendor/` o en `tests/Feature/MfaDelPaqueteTest.php:58`; si `gatherRouteMiddleware` devuelve el alias `mfa`, aceptar alias o clase y documentar cuál).
2. **Prueba de comportamiento:** un operador con permisos de la sala, MFA configurado y la sesión **sin** el segundo factor verificado hace el GET de transcripción → no recibe 200 ni el texto (redirección o 403, según lo que haga `ExigirSegundoFactor` en peticiones JSON; asertar el código real y que el cuerpo no contiene el texto del fragmento). Seguir el patrón de sesión sin verificar de los tests existentes de MFA (`tests/Feature/MfaDelPaqueteTest.php`, `MfaTresMetodosAdopcionTest.php`).
3. **Mutación:** agregar temporalmente `->withoutMiddleware('mfa')` a la ruta en `routes/consola/llamadas.php`, registrar con `--rojo` que los dos tests fallan y restaurar con `git checkout -- routes/consola/llamadas.php`. No se commitea.

Verificación: la misma de la Tarea 1 con el número 2.

Commit: `test(sala): el GET de transcripción exige el segundo factor verificado`.

## Verificación final

- `verificar.sh seg-tel-f5b-r7 final '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia tests/Feature/Consola tests/Unit'`
- `verificar.sh seg-tel-f5b-r7 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r7 final '~/bin/carga-segura seg-f5b-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f5b-r7 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r7 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- Si un test **ajeno** vence por tiempo, repetir una vez; si sigue fallando, anotar y detenerse sin tocarlo.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`. La mutación temporal no se commitea.
- Solo se tocan el controlador de F5b y `TranscripcionEnLaSalaTest.php`.

## Fuera de alcance

`RegistroDeLecturas` (tiene el mismo orden add-antes-del-INSERT; se anota para otra rama), el limitador, el frontend, push, PR y merge.

## Crítica del plan

Responde a Codex con decisiones del arquitecto. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus todo F5b (base `ac32c474`) y Codex confirma.

PLAN_LISTO
