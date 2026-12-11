I have everything verified. Here is the rewritten plan.

---

# Plan v2 — credenciales-graneros: cerrar los ítems [REPETIDO] de la revisión 2 y publicar el reemplazo del PR #108

Repo `credenciales-graneros`, worktree `/home/cesar/ai-worktrees/credenciales-graneros-deps-menores`, rama `chore/claude-deps-menores-20261206`.
BASE fija de todas las comparaciones: **`3637162`** (el commit de Dependabot). HEAD al empezar este plan: **`5bca476`** (dos commits sobre la base: `6f75ba2` Tarea 1 y `5bca476` corrección del CHANGELOG). Objetivo: que el reemplazo del PR #108 quede con la evidencia que las dos revisiones anterioresKER noридиaron.

Este plan **reescribe** el sellado (versión 2). La Tarea 1 ya está cumplida y **se conserva tal cual**: no se vuelve a hacer, no se vuelve a verificar, no se toca su diff. Lo que estaba marcado `[REPETIDO]` en `revision-2.md` pasa a ser tarea propia, con instrucción distinta, paso a paso y comando que lo comprueba.

## Diagnóstico

**Lo que ya está hecho y no se toca (Tarea 1, commits `6f75ba2` y `5bca476`).**
`composer.json:23` exige `muni-graneros/laravel-muni-ui: ^0.24` y el lock trae `v0.24.0` ref `1ec74f80` (`composer.lock:4545-4550`); Filament `v5.12.4` (`composer.lock:1620-1621`), Livewire `v4.4.11` (`composer.lock:4206-4207`), Laravel `v13.45.0` (`composer.lock:2902-2903`) y `bezhansalleh/filament-shield` `4.2.0` (`composer.lock:359-360`). La tabla de `CLAUDE.md:250-256` ya trae esas tres cifras. El tema republicado está en `public/vendor/muni-ui/filament.css` y `tests/Feature/MuniUiAlDiaTest.php:9-16` exige `^0.24` y `/^v0\.24\.\d+$/`. El CHANGELOG tiene su entrada en `CHANGELOG.md:9-12`.

**Ítem [REPETIDO] 1 — `filament:assets` sin ninguna evidencia, y el CHANGELOG afirma su resultado.**
El plan sellado lo tenía como un punto suelto dentro del paso 2 (`plan.md:49-50`), sin verificación asociada: por eso nadie lo corrió. La evidencia acumulada (`~/.local/state/minimax-arquitecto/credenciales-graneros-deps-menores-98c60e7c2872/deps-menores/verificacion.espejo:1-62`, 62 líneas) no tiene ni una mención a `filament:assets`, y `CHANGELOG.md:11` afirma que "no produce diferencias contra lo ya publicado" sin que exista registro de esa corrida. El revisor 2 de la ronda 2 verificó la cadena de producción y同道 el punto: `composer.json:58-62` pone `@php artisan filament:upgrade` en `post-autoload-dump`, y `vendor/filament/support/src/Commands/UpgradeCommand.php:19` invoca `AssetsCommand`; o sea, **todo** `composer install` republica los assets de Filament. En producción eso no pasa (`Dockerfile:83` copia el repo y no instala; `docker/docker-entrypoint.prod.sh:35-39` solo instala si no hay `vendor/`), así que **el `public/` commiteado es lo que se sirve** y el único control es correr el comando y commitear su resultado. `vendor/filament/support/src/Commands/AssetsCommand.php:87` usa `$filesystem->replace($to, $filesystem->get($from), …)`: **siempre** sobrescribe el destino, nunca lo salta. Eso permite un rojo honesto (deriva deliberada) que el comando borra.

**Ítem [REPETIDO] 2 — la PR debe apuntar a `develop`.**
`.github/dependabot.yml:1-3` lo dice en el comentario ("Las actualizaciones entran por `develop`… una PR de dependabot contra `main` se lo salta") y `:7`, `:19`, `:31`, `:42` lo fijan con `target-branch: develop`. El plan sellado lo dejó como observación suelta (`plan.md:111` «sin push, PR, merge ni tag»), sin dueño ni comando: dos rondas después sigue sin cerrarse.

