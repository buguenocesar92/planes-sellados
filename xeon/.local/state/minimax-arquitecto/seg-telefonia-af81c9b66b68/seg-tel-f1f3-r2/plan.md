# seg-tel-f1f3-r2 — hallazgos de Codex (segunda casa) sobre F1-F3

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`, base = HEAD actual (después de `seg-tel-f3b`). Sin push. Fuente: `/home/cesar/ai-worktrees/_logs/codex2-codex-f1f3.md`.

Los hallazgos 1 y 2 de Codex (geocerca y redondeo de la ubicación manual) son **falsos positivos**: Codex comparó con `git diff origin/develop..HEAD` (dos puntos) y la rama no tiene #392 ni #398, que entraron a develop después. Al fusionar develop quedan los de develop. **No** se tocan en esta ronda.

## Diagnóstico

1. **El limitador se elude con firmas inválidas.**
   - `routes/telefonia.php:29` aplica `[VerifyTelefoniaHmac::class, 'throttle:telefonia']`: el HMAC va antes, así que todo rechazo temprano escapa al límite.
   - `app/Http/Middleware/VerifyTelefoniaHmac.php:83-86` gasta el nonce en caché (`Cache::add`) **antes** de comprobar la firma. Un origen de la red permitida puede llenar la caché con nonces únicos de firma falsa, sin límite.
   - Lo mismo aplica a cualquier ruta de este grupo, incluida `/transcripcion` en la rama F5, que hereda este archivo.
2. **`llamadas_1511` no tiene plazo de conservación.** La migración `database/migrations/2026_11_30_160000_crear_llamadas_1511.php:16` guarda el teléfono cifrado y su índice ciego, y no existe purga ni anonimización.
3. **La idempotencia del alta no cubre el borrador.** `app/Services/Despacho/RegistroDeIncidenteEnSala.php:35` guarda la clave 10 min (`MINUTOS_DE_LA_CLAVE`), pero el borrador conserva `clave_de_envio` hasta 2 horas (`resources/js/consola/sala/borradorDeRegistro.ts:20`). Si una respuesta se pierde y el alta se reintenta pasados los 10 minutos, se crea un segundo incidente.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reordena el middleware, se agrega un comando de purga con el molde de los existentes y se cambia una constante.

## Tarea 1 — Throttle primero y nonce después de la firma

1. **Tests primero (Pest, `tests/Feature/Telefonia`):**
   - **(r1)** Con el cupo de `telefonia` agotado, una petición con firma **inválida** recibe 429, no 401. Esto prueba que el throttle va antes.
   - **(r2)** N+1 peticiones con firma inválida desde la misma red: la N+1 da 429.
   - **(r3)** Una firma inválida **no** deja nonce en caché: después, la misma cabecera `X-Nonce` con firma válida se acepta.
   - **(r4)** El anti-replay sigue en pie: una petición válida repetida idéntica da 401 la segunda vez.
   - **(r5)** Una carrera de dos peticiones válidas con el mismo nonce: solo una pasa. Se garantiza con `Cache::add` atómico después de validar la firma.
2. **Implementación:**
   - en `routes/telefonia.php:29`, `['throttle:telefonia', VerifyTelefoniaHmac::class]`; si hay un `throttle:telefonia-transcripcion` en otra rama, se deja como está;
   - en el middleware, calcular y comparar la firma con `hash_equals` **antes** de `Cache::add` del nonce;
   - actualizar el comentario de las líneas 81-82 con el porqué del nuevo orden: la firma no se puede falsificar, y el nonce gastado después de validarla sigue impidiendo el reenvío.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r2 1 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia'`

Commit: `fix(telefonia): el límite de la API va antes de la firma y el nonce se gasta solo con firma válida`.

## Tarea 2 — Plazo de conservación de las llamadas del 1511

1. **Tests primero (Pest):**
   - **(p1)** `telefonia:purgar-llamadas` borra las `llamadas_1511` **sin incidente** finalizadas o no contestadas hace más de `config('telefonia.llamadas_dias')` (180 por omisión, en el archivo de config y no en el entorno, con un comentario «MECANISMO, no la decisión», igual que `despacho.audio_dias`).
   - **(p2)** Una llamada **con incidente** vinculado no se borra por este plazo. Se anonimiza, es decir, se ponen en null el teléfono cifrado y su índice ciego, cuando `AnonimizarDenunciantes` anonimiza ese incidente. Agregarlo a ese comando con su test.
   - **(p3)** Las llamadas en curso (timbrando o contestadas) nunca se purgan.
   - **(p4)** El comando queda programado a diario (test sobre el schedule, con el molde de los otros comandos de purga).
   - **(p5)** El comando no imprime números ni datos personales: solo conteos.
