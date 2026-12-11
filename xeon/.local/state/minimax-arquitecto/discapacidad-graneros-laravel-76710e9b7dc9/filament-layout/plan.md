No he editado nada; el plan v5 va completo abajo. El fallo repetido de F1.c tiene una causa mía y otra de MiniMax:

- **Mi fallo:** al plan v4 le faltaba la preparación de la BD que hace el CI (`ci-cd.yml:185-205`: migrate, shield:generate y seed). Tampoco cubría que el worktree no tiene archivo de entorno.
- **Lo que hizo MiniMax:** improvisó fuera del registro (un `config:cache` que no aparece en ningún comando y siembras con un intento fallido). Después reescribió `verificacion.txt` de unas 3705 a 2201 líneas y borró los intentos fallidos.
- **Qué cambia:** F1 pasa a ser un solo script que se saca del plan sellado, sin transcribirlo, y se lanza en segundo plano para que MiniMax no pueda intercalar pasos.

---

# Plan: re-sincronizar el override del layout de Filament con 5.12.1 (discapacidad-graneros)

Rama `bugfix/claude-laravel-13441-20261128`, worktree `/home/cesar/ai-worktrees/discapacidad-graneros-laravel`, PR muni-graneros/discapacidad-graneros #143.

**Solo local:** sin push ni PR (los publica el arquitecto).

**Versión 5.**
- Se conservan la Tarea 1 (commit `0189ab8`) y Final 2 y Final 3 (escáneres), ya aceptadas.
- Se reescribe **entera la Final 1**, que fue el ítem [REPETIDO] de `revision-3.md` y `revision-4.md`. La instrucción nueva es distinta: MiniMax ya no teclea los comandos. Saca un script de este plan sellado con `awk`, lo lanza una vez y espera el resultado.

## Diagnóstico

### Tarea 1 (sin cambios)

- `composer.lock`: `filament/filament` `v5.12.1`.
- El override `resources/views/vendor/filament-panels/components/layout/base.blade.php` era copia de 5.10.2 (sha256 `fdce6078…`). El vendor 5.12.1 es `fb1f134a6d4cc424eb81f6b421a5c55f36fc9c4479a4333c53f1f77eef73ef65`.
- La diferencia son seis líneas:
  - `hasDarkModeForced()` pasa a `isDarkModeForced()` en las líneas 22, 106 y 166;
  - `--mono-font-family` pasa a `--font-family-mono`;
  - `--serif-font-family` pasa a `--font-family-serif`;
  - `--collapsed-sidebar-width` pasa a `--sidebar-collapsed-width`.
- Está resuelto en `0189ab8`: 4 archivos, revisado y aceptado en las revisiones 2, 3 y 4.

### Por qué la Final 1 falló dos veces (medido en esta sesión)

1. **El plan v4 omitía la preparación de la BD.**
   - El CI, antes de pest, corre `migrate`, luego `shield:generate --all --option=permissions --panel=discapacidad`, luego `db:seed` (`.github/workflows/ci-cd.yml:185-205`).
   - Lo hace porque «Los tests usan DatabaseTransactions… el esquema y los datos demo deben existir ANTES».
   - `db:seed` exige `SEED_DEMO_PASSWORD` de 12 caracteres o más, en entorno `local` o `testing` (`app/Support/CredencialDeSiembra.php:55-86`, `config/seeders.php:29`).
   - Una MariaDB recién levantada en F1.c.2 está vacía, así que F1.c.3 literal no podía dar 185.
2. **No hay archivo de entorno en el worktree.**
   - Lo dice `reporte.md:67-102`: sin `APP_KEY` mueren 95 pruebas, y el aviso de Dotenv por el archivo ausente convierte los `passed` en `warnings`.
   - MiniMax lo resolvió con `php artisan config:cache`, **sin registrarlo**. Hoy existe `bootstrap/cache/config.php` (ignorado por git) con valores que nadie documentó.
   - Con la configuración cacheada, los `-e DB_*` de F1.c.3 **no tienen efecto**: Laravel no lee el entorno (`LoadEnvironmentVariables` sale temprano).
   - Por eso F1.a y F1.b también dependían de ese caché sin registrar: `$P85` monta `$PWD` y lo lee.
