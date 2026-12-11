## Diagnóstico (medido el 2026-12-10)

**Estado:** `feature/traductor-e1` en `0c663611`, árbol limpio. La Tarea 1 está cumplida: la fusión `2c524de6` resolvió los 5 conflictos y la revisión 1 lo aprobó. `0c663611` es el arreglo de `PuertosTest`, con su verificación (d) ya registrada (revisión 2). El CI de `0c663611` dio 19/19 en verde. Quedan abiertos los dos ítems [REPETIDO] de `revision-2.md`.

1. **`e1i-1-stanpre` en rojo y `e1i-f-phpstan` sin ninguna corrida.**
   - **Por qué el comando del plan no puede quedar en verde hoy.** `phpstan.neon:155-158` declara una entrada de `ignoreErrors` con `path: presets/inertia-react/archivos/app/*`. Es un comodín, así que PHPStan no puede saber si esa ruta entró al análisis y reporta el patrón como no usado («Ignored error pattern … was not matched in reported errors») cuando se analiza solo `generador/Traductor`.
   - Las otras entradas con `path` (`phpstan.neon:137-140`, `:159-169`, `:171-177`) apuntan a archivos concretos. PHPStan las omite si el archivo no se analizó, y por eso no fallan.
   - **No es un error de código.** Es la configuración.
   - **Por qué fallaron dos veces.** El constructor cambió el comando (`-c phpstan-carril.neon`). La compuerta (`comprobar-entrega.sh:35`, regla 3) exige que el **último** bloque de cada par (tarea, cmd) salga con 0. Una variante con otro texto no limpia el rojo de `e1i-1-stanpre`, y `e1i-f-phpstan` nunca se corrió.
   - **Única salida que deja en verde el mismo texto de comando:** que `phpstan.neon` no reporte esa entrada cuando no casa. PHPStan (2.x; larastan exige `phpstan/phpstan ^2.2.0`, `vendor/larastan/larastan/composer.json:24`) admite `reportUnmatched: false` por entrada de `ignoreErrors`. El cambio afecta solo a esa entrada: el análisis completo sigue reportando las demás entradas no usadas.

2. **Falta explicar el CI rojo de `2c524de6`** (job `149487525306`, «Pint + Pest») y por qué `e1i-1-tr` pasaba en local.
   - **Lo que se sabe leyendo el `vendor/` local:** la `OppositeExpectation` de Pest no define `toContain`. `->not->toContain('Puertos', $ruta)` pasa por `__call` (`vendor/pestphp/pest/src/Expectations/OppositeExpectation.php:770-784`), que ejecuta `toContain('Puertos', $ruta)` y da por buena la negación si ese positivo falla por **cualquier** aguja.
   - El contenido emitido no contiene su propia ruta `$ruta`, así que el positivo siempre fallaba. En local, la versión vieja de `PuertosTest.php:117-119` no probaba nada.
   - **Lo que se ignora:** la línea literal del job y la causa de la diferencia con CI. Hay que leerlas del log. La hipótesis a contrastar es que el `vendor/` local tenga otra versión de Pest que la de `composer.lock`.

## Patrones de diseño (Refactoring Guru)

**No.** Es una corrección de configuración de una línea (`reportUnmatched: false`) más dos anotaciones de evidencia. No hay código ni acoplamiento que estructurar.

## Cambios al plan

- **Se agrega la Tarea 2.** Cambia `phpstan.neon` (una clave y su comentario), que antes estaba fuera de alcance. Es la única forma de que `e1i-1-stanpre` y `e1i-f-phpstan` terminen en verde **con el texto exacto del plan**, que es lo que pide la revisión 2, ítem 1. No cambia ningún criterio de aceptación: los dos comandos quedan tal cual.
- **Se agrega la Tarea 3.** Es la anotación del CI de `2c524de6` en `bloqueo.md`, con comandos exactos para obtener el dato.
- **Comandos que ya no se repiten:** `fusion-ok`, `fusion-ok-head1` y `arbol-intacto`. Tras el commit de la Tarea 2, la fusión queda en `HEAD~2`: `fusion-ok` (`HEAD` con 2 padres) daría rojo y ese rojo no se puede retirar. Sus verdes ya registrados siguen valiendo.
- **Las variantes `-c …/phpstan-carril.neon` quedan prohibidas** desde ahora.

## Reglas para el constructor

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-traductor-e1` (abajo, `<ruta>`).
  - Nunca hagas `cd`: usa `git -C <ruta>` y `env -C <ruta>`.
  - `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  - Toda verificación va con `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion <N|final> [--rojo] '<cmd>'`, **en serie** (nunca dos a la vez).
