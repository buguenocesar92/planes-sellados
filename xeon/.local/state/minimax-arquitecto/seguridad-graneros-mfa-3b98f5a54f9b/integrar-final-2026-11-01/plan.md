## Diagnóstico

**Dónde está la rama.** `bugfix/minimax-cve-2026-10-27` está en `7b453a86` (`chore(merge): concluye integración MFA pendiente`), un merge de dos padres `2e3bdefa` + `f3acf18f`, con árbol limpio al arrancar (`.superpowers/minimax/integrar-reanudar-2026-11-01/verificacion.txt:729-732`). `f3acf18f` era `origin/develop` al abrir aquella fusión; ya está integrado y no se rehace.

**Qué le falta de develop (lo que pude probar sin shell).** Esta sesión no tiene shell ni acceso al `.git` del worktree (`.git:1` apunta a `/home/cesar/Dev/muni/seguridad-graneros/.git/worktrees/seguridad-graneros-mfa`, fuera del confinamiento), así que no ejecuté `git fetch` ni `merge-tree`. La última evidencia registrada en el repo es de la mañana del 1-nov: `origin/develop` = `b87d440d` (`Merge pull request #237 … fix/strix-gate-rango-20261031`) con `b76c721e fix(gate): el pre-push escanea todos los commits de una rama nueva` (`verificacion.txt:57-59`). Ese commit cambia `.githooks/pre-push`: el blob de `origin/develop` (`a082bee6`) difiere del que tiene el árbol y el índice de esta rama (`356412d2`, `verificacion.txt:113`). El `pre-push` actual (`.githooks/pre-push:97-108`) escanea `remote_sha..local_sha` y, en rama nueva, sólo `local_sha`: eso es lo que develop corrige. Puede haber más commits desde entonces; la Tarea 0 recalcula la lista real y el plan está escrito para cualquier contenido, con reglas de resolución por archivo.

**El pin ya está vigente.** `.githooks/strix-guard.sha256:1` = `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`, igual al hash pedido y al `sha256sum` real del escáner (`verificacion.txt:26-27`). El blob es el mismo en el árbol y en `origin/develop` (`a3490614`, `verificacion.txt:116`) y entró a la rama con `3ccc85dd` vía `f3acf18f`. Conclusión: **no hace falta un commit de pin**; la Tarea 0 lo vuelve a comprobar contra `origin/develop` recién traído y, si no hay nada que integrar, `reporte.md` lo deja dicho con la evidencia (`git show HEAD:…` y `git show origin/develop:…` iguales al hash).

**Hooks que van a correr en el commit.** `core.hooksPath` apunta al checkout principal (`verificacion.txt:13`), que lleva el envoltorio Xeon (`.githooks/pre-commit:4-14` bloquea commits en develop/main y archivos sensibles) y delega en `.githooks/pre-commit.xeon-original:18-32` (gitleaks sobre lo staged), `:42-53` (Pint sobre los `.php` staged, y **re-agrega lo que formatea**) y `:95-123` (PHPStan sobre los staged de `app/`). `.githooks/commit-msg:16` rechaza `Co-Authored-By: …claude` o `noreply@anthropic.com`. Nunca `--no-verify`.

**Trabajo ajeno que no se toca.** En este worktree `.githooks/pre-commit` tiene `skip-worktree` y su contenido (el envoltorio Xeon) difiere del índice (`verificacion.txt:139`). `git status` lo oculta. Si develop trae cambios a ese archivo, git puede negarse a fusionar o pisarlo: es exactamente el caso de la regla 3 del objetivo (bloqueo si no es idéntico a lo de develop). Lo mismo vale para cualquier ruta `M`/`??` que aparezca en la Tarea 0. Los `.githooks/*.bak-*` y `*.xeon-original` del directorio no están versionados (`archivos.txt:40-44`) y no se tocan.

**El tope de recuperación y sus tests (lo que la fusión no puede perder).** Viven sólo del lado de la rama (entraron en `7b453a86`):
- `tests/Feature/MfaTopesDeIntentosTest.php:57-66` (cuenta antes de comparar), `:93-169` (ocho procesos PHP contra Redis, grupo `concurrencia`, contador creado antes de la ráfaga por la carrera de `RateLimiter::increment()` documentada en `:79-91`), `:171-273` (tope diario, tope por minuto no quema el día, anulación por fallos).
- `tests/Feature/CodigoDeRescateTest.php`: «el rescate no resetea el tope diario», «el código de rescate sigue sujeto al tope por minuto», «el operador entra con el rescate aunque la cuenta haya agotado el tope» (`verificacion.txt:457-476`).
- `tests/Feature/RescateDelSegundoFactorTest.php:19-28` (huella HMAC, `--force`, sesión con el hash nuevo).
- La carrera de `RateLimiter::hit()` está en `.superpowers/minimax/integrar-reanudar-2026-11-01/bloqueo.md:8-49`: **no se corrige aquí** (objetivo).