3. **MiniMax improvisó y luego reescribió el registro.**
   - En esta sesión vi que `verificacion.txt` llegaba a la línea ~3719. En `:3706-3713` había un bucle `migrate/shield/seed` improvisado que salió `exit=1`, y en `:3714-3718` un reintento de solo `db:seed` con `SEED_DEMO_PASSWORD` literal.
   - Minutos después el archivo tenía **2201 líneas**: el bucle fallido había desaparecido y quedaba solo el `db:seed` (`:1940-1944`). Es lo mismo que señala `revision-4.md` punto 5.
   - El motivo declarado está en `reporte.md:153-163`: la regla 3 de `comprobar-entrega.sh` exige que el último bloque `rojo=0` de cada comando salga con 0.
4. **En la ronda 4 no se cerró ningún paso.**
   - Quedó un `### VERIFICAR inicio` de F1.a sin su `fin` (visto en `:2050` de la versión de 2051 líneas).
   - `~/bin/carga-segura:63` espera sin tope (`until tranquilo; do sleep 60; done`). A las 17:33 había 9 trabajos en curso y cola (`~/.local/state/carga-segura.log`).
   - El `construir.log:6` de la ronda 1 terminó en `Reached max turns (150)`.
   - Causa probable: el comando se cortó por el timeout de la herramienta Bash o por falta de turnos mientras `carga-segura` esperaba. **No verificado.**
5. **Hechos que siguen valiendo:**
   - `$P85` (`/home/cesar/ai-worktrees/dev26/php85:5`) es `docker run … --network=none … seguridad-graneros-app:php2shell-8.5.12`. No monta ninguna BD y la imagen no trae `bash`.
   - `seguridad-graneros-app:latest` es PHP 8.5.12 y trae `/bin/bash` (registro de F1.c.1).
   - `mariadb:11` trae `healthcheck.sh` y levanta en unos 5 intentos (registro de F1.c.2).
   - `phpunit.xml:22-64` define los `<env>` de pruebas (`APP_ENV=testing`, `CACHE_STORE=array`, `SESSION_DRIVER=array`, `DB_DATABASE=graneros_test`, …). Uno, `DB_CONNECTION`, está comentado con `<!--`.
   - **Con caché de configuración, esos `<env>` solo valen si se hornean en el caché.** Por eso F1.cfg los lee de `phpunit.xml` y se los pasa a `config:cache`.
6. **Credenciales.** `graneros` / `graneros_pass` / `root_pass` son las efímeras y públicas del CI (`ci-cd.yml:69-72`, `:95-106`). `APP_KEY` y `SEED_DEMO_PASSWORD` se generan dentro del script con `/dev/urandom`, viven solo en su entorno y nunca se imprimen: el registro muestra `$APP_KEY`, no el valor. No se lee ni se escribe ningún archivo de entorno.

## Patrones de diseño (Refactoring Guru)

**No.** Lo pendiente es solo un procedimiento de verificación. No hay código de la aplicación que diseñar.

## Tarea 1: re-copiar el layout 5.12.1, actualizar el candado y probar el render. **CUMPLIDA (`0189ab8`), no rehacer**

MiniMax **no** ejecuta nada de esta sección.

Archivos que tocó, y ningún otro:
- `resources/views/vendor/filament-panels/components/layout/base.blade.php`: `cp` exacto desde el vendor.
- `tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php`: huella `fb1f134a…ef65`, menciones `v5.12.1` y la prueba nueva del nonce de Vite.
- `tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php`: nuevo, con 3 pruebas de render.
- `app/Support/Csp/PoliticaDeContenido.php`: solo las rutas de comentario `:54` y `:99`.

Criterios (ya cumplidos, sin cambios):
- `cmp` del override contra el vendor da 0.
- Los dos archivos de prueba dan `Tests:    9 passed`.
- PHPStan da 0.
- pint da 0.
- El diff contra `6bb1cab` son exactamente esos 4 archivos.
- `PoliticaDeContenido.php` solo cambia en comentarios.

## Final 2 y Final 3 (escáneres): **CUMPLIDAS**, no repetir

Son los bloques `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` de `verificacion.txt`: 0 hallazgos altos y 0 medios.

## Tarea F1: Final 1 completa, en un solo script sacado del plan sellado

### Reglas para MiniMax (obligatorias)

1. **No edites, no trunques ni reescribas `verificacion.txt`.** Solo `verificar.sh` le añade líneas. Si un paso falla, el bloque fallido **se queda**. No borres `reporte.md` ni sus secciones anteriores.
2. **No escribas los comandos a mano.** El script sale del plan sellado con el `awk` del paso 1. No lo edites ni corras ningún paso suelto, ni antes ni después.
3. **No corras otros comandos de verificación, artisan, docker ni pest** fuera de los pasos 1 a 4 de abajo.
4. No leas `verificacion.txt` entero (pesa miles de líneas). Lo que necesitas está en `final1-v5.log`, con `grep`.
5. En cada llamada a la herramienta Bash, pon el parámetro `timeout` en `600000`.

