<!-- crítica: claude (claude-fable-5-2), 2026-11-30T15:15:12-03:00 -->
El plan corrigió casi todo lo de la ronda 2, pero quedan seis objeciones; las dos primeras pueden dar un resultado falso o un bloqueo seguro.

**Confirmado contra el código, sin objeción:**
- BASE es correcta: la rama y `origin/develop` apuntan a `86fe72633612b1b7d0d72a2062ab05372c81daef` (leído de las refs).
- `composer.json:7-11`, `.gitignore:2` y `ci.yml:30,45,48,51,54,60,82` dicen lo que el plan cita.
- `CHANGELOG.md:5` trae `## [0.3.0] - 2026-10-16` una sola vez; el bloque de la Tarea 3 añade 6 líneas, que es lo que exige su `numstat`.
- El hook está activo (`core.hooksPath = .githooks`) y con solo `CHANGELOG.md` preparado termina en `.githooks/pre-commit:36` tras gitleaks.
- La compuerta no pide escáneres para `*.md` (`comprobar-entrega.sh:154`) y los bloques rojos no cuentan (`:111`), así que rotular el Paso 0 como `1` no rompe nada.
- No hay `composer.lock` ni `vendor/` en el worktree, y existen el lock del checkout principal, `composer.phar` y `/home/cesar/Dev/scripts/sesion`.

## Objeciones

1. **`audit-cero.sh` puede dar «cero avisos» sin haber auditado.**
   - `audit-cero.sh:8` descarta stderr y no mira el código de salida de composer; `:16-26` decide solo por la clave `advisories`.
   - Si composer devuelve JSON con `advisories` vacío porque no alcanzó el repositorio de avisos, el script sale 0. Qué hace Composer 2.11 en ese caso queda NO VERIFICADO.
   - El rojo de la Tarea 1 prueba que hubo red en ese momento, no en el verde de la Tarea 1 ni en el Final, que es el criterio de cierre.
   - Corrección (la hace el arquitecto en el ayudante, antes de sellar): guardar `rc=$?` de composer en `:8` y salir 0 solo si no hay avisos y `rc` es 0. Con avisos vacíos y `rc` distinto de 0, o si el JSON trae una clave de repositorios inalcanzables, salir 2.

2. **Tarea 1 paso 2: `$WS` se pierde entre dos comandos.**
   - El plan da dos líneas separadas (`plan.md:111` y `:112`). Si el implementador las corre en dos invocaciones de shell, `$WS` llega vacío y el update corre sin pines.
   - El propio Diagnóstico dice que sin pines los 18 symfony suben a 8.2. `series.py:48-49` lo detecta, así que el efecto es un bloqueo seguro con el lock ya modificado, no un falso verde.
   - Corrección: una sola línea, sin variable: `test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock | wc -w)" = 18 && /home/cesar/bin/carga-segura pb5122-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update 'filament/*' livewire/livewire 'symfony/*' league/csv laravel/framework -W $(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock) --no-interaction --no-progress --ignore-platform-req='ext-*'`.

3. **El «rojo válido» sigue sin ser mecánico.**
   - `verificar.sh:89-92` acepta cualquier código distinto de 0, también el 2 de `audit-cero.sh:13-15`. El plan lo resuelve con una regla en prosa (`plan.md:36-37`) que obliga a leer `exit=` en `verificacion.txt`.
   - La nota «mismo literal que el rojo» no es requisito de la compuerta (`comprobar-entrega.sh:111`).
   - Corrección: `verificar.sh filament-5122 1 --rojo 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh; test $? -ne 1'` y quitar esa nota.

4. **El código de salida de Pest se descarta.**
   - Paso 0.3 termina en `; true` y la Tarea 2.1 sigue con `;`. El veredicto depende solo de `normalizar-fallos.sh:5` (líneas `FAILED|⨯|✗`) y del conteo `passed` (`comparar-completa.sh:7-10`).
   - Una corrida que termine distinto de 0 sin esas líneas, por ejemplo un fatal después del resumen, pasa.
   - Corrección: en ambos, `…pest --colors=never > <log> 2>&1; echo "PEST_EXIT=$?" >> <log>`. Añadir a la verificación 1 del Paso 0 y a la Tarea 2.1: `grep -qx "PEST_EXIT=0" <log> && ! grep -E "^ *Tests: .*(failed|error)" <log>`.

5. **Orden del Paso 0: las herramientas se comprueban después de usarlas.**
   - Las verificaciones 3 (lock de partida) y 4 (PHP del host, Composer 2.11, `pdo_sqlite`) van después del install y de la suite base (`plan.md:94-103`).
   - Corrección: correr la 4 antes del paso 2 y la 3 justo después del `cp` del paso 1.
   - Además, que `install` acepte un lock con avisos en Composer 2.11 queda NO VERIFICADO (la prueba en seco fue del update). Si lo rechaza, es `bloqueo.md`: no añadir flags.

6. **Ambigüedades que un implementador literal no resuelve.**
   - `sesion soltar` como «último paso» no dice qué hacer al parar. Corrección: «también se corre tras escribir `bloqueo.md`».
   - `carga-segura:173-176` espera sin límite a que el equipo esté tranquilo, y un timeout de la herramienta no figura en la «Parada general». Corrección: lanzar esos comandos con el timeout máximo o en segundo plano; un timeout es `bloqueo.md`, sin relanzar encima.
   - El `CHANGELOG` dice que Pint pasa «en PHP 8.5», pero el plan lo corre con el PHP del host (`plan.md:16,134`). Corrección: «pest y PHPStan en PHP 8.5; Pint con el PHP del host».
   - «avisos de seguridad del 28-nov-2026» queda NO VERIFICADO. Corrección: citar los GHSA como en `CHANGELOG.md:21`, o quitar la fecha.

No encontré riesgos de inyección, IDOR, SSRF ni exposición de secretos: no hay credenciales, la `APP_KEY` de `php85-test:6` es efímera y no cambia código.

CRITICA: OBJECIONES