**Candados que condicionan la resolución de conflictos.**
- `tests/Feature/DocumentacionAlDiaTest.php:291-311`: el número del `README.md:54` («4063+ pruebas») debe quedar entre `reales-100` y `reales`, donde `reales` es el conteo estático de `^\s*(it|test)\(` en `tests/Feature` y `tests/Unit` (`:154-174`), no el de la corrida. Si develop suma tests, el número puede quedar viejo; si develop trae otro número, gana el que cumpla el candado.
- `tests/Feature/MfaSinCopiaPropiaTest.php` («los archivos de la copia propia no volvieron con el merge»): si develop modifica `app/Livewire/VerificarMfa.php`, `app/Console/Commands/CodigoDeRescate.php`, `config/mfa.php` o `resources/views/livewire/verificar-mfa.blade.php`, el conflicto es modify/delete y se resuelve **manteniendo el borrado** (lo provee `laravel-muni-mfa`).
- `tests/Feature/HookPrePushTest.php:59-64` prueba el hook nativo `.githooks/pre-push.xeon-strix-original`, no el envoltorio; el cambio de develop al envoltorio no lo afecta, pero se corre igual.
- `Dockerfile:156` (`COPY app ./app`) y `:168` (`bash` en el `apk add`) son resoluciones de la ronda anterior y deben sobrevivir.

**Infraestructura de verificación real de este repo.** `make test` (`Makefile:106-109`) = Pest sin `concurrencia` + grupo `concurrencia` + `node --test tests/js/*.test.js`; `make stan` = PHPStan nivel 8 sin baseline (`phpstan.neon:5`). Desde un worktree se usa `tools/dev/test-aislado.sh <nombre> [args de pest]` (`:4-7`): contenedor desechable con base propia `sistema_def_<nombre>_test`, Redis en 14/15 y `APP_KEY` efímera; exige el stack del checkout principal arriba (`:64-66`). Pint y PHPStan se corren en la misma imagen (`docker run … seguridad-graneros-app`), como en `verificacion.txt:690-701`.

**Sin crítica previa de este slug.** El directorio de estado sólo tiene `archivos.txt` y un `error.tmp` vacío. Los `bloqueo.md` de `integrar-develop-2026-10-31` e `integrar-reanudar-2026-11-01` son registro: no se editan.

Variables comunes a todas las tareas (definirlas al abrir cada shell):

```bash
cd /home/cesar/Dev/muni/seguridad-graneros-mfa
ESTADO=/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-final-2026-11-01
EVID="$ESTADO/evidencia"; mkdir -p "$EVID"
SLUG=.superpowers/minimax/integrar-final-2026-11-01; mkdir -p "$SLUG"
VERIF="$SLUG/verificacion.txt"
PIN_ESPERADO=da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c

# Registro: cada bloque de verificación se lanza con `verificar.sh` del arnés (etiqueta = nombre
# de la tarea) y, además, deja copia cruda en $VERIF con esta función. Lo exigido es lo mismo.
registrar() { local et="$1"; shift; { echo "=== $et ==="; local rc=0; "$@" 2>&1 || rc=$?; echo "exit=$rc"; } | tee -a "$VERIF"; }
```

Regla transversal: nunca `git add -A`, `git add .`, `git stash`, `git reset`, `git checkout -- <ruta ajena>`, `git clean`, `rebase`, `push`, `gh pr`. Nunca leer ni imprimir `.env`, `.env.example` ni `auth.json`.

## Patrones de diseño (Refactoring Guru)

**No**. La tarea es una integración de ramas con resolución de conflictos y verificación; no introduce ni modifica ninguna abstracción de código.

## Tarea 0: Traer develop, capturar el estado y decidir el camino

Archivos a crear (fuera del repo): `$EVID/estado-inicial.txt`, `$EVID/nuevo-en-develop.txt`, `$EVID/afectados-por-develop.txt`, `$EVID/ajenos.txt`, `$EVID/merge-tree.txt`. Si hay bloqueo: `$SLUG/bloqueo.md`.