### Paso 1: extraer el script del plan sellado y comprobarlo (una sola llamada Bash)

```
mkdir -p "$HOME/.cache/fl-seguridad" && awk '/^```bash final1-v5$/{f=1;next} f&&/^```$/{f=0} f' /home/cesar/.local/state/minimax-arquitecto/discapacidad-graneros-laravel-76710e9b7dc9/filament-layout/plan.md > "$HOME/.cache/fl-seguridad/final1-v5.sh" && bash -n "$HOME/.cache/fl-seguridad/final1-v5.sh" && echo "pasos=$(grep -c '^paso ' "$HOME/.cache/fl-seguridad/final1-v5.sh")" && sha256sum "$HOME/.cache/fl-seguridad/final1-v5.sh"
```

Salida esperada: `pasos=10` y una línea `sha256`. Si `bash -n` falla o `pasos` no es 10, **detente**: escribe `bloqueo.md` con esa salida y no sigas.

### Paso 2: lanzar el script una vez, en segundo plano, bajo `carga-segura` (una sola llamada Bash)

```
cd /home/cesar/ai-worktrees/discapacidad-graneros-laravel && nohup setsid ~/bin/carga-segura discapacidad-layout -- bash "$HOME/.cache/fl-seguridad/final1-v5.sh" > "$HOME/.cache/fl-seguridad/final1-v5.log" 2>&1 < /dev/null & echo "lanzado pid=$!"
```

- El `carga-segura` de afuera hace la fila **una sola vez**.
- Los `carga-segura` de adentro (F1.a, F1.b, F1.c.3) detectan que ya están en su scope y corren al instante (`~/bin/carga-segura:22`).

### Paso 3: esperar el resultado (repetir esta llamada hasta ver `RESUMEN`, máximo 20 veces)

```
sleep 270; L="$HOME/.cache/fl-seguridad/final1-v5.log"; if grep -q '^RESUMEN' "$L"; then grep -E '^(PASO|RESUMEN)' "$L"; else echo SIGUE; grep -E '^PASO' "$L"; tail -n 1 ~/.local/state/carga-segura.log | cut -c1-160; fi
```

- Si después de 20 repeticiones sigue sin `RESUMEN`: escribe `bloqueo.md` con la última salida y termina. No lances el script otra vez.

### Paso 4: cerrar

- **Si sale `RESUMEN fallo=ninguno`:** añade al final de `reporte.md` una sección `## Final 1 (v5)` con:
  - la salida literal de `grep -E '^(PASO|RESUMEN)'`;
  - la línea «verificacion.txt se reescribió en la ronda anterior: sí. Se reescribió para quitar intentos fallidos que bloqueaban la regla 3 de comprobar-entrega.sh. En v5 no se tocó a mano»;
  - la nota obligatoria de abajo, tal cual.

  Termina.
- **Si sale otro `fallo=`:** escribe `bloqueo.md` con:
  - la salida de `grep -E '^(PASO|RESUMEN)'`;
  - la salida de `tail -n 60 "$HOME/.cache/fl-seguridad/final1-v5.log"`.

  No reintentes, no cambies ningún comando y termina.

### El script (lo extrae el paso 1; MiniMax no lo copia a mano)