**Ítem [REPETIDO] 3 — falta la evidencia del CI.**
`plan.md:41-42` y `plan.md:113` lo ponían como condición de aprobación ("que el arquitecto agrega como evidencia con `ci-github.sh` antes de `revisar`"), pero `verificacion.espejo:1-62` no tiene ninguna línea con `ci-github.sh`. Consecuencia medida: `tests/Feature/MuniUiAlDiaTest.php` —el test que este carril modifica— **nunca se ha ejecutado**: es la única comprobación que puede satisfacer el sha256 contra el paquete instalado en limpio, y es justo la que falló en el run 47677273034. `scripts/ci-github.sh:80-87` mapea el dueño `Graneros-Municipalidad` a la cuenta `muni-graneros` y resuelve solo el token; `scripts/comprobar-entrega.sh:152-167` exige que cada `## Tarea N` del plan tenga un bloque verde en `verificacion.txt`.

**Ítem [REPETIDO] 4 — el escudo del panel no existe y el pie de la barra lateral lo pide.**
`vendor/muni-graneros/laravel-muni-ui/src/Filament/MuniPanel.php:105` emite `<img src="vendor/muni-ui/logo-graneros.png">` en el hook `SIDEBAR_FOOTER`; el propio `:24` documenta `vendor:publish --tag=muni-ui-images --tag=muni-ui-filament`; y `vendor/muni-graneros/laravel-muni-ui/src/MuniUiServiceProvider.php:30-32` publica `resources/images` → `public/vendor/muni-ui`. El paquete trae el archivo (`vendor/muni-graneros/laravel-muni-ui/resources/images/logo-graneros.png`) pero **en `public/vendor/muni-ui/` no hay ningún `.png`**: 404 en todas las pantallas del panel. El test general no lo ve porque `tests/Feature/AssetsDelPanelPublicadosTest.php:21` solo casa `css|js`.

**Lo que NO es un defecto (para que no vuelva como ítem).** `universal-pattern-detector` dijo "0 archivos analizados" porque el diff acumulado es CSS + Markdown + un test de PHP ya commiteado: la base de comparación era el propio test. Este carril vuelve a tener `.php` en el diff (`tests/Feature/MuniUiAlDiaTest.php`), así que el detector recupera señal; su salida se anexa igual.

## Patrones de diseño (Refactoring Guru)

**No.** No se introduce código de aplicación: este carril publica copias de assets que el paquete ya trae, ajusta una entrada de CHANGELOG y publica la rama. No hay tres casos, ni acoplamiento, ni abstracción que extraer; un arreglo de causa no es un patrón.

## Datos de cliente: no

## Tarea 1: (CONSERVADA — ya cumplida, no rehacer)

Los commits `6f75ba2` y `5bca476` ya dejaron el tema republicado, el test exigiendo `^0.24`/`v0.24.x`, la tabla de `CLAUDE.md` con las tres cifras del lock y la entrada del CHANGELOG con la redacción corregida. **No la ejecutes, no la verifiques otra vez, no cambies ninguno de esos archivos** salvo lo que diga la Tarea 3 (la fecha del encabezado del CHANGELOG) y la Tarea 4 (una fila más en el dataset de `tests/Feature/MuniUiAlDiaTest.php`). Su evidencia ya está en `verificacion.txt` (`tarea=1`, último bloque `exit=0`) y no se borra.

## Tarea 2: `filament:assets` con evidencia — la copia publicada es la del vendor instalado

**Dueño:** el constructor. **Cierra el ítem [REPETIDO] 1.**

**Archivos:** `public/js/filament/**`, `public/css/filament/**`, `public/fonts/filament/**` (solo si el comando los cambia). Ningún archivo de código, ningún archivo de `vendor/`.

**Precondición (si falla, hay que instalar):** el `vendor/` de este worktree ya está instalado (Paso 0 de la ronda anterior). Verifícalo primero; si el chequeo falla, instala con
`~/bin/carga-segura composer-credenciales -- bash /home/cesar/ai-worktrees/dev26/composer-muni.sh install --no-interaction --no-scripts`
y vuelve a correr el chequeo. **Nunca** edites `composer.lock` a mano y nunca uses el `composer` del host.