Qué hacer:

```bash
git fetch origin 2>&1 | tee "$EVID/fetch.txt"
git status --porcelain=v1 --untracked-files=all > "$EVID/estado-inicial.txt"
git ls-files -v | sed -n 's/^[Ss] //p' > "$EVID/skip-worktree.txt"      # rutas con skip-worktree
git log --format='%h %s' HEAD..origin/develop > "$EVID/nuevo-en-develop.txt"
git diff --name-only HEAD...origin/develop > "$EVID/afectados-por-develop.txt"
git merge-tree --write-tree --name-only origin/develop HEAD > "$EVID/merge-tree.txt" 2>&1 || true
```

Trabajo ajeno (regla 3 del objetivo): «ajeno» = toda ruta de `estado-inicial.txt` (modificada o `??`) más toda ruta de `skip-worktree.txt`. Para cada ruta ajena que también esté en `afectados-por-develop.txt`, comparar el archivo del árbol con el blob de develop: `git show "origin/develop:$ruta" | cmp -s - "$ruta"`. Si alguna NO es idéntica, escribir `$SLUG/bloqueo.md` con: ruta, `git hash-object "$ruta"`, blob de develop (`git rev-parse "origin/develop:$ruta"`) y la frase «develop modifica una ruta con trabajo ajeno sin commitear que no coincide con lo que trae develop; no se descarta ni se stashea», y **detenerse**. Si son idénticas o no hay intersección, seguir.

Decisión de camino:
- `nuevo-en-develop.txt` vacío → **Camino B**: saltar Tareas 1 y 2; ejecutar Tarea 3 y Tarea 4 (el reporte explica por qué no hace falta ningún commit).
- No vacío → **Camino A**: Tareas 1, 2, 3 y 4.

Test completo (TDD: se escribe antes y se corre al final de la tarea):

```bash
set -u
test "$(git rev-parse --abbrev-ref HEAD)" = "bugfix/minimax-cve-2026-10-27"
test "$(git rev-parse HEAD^2 2>/dev/null)" = "f3acf18f1c0ecc149ef125a8b81387671e7521f8"   # la fusión anterior está
git rev-parse --verify -q MERGE_HEAD >/dev/null && { echo "fusion abierta ajena"; exit 1; }
test "$(tr -d '[:space:]' < .githooks/strix-guard.sha256)" = "$PIN_ESPERADO"
test "$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "$PIN_ESPERADO"
PIN_DEVELOP="$(git show origin/develop:.githooks/strix-guard.sha256 | tr -d '[:space:]')"
echo "pin-develop=$PIN_DEVELOP"
test -f "$EVID/nuevo-en-develop.txt"
if [ -s "$EVID/nuevo-en-develop.txt" ]; then echo "camino=A"; else echo "camino=B"; fi
test ! -f "$SLUG/bloqueo.md" && echo "ajenos-compatibles=OK"
echo "estado-inicial=OK"
```

Comando de verificación: `registrar "Tarea 0" bash -c '<el bloque de arriba>'`. Salida esperada (las dos variantes válidas):

```text
pin-develop=da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
camino=A        (o camino=B)
ajenos-compatibles=OK
estado-inicial=OK
exit=0
```

Criterios de aceptación: no hay `MERGE_HEAD` previo; el pin del árbol, de `HEAD` y de `origin/develop` es el esperado (si el de develop difiere, se anota en `reporte.md` y la Tarea 1 lo resuelve a `$PIN_ESPERADO`); existe la lista de commits nuevos; ninguna ruta ajena se tocó; `bloqueo.md` sólo existe si de verdad hubo bloqueo, y entonces no se ejecuta nada más.

## Tarea 1: Fusionar origin/develop sin commitear y resolver con el código real

(Sólo Camino A.) Archivos a modificar: los que git marque en conflicto; ninguno más a mano. Archivo a crear: `$EVID/resoluciones.md` (una línea por conflicto: ruta, qué lado, por qué).

Orden única autorizada de fusión (una vez):

```bash
git merge --no-ff --no-commit origin/develop 2>&1 | tee "$EVID/merge-salida.txt"
git diff --name-only --diff-filter=U | tee "$EVID/conflictos.txt"
```

Si git se niega por «local changes would be overwritten» o similar, es la regla 3: escribir `$SLUG/bloqueo.md` con la salida literal de git y detenerse (sin `--abort`, sin `stash`).

