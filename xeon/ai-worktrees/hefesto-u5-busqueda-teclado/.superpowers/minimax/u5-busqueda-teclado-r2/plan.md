# Plan r2 de u5-busqueda-teclado: la CI del PR #195 en verde (composer audit) tras traer develop

Repo: hefesto-scaffold. Worktree: `/home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado`. Rama:
`feature/u5-busqueda-teclado` (PR #195 → `develop`). HEAD al escribir este plan: `c726bc0c` (merge de
`origin/develop` hecho por el arquitecto; único conflicto `CHANGELOG.md`, resuelto conservando ambos bloques).

Continúa los slugs `u5-busqueda-teclado` y `u5-comentario-atajos-r2`, ambos con `VEREDICTO: APROBADO`. No se tocan.

## Zona sensible: no

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) sobre `c726bc0c`, CI del PR #195:

- 10 checks en `pass` (Pint + Pest, Playwright E2E, Proyecto generado mariadb/postgres, gitleaks, Trivy, SBOM,
  preview, política de workflows); 2 en `fail`: «Pint + PHPStan + audit» y «CI listo» (agregador, falla porque falla
  el primero).
- El paso que falla es `.github/workflows/ci.yml:104-105` («Auditoría de dependencias (composer audit)»,
  `composer audit --no-dev --format=plain`): «Found 7 security vulnerability advisories affecting 2 packages».
- `composer audit --locked` local en `c726bc0c`:
  - `guzzlehttp/guzzle` 8.6.2 (`composer.lock`), afectado `>=8.0.0,<8.6.4` (GHSA-q8xj-qg45-4pvq).
  - `laravel/framework` v13.45.0, afectado `>=13.0.0,<13.46.0` (6 avisos: GHSA-4829-mfp9-g3rr, GHSA-mgcq-m6gm-6rf9,
    GHSA-95r9-r7qm-3h5q, GHSA-584h-q53v-xhgf, GHSA-ghf7-h74p-xxrm y uno de `whereRelation()`).
  - `laravel/mcp` también aparece, pero es `require-dev` y el CI audita con `--no-dev`: fuera de alcance.
- No lo causó U5: los avisos son nuevos y afectan a cualquier PR contra develop con ese lock. `composer.json` pide
  `"laravel/framework": "^13.45"`, así que 13.46.0 entra sin tocar restricciones.
- `composer update laravel/framework guzzlehttp/guzzle --with-dependencies --dry-run` (medido): guzzle 8.6.2→8.7.0,
  psr7 3.6.0→3.6.1, framework v13.45.0→v13.46.0, prompts 0.3.28→0.3.29 y parches `symfony/*` v8.2.0→v8.2.1 y
  polyfills 1.43→1.44. Sin saltos de mayor.