**Paso 2.1 — precondition (verde).**
```
bash $S/verificar.sh deps-menores 2 'test -f vendor/filament/filament/dist/echo.js && test -f vendor/muni-graneros/laravel-muni-ui/resources/images/logo-graneros.png && test -f vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css && test "$(jq -r "[.packages[],.\"packages-dev\"[]]|.[]|select(.name==\"muni-graneros/laravel-muni-ui\")|.version" composer.lock)" = "v0.24.0"'
```
Salida esperada: sin texto; `### VERIFICAR fin tarea=2 rojo=0 exit=0`.

**Paso 2.2 — ROJO. La deriva deliberada y el control que la ve.**
El comando introduce una deriva de una línea en un asset publicado y después exige que no haya deriva: el `test -z` falla a propósito. Salida esperada: la línea ` M public/js/filament/filament/echo.js` y `### VERIFICAR fin tarea=2 rojo=1 exit=1`. **Un `exit=1` aquí es el resultado esperado**; `verificar.sh` con `--rojo` sale 0 cuando el comando falla (`scripts/verificar.sh:181-185`).
```
bash $S/verificar.sh deps-menores 2 --rojo 'printf "/* deriva deliberada: control de republicacion de assets */\n" >> public/js/filament/filament/echo.js; git -c core.fsmonitor= status --porcelain -- public/js/filament; test -z "$(git -c core.fsmonitor= status --porcelain -- public/js/filament public/css/filament public/fonts/filament)"'
```

**Paso 2.3 — el comando. Esta es la evidencia que faltaba.**
```
bash $S/verificar.sh deps-menores 2 '~/bin/carga-segura publicar-credenciales -- env APP_ENV=testing php artisan filament:assets'
```
Salida esperada: la lista de assets publicados y `Successfully published assets!`, con `### VERIFICAR fin tarea=2 rojo=0 exit=0`. Si el comando no arranca o sale distinto de 0: `bloqueo.md` con la salida literal y terminar. Nunca copies a mano desde `vendor/`.

**Paso 2.4 — la deriva desapareció: la copia publicada es la del vendor.**
```
bash $S/verificar.sh deps-menores 2 'cmp -s public/js/filament/filament/echo.js vendor/filament/filament/dist/echo.js'
```
Salida esperada: sin texto; `exit=0`. Esto prueba las dos cosas a la vez: que el comando corrió de verdad (borró la deriva que el rojo dejó) y que lo publicado es byte a byte lo del vendor instalado.

**Paso 2.5 — el listing que decide la rama.**
```
bash $S/verificar.sh deps-menores 2 'git -c core.fsmonitor= status --porcelain -- public/js/filament public/css/filament public/fonts/filament'
```
`git status --porcelain` sale 0 siempre; el contenido de la salida es el que decide:
- **Rama A (salida vacía):** el comando no cambió nada ⇒ no hay commit que hacer en esta tarea ⇒ la frase del CHANGELOG se queda como está (solo cambia la fecha, Tarea 3).
- **Rama B (salida con rutas):** el comando cambió assets ⇒ hay que commitearlos (Paso 2.7) ⇒ la frase del CHANGELOG pasa a la de la rama B (Tarea 3).

**Paso 2.6 — nada se escribió fuera de las rutas permitidas.**
```
bash $S/verificar.sh deps-menores 2 'test -z "$(git -c core.fsmonitor= status --porcelain -- public | grep -vE "^.. public/(vendor/muni-ui/|js/filament/|css/filament/|fonts/filament/)")"'
```
Salida esperada: sin texto; `exit=0`. **Si imprime algo** (por ejemplo `public/js/<otro-plugin>/…`): `bloqueo.md` con esa salida literal y terminar; no lo commitees ni lo borres (la objeción 1 de `critica-plan.md`).

**Paso 2.7 — commit (solo en Rama B).**
```
test -d public/js/filament && test -d public/css/filament && test -d public/fonts/filament
git add -- public/js/filament public/css/filament public/fonts/filament
git commit --only -- public/js/filament public/css/filament public/fonts/filament -m "chore(deps): republica los assets de Filament 5.12.4"
```
Si alguno de los tres directorios no existiera: `bloqueo.md` con `ls public/js public/css public/fonts` y terminar (objeción 6 de `critica-plan.md`). El mensaje va en español y sin atribución a IA.