- **El texto de cada comando se copia exactamente** del plan, carácter por carácter. Para no reescribirlo a mano, extráelo con `sed -n` del propio `plan.md`. Prohibido agregar `-c`, flags, otros nombres de `carga-segura` o cualquier variante.
- **Prohibido:**
  - `git reset --hard`, `git rebase`, `git push` (lo hace el arquitecto), `--force`, `--no-verify`, `*_OMITIR=1`, `SKIP_PREPUSH`.
  - Docker, subir `CARGA_MAX`, editar `verificacion.txt` a mano.
  - Tocar `~/.claude/**` u otros worktrees.
  - Usar `phpstan-carril.neon`.
  - Repetir `fusion-ok`, `fusion-ok-head1`, `arbol-intacto`, `git diff --cached …` o `pint-premerge-ok`.
- **Si un comando de este plan sale distinto de lo esperado:** parar, anotar la salida literal en `.superpowers/minimax/traductor-e1-integracion/bloqueo.md` (sección «Bloqueo abierto») y no improvisar.
- Commits en español, sin atribución a IA. Para commits normales, `git commit --only -- <rutas>`.

## Tarea 1: fusionar origin/develop (8b0321ca) y resolver los 5 conflictos (CUMPLIDA; no se rehace)

**Hecha en `2c524de6`.** Los 5 conflictos quedaron resueltos así:

| Archivo | Resolución |
|---|---|
| `.github/workflows/ci.yml` | Comentario de develop; paso `Pest` sin `env`, con `run: php -d memory_limit=1G ./vendor/bin/pest` |
| `.github/workflows/data-py.yml` | `uv sync --locked --extra requerimientos --extra importer --extra traductor` |
| `data-py/pyproject.toml` | Una sola tabla `[project.optional-dependencies]` en la posición de develop: `requerimientos`, `importer` y `traductor` |
| `data-py/uv.lock` | Regenerado con `uvx --from uv==0.13.8 uv lock` |
| `tests/Generador/CiDelNucleoTest.php` | Aserción del comando nuevo |

- El arreglo semántico `0c663611` (`PuertosTest.php:117-119`) tiene registrados `check-arreglo-ok` y `pint-arreglo-ok`, y el bloque repetido en serie.
- **Verificación de la Tarea 1:** el bloque registrado en `verificacion.txt` (tarea=1). Lo único pendiente de la tarea 1 es el último verde de este comando, que se registra en la Tarea 2, paso 5:

```
~/bin/carga-segura e1i-1-stanpre -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor
```

No corras de nuevo ningún otro comando de la Tarea 1, salvo los dos de la Tarea 2, paso 7.

**Criterio de aceptación (sin cambios):** todo par (tarea=1, cmd) tiene su último bloque con `exit=0`.

## Tarea 2: `e1i-1-stanpre` y `e1i-f-phpstan` en verde con su texto exacto

**Archivos:** modificar `phpstan.neon`; crear `.superpowers/minimax/traductor-e1-integracion/bloqueo.md` (ignorado por git, no se commitea).

**Paso 1. Dejar en `bloqueo.md` la salida literal del rojo**, ANTES de cualquier otra verificación. Ejecuta exactamente:

```bash
V=/home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion/verificacion.txt
B=/home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion/bloqueo.md
L=$(grep -n -F 'cmd=~/bin/carga-segura e1i-1-stanpre -- ' "$V" | tail -1 | cut -d: -f1)
test -n "$L" || echo "NO ENCONTRADO"
{
  echo '# Registro de bloqueos — traductor-e1-integracion'
  echo
  echo '## 1. e1i-1-stanpre en rojo (resuelto en la Tarea 2 del re-plan)'
  echo
  echo 'Salida literal del último bloque registrado:'
  echo
  echo '```'
  sed -n "${L},/^### VERIFICAR fin/p" "$V"
  echo '```'
  echo
  echo 'Diagnóstico: el error viene de phpstan.neon, no del código de la rama ni de develop.'
  echo 'La entrada de ignoreErrors con path comodín `presets/inertia-react/archivos/app/*`'
  echo '(phpstan.neon:155-158) se reporta como no usada cuando el análisis se limita a'
  echo '`generador/Traductor`: con comodín, PHPStan no sabe si esa ruta entró al análisis.'
  echo 'Corrección autorizada por el re-plan: `reportUnmatched: false` en esa sola entrada.'
  echo 'Las corridas `e1i-1-stanpre-c` / `e1i-f-phpstan-c` con phpstan-carril.neon no estaban'
  echo 'en el plan y no cuentan como evidencia.'
} > "$B"
```

- **Comprobación:** `grep -c 'Ignored error pattern' "$B"` debe dar `1` o más.
  - Si `L` sale vacío o el grep da `0`, para y anótalo.

**Paso 2. Rojo de la Tarea 2** (mismo texto exacto, con `phpstan.neon` todavía sin tocar):

```bash
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 2 --rojo '~/bin/carga-segura e1i-1-stanpre -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor'
```

- **Esperado:** el bloque cierra con `rojo=1 exit=1` y la salida incluye `presets/inertia-react/archivos/app/*`.

**Paso 3. Editar `phpstan.neon`.** En la entrada que hoy son las líneas 155-158:

```neon
        -
            identifier: class.notFound
            message: '#(Inertia\\(Inertia|Response|Middleware)|Tighten\\Ziggy\\Ziggy)#'
            path: presets/inertia-react/archivos/app/*
```

déjala EXACTAMENTE así (cuatro líneas nuevas después de `path:`, con 12 espacios de sangría, como `path:`):

```neon
        -
            identifier: class.notFound
            message: '#(Inertia\\(Inertia|Response|Middleware)|Tighten\\Ziggy\\Ziggy)#'
            path: presets/inertia-react/archivos/app/*
            # Con comodín en `path`, PHPStan no sabe si la ruta entró al análisis y, al
            # analizar un subconjunto (`phpstan analyse generador/Traductor`), reporta el
            # patrón como no usado. En el análisis completo sí casa.
            reportUnmatched: false
```

- No toques ninguna otra línea, ni los marcadores `# >>> sólo-en-el-scaffold` / `# <<< sólo-en-el-scaffold`. La entrada sigue dentro del bloque que abre en la línea 141 y cierra en la 170 (pasa a la 174).
- **Comprobación del diff** (debe imprimir `cuatro-lineas-ok`):

```bash
test "$(git -C <ruta> diff --numstat -- phpstan.neon)" = "$(printf '4\t0\tphpstan.neon')" && echo cuatro-lineas-ok
```

**Paso 4. Verde de la Tarea 2** (mismo texto exacto):

```bash
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 2 '~/bin/carga-segura e1i-1-stanpre -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor'
```

- **Esperado:** `[OK] No errors` y `exit=0`.
- Si sale `Invalid configuration` / `Unexpected item … reportUnmatched` (la clave no existe en esta versión), o cualquier otro error, para:
  - revierte con `git -C <ruta> checkout -- phpstan.neon`;
  - pega la salida literal en `bloqueo.md`, sección «Bloqueo abierto»;
  - **no** pruebes otra configuración.

**Paso 5. Cerrar el par de la Tarea 1** (mismo texto, ahora con tarea `1`):

```bash
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 1 '~/bin/carga-segura e1i-1-stanpre -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor'
```

- **Esperado:** `exit=0`.

**Paso 6. Commit** (el hook pre-commit corre gitleaks; no hay `.php` staged):

```bash
git -C <ruta> commit --only -F <ruta>/.superpowers/minimax/traductor-e1-integracion/msg-tarea2.txt -- phpstan.neon
```

Contenido literal de `msg-tarea2.txt`:

```
phpstan: no reportar como no usado el ignore con comodín de la consola Inertia

La entrada de ignoreErrors con path presets/inertia-react/archivos/app/* se
reporta como no usada al analizar solo un subconjunto (phpstan analyse
generador/Traductor), porque con comodín PHPStan no sabe si la ruta entró al
análisis. reportUnmatched: false solo en esa entrada; el análisis completo sigue
reportando el resto de ignores sin usar.
```

**Paso 7. Tras el commit**, en serie (estos dos ya existen con tarea 1; ahora miran el commit de la Tarea 2):

```bash
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 1 'git diff --check HEAD~1 HEAD && echo check-arreglo-ok'
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 1 'git diff --name-only --diff-filter=ACMR -z HEAD~1 HEAD -- '\''*.php'\'' | xargs -0 -r ./vendor/bin/pint --test && echo pint-arreglo-ok'
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 2 'test "$(git diff --name-only HEAD~1 HEAD)" = phpstan.neon && test "$(git diff --numstat HEAD~1 HEAD)" = "$(printf '\''4\t0\tphpstan.neon'\'')" && echo solo-phpstan-neon'
```

- **Esperado:** las tres con `exit=0` e imprimen `check-arreglo-ok`, `pint-arreglo-ok` y `solo-phpstan-neon`.

**Criterios de aceptación**
- En `verificacion.txt`, el último bloque (tarea=1, `~/bin/carga-segura e1i-1-stanpre -- …`) cierra con `exit=0`.
- Existe el par rojo (tarea=2, `rojo=1 exit=1`) → verde (tarea=2, `exit=0`) del mismo comando.
- `HEAD` es un commit de un solo padre que cambia solo `phpstan.neon` (+4 −0).
- `bloqueo.md` contiene la salida literal del rojo y el diagnóstico.

## Tarea 3: anotar por qué falló el CI de `2c524de6` (job 149487525306)

**Archivo:** se agrega una sección a `.superpowers/minimax/traductor-e1-integracion/bloqueo.md`. No se commitea; no hay cambio de código ni se reescribe ningún commit.

**Paso 1. Bajar el log y extraer las líneas del fallo** (usa la cuenta `gh` por defecto; nunca `gh auth switch`):

```bash
D=/home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion
gh run view --job 149487525306 -R Hefesto-spa/hefesto-scaffold --log-failed > "$D/ci-job-149487525306.log"
sed 's/\x1b\[[0-9;]*m//g' "$D/ci-job-149487525306.log" | grep -nE 'FAILED|FAIL |⨯|✕|Failed asserting|Expecting|Tests:|PuertosTest|Pint|pint' | head -80 > "$D/ci-job-extracto.txt"
wc -l "$D/ci-job-extracto.txt"
```

- Si `gh` responde 404 o 403, para y anota la salida literal en «Bloqueo abierto».

**Paso 2. Versiones de Pest local y del lock:**

```bash
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 php -r '$i=require "vendor/composer/installed.php"; echo "vendor: ", $i["versions"]["pestphp/pest"]["pretty_version"], "\n";'
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 php -r '$l=json_decode(file_get_contents("composer.lock"),true); foreach(array_merge($l["packages"],$l["packages-dev"]) as $p){ if($p["name"]==="pestphp/pest"){ echo "lock: ", $p["version"], "\n"; } }'
git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 show 2c524de6:tests/Generador/Traductor/Acciones/PuertosTest.php | sed -n '111,121p'
```

**Paso 3. Anexar a `bloqueo.md`** con esta plantilla exacta. Rellena cada `<…>` con datos de los pasos 1-2, sin inventar; si algo no se puede determinar, escribe «no determinado» y el dato que falta.

````markdown
## 2. CI rojo de 2c524de6 (job 149487525306, «Pint + Pest»)

Líneas literales del fallo (de ci-job-extracto.txt):

```
<pegar aquí las líneas del extracto que nombran el test fallido y su mensaje>
```

Test fallido: <archivo › nombre del test, o «no es PuertosTest: <cuál>»>

Versión de Pest: vendor local <x>; composer.lock <y>.

Versión vieja de PuertosTest.php:117-119 en 2c524de6:

```
<pegar la salida del sed del paso 2>
```

Qué probaba antes en local: nada. En el Pest del vendor local, la OppositeExpectation
no define toContain y `->not->toContain('Puertos', $ruta)` pasa por __call
(vendor/pestphp/pest/src/Expectations/OppositeExpectation.php:770-784): ejecuta
toContain('Puertos', $ruta), que falla si falta CUALQUIER aguja; como el contenido
emitido no contiene su propia ruta, la negación pasaba siempre.

Causa de la diferencia local/CI: <elige UNA y complétala>
- (a) Versiones distintas de Pest (vendor <x> ≠ lock <y>): CI instala la del lock, cuya
  negación de toContain <describe lo que muestra el mensaje «Expecting … not to contain …»>.
- (b) Mismo Pest en los dos: <causa que muestre el log>.
- (c) El fallo no era de PuertosTest (<test o paso>): 0c663611 no es el arreglo de ese
  fallo; el CI de 0c663611 quedó 19/19 en verde.

¿0c663611 es el arreglo mínimo?: <sí/no y por qué, en una línea: cambia solo
PuertosTest.php:117-119 a str_contains(...)->toBeFalse($ruta), que comprueba de verdad
la ausencia de 'Puertos', 'CobroPresencial' y 'DocumentoTributario'>.
````

**Paso 4. Verificación** (debe salir 0):

```bash
env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 3 'grep -q "^## 2. CI rojo de 2c524de6" .superpowers/minimax/traductor-e1-integracion/bloqueo.md && grep -q "149487525306" .superpowers/minimax/traductor-e1-integracion/bloqueo.md && ! grep -nE "<[^>]*>" .superpowers/minimax/traductor-e1-integracion/bloqueo.md | grep -v "^.*\`" | grep -q . && echo ci-anotado'
```

- **Esperado:** imprime `ci-anotado`. El último grep falla si quedó algún marcador `<…>` sin rellenar fuera de código.
- Si sale distinto de 0, termina de rellenar la plantilla y vuelve a correr **el mismo** comando.

**Criterios de aceptación**
- `bloqueo.md` tiene la sección 2 con la línea literal del test fallido del job y la versión de Pest local y del lock.
- La sección 2 dice si la versión vieja de `PuertosTest.php:117-119` probaba algo, la causa elegida (a/b/c) y si `0c663611` es mínimo.
- El bloque (tarea=3, `ci-anotado`) tiene `exit=0`.

## Tarea final

Tras las Tareas 2 y 3, corre **en serie y en este orden** el bloque completo, cada línea con `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion final '<cmd>'`. Las comillas simples internas se escapan con `'\''`.

```
~/bin/carga-segura e1i-f-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor
~/bin/carga-segura e1i-f-pint -- ./vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php
~/bin/carga-segura e1i-f-bandit -- env -C data-py uvx --from uv==0.13.8 uv run --no-sync bandit -q -r src
~/bin/carga-segura e1i-f-rtf -- bash -c 'git diff --name-only --diff-filter=ACMR -z 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD -- "*.php" "*.py" "*.ts" "*.js" ":!tests" ":!data-py/tests" | xargs -0 -r -n1 red-team-fuzzer'
~/bin/carga-segura e1i-f-upd -- bash -c 'git diff --name-only --diff-filter=ACMR -z 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD -- "*.php" "*.py" "*.ts" "*.js" ":!tests" ":!data-py/tests" | xargs -0 -r -n1 universal-pattern-detector --with-semgrep'
test "$(git log --first-parent --format=%B 3799064c3ad1195d03f516880328b870f738f38a..HEAD | grep -ciE 'co-authored|generated with')" = 0 && echo sin-atribucion
test -z "$(git status --porcelain --untracked-files=no -- . ':!.superpowers')" && echo limpio
```

- **Esperado:** todas con `exit=0`; `e1i-f-phpstan` imprime `[OK] No errors`.
- PHPStan local es **solo** el acotado a `generador/Traductor`. El nivel 8 completo lo hace el CI de GitHub (`ci-github.sh`).
- Un hallazgo alto de un escáner (salida 1): para y repórtalo en «Bloqueo abierto» con la línea literal.

**Verificación en GitHub (la corre el arquitecto, no el constructor):**
1. `git push origin feature/traductor-e1` (sin force).
2. `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha '"$(git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 rev-parse HEAD)"`. El job de PHPStan completo comprueba que `reportUnmatched` no rompió el análisis nivel 8.
3. Comprobar que `gh pr view 182 -R Hefesto-spa/hefesto-scaffold --json mergeable` dice `MERGEABLE`.
4. Luego `revisar`.

## Fuera de alcance

- Cualquier cambio funcional al traductor, a los emisores o a los planes anteriores.
- Cualquier otra línea de `phpstan.neon`, en particular:
  - el `reportUnmatchedIgnoredErrors` global;
  - otras entradas de `ignoreErrors`;
  - `paths` / `excludePaths`.
- Reescribir commits (`0c663611`, `2c524de6`) o su mensaje: la anotación de la Tarea 3 basta (revisión 2, ítem 2).
- Borrar o usar `phpstan-carril.neon`: queda sin versionar y sin uso.
- Repetir `fusion-ok`, `fusion-ok-head1`, `arbol-intacto` o las líneas `--cached`.
- Actualizar `package.json`/`package-lock.json`, `composer.lock` o el `vendor/` local, aunque la Tarea 3 muestre una versión desfasada: solo se anota.
- Sacar la PR de borrador, hacer merge a develop (zona sensible: queda abierta), release o tag.
- Los 4 tests de `tests/Feature` que leen workflows: necesitan MariaDB y se validan solo en el CI de GitHub.
- Los tests de `data-py/tests/traductor` que requieren Node, bwrap o carga-segura: el CI no los ejercita (`conftest.py:31-34`).

PLAN_LISTO