2. **Implementación:** el comando, la clave de config, el cambio en `AnonimizarDenunciantes` y la entrada en `routes/console.php` o donde el repo programe sus purgas.

Verificación: `verificar.sh seg-tel-f1f3-r2 2 [--rojo] '<el Pest de la Tarea 1>'`

Commit: `feat(telefonia): las llamadas del 1511 sin incidente se purgan a los 180 días y las vinculadas se anonimizan con su incidente`.

## Tarea 3 — La idempotencia del alta dura lo mismo que el borrador

1. **Test primero (Pest, el test existente de `RegistroDeIncidenteEnSala`):**
   - **(i1)** Con `travel(119)->minutes()`, un reintento con la misma `clave_de_envio` devuelve el mismo incidente, sin segundo folio.
2. **Implementación:** `MINUTOS_DE_LA_CLAVE = 150`, por encima de las 2 horas del borrador, con un comentario que lo ate a `borradorDeRegistro.ts:20`. Agregar un test que lea los dos valores y falle si la clave dura menos que el borrador. El TS se lee como texto con una regex, igual que otros tests del repo que leen archivos.

Verificación: `verificar.sh seg-tel-f1f3-r2 3 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia tests/Feature/Despacho'`. Si el test del alta vive en otra carpeta, agregarla al final del comando.

Commit: `fix(sala): la clave de envío del alta vale 150 minutos, más que el borrador de 2 horas`.

## Tarea 3b — Carrera del alta y test de MFA (Codex sobre #400, 30-nov)

Fuente: `/home/cesar/ai-worktrees/_logs/codex2-codex-400.md`, ítems 3 y 5. Los ítems 1, 2, 4 y 6 son falsos positivos por la base del diff: la rama no toca esos archivos.

1. **Carrera:** `RegistroDeIncidenteEnSala.php:47` toma un candado de 15 s que no se renueva, y la clave idempotente se guarda recién en la línea 70, después de crear y emitir. Si la transacción o la emisión síncrona duran más que el candado, una segunda petición crea un duplicado.
   - **Test (i2):** simular un alta lenta (un `Event::listen` o el doble de la emisión que duerma más que el candado, o un candado inyectable con TTL corto en el test) y una segunda petición con la misma clave durante la espera. Debe dar el mismo incidente o un 409, **nunca** un segundo folio.
   - **Implementación:** reservar la clave idempotente **antes** de crear, dentro del candado, con un marcador «en curso» que una segunda petición respeta (409 «el registro ya está en curso»). Al terminar, se reemplaza por el id del incidente. Tras un fallo, el marcador se borra en `finally`. Un TTL del candado ≥ el tiempo máximo razonable del alta (por ejemplo 60 s) es solo un respaldo, no la garantía.
2. **Test de MFA (`tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php:146`):** hoy acepta 302, 401, 403 o 423.
   - Debe exigir la respuesta específica del middleware de MFA: la redirección exacta al desafío o el estado que use el repo, comprobado contra el middleware real.
   - Agregar un caso positivo: tras superar el factor, la misma petición registra.

Verificación: la misma de la Tarea 3, registrada como `tarea=3` (`verificar.sh seg-tel-f1f3-r2 3 [--rojo] '<Pest de la Tarea 3>'`). **Nota del arquitecto (ronda 4):** `verificar.sh` solo acepta tareas numéricas; la exigencia de un bloque `3b` era un defecto del plan. Los rojos de i2 y del MFA y su verde registrados como `tarea=3` cumplen esta tarea. Si el test de la consola vive en `tests/Feature/Consola`, agregar esa carpeta al final del comando.

Commit: `fix(sala): la clave del alta se reserva antes de crear el incidente; el test de MFA exige el rechazo exacto`.

## Tarea 4 — Docs

`CHANGELOG.md` y `docs/DESPLIEGUE.md`: el plazo de 180 días de las llamadas, el orden throttle → firma, y la nueva duración de la clave del alta.

Verificación: `verificar.sh seg-tel-f1f3-r2 4 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/DocumentacionAlDiaTest.php'`

## Verificación final

- `verificar.sh seg-tel-f1f3-r2 final '<el Pest de la Tarea 3>'`
- `verificar.sh seg-tel-f1f3-r2 final '~/bin/carga-segura seg-tel-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f1f3-r2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. **Nunca** editar `verificacion.txt` a mano. No tocar el entorno `seg-f3env` ni Asterisk.

## Fuera de alcance

La geocerca y la ubicación manual (falsos positivos), la UI, F5, push, PR y merge.

## Crítica del plan

Correcciones de la segunda casa (Codex); se sella con ARQ_CRITICA_PLAN=0. Construye Codex y revisa Opus.

PLAN_LISTO