**Criterios de aceptación de la Tarea 2**
1. `verificacion.txt` tiene un bloque `tarea=2 rojo=1 exit=1` (la deriva se vio) **y** al menos un bloque `tarea=2 rojo=0 exit=0` con la salida de `filament:assets` (el comando corrió).
2. `public/js/filament/filament/echo.js` es byte a byte igual a `vendor/filament/filament/dist/echo.js` (el `cmp` verde).
3. `git status --porcelain -- public` no lista nada fuera de `public/vendor/muni-ui/`, `public/js/filament/`, `public/css/filament/`, `public/fonts/filament/`.
4. Rama B: los assets republicados quedan commiteados y el árbol queda limpio; Rama A: no hay commit nuevo en esta tarea.

## Tarea 3: el CHANGELOG dice lo que pasó (y la fecha es la del commit)

**Dueño:** el constructor. **Cierra la obs. 1 y la obs. 2 de `revision-2.md`** (el texto sellado quedó desactualizado y la fecha no coincidía con los commits).

**Archivo:** `CHANGELOG.md` (solo la entrada `### 2026-12-06 · Dependencias menores`, en `CHANGELOG.md:9-12`).

**Paso 3.1 — la fecha.** En `CHANGELOG.md:9`, `### 2026-12-06 · Dependencias menores` pasa a `### 2026-12-07 · Dependencias menores` (los commits `6f75ba2` y `5bca476` son del 7 de diciembre).

**Paso 3.2 — la frase, según la rama que decidió el Paso 2.5.**
- **Rama A** (no hubo diferencias): `CHANGELOG.md:11` **se deja tal cual** (ya dice que los assets de Filament no cambian). No lo reescribas.
- **Rama B** (hubo diferencias): en `CHANGELOG.md:11`, la segunda oración
  «los assets de Filament (`public/js|css|fonts/filament`) no cambian: `filament:assets` con la 5.12.4 no produce diferencias contra lo ya publicado.»
  se reemplaza por
  «y los assets de Filament (`public/js|css|fonts/filament`) van republicados en el commit.»
  dejando el resto de la línea igual («El tema del panel (`public/vendor/muni-ui`) va republicado en el commit;» → «El tema del panel (`public/vendor/muni-ui`) **y** los assets de Filament (`public/js|css|fonts/filament`) van republicados en el commit.»).

**Paso 3.3 — verificaciones (la última es la que decide la tarea).**
```
bash $S/verificar.sh deps-menores 3 'grep -qF "### 2026-12-07 · Dependencias menores" CHANGELOG.md && ! grep -qF "### 2026-12-06 · Dependencias menores" CHANGELOG.md'
```
y **solo una** de estas dos, según la rama (tiene que ser la última):
```
bash $S/verificar.sh deps-menores 3 'grep -qF "no cambian" CHANGELOG.md && grep -qF "los assets de Filament" CHANGELOG.md'      # Rama A
bash $S/verificar.sh deps-menores 3 'grep -qF "van republicados en el commit" CHANGELOG.md && ! grep -qF "no cambian" CHANGELOG.md'  # Rama B
```
Salida esperada: sin texto; `exit=0` en los dos casos.

**Paso 3.4 — commit.**
```
git commit --only -- CHANGELOG.md -m "docs(changelog): fecha y redacción de las dependencias menores"
```

**Criterios de aceptación de la Tarea 3**
1. El encabezado de la entrada dice `2026-12-07` y no queda `2026-12-06`.
2. La frase sobre los assets de Filament corresponde a la rama que decidió el Paso 2.5 (no se afirma "no cambian" si hubo diferencias).
3. `git status --porcelain` queda vacío.

## Tarea 4: el escudo del panel — `public/vendor/muni-ui/logo-graneros.png`

**Dueño:** el constructor. **Cierra el ítem [REPETIDO] 4** (404 en todas las pantallas del panel).