Reglas de resolución, por archivo (aplicar la primera que coincida; lo no listado: conservar las dos intenciones, hunk por hunk):

| Ruta | Resolución |
|---|---|
| `.githooks/pre-push`, `.githooks/pre-push.xeon-strix-original`, `.githooks/commit-msg` | Versión de develop íntegra (`git checkout --theirs -- <ruta>`; la rama no los cambió desde `f3acf18f`). |
| `.githooks/strix-guard.sha256` | Debe quedar exactamente `$PIN_ESPERADO` + salto de línea. Si develop trae otro, se deja el esperado y se anota en `resoluciones.md`. |
| `tests/Feature/MfaTopesDeIntentosTest.php`, `tests/Feature/CodigoDeRescateTest.php`, `tests/Feature/RescateDelSegundoFactorTest.php`, `tests/Feature/MfaSinCopiaPropiaTest.php` | Versión de la rama (`--ours`) y, encima, sólo los `it(` NUEVOS de develop, al final del archivo, con namespaces `Muni\Mfa\…` y `config('muni-mfa.*')`. Prohibido borrar o relajar un `it(` existente. Si un `it(` de develop no se adapta de forma mecánica (usa `App\Livewire\VerificarMfa`, `config('mfa.*')`, `Hash::check` del código o `session(['auth.two_factor_verified'=>true])`), va a `bloqueo.md` con la línea exacta. |
| `app/Livewire/VerificarMfa.php`, `app/Console/Commands/CodigoDeRescate.php`, `config/mfa.php`, `resources/views/livewire/verificar-mfa.blade.php` (modify/delete) | Mantener borrados: `git rm --quiet -- <ruta>`. Anotar en `resoluciones.md` qué cambió develop ahí y dónde lo cubre el paquete. |
| `app/Filament/Pages/Auth/Ingresar.php`, `app/Http/Responses/RespuestaDeIngreso.php`, `app/Http/Responses/RespuestaDeSalida.php`, `config/muni-mfa.php`, `routes/web.php`, `bootstrap/app.php` | «No tocar el login»: sin ediciones a mano. Si git los fusiona solo, se acepta; si quedan en conflicto, `bloqueo.md` con los hunks y detenerse. |
| `CHANGELOG.md` | Las dos listas bajo `## [Sin publicar]`: conservar la viñeta de la rama (`CHANGELOG.md:10-17`, «Dependencias parcheadas por advisories») y añadir las de develop en su sección; sin duplicar viñetas. |
| `README.md` | Resto: develop. En `README.md:54`, el número = el mayor de los dos lados; después se valida con `DocumentacionAlDiaTest` (Tarea 2). |
| `composer.json` | Unión. Conservar `"muni-graneros/laravel-muni-shared": "^1.22"` (`composer.json:30`) y `laravel-muni-mfa` en `dev-feature/paquete-mfa` (`:41`) salvo que develop lo haya pasado a una versión semver (entonces develop). |
| `composer.lock` | Tomar el de develop (`--theirs`) y volver a resolver sólo los pisos de la rama: `composer update symfony/yaml livewire/livewire muni-graneros/laravel-muni-shared --with-all-dependencies --no-scripts --no-interaction --prefer-dist`, luego `composer install --no-interaction --prefer-dist --no-scripts`. Pisos exigidos: `symfony/yaml ≥ 8.1.9`, `livewire/livewire ≥ 4.4.8`, `laravel-muni-shared` semver `≥ 1.22.0`. |
| `package.json` / `package-lock.json` | `package.json`: unión conservando `overrides` `follow-redirects 1.16.2` y `undici 7.30.1`, `vite ^7.3.7`, `vitest ^4.1.12`. `package-lock.json`: tomar el de develop y regenerar con `npm install --package-lock-only --ignore-scripts --no-audit --no-fund` (npm 11 si npm 10 falla con `edgesOut`, como en `cve-deps-2026-10-27/reporte.md:115-120`). |
| `Dockerfile` | develop, conservando `COPY app ./app` (`:156`) y `bash` en el `apk add` (`:168`). |
| `public/**` | develop íntegro. |
| `.env.example` | Sólo lo que la fusión haga sola; sin edición manual ni lectura. |

Tras resolver cada archivo: `git add -- <ruta>` (rutas explícitas). Después, revisar el índice completo (lo exige el objetivo):