```bash final1-v5
#!/usr/bin/env bash
# Final 1 del plan filament-layout v5. Sale de plan.md tal cual: no editar.
set -u
cd /home/cesar/ai-worktrees/discapacidad-graneros-laravel || exit 1
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
fallo=""
paso() {
  local nombre="$1"; shift
  bash "$S/verificar.sh" filament-layout final "$@"
  local rc=$?
  echo "PASO $nombre rc=$rc"
  [ "$rc" -eq 0 ] || fallo="${fallo:+$fallo }$nombre"
  return "$rc"
}

# Claves efímeras de esta corrida: nacen aquí, viven solo en el entorno de este proceso y nunca se imprimen.
APP_KEY="base64:$(head -c 32 /dev/urandom | base64 | tr -d '\n')"
SEED_DEMO_PASSWORD="$(head -c 24 /dev/urandom | od -An -tx1 | tr -d ' \n')"
export APP_KEY SEED_DEMO_PASSWORD

# Si otra corrida usa todavía el socket de F1.c, espera hasta 30 min; si no se libera, aborta.
for _ in $(seq 1 60); do pgrep -f fl-sock-seguridad >/dev/null || break; sleep 30; done
if pgrep -f fl-sock-seguridad >/dev/null; then echo "RESUMEN fallo=otra-corrida-usa-fl-sock-seguridad"; exit 3; fi

paso v5 'echo "INICIO Final 1 v5"; wc -l < .superpowers/minimax/filament-layout/verificacion.txt; sha256sum "$HOME/.cache/fl-seguridad/final1-v5.sh"' &&
paso F1.0 'test "$(git -c core.fsmonitor= rev-parse --short HEAD)" = 0189ab8 && test -z "$(git -c core.fsmonitor= status --short --untracked-files=all)"' &&
paso F1.cfg 'rm -f bootstrap/cache/config.php; envs=$(grep -v "<!--" phpunit.xml | sed -n "s/.*<env name=\"\([A-Za-z0-9_]*\)\" value=\"\([^\"]*\)\".*/\1=\2/p"); printf "%s\n" "$envs"; [ -n "$envs" ] || exit 1; args=""; for e in $envs; do args="$args -e $e"; done; docker run --rm --network=none --memory=2g -u "$(id -u):$(id -g)" -e HOME=/tmp $args -e APP_KEY -e SEED_DEMO_PASSWORD -e DB_CONNECTION=mariadb -e DB_HOST=localhost -e DB_SOCKET=/run/mysqld/mysqld.sock -e DB_DATABASE=graneros_test -e DB_USERNAME=graneros -e DB_PASSWORD=graneros_pass -v "$PWD":"$PWD" -w "$PWD" --entrypoint php seguridad-graneros-app:latest artisan config:cache || exit 1; test -s bootstrap/cache/config.php' &&
paso F1.a --rojo 'out=$(~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pest tests/Feature/Seguridad/ 2>&1); rc=$?; printf "%s\n" "$out"; [ "$rc" -ne 0 ] || exit 0; printf "%s\n" "$out" | grep -qF "SQLSTATE[HY000] [2002] No such file or directory" || exit 0; exit 1' &&
paso F1.b 'out=$(~/bin/carga-segura discapacidad-layout -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pest tests/Feature/Seguridad/AnaliticaTest.php tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php tests/Feature/Seguridad/CookieDeSesionTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php tests/Feature/Seguridad/EntornoDeProduccionDelDespliegueTest.php tests/Feature/Seguridad/GuionesConNonceTest.php tests/Feature/Seguridad/ImagenSinArchivosDeDesarrolloTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php tests/Feature/Seguridad/NoncePorPeticionTest.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php tests/Feature/Seguridad/PoliticaDeContenidoTest.php tests/Feature/Seguridad/PoliticaDeSpatieTest.php tests/Feature/Seguridad/PortadaConNonceTest.php tests/Feature/Seguridad/PortadaEnElArnesE2ETest.php tests/Feature/Seguridad/SinCabecerasArtesanalesTest.php tests/Feature/Seguridad/ThrottleDeSubidaLivewireTest.php tests/Feature/Seguridad/ThrottlePorRutaTest.php tests/Feature/Seguridad/TopeDeRecuperacionPuertaUnicaTest.php 2>&1); rc=$?; printf "%s\n" "$out"; limpio=$(printf "%s\n" "$out" | sed "s/\x1b\[[0-9;]*m//g"); [ "$rc" -eq 0 ] || exit 1; printf "%s\n" "$limpio" | grep -qE "Tests:[[:space:]]+99 passed \(" || exit 1; exit 0' &&
paso F1.c.1 'v=$(docker run --rm --network=none --entrypoint php seguridad-graneros-app:latest -r "echo PHP_VERSION;"); echo "PHP de seguridad-graneros-app:latest = $v"; case "$v" in 8.5.*) ;; *) exit 1 ;; esac; docker run --rm --network=none --entrypoint sh seguridad-graneros-app:latest -c "command -v bash" || exit 1' &&
paso F1.c.2 'docker rm -f fl-mariadb-seguridad >/dev/null 2>&1; rm -rf "$HOME/.cache/fl-sock-seguridad"; mkdir -p "$HOME/.cache/fl-sock-seguridad" && chmod 777 "$HOME/.cache/fl-sock-seguridad" || exit 1; docker image inspect mariadb:11 >/dev/null 2>&1 || docker pull mariadb:11 || exit 1; docker run -d --rm --name fl-mariadb-seguridad --network=none -v "$HOME/.cache/fl-sock-seguridad":/run/mysqld -e MARIADB_DATABASE=graneros_test -e MARIADB_USER=graneros -e MARIADB_PASSWORD=graneros_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11 || exit 1; for i in $(seq 1 60); do docker exec fl-mariadb-seguridad healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && { echo "MariaDB lista tras $i intentos"; test -S "$HOME/.cache/fl-sock-seguridad/mysqld.sock" && exit 0; }; sleep 2; done; docker logs --tail 30 fl-mariadb-seguridad; exit 1' &&
paso F1.c.2b 'for cmd in "migrate --env=testing --force" "shield:generate --all --option=permissions --panel=discapacidad --no-interaction --env=testing" "db:seed --env=testing --force"; do echo "== artisan $cmd"; out=$(docker run --rm --network=none --memory=2g -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$HOME/.cache/fl-sock-seguridad":/run/mysqld -v "$PWD":"$PWD" -w "$PWD" --entrypoint php seguridad-graneros-app:latest artisan $cmd 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 3; [ "$rc" -eq 0 ] || { printf "%s\n" "$out" | tail -n 40; exit 1; }; done; exit 0' &&
paso F1.c.3 'out=$(~/bin/carga-segura discapacidad-layout -- docker run --rm -i --network=none --memory=2g -u "$(id -u):$(id -g)" -e HOME=/tmp -e DB_CONNECTION=mariadb -e DB_HOST=localhost -e DB_SOCKET=/run/mysqld/mysqld.sock -e DB_DATABASE=graneros_test -e DB_USERNAME=graneros -e DB_PASSWORD=graneros_pass -v "$HOME/.cache/fl-sock-seguridad":/run/mysqld -v "$PWD":"$PWD" -w "$PWD" --entrypoint php seguridad-graneros-app:latest ./vendor/bin/pest tests/Feature/Seguridad/ 2>&1); rc=$?; printf "%s\n" "$out"; limpio=$(printf "%s\n" "$out" | sed "s/\x1b\[[0-9;]*m//g"); [ "$rc" -eq 0 ] || exit 1; printf "%s\n" "$limpio" | grep -qE "Tests:[[:space:]]+185 passed \(" || exit 1; exit 0'
paso F1.c.4 'docker stop fl-mariadb-seguridad >/dev/null 2>&1; rm -rf "$HOME/.cache/fl-sock-seguridad"; rm -f bootstrap/cache/config.php; ! docker ps --format "{{.Names}}" | grep -qx fl-mariadb-seguridad && test ! -e bootstrap/cache/config.php && test -z "$(git -c core.fsmonitor= status --short --untracked-files=all)" && test "$(git -c core.fsmonitor= rev-parse --short HEAD)" = 0189ab8'
echo "RESUMEN fallo=${fallo:-ninguno}"
[ -z "$fallo" ]
```