**Archivos:** `public/vendor/muni-ui/logo-graneros.png` (nuevo, binario, copiado del paquete) y `tests/Feature/MuniUiAlDiaTest.php` (dataset + mensaje).

**Paso 4.1 — ROJO: el archivo que el panel pide no existe.**
```
bash $S/verificar.sh deps-menores 4 --rojo 'test -f public/vendor/muni-ui/logo-graneros.png'
```
Salida esperada: sin texto; `### VERIFICAR fin tarea=4 rojo=1 exit=1` (es el rojo esperado; `verificar.sh` sale 0).

**Paso 4.2 — el test primero (dataset y mensaje).** En `tests/Feature/MuniUiAlDiaTest.php`:
- Añade **una** fila al dataset de `:23-27`, después de la de `nombre-accesible-select.js`:
  ```php
  ['resources/images/logo-graneros.png', 'vendor/muni-ui/logo-graneros.png'],
  ```
- En el mensaje de `:22`, cambia `republicar con vendor:publish --tag=muni-ui-filament --force:` por `republicar con vendor:publish --tag=muni-ui-filament --tag=muni-ui-images --force:`.
No toques nada más del archivo.

**Paso 4.3 — publicar el escudo.**
```
~/bin/carga-segura publicar-credenciales -- env APP_ENV=testing php artisan vendor:publish --tag=muni-ui-images --force
```
Debe crear `public/vendor/muni-ui/logo-graneros.png` y **nada más** bajo `public/vendor/muni-ui/` (el paquete solo trae ese PNG). Si publica otro archivo: `bloqueo.md` con `git status --porcelain -- public/vendor/muni-ui` y terminar. Si el comando no arranca: `bloqueo.md` con la salida literal y terminar.

**Paso 4.4 — verificaciones (la última es la que decide la tarea).**
```
bash $S/verificar.sh deps-menores 4 'test -f public/vendor/muni-ui/logo-graneros.png && cmp -s public/vendor/muni-ui/logo-graneros.png vendor/muni-graneros/laravel-muni-ui/resources/images/logo-graneros.png'
bash $S/verificar.sh deps-menores 4 'grep -qF "resources/images/logo-graneros.png" tests/Feature/MuniUiAlDiaTest.php && grep -qF "vendor/muni-ui/logo-graneros.png" tests/Feature/MuniUiAlDiaTest.php && grep -qF "tag=muni-ui-images" tests/Feature/MuniUiAlDiaTest.php'
bash $S/verificar.sh deps-menores 4 '~/bin/carga-segura pint-credenciales -- php vendor/bin/pint --test tests/Feature/MuniUiAlDiaTest.php'
```
Salida esperada: la tercera imprime `{"tool":"pint","result":"passed"}`; las tres con `exit=0`.

**Paso 4.5 — commit.**
```
git add -- public/vendor/muni-ui/logo-graneros.png
git commit --only -- public/vendor/muni-ui/logo-graneros.png tests/Feature/MuniUiAlDiaTest.php -m "fix(panel): publica el escudo que pide el pie de la barra lateral"
```

**Criterios de aceptación de la Tarea 4**
1. `public/vendor/muni-ui/logo-graneros.png` existe y es byte a byte el del paquete (`cmp` verde).
2. `tests/Feature/MuniUiAlDiaTest.php` tiene la cuarta fila del dataset y el mensaje menciona `--tag=muni-ui-images`.
3. Pint verde sobre ese archivo.
4. El commit toca solo esos dos paths.

## Tarea 5: publicar la rama, abrir la PR contra `develop` y dejar el CI en verde

**Dueño:** el constructor. **Cierra los ítems [REPETIDO] 2 y 3.** El objetivo de este carril es reemplazar el PR #108, así que la publicación está dentro del alcance. **El merge y el cierre del PR #108 NO están en este carril** (los hace el coordinador con la aprobación).

**Paso 5.1 — todo commiteado antes de publicar.**
```
bash $S/verificar.sh deps-menores 5 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
```
Salida esperada: sin texto; `exit=0`. Si no está vacío: commitear lo que falte o `bloqueo.md`.

**Paso 5.2 — push de la rama.**
```
git push -u origin chore/claude-deps-menores-20261206
```
Si el push es rechazado (por ejemplo por `non-fast-forward`), **no fuerces nunca**: `bloqueo.md` con la salida literal y sigue con las tareas independientes.