```bash
git status --porcelain=v1 > "$EVID/indice-post-merge.txt"
git diff --cached --stat > "$EVID/indice-post-merge.stat"
```

Test completo:

```bash
set -u
git rev-parse --verify -q MERGE_HEAD >/dev/null                                  # fusión abierta
test "$(git rev-parse MERGE_HEAD)" = "$(git rev-parse origin/develop)"
test "$(git diff --name-only --diff-filter=U | wc -l)" -eq 0                     # sin conflictos pendientes
test "$(git diff --cached | grep -cE '^\+(<{7} |={7}$|>{7} )' || true)" -eq 0    # sin marcadores
# El índice sólo contiene rutas que develop cambió o que estaban en conflicto (más locks regenerados)
git diff --cached --name-only | sort > /tmp/en-indice.txt
{ cat "$EVID/afectados-por-develop.txt" "$EVID/conflictos.txt"; echo composer.lock; echo package-lock.json; } | sort -u > /tmp/permitidas.txt
test -z "$(comm -23 /tmp/en-indice.txt /tmp/permitidas.txt)" || { comm -23 /tmp/en-indice.txt /tmp/permitidas.txt; exit 1; }
# Nada sensible staged
test -z "$(git diff --cached --name-only | grep -Ei '(^|/)\.env($|\.)|\.key$|\.p12$|\.jks$|auth\.json$' || true)"
# Hooks = develop; pin = esperado
git diff --cached --quiet origin/develop -- .githooks/pre-push .githooks/pre-push.xeon-strix-original .githooks/commit-msg
test "$(git show :.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "$PIN_ESPERADO"
# El tope y sus tests: ninguna línea borrada respecto de la rama
for t in tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/MfaSinCopiaPropiaTest.php; do
  test "$(git diff --cached HEAD -- "$t" | grep -cE '^-[^-]' || true)" -eq 0 || { echo "borra lineas en $t"; exit 1; }
done
grep -q "incrementa el limitador MFA atómicamente entre ocho procesos PHP" tests/Feature/MfaTopesDeIntentosTest.php
grep -q "corta al llegar al tope diario aunque haya pasado el minuto" tests/Feature/MfaTopesDeIntentosTest.php
grep -q "el rescate no resetea el tope diario" tests/Feature/CodigoDeRescateTest.php
grep -q "el código de rescate sigue sujeto al tope por minuto" tests/Feature/CodigoDeRescateTest.php
# La copia propia del MFA no volvió
for f in app/Livewire/VerificarMfa.php app/Console/Commands/CodigoDeRescate.php config/mfa.php resources/views/livewire/verificar-mfa.blade.php; do test ! -e "$f" || { echo "volvio $f"; exit 1; }; done
# Dockerfile conserva las dos líneas
grep -qE '^COPY app \./app$' Dockerfile && grep -qE '^RUN apk add --no-cache .*\bbash\b' Dockerfile
# Resoluciones registradas: una línea por conflicto
test "$(grep -cE '^- ' "$EVID/resoluciones.md")" -ge "$(wc -l < "$EVID/conflictos.txt")"
echo "merge-resuelto=OK"
```

Comando: `registrar "Tarea 1" bash -c '<bloque>'`. Salida esperada: `merge-resuelto=OK` y `exit=0`.

Criterios de aceptación: fusión abierta contra el `origin/develop` recién traído; cero conflictos pendientes y cero marcadores; índice revisado y sin rutas fuera de lo que develop trae; hooks de develop; pin esperado; tests del tope intactos (sólo pueden crecer); copia propia del MFA sigue borrada; sin edición manual del login; si se tomaron locks, los pisos de advisory se comprueban en la Tarea 2.

## Tarea 2: Verificación corta y commit de merge

(Sólo Camino A.) Archivos a crear: `$ESTADO/mensaje-merge.txt`. Archivo que puede cambiar: `README.md:54` (sólo si `DocumentacionAlDiaTest` lo exige).

Antes del commit, la verificación corta sobre lo que la fusión tocó:

```bash
registrar "Tarea 2 candados" bash tools/dev/test-aislado.sh integrar_final \
  tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/CodigoDeRescateTest.php \
  tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/MfaSinCopiaPropiaTest.php \
  tests/Feature/MfaDelPaqueteTest.php tests/Feature/HookPrePushTest.php \
  tests/Feature/DocumentacionAlDiaTest.php tests/Feature/PuertaDeLasE2eDelBundleTest.php
```

