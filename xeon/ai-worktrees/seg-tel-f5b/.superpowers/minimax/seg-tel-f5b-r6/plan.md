# seg-tel-f5b-r6 — La transcripción no gasta el cupo de las acciones de la sala, y la bitácora no se silencia si falla

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. Sin push.

## Diagnóstico (Codex, segunda casa sobre `f1185047...HEAD`)

1. **El cupo compartido.**
   - `resources/js/consola/sala/transcripcionEnVivo.ts:53` lanza un GET por cada aviso nuevo y solo excluye pedidos dentro de la misma llamada.
   - El grupo de la consola aplica `throttle:consola` (`routes/consola.php:74`), definido en `app/Providers/AppServiceProvider.php:~747` como 120 por minuto por usuario.
   - Seis llamadas con un fragmento cada 3 s consumen ese cupo y dejan en 429 acciones críticas como registrar o despachar. La entrada de transcripciones admite 300 por minuto, así que el escenario es posible.
2. **La bitácora silenciada.** `TranscripcionDeLlamadaEnSalaController.php:~50` pone la marca en caché **antes** de escribir `activity_log`. Si el INSERT falla, la marca queda puesta y durante 10 minutos las consultas devuelven el texto sin dejar registro. El patrón correcto ya existe en `app/Support/Trazabilidad/RegistroDeLecturas.php:93-97`: un `catch` que hace `Cache::forget($llave)`.

**Decisiones del arquitecto:**
- **(a)** La ruta del GET de transcripción **sale** de `throttle:consola` y usa un limitador propio, `consola-transcripcion`: 240 por minuto por usuario, definido en `AppServiceProvider` junto a `consola`, por la misma razón de `route:cache`. Así la transcripción nunca puede dejar sin cupo a registrar o despachar.
- **(b)** Además, el cliente junta los avisos: como máximo un GET por llamada por segundo. Los avisos que llegan mientras tanto se resuelven con un solo pedido al terminar la ventana. Se mantiene la guarda de progreso de la r4.
- **(c)** La bitácora sigue el patrón de `RegistroDeLecturas`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es configuración de un limitador, un temporizador de agrupamiento en una función existente y un `try/catch` que copia un patrón del repo.

## Tarea 1 — Limitador propio

1. `RateLimiter::for('consola-transcripcion', …)` en `AppServiceProvider`: 240 por minuto por usuario y 30 por minuto por IP para invitados, igual que `consola`.
2. En `routes/consola/llamadas.php`, la ruta `sala.llamada.transcripcion` hace `->withoutMiddleware('throttle:consola')->middleware('throttle:consola-transcripcion')`.
   - Comprobar con `route:list --json` o con un test que la ruta **no** tenga `throttle:consola` y **sí** tenga `throttle:consola-transcripcion`.
   - Comprobar también que conserva auth, MFA y sesión.

**Tests:**
- agotar `consola-transcripcion` (con `RateLimiter::hit` o con 241 peticiones) da 429 en el GET de transcripción, **y una acción de la sala con `throttle:consola`** (por ejemplo, `GET sala.llamada`) sigue respondiendo 200;
- el limitador sobrevive a `route:cache`, siguiendo el patrón de `LimitadorDeLaConsolaSobreviveALaCacheDeRutasTest`;
- la ruta conserva el middleware de auth y MFA.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r6 1 [--rojo] '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia tests/Feature/Consola'`

Commit: `fix(sala): la transcripción tiene su propio límite y no deja sin cupo a registrar ni despachar`.

## Tarea 2 — Bitácora que no se silencia

En el controlador, envolver la escritura de `activity_log` en `try/catch (Throwable)`. Si falla, `Cache::forget` de la marca y se relanza la excepción, como en `RegistroDeLecturas.php:93-97`. La respuesta con el texto **no** se entrega si la bitácora falla.

**Test:** simular el fallo del registro (por ejemplo, con un `Activity::creating` que lance). La primera consulta da 500 y no entrega el texto. Después, con el registro funcionando, la segunda consulta **sí** escribe la bitácora.

Verificación: la misma de la Tarea 1 con el número 2.

Commit: `fix(sala): si la bitácora de la transcripción falla, la marca se libera y no se entrega el texto`.

## Tarea 3 — Agrupar avisos en el cliente

1. En `transcripcionEnVivo.ts`:
   - por llamada, como máximo un GET por segundo (`setTimeout` o un reloj inyectable para los tests);
   - un aviso que llega dentro de la ventana solo actualiza `seguimiento.anunciada`, y al cerrarse la ventana sale **un** pedido si todavía hay algo pendiente;
   - se mantienen la guarda de progreso, la de llamada ajena y la de un pedido en vuelo de la r4.
2. **Tests Vitest con timers falsos:**
   - 10 avisos de la misma llamada en 900 ms producen un solo GET, y al pasar 1 s, uno más si quedó algo pendiente;
   - 6 llamadas con avisos cada 3 s durante 60 s producen como máximo 6 × 21 pedidos. Se aserta que el total queda ≤ 130;
   - siguen en verde los tests de la r4.

Verificación:
- `verificar.sh seg-tel-f5b-r6 3 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r6 3 '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`

Commit: `fix(sala): el seguidor junta avisos y pide como máximo una vez por segundo por llamada`.

## Verificación final

- `verificar.sh seg-tel-f5b-r6 final '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia tests/Feature/Consola tests/Unit'`
- `verificar.sh seg-tel-f5b-r6 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r6 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r6 final '~/bin/carga-segura seg-f5b-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f5b-r6 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r6 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- Si un test **ajeno** vence por tiempo, repetir una vez; si sigue fallando, anotar y detenerse sin tocarlo.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- No tocar archivos ajenos a F5b, salvo `AppServiceProvider` (el limitador nuevo) y las rutas de F5b.

## Fuera de alcance

El limitador `consola` existente, la entrada de transcripciones (`throttle:telefonia-transcripcion`), push, PR y merge.

## Crítica del plan

Responde a Codex con decisiones del arquitecto. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus todo F5b (base `ac32c474`) y Codex confirma.

PLAN_LISTO