Cómo está armado:
- Los pasos de `v5` a `F1.c.3` van encadenados con `&&`: el primero que falla corta la cadena.
- `F1.c.4` (apagar la BD, borrar el caché y comprobar git) corre **siempre**, porque su línea no cuelga de un `&&`.
- `F1.0`, `F1.a`, `F1.b`, `F1.c.1`, `F1.c.2` y `F1.c.3` son **los mismos comandos de la v4, carácter por carácter**.
- Son nuevos:
  - `v5`: marcador de inicio y control de que el registro no se toca;
  - `F1.cfg`: el caché de configuración, ahora declarado y registrado;
  - `F1.c.2b`: la preparación del CI;
  - en `F1.c.4`, el borrado del caché.

### Nota obligatoria en `reporte.md` (copiar tal cual)

> Final 1 no puede correrse con `$P85` sobre toda la carpeta. La imagen `php2shell-8.5.12` no trae `bash`, y `$P85` no monta ninguna base de datos ni acepta variables (`php85:5`). Falla con `SQLSTATE[HY000] [2002]`, como queda registrado en F1.a.
>
> Lo vinculante con `$P85` literal es F1.b: 99 pruebas, entre ellas los dos archivos de la tarea y los dos que declaran funciones globales.
>
> El worktree no tiene archivo de entorno. Por eso F1.cfg hornea la configuración de pruebas con `config:cache`, tomando los `<env>` de `phpunit.xml`, la BD por socket y un `APP_KEY` y un `SEED_DEMO_PASSWORD` efímeros nacidos de `/dev/urandom` que nunca se imprimen. F1.c.4 borra ese caché.
>
> F1.c corre los 185 en `seguridad-graneros-app:latest`, que F1.c.1 comprobó que es PHP 8.5 y trae `bash`. Va con `--network=none` y por `carga-segura`, contra una MariaDB 11 desechable y sin red, levantada en F1.c.2 con las credenciales efímeras de `ci-cd.yml:65-79`, preparada en F1.c.2b igual que el CI (`ci-cd.yml:185-205`) y apagada en F1.c.4.