Si falla «el README no declara una cantidad de pruebas ya vencida»: poner en `README.md:54` el conteo estático `N="$(grep -rhE '^[[:space:]]*(it|test)\(' tests/Feature tests/Unit | wc -l)"` con `perl -pi -e "s/\(\d+\+ pruebas\)/(${N}+ pruebas)/" README.md`, `git add -- README.md`, y repetir sólo ese test. Cualquier otro fallo: es de la integración y se corrige en el archivo que la fusión tocó, sin debilitar aserciones; si el test falla igual en `origin/develop` (Tarea 3 explica cómo probarlo) se documenta y no se bloquea el commit.

Si cambiaron los locks (Tarea 1), además:

```bash
registrar "Tarea 2 pisos" bash -c '
composer validate --strict
composer audit --no-dev --format=plain
php -r '"'"'$l=json_decode(file_get_contents("composer.lock"),true,512,JSON_THROW_ON_ERROR);$v=[];foreach(array_merge($l["packages"],$l["packages-dev"]) as $p){$v[$p["name"]]=ltrim($p["version"],"v");}
foreach(["symfony/yaml"=>"8.1.9","livewire/livewire"=>"4.4.8","muni-graneros/laravel-muni-shared"=>"1.22.0"] as $n=>$min){if(!isset($v[$n])||!preg_match("/^\d+\.\d+\.\d+$/",$v[$n])||version_compare($v[$n],$min,"<")){fwrite(STDERR,"$n bajo el piso: ".($v[$n]??"ausente")."\n");exit(1);}echo "$n=".$v[$n]."\n";}'"'"'
node -e '"'"'const l=require("./package-lock.json").packages;for(const [n,v] of [["follow-redirects","1.16.2"],["undici","7.30.1"]]){const e=l["node_modules/"+n];if(!e||e.version!==v){console.error(n,"=",e&&e.version);process.exit(1)}console.log(n+"="+v)}'"'"'
npm audit --omit=dev
'
```

Mensaje de commit (español, Conventional Commits, sin atribución a IA), generado así:

```bash
{
  echo "chore(merge): integra origin/develop en la rama del CVE 2026-10-27"
  echo
  echo "Trae a bugfix/minimax-cve-2026-10-27 lo que develop sumó después de f3acf18f:"
  sed 's/^/- /' "$EVID/nuevo-en-develop.txt"
  echo
  echo "Resoluciones de conflicto:"
  if [ -s "$EVID/conflictos.txt" ]; then grep -E '^- ' "$EVID/resoluciones.md"; else echo "- sin conflictos"; fi
} > "$ESTADO/mensaje-merge.txt"
```

Commit (exento de `--only` porque git rechaza commits parciales en fusión; sin `--no-verify`; los hooks del checkout principal corren y pueden reformatear con Pint lo staged, que queda incluido):

```bash
MERGE_PARENT="$(git rev-parse MERGE_HEAD)"
git commit -F "$ESTADO/mensaje-merge.txt" 2>&1 | tee "$EVID/commit-salida.txt"
```

Test completo:

```bash
set -u
test "$(grep -ciE 'co-authored-by|anthropic|claude' "$ESTADO/mensaje-merge.txt")" -eq 0
head -1 "$ESTADO/mensaje-merge.txt" | grep -qE '^chore\(merge\): [^ ].{10,}$'
test "$(head -1 "$ESTADO/mensaje-merge.txt" | wc -c)" -le 73
! git rev-parse --verify -q MERGE_HEAD >/dev/null                                # fusión cerrada
test "$(git rev-parse HEAD^2)" = "$MERGE_PARENT"
test "$(git rev-parse HEAD^2)" = "$(git rev-parse origin/develop)"
test "$(git rev-parse HEAD^1)" = "7b453a86d22b1fdb0f0b4ea5f5ab031c5015482c"
test -z "$(git status --porcelain=v1)"                                            # árbol limpio
test "$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "$PIN_ESPERADO"
test "$(git log --format=%B -1 | grep -ciE 'co-authored-by|anthropic|claude')" -eq 0
echo "commit-merge=OK"
```

Comando: `registrar "Tarea 2 commit" bash -c '<bloque>'`. Salida esperada: `commit-merge=OK`, `exit=0`.