**Paso 5.3 — la PR contra `develop` (nunca contra `main`).**
```
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr create -R Graneros-Municipalidad/credenciales-graneros --base develop --head chore/claude-deps-menores-20261206 --draft --title "chore(deps): menores sin shield y tema de muni-ui 0.24 republicado" --body "Reemplaza el PR #108 de Dependabot (grupo dependencias-menores). Sube laravel-muni-ui a ^0.24 (lock v0.24.0) y deja Filament v5.12.4, Livewire v4.4.11 y Laravel v13.45.0; filament-shield sigue en ~4.2.0. Republica la copia publicada del tema del panel (public/vendor/muni-ui) y publica el escudo que el pie de la barra lateral pide. Sin migraciones ni configuración nueva: al desplegar basta composer install sobre el lock."
```
Si ya existe una PR para esa rama, `gh pr edit <número> -R Graneros-Municipalidad/credenciales-graneros --base develop`. Nunca uses `gh auth switch`.

**Paso 5.4 — verificar la base y la rama de la PR (el ítem [REPETIDO] 2, comprobable).**
```
bash $S/verificar.sh deps-menores 5 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view -R Graneros-Municipalidad/credenciales-graneros --json baseRefName,headRefName,url | jq -e ".baseRefName == \"develop\" and .headRefName == \"chore/claude-deps-menores-20261206\""'
```
Salida esperada: `true`; `exit=0`. Si `baseRefName` no es `develop`, corrige la PR (`gh pr edit … --base develop`) y vuelve a verificar.

**Paso 5.5 — el push quedó en el remoto.**
```
bash $S/verificar.sh deps-menores 5 'test "$(git -c core.fsmonitor= rev-parse HEAD)" = "$(git -c core.fsmonitor= rev-parse origin/chore/claude-deps-menores-20261206)"'
```
Salida esperada: sin texto; `exit=0`.

**Paso 5.6 — el CI en verde (el ítem [REPETIDO] 3).**
```
bash $S/verificar.sh deps-menores 5 'bash $S/ci-github.sh --repo Graneros-Municipalidad/credenciales-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120 --timeout 3600'
```
Salida esperada: el reporte TSV de los checks y la línea `ci-github: …: N checks, N verdes, 0 no verdes, 0 pendientes`, con `### VERIFICAR fin tarea=5 rojo=0 exit=0`. Códigos distintos de 0 de `ci-github.sh`: `1` hay checks no verdes (mira el reporte: si es un fallo real del repo, se corrige y se vuelve a pushear; si es del entorno, `bloqueo.md`), `2` API no disponible, `3` el commit no está publicado o la cuenta no tiene acceso, `4` no hay checks (el workflow no corrió en esta rama), `124` pendientes al agotar el tiempo (espera y repite). **El job que bloquea es «Pint + Pest»** (`.github/workflows/ci.yml:101-118`: Pint, PHPStan nivel 8, `composer audit`, migraciones y `pest`); «Playwright E2E» es informativo en PR (`ci.yml:135-143`). Esta verificación puede tardar 10-20 minutos: **espera hasta 3900 s**, no 540.

**Criterios de aceptación de la Tarea 5**
1. La rama `chore/claude-deps-menores-20261206` está publicada y `origin/…` == HEAD local.
2. Existe una PR de `chore/claude-deps-menores-20261206` hacia **`develop`** (verificado con `jq`, no de memoria).
3. `ci-github.sh` devuelve 0 con todos los checks en verde, y esa salida queda en `verificacion.txt` con `tarea=5`.
4. `tests/Feature/MuniUiAlDiaTest.php` —modificado por este carril— pasó en el CI (es la prueba que falló en el run 47677273034).

## Verificación final

Lanza cada línea con la plantilla de «Cómo se corre cada verificación», una por vez, y espera su `### VERIFICAR fin`:

```
bash $S/verificar.sh deps-menores final 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
bash $S/verificar.sh deps-menores final 'test -z "$(git -c core.fsmonitor= diff --name-only 3637162 HEAD -- composer.json composer.lock)"'
bash $S/verificar.sh deps-menores final 'diff <(git -c core.fsmonitor= show 3637162:composer.lock | jq -r "[.packages[],.\"packages-dev\"[]]|.[]|\"\\(.name) \\(.version) \\(.source.reference)\"") <(jq -r "[.packages[],.\"packages-dev\"[]]|.[]|\"\\(.name) \\(.version) \\(.source.reference)\"" composer.lock)'
bash $S/verificar.sh deps-menores final 'test -z "$(git -c core.fsmonitor= diff --name-only 3637162 HEAD | grep -vxE "^(CHANGELOG\.md|CLAUDE\.md|tests/Feature/MuniUiAlDiaTest\.php|public/vendor/muni-ui/(filament\.css|filepond-video\.js|nombre-accesible-select\.js|logo-graneros\.png)|public/(js|css|fonts)/filament/.*)$")"'
bash $S/verificar.sh deps-menores final 'red-team-fuzzer --base 3637162 .'
bash $S/verificar.sh deps-menores final 'universal-pattern-detector --with-semgrep --base 3637162 .'
```
La tercera dice que ninguna versión ni referencia del lock cambió respecto de la base; la cuarta que el diff acumulado contra `3637162` solo toca las rutas permitidas (más los assets de Filament si se dio la Rama B). Los dos escáneres deben salir con `exit=0`; salida 1 = hallazgo alto, se corrige antes de seguir.

## Cómo se corre cada verificación