- Re-medido en la ronda 4 con Composer 2.11.3 (el phar fijado abajo), `--dry-run`: «Lock file operations: 0 installs,
  24 updates, 0 removals»: los de arriba más `webmozart/assert` 2.5.1→2.6.0 (menor; está en `packages-dev`,
  `composer.lock:15081-15094`, no en producción: crítica ronda 5, objeción 1). Por eso `webmozart/assert` entra en la
  lista permitida, que la verificación 7 aplica igual a `packages` y a `packages-dev`. La parte «Installing dependencies from lock file» del mismo dry-run
  muestra ~60 actualizaciones en `vendor/` (filament 5.11→5.12.4, etc.): es `vendor/` del worktree desfasado respecto
  del lock ya commiteado, no cambios del lock; `vendor/` está ignorado y quedar sincronizado ayuda a PHPStan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: es una actualización de dependencias en el lock, sin código.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 <1|final> [--rojo] '<comando>'`.
  No uses `cd` (un hook lo bloquea); usa `git -C` y `env -C`.
- TDD: primero el rojo (`--rojo`) del comando de auditoría, después el cambio, después el verde.
- Commit con `git -C <ruta> commit --only -- composer.lock CHANGELOG.md` y el mensaje de la Tarea 1, en español, SIN
  Co-Authored-By ni atribución a IA. Sin `--no-verify`, sin variables `*_OMITIR`, sin SKIP_PREPUSH.
- Prohibido: Docker, subir `CARGA_MAX`, editar `verificacion.txt` a mano, `git reset --hard`, borrar ramas o
  worktrees, push, PR, merge, tocar `composer.json`, código (`app/`, `tests/`, `resources/`, `public/`), workflows o
  `presets/`; `--ignore-platform-reqs`; leer, mostrar o configurar tokens o credenciales de Composer.
- **Pest no se corre en local** (crítica, objeción 1): las pruebas de U5 usan base de datos (`phpunit.xml:32`,
  `DB_DATABASE=sistema_test`) y el carril aprobado solo las corrió con una base desechable en Docker
  (`.superpowers/minimax/u5-busqueda-teclado/pest.sh:33-58`), que este plan no permite. La suite completa la corre la
  CI (jobs «Pint + Pest», «Proyecto generado (mariadb|postgres, stan + test)», «Playwright E2E») sobre el commit
  empujado; el arquitecto la exige en verde antes de revisar.
- Si `composer update` sale distinto de 0 (autenticación de los repos VCS privados `composer.json:99-111`, red,
  plataforma): parar y escribir `.superpowers/minimax/u5-busqueda-teclado-r2/bloqueo.md` con la salida (sin tokens).
- Si `composer update` sube algo distinto de lo listado en el diagnóstico (un mayor, o un paquete que no sea de
  `laravel/*`, `guzzlehttp/*`, `symfony/*`, `psr/*` o exactamente `webmozart/assert`), parar con `bloqueo.md`. No arreglar código.
- Si un bloque de `verificar.sh` con `~/bin/carga-segura` no arranca (crítica ronda 4, objeción 3; ronda 5,
  objeciones 2 y 3, orden literal). Criterio de «no arrancó»: pasados 15 minutos desde su `### VERIFICAR inicio`,
  `ps -eo args= | grep -c '[v]endor/bin/phpstan analyse'` da `0`. Si da 1 o más, PHPStan ya corre: NO se mata nada y
  se espera. Si da 0: obtener el PID del proceso `carga-segura` mismo (no un hijo; es un script bash, así que su
  línea es `bash /home/cesar/bin/carga-segura u5r2-stan -- …`) con
  `ps -eo pid=,args= | awk '{for(i=2;i<=3;i++) if($i=="/home/cesar/bin/carga-segura" && $(i+1)=="u5r2-stan") print $1}'`
  (esto excluye el `bash` de `verificar.sh` y el `bash -c`, cuyos argumentos empiezan con `-c` o con la ruta de
  `verificar.sh`). Debe salir EXACTAMENTE un PID; si salen cero o más de uno, `bloqueo.md` y no matar nada. Si sale
  uno: `kill <ese PID>`, nunca `pkill -f`. Nunca matar
  `verificar.sh` ni la sesión (un bloque sin `### VERIFICAR fin` deja el slug con salida 65 en toda llamada
  siguiente, `verificar.sh:148-154`). Esperar a que `verificar.sh` escriba su `### VERIFICAR fin` (con exit ≠ 0),
  no reintentar, y anotar en `bloqueo.md` que el par `final`/phpstan quedó en rojo por la cola de carga y que el
  arquitecto debe repetir esa misma cadena antes de `revisar`.
- Si un paso es contradictorio, parar y reportarlo en `bloqueo.md`.
- **Composer fijado (crítica ronda 3, objeción 4):** el `composer` del host es 2.8.9 y la CI usa 2.11.3
  (`composer.lock:15105`, `"plugin-api-version": "2.11.0"`; `CHANGELOG.md:75-77` exige regenerar el lock con la
  misma Composer que la CI). En TODO este plan, `composer` significa
  `php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar`, y antes del primer uso se comprueba:
  `sha256sum /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar` debe dar
  `04f8b003da4e3a2459056591fbfebd02b4dc3e5adeb158616b90cf55a65113ec` y `--version` debe decir `2.11.3`; si no, `bloqueo.md`.
  Para abreviar: `C="php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar"`. Dentro de las comillas de
  `verificar.sh` se escribe la ruta completa del phar (la variable no viaja).

## Tarea 1: subir laravel/framework y guzzle a versiones sin avisos

**Pasos:**

1. Rojo (hoy hay 7 avisos). El comando falla solo si `composer audit` informa avisos; un fallo de red no imprime esa
   frase, así que no cuenta como rojo (objeción 4):
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 --rojo 'o="$(php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar audit --no-dev --locked --format=plain 2>&1)"; echo "$o"; ! printf "%s" "$o" | grep -qE "Found [0-9]+ security vulnerability advisor"'`
   (crítica ronda 3, objeción 1: la frase de éxito «No security vulnerability advisories found» también contiene
   «security vulnerability advisor»; por eso el patrón exige `Found <n>`.)
   → `verificar.sh` sale 0. Si sale 1 (no hubo avisos o falló la red), `bloqueo.md` con la salida y PARA.
   Guardar los títulos reales con ruta absoluta (el `>` lo resuelve la shell que llama):
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar audit --no-dev --locked --format=json > /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado/.superpowers/minimax/u5-busqueda-teclado-r2/avisos.json`
   (sale 1; es esperado). De ahí salen, por aviso (crítica ronda 4, objeción 1): el ID = `remoteId` de la entrada de
   `sources[]` con `name == "GitHub"` (el GHSA; `advisoryId` es un `PKSA-…` y solo se usa si no hay entrada GitHub)
   y el `title`. El CHANGELOG usa exactamente esos IDs.
2. Actualizar solo esos paquetes, sin scripts (los `post-update-cmd` de `composer.json:66-70` reescriben `public/` con
   `vendor:publish --force`):
   antes, `git -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado show HEAD:composer.lock > /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado/.superpowers/minimax/u5-busqueda-teclado-r2/lock-base.json`
   (lo usa la verificación 7) y anotar en `reporte.md` la salida de `$C --version`. Luego:
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar update laravel/framework guzzlehttp/guzzle --with-dependencies --no-scripts --no-interaction --no-progress`
   y después (crítica ronda 4, objeción 4: `--no-scripts` también salta `ComposerScripts::postAutoloadDump`,
   `composer.json:62`, que borra los cachés de servicios) primero
   `rm -f /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado/bootstrap/cache/services.php /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado/bootstrap/cache/packages.php`
   (ignorados por git; es lo que haría el script saltado) y luego
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado php artisan package:discover --ansi` (solo escribe `bootstrap/cache/`, ignorado).
   Si `package:discover` sale distinto de 0, escribir `bloqueo.md` con la salida y PARAR; no crear ni copiar `.env`
   (crítica ronda 3, objeción 5). `php artisan filament:upgrade` (`composer.json:64`) NO se corre a propósito:
   `filament/*` no cambia de versión en este update (lo garantiza la verificación 7) y ese comando publica assets
   en `public/`, fuera de alcance.
   Si `git -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado status --porcelain` muestra algo además de `composer.lock` y son solo archivos bajo `public/`
   o `bootstrap/cache/` reescritos por scripts, restaurarlos con `git -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado restore -- <esas rutas>` y anotarlo
   en `/home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado/.superpowers/minimax/u5-busqueda-teclado-r2/reporte.md`; cualquier otro cambio va a `bloqueo.md`.
3. El lock NUEVO es instalable con el PHP del host (`composer.json` pide `"php": "^8.4"`; host 8.4.x, CI 8.5; objeción 1):
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'php -v && php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar check-platform-reqs --lock --no-dev'` → 0.
4. `CHANGELOG.md`, sección `## Sin publicar` (crítica ronda 3, objeción 2): la viñeta va en el bloque cuya línea es
   EXACTAMENTE `### Seguridad` (hoy `CHANGELOG.md:113`; los de `:93`, `:138` y `:149` tienen texto después de
   «Seguridad» y NO sirven), después de su última viñeta (hoy `:115-116`) y antes de `### Módulo mantenciones, ola 1`
   (hoy `:118`), dejando una línea en blanco antes de ese encabezado. Una sola
   viñeta, con el estilo del archivo (`CHANGELOG.md:10-25`): líneas de hasta ~120 caracteres y continuación sangrada
   con 2 espacios. Contenido: versiones reales de `composer.lock` (mayor.menor.parche) de `laravel/framework` y
   `guzzlehttp/guzzle`, y los IDs de `avisos.json` (el `remoteId` GitHub de cada aviso, o su `advisoryId` si no tiene) con el `title` de cada uno resumido a sus primeras palabras
   tal cual aparecen (prohibido redactar descripciones que no salgan de esa salida), cerrando con
   «`composer audit --no-dev` vuelve a 0.». Deben aparecer los SIETE GHSA de `avisos.json` (la verificación 6 lo
   comprueba; el séptimo, el de `whereRelation()`, se agrega a la lista de esa verificación con su ID real tomado de
   `avisos.json` antes de correrla; si `avisos.json` trae otro número de avisos, se usan todos los que traiga).

**Tests de aceptación:**

- Rojo hoy / verde después: `composer audit --no-dev --locked --format=plain` sale 0 e imprime
  «No security vulnerability advisories found» (verificación 1).
- Versiones del lock: framework `>= 13.46.0` y guzzle `>= 8.6.4` (verificación 2; única forma de comprobarlo).
- Lock nuevo instalable en el host (paso 3).
- Humo, no regresión (no detectan nada de esta tarea, solo que el lock no rompió la carga): `node --test
  tests/js/atajos.test.cjs` → 0 y `vendor/bin/pint --test` → 0. PHPStan (Tarea final) sí carga el framework nuevo.
- Suites con base: en la CI, sobre el commit empujado (las exige el arquitecto).

**Verificación** (cada una registrada y con salida 0):

1. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'o="$(php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar audit --no-dev --locked --format=plain 2>&1)"; rc=$?; echo "$o"; test $rc -eq 0 && printf "%s" "$o" | grep -q "No security vulnerability advisories found"'`
2. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'php -r '"'"'$l=json_decode(file_get_contents("composer.lock"),true);$v=[];foreach($l["packages"] as $p){$v[$p["name"]]=ltrim($p["version"],"v");}exit((version_compare($v["laravel/framework"],"13.46.0",">=")&&version_compare($v["guzzlehttp/guzzle"],"8.6.4",">="))?0:1);'"'"''`
3. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'node --test tests/js/atajos.test.cjs'`
4. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'vendor/bin/pint --test'`
5. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'test "$(git status --porcelain --untracked-files=no | sed -E "s/^.. //" | sort | tr "\n" " ")" = "CHANGELOG.md composer.lock "'` (antes del commit)
6. Contenido del CHANGELOG (crítica ronda 3, objeción 3; ronda 4, objeciones 1 y 2). Literal, sin marcadores que
   editar: los IDs salen de `avisos.json` dentro del mismo comando, se exige que sean al menos 7, y el `awk` toma solo
   el bloque exacto `### Seguridad` DENTRO de `## Sin publicar` (se cierra en cualquier `##` o `###`):
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 's="$(awk "/^## /{z=(\$0==\"## Sin publicar\")} z && /^### Seguridad\$/{f=1;next} /^##/{f=0} z && f" CHANGELOG.md)"; v=$(php -r '"'"'$l=json_decode(file_get_contents("composer.lock"),true);foreach($l["packages"] as $p){if(in_array($p["name"],["laravel/framework","guzzlehttp/guzzle"])){echo ltrim($p["version"],"v")," ";}}'"'"'); ids=$(php -r '"'"'$j=json_decode(file_get_contents(".superpowers/minimax/u5-busqueda-teclado-r2/avisos.json"),true);foreach($j["advisories"] as $ps){foreach($ps as $a){$g="";foreach($a["sources"]??[] as $s){if(($s["name"]??"")==="GitHub"){$g=$s["remoteId"];}}echo ($g!==""?$g:$a["advisoryId"])," ";}}'"'"'); echo "ids: $ids"; test "$(printf "%s" "$ids" | wc -w)" -ge 7 || { echo "menos de 7 avisos en avisos.json"; exit 1; }; for x in $v $ids "composer audit --no-dev"; do printf "%s" "$s" | grep -qF -- "$x" || { echo "falta $x"; exit 1; }; done'`
   (una viñeta en otro bloque o en otra sección falla.)
7. El lock solo movió lo permitido (crítica ronda 3, objeción 4). Falla si un paquete de `packages` cambió de versión
   fuera de `^(laravel|guzzlehttp|symfony|psr)/` y distinto de `webmozart/assert`, si alguno subió de mayor, o si
   apareció o desapareció un paquete; la misma regla se aplica por separado a `packages` y a `packages-dev`
   (crítica ronda 5, objeción 1):
   `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 1 'php -r '"'"'$a=json_decode(file_get_contents(".superpowers/minimax/u5-busqueda-teclado-r2/lock-base.json"),true);$b=json_decode(file_get_contents("composer.lock"),true);$m=function($x){$r=[];foreach($x as $p){$r[$p["name"]]=ltrim($p["version"],"v");}return $r;};$e=0;foreach(["packages","packages-dev"] as $k){$va=$m($a[$k]);$vb=$m($b[$k]);$ka=array_keys($va);$kb=array_keys($vb);sort($ka);sort($kb);if($ka!==$kb){echo "$k: cambió la lista de paquetes\n";$e=1;}foreach($vb as $n=>$v){if(!isset($va[$n])||$va[$n]===$v)continue;if(!preg_match("#^((laravel|guzzlehttp|symfony|psr)/|webmozart/assert$)#",$n)){echo "$k: fuera de alcance: $n\n";$e=1;}if(explode(".",$va[$n])[0]!==explode(".",$v)[0]){echo "$k: mayor: $n {$va[$n]} -> $v\n";$e=1;}echo "$k: $n {$va[$n]} -> $v\n";}}exit($e);'"'"''`
   → 0. Si sale 1, NO se arregla: `bloqueo.md` con la salida.

**Commit:** `deps: laravel/framework <mayor.menor> y guzzle <mayor.menor> para que composer audit vuelva a 0 en el PR de U5`
con las versiones reales de `composer.lock` (se esperan 13.46 y 8.7; si difieren, se usan las reales y se anota en
`reporte.md`).

## Tarea final

1. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 final '~/bin/carga-segura u5r2-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'` → 0 (nivel de `phpstan.neon`). Si falla
   por la versión de PHP del host (no por el código), va a `bloqueo.md` y lo decide el arquitecto con la CI.
2. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 final 'red-team-fuzzer .'` → 0.
3. `env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 final 'universal-pattern-detector --with-semgrep .'` → 0.

Lo remoto lo hace el ARQUITECTO: push al PR #195, `gh pr checks 195 -R Hefesto-spa/hefesto-scaffold --watch` y luego
`env -C /home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado bash $S/verificar.sh u5-busqueda-teclado-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
→ 0, comprobando además que «CI listo», «Pint + PHPStan + audit», «Pint + Pest» y los dos «Proyecto generado» estén
en `pass` en `gh pr checks 195`. Después `revisar` con `ARQUITECTO_CADENA=claude` y merge `--merge` a develop (no
sensible). Nota sobre la crítica (objeción 7): la cadena `copilot,…` del CLAUDE.md global la reemplaza para esta tanda
la instrucción de César del 10-dic («solo Claude Opus + modelos baratos»), registrada en el brief del carril
(`/tmp/claude-1000/s/077576683779/scratchpad/brief-carril.md`, «Crítica y revisión SOLO con Claude: … `ARQUITECTO_CADENA=claude`»),
que el orquestador entregó a este arquitecto.

## Fuera de alcance

- `laravel/mcp` y cualquier aviso de `require-dev`.
- Locks de `presets/` y del proyecto generado (sus jobs están en verde).
- Cualquier cambio de código de U5 (ya aprobado).
- Push, PR, merge (los hace el arquitecto).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 en el carril, 4 y 5 en esta tanda). La ronda 5 dejó tres objeciones; las tres se
corrigieron en este plan sin otra ronda de crítica (`ARQ_CRITICA_PLAN=0`, decisión de César del 10-dic):

1. Verificación 7 imposible por `webmozart/assert` en `packages-dev` (era mayor: el test fallaba siempre). Resuelta:
   la regla de la lista permitida se aplica igual a `packages` y `packages-dev`, sin altas, bajas ni mayores. El
   arquitecto la probó sobre un lock regenerado en una copia aparte con el phar 2.11.3 (`--no-install`): sale 0 y
   lista solo `laravel/*`, `guzzlehttp/*`, `symfony/*`, `psr/*` y `webmozart/assert`.
2. PID ambiguo de `carga-segura`. Resuelta: `awk` que exige la ruta del script seguida de `u5r2-stan`, exactamente un
   PID o `bloqueo.md`. Menor: solo aplica si la cola de carga no arranca, y nunca toca `verificar.sh`.
3. Criterio de «no arrancó». Resuelto: ningún proceso `vendor/bin/phpstan analyse` tras 15 minutos. Menor: mismo
   caso marginal.

Ninguna es de seguridad ni deja un test trivial; el revisor Opus comprueba en el código que la verificación 7 y el
procedimiento de corte están como se escribió aquí.

PLAN_LISTO