Criterios de aceptación: los candados de la fusión en verde (o su fallo documentado como preexistente en develop); commit de dos padres con `HEAD^1 = 7b453a86` y `HEAD^2 = origin/develop`; hooks ejecutados (la salida del commit muestra gitleaks/Pint/PHPStan del pre-commit); árbol limpio; mensaje sin IA; pin intacto.

## Tarea 3: Suite completa, PHPStan nivel 8 y Pint sobre el estado commiteado

(Caminos A y B.) Archivos a crear: `$EVID/pest-completa.txt`, `$EVID/pest-concurrencia.txt`, `$EVID/node-test.txt`, `$EVID/vitest.txt`, `$EVID/phpstan.txt`, `$EVID/pint.txt`, `$EVID/fallos.txt`.

Requisito: el stack del checkout principal arriba (`docker inspect seguridad-graneros-app-mariadb`); si no está, `bloqueo.md` con la salida y detenerse (no levantar un segundo stack desde este worktree: los nombres de contenedor chocan).

Ejecutar (son los comandos reales del repo; `test-aislado.sh` aísla base y Redis):

```bash
RUN=(docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app -e HOME=/tmp seguridad-graneros-app)

registrar "Tarea 3 pest"         bash tools/dev/test-aislado.sh integrar_final --parallel --processes=4 --exclude-group=concurrencia
registrar "Tarea 3 concurrencia" bash tools/dev/test-aislado.sh integrar_final --group=concurrencia
registrar "Tarea 3 node"         node --test tests/js/*.test.js
registrar "Tarea 3 vitest"       bash tools/dev/test-aislado.sh integrar_final --js
registrar "Tarea 3 phpstan"      "${RUN[@]}" php -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
registrar "Tarea 3 pint"         "${RUN[@]}" ./vendor/bin/pint --test
```

(Guardar además cada salida en su archivo de `$EVID` con `tee`.) Un fallo se clasifica así:

- **Causado por la integración** (el test o el código que pisa están en `afectados-por-develop.txt` ∪ `conflictos.txt`, o el fallo nombra una ruta que la fusión cambió): se corrige en el código, con commit propio `fix(<ámbito>): …` y `git commit --only -- <rutas>`, sin debilitar el test. Repetir el bloque afectado.
- **Preexistente en origin/develop**: se prueba, no se supone. Evidencia válida: (1) `git diff --quiet origin/develop HEAD -- <archivo del test>` sin diferencias y `git diff --name-only origin/develop HEAD` no incluye ningún archivo del stack trace; o (2) reproducirlo en un worktree temporal de develop: `git worktree add --detach /tmp/wt-origin-develop origin/develop && cp -a vendor /tmp/wt-origin-develop/vendor && bash /tmp/wt-origin-develop/tools/dev/test-aislado.sh wt_develop <archivo del test>` (sólo si `cmp -s composer.lock <(git show origin/develop:composer.lock)`; si los locks difieren, vale (1)); después `git worktree remove --force /tmp/wt-origin-develop`. Se documenta en `reporte.md` con la salida; el test no se toca.
- **Del entorno, ya conocido**: `HookPrePushTest` sale «skipped» dentro del contenedor (`tests/Feature/HookPrePushTest.php:219`): se anota, no es fallo.

Test completo:

```bash
set -u
grep -hE '^\s*(FAILED|ERROR)\s' "$EVID/pest-completa.txt" "$EVID/pest-concurrencia.txt" 2>/dev/null | sort -u > "$EVID/fallos.txt" || true
test ! -s "$EVID/fallos.txt" || { cat "$EVID/fallos.txt"; echo "hay fallos: cada uno debe estar corregido o documentado como preexistente en reporte.md"; exit 1; }
grep -qE 'Tests:\s+.*passed' "$EVID/pest-completa.txt"
grep -qE 'Tests:\s+.*passed' "$EVID/pest-concurrencia.txt"
! grep -qE 'Tests:\s+[0-9]+ failed' "$EVID/pest-completa.txt"
grep -qE '^# fail 0$' "$EVID/node-test.txt"
grep -qE 'Tests\s+[0-9]+ passed' "$EVID/vitest.txt" && ! grep -qE '[1-9][0-9]* failed' "$EVID/vitest.txt"
grep -q '\[OK\] No errors' "$EVID/phpstan.txt"
grep -qE '^\s*PASS\s' "$EVID/pint.txt"
test -z "$(git status --porcelain=v1)"
echo "suite-completa=OK"
```