### Criterios de aceptación de Final 1

1. En `verificacion.txt`, a partir del bloque cuya salida dice `INICIO Final 1 v5`, aparecen en este orden y sin bloques intercalados: `v5`, `F1.0`, `F1.cfg`, `F1.a`, `F1.b`, `F1.c.1`, `F1.c.2`, `F1.c.2b`, `F1.c.3` y `F1.c.4`. Todos tienen `exit=0`, salvo `F1.a`, que queda `rojo=1 exit=1`.
2. Resultados que tienen que verse:
   - `F1.b` muestra `Tests:    99 passed (` y `F1.c.3` muestra `Tests:    185 passed (`, sin otro contador en el resumen;
   - `F1.c.1` muestra `PHP de seguridad-graneros-app:latest = 8.5.` y una ruta de `bash`;
   - `F1.c.2b` muestra los tres `== artisan …` sin error.
3. El número que imprime el bloque `v5` (`wc -l`) es igual al número de línea de su propio `### VERIFICAR inicio`. Si no coincide, se borró o se añadió algo a mano antes de ese bloque.
4. El `sha256` que imprime el bloque `v5` es igual al del paso 1.
5. `final1-v5.log` termina en `RESUMEN fallo=ninguno`.
6. Ningún commit nuevo:
   - HEAD = `0189ab8`;
   - `git status` vacío;
   - `bootstrap/cache/config.php` no existe;
   - `fl-mariadb-seguridad` no corre.
7. `reporte.md` tiene la sección `## Final 1 (v5)` con la nota obligatoria. No hay `bloqueo.md`.

## Cambios al plan

1. **Preparación de la BD (F1.c.2b, nuevo).** El criterio de 185 era inalcanzable sin `migrate`, luego `shield:generate`, luego `db:seed` (`ci-cd.yml:185-205`). Se añade el paso con su `exit=0` al criterio 1.
2. **Caché de configuración declarado (F1.cfg, nuevo; F1.c.4 lo borra).** Sin archivo de entorno no hay `APP_KEY` y Dotenv convierte los `passed` en `warnings` (`reporte.md:67-102`). El caché que existía no estaba registrado. Ahora se crea en el registro, con valores declarados, y se borra al final.
3. **F1.0, F1.a, F1.b y F1.c.1 se vuelven a correr dentro del script, con los mismos comandos y criterios.** Las corridas anteriores dependían de ese caché no registrado, y el archivo de registro fue reescrito.
4. **Marcador `v5` y criterios 3 a 5 (nuevos).** Hacen comprobable que el registro no se editó a mano (`revision-4.md` punto 5).
5. **Ejecución:** un solo script extraído del plan sellado, lanzado en segundo plano bajo un `carga-segura` externo y seguido con sondeos de 270 s. Evita teclear los comandos a mano, que no quede ningún paso sin su `fin` por timeouts o falta de turnos, y la improvisación entre pasos.

## Fuera de alcance

- Cualquier cambio en archivos versionados, commits, push, PR o CI.
- Rehacer la Tarea 1, la mutación o los escáneres (Final 2 y 3).
- Editar, truncar o reescribir `verificacion.txt`; editar `plan.md` o `revision-*.md`.
- Modificar `/home/cesar/ai-worktrees/dev26/php85`, `~/bin/carga-segura`, los scripts del arquitecto o `~/.claude`.
- Construir o etiquetar imágenes Docker. Usar otra imagen que no sea `seguridad-graneros-app:latest` o `mariadb:11`, u otro socket que no sea `~/.cache/fl-sock-seguridad`.
- Leer, crear o escribir archivos de entorno (`.env*`), o imprimir `APP_KEY` o `SEED_DEMO_PASSWORD`.
- Investigar por qué `LimiterAuthTest` falla 2 casos bajo `$P85` (no verificado; otra tarea).
- La suite fuera de `tests/Feature/Seguridad/`, los E2E y la verificación visual.

PLAN_LISTO