Una verificación a la vez, desacoplada del shell, en el mismo shell donde se definen `S`, `D`, `V` y `K`:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/deps-menores
V=$D/verificacion.txt
K=/home/cesar/ai-worktrees/dev26/composer-muni.sh
antes=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null); antes=${antes:-0}
setsid nohup bash $S/verificar.sh deps-menores <N|final> [--rojo] '<comando literal>' >> $D/lanzamientos.log 2>&1 < /dev/null &
timeout 540 bash -c "until [ \$(grep -c '^### VERIFICAR fin ' $V) -gt $antes ]; do sleep 20; done"
```
- Para la verificación del CI (Paso 5.6), el `timeout` de la espera es **3900**, no 540.
- `verificacion.txt` es de **solo anexar**: solo lo escribe `verificar.sh`. No lo edites, no lo recortes, no lo archives, no dejes otro `verificacion*` al lado (`scripts/comprobar-entrega.sh:213-224`).
- Si `verificar.sh` sale **65** (hay un bloque abierto de una verificación anterior): no sigas, escribe `bloqueo.md` con la salida literal y termina la tarea; el arquitecto rehace con un slug nuevo.
- Si `verificar.sh` sale **75**: hay otra verificación en curso; espera y repite.

**Reglas de todo el carril.**
- Si cualquier verificación sin `--rojo` sale distinta de 0, o si un hook rechaza un commit: `$D/bloqueo.md` con la salida literal y terminar. **Nunca** `--no-verify`, nunca `git add -A`/`git add .`, nunca Docker, nunca editar el lock a mano.
- Antes de cualquier `git add`: `git -c core.fsmonitor= status --porcelain --untracked-files=all` solo puede listar `public/vendor/muni-ui/{filament.css,filepond-video.js,nombre-accesible-select.js,logo-graneros.png}`, `public/js/filament/`, `public/css/filament/`, `public/fonts/filament/`, `CHANGELOG.md`, `CLAUDE.md` y `tests/Feature/MuniUiAlDiaTest.php`. Cualquier otra ruta → `bloqueo.md` con esa salida y terminar.
- Nunca `git stash` (la pila es compartida), nunca cambies de rama, nunca toques `.env*`, `.githooks`, `~/.claude`, el arnés ni `CARGA_*`.
- **Composer:** siempre `bash $K …` (Composer 2.11.3 con `COMPOSER_AUTH` de muni-graneros; no imprime el token). Nunca el `composer` del host ni `-w`/`-W`. Si `K` sale 90/91 o Composer da 401/403/404: `bloqueo.md` y terminar.
- Todo commit: mensaje en español, con el porqué, **sin** `Co-Authored-By` ni atribución a IA.

## Cambios al plan

1. **Ningún criterio de aceptación de la Tarea 1 cambió.** Se conserva tal cual, con su diff y su evidencia. La fecha del encabezado del CHANGELOG y la cuarta fila del dataset son correcciones puntuales pedidas por la revisión 2 (obs. 1 y obs. 2), no cambios de criterio.
2. **`filament:assets` deja de ser un punto suelto** dentro del paso 2 del plan sellado (`plan.md:49-50`, sin verificación asociada, y por eso nadie lo corrió) y pasa a ser la Tarea 2, con rojo que demuestra que el control tiene dientes (deriva deliberada de una línea en `public/js/filament/filament/echo.js`), comando que se ejecuta con su salida en la evidencia, y verde que prueba que lo publicado es byte a byte lo del vendor. Es la instrucción **distinta** que pedía el ítem [REPETIDO].
3. **La publicación pasa de precondición suelta a tarea con dueño y comandos**: `plan.md:41-42`/`plan.md:113` y `plan.md:111` la dejaban como "precondición del arquitecto" sin nadie ni comando, y por eso dos rondas seguidas la cerraron sin hacer. Ahora es la Tarea 5, con el push, el `--base develop` verificado con `jq`, y `ci-github.sh` registrado en `verificacion.txt` con `tarea=5`. El merge y el cierre del PR #108 siguen fuera de alcance.
4. **Se añade la Tarea 4 (el escudo)**: era una observación `[REPETIDO]` en las dos revisiones y es un 404 real en todas las pantallas del panel (`MuniPanel.php:105`); el plan sellado excluía expresamente cualquier archivo nuevo bajo `public/vendor/muni-ui/`, y esa exclusión ya no aplica.
5. **Se re-sella el texto del CHANGELOG**: `plan.md:62` seguía pidiendo la redacción vieja ("los assets de Filament … van republicados en el commit") que la revisión 1 corrigió en `5bca476`; ahora el plan lleva las dos ramas explícitas (A: no cambian; B: van republicados) según lo que devuelva el Paso 2.5.
6. **Se mantiene fuera de alcance** el control que ata `public/js|css|fonts/filament` al vendor (obs. `[REPETIDO]` de las dos revisiones), con la receta exacta abajo.

## Fuera de alcance

- **Atar `public/js|css|fonts/filament` al vendor con un test.** La receta concreta, para la próxima tarea: comparar el **blob commiteado** contra el vendor (comparar el archivo del disco es vacuo en el CI: `composer.json:58-62` corre `filament:upgrade` → `filament:assets` y republica antes de correr Pest), o agregar al CI un paso `git diff --exit-code -- public/js/filament public/css/filament public/fonts/filament` después del `composer install` (`ci.yml:94`). La segunda toca `.github/workflows/ci.yml`, que es **zona sensible** (`scripts/zonas-sensibles.txt`): tarea aparte, con su propia revisión.
- **Borrar los assets huérfanos** que la 5.12.4 ya no publica (`public/css/filament/forms/forms.css`, `public/css/filament/support/support.css`, `public/js/filament/tables/components/table.js` y 7 `.woff2` de más en `public/fonts/filament/filament/inter/`). `filament:assets` no borra nada (`AssetsCommand.php:25-67` solo copia). No rompen nada y no se tocaron en las dos rondas anteriores.
- `bezhansalleh/filament-shield` (queda en `~4.2.0`; su subida a 4.3 rompe permisos y la evalúa Codex), cualquier otra versión del lock, `composer.json`, `composer.lock`, `.env*`, `.githooks`, `~/.claude`, el arnés, `CARGA_*`, `docker/`, `Dockerfile`.
- Sin merge a `develop`/`main`, sin tag, sin despliegue, sin cerrar el PR #108 (los hace el coordinador con la aprobación). Sin tocar `.github/workflows/ci.yml`.
- La suite completa (Pest + Pint + PHPStan + Playwright) la corre el CI del PR en GitHub, en la Tarea 5. En local no se corre Pest: este worktree no tiene MariaDB/Redis garantizados y el CI es quien mide `MuniUiAlDiaTest` en limpio, que es justo lo que falló en el run 47677273034.

PLAN_LISTO