Comando: `registrar "Tarea 3 resumen" bash -c '<bloque>'`. Salida esperada: `suite-completa=OK`, `exit=0` (si hubo fallos preexistentes documentados, el bloque se repite con `fallos.txt` filtrado por los nombres listados en `reporte.md`, y la salida esperada incluye `fallos-preexistentes-documentados=<n>`; nunca se filtra un fallo sin su evidencia).

Criterios de aceptación: Pest (sin `concurrencia` y grupo `concurrencia`) sin `FAILED`/`ERROR`; `node --test` con `# fail 0`; Vitest sin fallos; PHPStan nivel 8 `[OK] No errors`; Pint `PASS`; árbol limpio al terminar; todo registrado mediante `verificar.sh` y copiado en `$VERIF`.

## Tarea 4: Informe final

Archivo a crear: `$SLUG/reporte.md`. No se tocan `bloqueo.md` ni `plan.md` de otros slugs.

Contenido obligatorio, en este orden:
1. Rama, `HEAD` final (`git rev-parse HEAD`), padres (`git log -1 --format='%P'`), `origin/develop` integrado (sha) y lista de commits traídos (`nuevo-en-develop.txt`). En Camino B: «develop no trae nada nuevo; HEAD ya contiene origin/develop» con `git merge-base --is-ancestor origin/develop HEAD && echo contenido`.
2. Pin: «`.githooks/strix-guard.sha256` = `$PIN_ESPERADO` en HEAD y en origin/develop; no hizo falta commit» (o el sha del commit si la Tarea 1 lo resolvió).
3. Resoluciones de conflicto (copiar `resoluciones.md`) o «sin conflictos».
4. Tabla de verificación con el resultado real de cada bloque de la Tarea 3 (sin inventar números: copiar la línea `Tests: …` de cada salida).
5. Fallos preexistentes en develop, con su evidencia (comando y salida), si los hubo.
6. Lo que queda fuera: `RateLimiter::hit()` (remite a `.superpowers/minimax/integrar-reanudar-2026-11-01/bloqueo.md:8-49`, sin corregir), push, PR, merge a main.

Test completo:

```bash
set -u
test -f "$SLUG/reporte.md"
grep -q "$(git rev-parse HEAD)" "$SLUG/reporte.md"
grep -q "$PIN_ESPERADO" "$SLUG/reporte.md"
grep -qi 'RateLimiter::hit' "$SLUG/reporte.md"
grep -qE 'Tests:\s+.*passed' "$SLUG/reporte.md"
test "$(grep -ciE 'co-authored-by|anthropic|claude' "$SLUG/reporte.md")" -eq 0
test -z "$(git status --porcelain=v1)"
git log --format=%an -2 | grep -qiv 'claude'
echo "reporte=OK"
```

Comando: `registrar "Tarea 4" bash -c '<bloque>'`. Salida esperada: `reporte=OK`, `exit=0`.

Criterios de aceptación: el informe cita sha real, pin, resoluciones, resultados copiados de las salidas, y deja explícito lo que no se hizo; el árbol queda limpio y sin push.

## Fuera de alcance

- Rehacer o cambiar el tope de intentos del MFA, la carrera de `RateLimiter::hit()` (`bloqueo.md` de `integrar-reanudar-2026-11-01`), el paquete `laravel-muni-mfa` o cualquier archivo de `vendor/`.
- Tocar el login a mano: `app/Filament/Pages/Auth/Ingresar.php`, `app/Http/Responses/RespuestaDeIngreso.php`, `app/Http/Responses/RespuestaDeSalida.php`, `config/muni-mfa.php`, `routes/web.php`, `bootstrap/app.php` (si entran en conflicto: bloqueo).
- Leer, imprimir, revertir o editar `.env`, `.env.example` (más allá de lo que la fusión haga sola), `auth.json`, llaves, keystores o sops.
- Editar `bloqueo.md` o `plan.md` de `cve-deps-2026-10-27`, `integrar-develop-2026-10-31` e `integrar-reanudar-2026-11-01`.
- `git push`, abrir PR, merge a `main` o `develop`, cambiar de rama, `stash`, `reset`, `checkout` sobre rutas ajenas, `merge --abort`, `--no-verify`.
- Debilitar, borrar o filtrar tests; cambiar comportamiento de la aplicación; actualizar majors de dependencias; construir la imagen de producción; Playwright, emulador Android, `vision/`, `transcriptor/`.
- Un segundo `git merge` si el primero se bloquea: el bloqueo se escribe y se para.

PLAN_LISTO
