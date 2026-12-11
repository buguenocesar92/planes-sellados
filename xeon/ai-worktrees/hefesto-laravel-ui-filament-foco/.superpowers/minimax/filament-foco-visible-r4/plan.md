# filament-foco-visible-r4 — evidencia del foco visible del panel Filament (carril de corrección)

Repo `hefesto-laravel-ui`, worktree `/home/cesar/ai-worktrees/hefesto-laravel-ui-filament-foco`, rama
`bugfix/claude-filament-foco-visible`, PR #18 (base `develop`).
**Base de este plan: `7c4267d`** (HEAD de la rama al sellar). `3a36de6` aparece solo como origen de la hoja con el
defecto, para el rojo de la Tarea 2. `bf67582` aparece solo como origen de los archivos sin los candados de #22, para
el rojo de la Tarea 3.

Este carril no construye código. Lo construido en r1–r3 no se rehace. Las tareas de r4 registran con `verificar.sh`
el rojo y el verde de cada tarea sobre HEAD, y la verificación final exige que el banco haya corrido en el CI de
GitHub. Responde a la crítica de r3 (Opus, «CRITICA: OBJECIONES»).

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1 se corre `test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot no responde y DeepSeek da 402. Se sella con la
crítica de Codex registrada (`critica-codex.txt`, veredicto literal al final) y `ARQ_CRITICA_PLAN=0`. Las objeciones se
incorporaron antes de sellar: ver «Respuesta a la crítica de Codex (4-dic)».

## Estado

| Tarea | Qué hace | Commits (ya en la rama) |
|---|---|---|
| 1 | Banco de navegador del foco del panel: `tests/FocoDelPanelNavegadorTest.php` y `tests/navegador/foco-del-panel.py` | `8c6a3a1` (banco), `950a258` (el timeout de Playwright cuenta como fallo) |
| 2 | El tema declara el foco como contorno: `resources/css/hefesto-ui-filament.css`, `tests/FocoDelPanelFilamentTest.php`, `CHANGELOG.md` | `01dcecf` |
| 3 | El banco cumple los candados de #22: grupo `bancos`, `lanzamiento.py`, línea en `paths:` de `.github/workflows/bancos-navegador.yml` | `7c4267d` |

- `bf67582`: merge de develop `e85293d` (#22, bancos en GitHub Actions) en la rama.
- El PR #18 toca `.github/workflows/bancos-navegador.yml`, `CHANGELOG.md`, `resources/css/hefesto-ui-filament.css`,
  `tests/FocoDelPanelFilamentTest.php`, `tests/FocoDelPanelNavegadorTest.php` y `tests/navegador/foco-del-panel.py`
  (`gh pr diff 18 --name-only`, 3-dic). Cuatro de esos archivos están en `on.pull_request.paths` del workflow de
  bancos (`resources/**`, `tests/navegador/**`, `.github/workflows/bancos-navegador.yml` y
  `tests/FocoDelPanelNavegadorTest.php`), así que el job de bancos se dispara en #18. El PR no viene de un fork
  (`isCrossRepository: false`), así que no lo frena el `if:` del job.
- 3-dic: `gh pr checks 18` muestra `Bancos de navegador: fail`, `Pint + PHPStan + Pest: fail` y
  `Aviso de PR desde un fork: skipping`. Los dos `fail` se deben a que Actions está bloqueado por cobro. Hasta que eso
  se resuelva, el final remoto no puede pasar. Eso es lo correcto: el final exige que el banco haya corrido.

## Datos de cliente: no

El carril toca CSS del tema del panel, pruebas y un banco de navegador del kit; no hay datos de ningún cliente ni
de la municipalidad, ni fixtures con personas reales.

## Diagnóstico

- El defecto (reporte del 2026-12-01 desde `hefesto-scaffold`) era que la sombra decorativa del botón primario
  (`resources/css/hefesto-ui-filament.css`, regla sin capa de `.fi-btn.fi-color-primary`) pisaba el `box-shadow` con
  que Filament dibuja el foco (`@layer components`). El botón enfocado se veía igual que sin foco (WCAG 2.4.7). El
  anillo gris al 10 % no llegaba a 3:1 (WCAG 1.4.11). La Tarea 2 lo corrigió con un `outline` de 3 px.
- Lo que falta, según la crítica de r3:
  - la Tarea 1 no tenía evidencia que tocara sus propios archivos (obj. 3);
  - el final remoto aceptaba un job de bancos en `skipping` (obj. 4);
  - el rojo de la Tarea 2 venía de una base que no se había comprobado contra `e85293d` (obj. 5);
  - el rojo de la Tarea 3 ya no podía fallar sobre HEAD (obj. 1).
- `tests/FocoDelPanelNavegadorTest.php` tiene dos pruebas (`--list-tests`, 3-dic):
  1. `genera el banco de navegador en build/foco-del-panel/`: rinde con Blade el marcado real de Filament y escribe
     `build/foco-del-panel/{claro,oscuro}.html` (`build/` está en `.gitignore`). Solo se salta si falta
     `vendor/filament/filament/dist/theme.css`, que en este worktree existe. No abre navegador.
  2. `en Chromium: el foco de los seis controles del panel se ve, en claro y en oscuro`: lanza
     `.venv-a11y/bin/python tests/navegador/foco-del-panel.py`, o sea Chromium. Este worktree no tiene `.venv-a11y`,
     así que la prueba se salta con el motivo «Sin .venv-a11y … no hay Chromium». Además, la regla del 2-dic prohíbe
     correr navegador en local. Por eso se excluye con `--filter "genera el banco"`. Con el filtro, `--list-tests`
     pasa de 2 pruebas a 1. Esa prueba de Chromium solo corre en el job `Bancos de navegador` de GitHub, y el final
     remoto exige que ese job salga en `pass`.
- `tests/BancosDeNavegadorEnCiTest.php` lee el workflow y los bancos como texto, sin navegador. Vigila los candados
  de #22:
  - grupo `bancos` (`:141`);
  - banco lanzado por alguna prueba del grupo (`:171`);
  - archivo del grupo en `paths:` (`:187`);
  - `launch(**opciones_de_lanzamiento(...))` y el import de `lanzamiento` (`:202`).
- Comprobación de la obj. 5: la hoja y sus pruebas no cambiaron entre `3a36de6` y `e85293d`.
  `git diff 3a36de6 e85293d -- resources/css/hefesto-ui-filament.css tests/TemaFilamentTest.php tests/FocoVisibleTest.php tests/Pest.php`
  sale vacío (3-dic: `test -z …` → rc=0). Por eso el rojo con la hoja de `3a36de6` sigue siendo válido.
- Medido en el worktree (3-dic, HEAD `7c4267d`, con `carga-segura`), con `git status --short` vacío al terminar:

| Comando | Resultado |
|---|---|
| verde de la Tarea 1 | `BancosDeNavegadorEnCiTest`: 15 pasan. «genera el banco»: 1 pasa. `py_compile`: rc 0 |
| rojo de la Tarea 2 | 10 fallan, 10 pasan (rc 1); la hoja vuelve a HEAD |
| verde de la Tarea 2 | 25 pasan |
| rojo de la Tarea 3 | 3 fallan en `BancosDeNavegadorEnCiTest`, 12 pasan (rc 1); los tres archivos vuelven a HEAD |
| verde de la Tarea 3 | 29 pasan. `py_compile`: rc 0 |
| `pint --test` | passed |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 hallazgos |

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Este carril solo registra evidencia con comandos de prueba. Lo ya
  construido es CSS del tema y bancos de prueba, sin una estructura de objetos que ordenar.

## Tarea 1 — Evidencia del banco de navegador del foco (commits `8c6a3a1`, `950a258`)

No se cambia ningún archivo. Se registran los verdes de los archivos de la Tarea 1 sin navegador.

**Sin rojo local, por esta razón:** el rojo real de la Tarea 1 es que el banco detecte el defecto en Chromium con la
hoja de `3a36de6`. Eso exige navegador, que en local está prohibido (regla del 2-dic) y que este worktree no tiene
(`.venv-a11y` no existe). Borrar los archivos para que el comando falle solo probaría que no existen, no que el banco
mide algo. Ese rojo no se registra.

El rojo del defecto queda cubierto de dos maneras:
- localmente, por el rojo de la Tarea 2 (las pruebas estáticas del foco fallan con la hoja de `3a36de6`);
- en GitHub, por el job `Bancos de navegador`, que el final remoto exige en `pass`.

**Verdes (en este orden):**

```bash
bash $S/verificar.sh filament-foco-visible-r4 1 "python3 -c 'compile(open(\"tests/navegador/foco-del-panel.py\").read(), \"foco-del-panel.py\", \"exec\")'"
bash $S/verificar.sh filament-foco-visible-r4 1 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php --fail-on-incomplete --fail-on-skipped'
bash $S/verificar.sh filament-foco-visible-r4 1 'vendor/bin/pest tests/FocoDelPanelNavegadorTest.php --filter "genera el banco" --fail-on-incomplete --fail-on-skipped'
```

Resultado esperado:
- compilación del `.py` sin escribir bytecode: rc 0.
- `BancosDeNavegadorEnCiTest`: 15 pasan.
- `FocoDelPanelNavegadorTest` filtrado: 1 pasa, 0 saltadas. Solo corre «genera el banco». La prueba de Chromium queda
  fuera por el filtro, como se explica en el Diagnóstico.

`BancosDeNavegadorEnCiTest` y `FocoDelPanelNavegadorTest` van en dos comandos porque `--filter` dejaría fuera las
pruebas de `BancosDeNavegadorEnCiTest`.

## Tarea 2 — Evidencia del contorno de foco del tema (commit `01dcecf`)

No se cambia ningún archivo de forma permanente. El rojo restaura de forma temporal la hoja de `3a36de6` y la devuelve
dentro del mismo comando.

**Paso 1 (verde): la base del rojo sigue siendo válida (obj. 5).**

```bash
bash $S/verificar.sh filament-foco-visible-r4 2 'test -z "$(git diff 3a36de6 e85293d -- resources/css/hefesto-ui-filament.css tests/TemaFilamentTest.php tests/FocoVisibleTest.php tests/Pest.php)"'
```

Resultado esperado: rc 0. Si no sale 0, escribe `bloqueo.md` con la salida y PARA: no se registra el rojo con una
hoja que no es la de la base.

**Paso 2 (rojo):**

```bash
bash $S/verificar.sh filament-foco-visible-r4 2 --rojo 'H=resources/css/hefesto-ui-filament.css; test -z "$(git status --porcelain -- $H)" || exit 0; cp $H /tmp/foco-r4-hoja.css && git show 3a36de6:$H > $H && { vendor/bin/pest tests/FocoDelPanelFilamentTest.php tests/TemaFilamentTest.php --fail-on-incomplete --fail-on-skipped; rc=$?; cp /tmp/foco-r4-hoja.css $H && rm -f /tmp/foco-r4-hoja.css && git diff --quiet -- $H || rc=0; exit $rc; }'
```

Resultado esperado: pest falla (medido por Codex el 4-dic: 10 fallan y 11 pasan; lo que importa es que falle al menos `FocoDelPanelFilamentTest`) y `verificar.sh` sale 0. Si las rutas no estaban limpias antes, el comando sale 0 sin tocar nada, `verificar.sh` lo registra como «no falló» y se PARA.

Si no se pudo devolver la hoja, el comando sale 0 a propósito. Entonces `verificar.sh` registra el rojo como «no
falló» y sale 1. En ese caso, comprueba `git status --short`, escribe `bloqueo.md` y PARA.

**Paso 3: confirmar que la hoja quedó igual a HEAD.** `git status --short` tiene que salir vacío.

**Paso 4 (verde):** primero, la entrada del `CHANGELOG.md` de `01dcecf` sigue ahí (obj. 6 de Codex):

```bash
bash $S/verificar.sh filament-foco-visible-r4 2 'command grep -qF -- "- Tema del panel Filament: el foco de los controles ya se ve." CHANGELOG.md'
```

Resultado esperado: rc 0. Después:

```bash
bash $S/verificar.sh filament-foco-visible-r4 2 'vendor/bin/pest tests/FocoDelPanelFilamentTest.php tests/TemaFilamentTest.php tests/FocoVisibleTest.php --fail-on-incomplete --fail-on-skipped'
```

Resultado esperado: todas pasan, 0 fallan y 0 saltadas, con el mismo número que lista `--list-tests` de esos tres archivos (Codex contó 26 el 4-dic; el 3-dic se midió 25. Manda `--list-tests`, no la cifra).

## Tarea 3 — Evidencia de los candados de bancos en CI (commit `7c4267d`)

No se cambia ningún archivo de forma permanente. El rojo restaura de forma temporal, desde `bf67582` (antes de
`7c4267d`), estos tres archivos:
- `tests/FocoDelPanelNavegadorTest.php`
- `tests/navegador/foco-del-panel.py`
- `.github/workflows/bancos-navegador.yml`

El mismo comando los devuelve a HEAD.

**Paso 1 (rojo):**

```bash
bash $S/verificar.sh filament-foco-visible-r4 3 --rojo 'F="tests/FocoDelPanelNavegadorTest.php tests/navegador/foco-del-panel.py .github/workflows/bancos-navegador.yml"; test -z "$(git status --porcelain -- $F)" || exit 0; D=$(mktemp -d); for f in $F; do mkdir -p "$D/$(dirname $f)" && cp $f "$D/$f"; done; vuelve() { for f in $F; do cp "$D/$f" $f; done; rm -rf "$D"; }; for f in $F; do git show bf67582:$f > $f || { vuelve; exit 0; }; done; vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php --fail-on-incomplete --fail-on-skipped; rc=$?; vuelve; git diff --quiet -- $F || rc=0; exit $rc'
```

Resultado esperado: fallan 3 candados de `BancosDeNavegadorEnCiTest` (12 pasan) y `verificar.sh` sale 0. Las tres
fallas son:
- el grupo `bancos`;
- el banco lanzado por el grupo;
- las opciones de lanzamiento.

Si el comando sale 0 porque no pudo restaurar o devolver los archivos, comprueba `git status --short`, escribe
`bloqueo.md` y PARA.

**Paso 2: confirmar que los tres archivos quedaron igual a HEAD.** `git status --short` tiene que salir vacío.

**Paso 3 (verdes):**

```bash
bash $S/verificar.sh filament-foco-visible-r4 3 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/FocoDelPanelFilamentTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped'
bash $S/verificar.sh filament-foco-visible-r4 3 "python3 -c 'compile(open(\"tests/navegador/foco-del-panel.py\").read(), \"foco-del-panel.py\", \"exec\")'"
```

Resultado esperado: todas pasan, 0 fallan y 0 saltadas, con el mismo número que lista `--list-tests` de esos archivos (medido el 3-dic: 29); la compilación del `.py` sale con rc 0.

## Verificación final

**El constructor corre los estáticos:**

```bash
bash $S/verificar.sh filament-foco-visible-r4 final 'vendor/bin/pint --test'
bash $S/verificar.sh filament-foco-visible-r4 final 'test ! -e .env && test ! -e auth.json && red-team-fuzzer .'
bash $S/verificar.sh filament-foco-visible-r4 final 'test ! -e .env && test ! -e auth.json && universal-pattern-detector --with-semgrep .'
```

Resultado esperado: `pint --test` limpio y los dos escáneres sin hallazgo alto. Una salida 1 de un escáner es un
hallazgo alto: escribe `bloqueo.md` y PARA, porque este carril no cambia código.

**El arquitecto corre el final remoto, después del push y de que GitHub corra el CI:**

```bash
bash $S/verificar.sh filament-foco-visible-r4 final 'gh pr checks 18 -R Hefesto-spa/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 18 -R Hefesto-spa/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 18 -R Hefesto-spa/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && test "$(gh pr checks 18 -R Hefesto-spa/hefesto-laravel-ui --json name,bucket -q ".[] | select(.name == \"Bancos de navegador\") | .bucket")" = pass'
```

Para pasar, el final remoto exige que:
- todos los checks estén en `pass` o `skipping`;
- `headRefOid` sea igual a HEAD;
- el check `Bancos de navegador` exista y esté en `pass`, no en `skipping`.

El nombre del check sale de `jobs.bancos.name` en `.github/workflows/bancos-navegador.yml:65`, y coincide con lo que
devuelve `gh pr checks 18 --json name,bucket`.

Forma probada el 3-dic sin `--watch`, con los checks actuales:

| Parte del final | Resultado |
|---|---|
| `headRefOid` = HEAD | rc 0 |
| buckets | `fail fail skipping` |
| `test -n` | rc 0 |
| `pass\|skipping` | rc 1 |
| `select(.name == "Bancos de navegador")` | devuelve `fail` (`test … = pass` rc 1) |

Es decir, hoy el final cae por el bloqueo de cobro, y cae por las razones correctas.

## Prohibiciones del entorno

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma, e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/*/environ`, `systemctl show-environment` y similares).
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Sin navegador local, sin suite completa, sin PHPStan completo y sin builds (regla del 2-dic). No se crea ni se copia
  ningún `.venv-a11y`.
- Prohibido subir el cupo de `carga-segura` (`CARGA_MAX_*`).
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Este carril no espera commits. Si hiciera falta alguno, va con `git commit --only -- <rutas>`, en Conventional
  Commits en español y sin atribución a ninguna IA. Sin push, sin PR y sin merge: los hace el arquitecto.

## Fuera de alcance

- Rehacer o cambiar el código de las Tareas 1–3: la hoja del tema, las pruebas, el script del banco, el workflow y el
  `CHANGELOG.md`. Si un verde falla sobre HEAD, no se corrige en este carril: se escribe `bloqueo.md` con la salida y
  se PARA.
- El foco de los campos (`.fi-input-wrp:focus-within`), la sombra, el degradado y los colores del botón primario.
- `hefesto-ui.css`, los componentes `<x-hefesto::*>` y el plugin `HefestoPanel`.
- `hefesto-scaffold` y su copia publicada (`public/vendor/hefesto-ui/filament.css`).
- `.githooks/`, `.env`, `vendor/`, `node_modules`: no se tocan ni se commitean.
- El desbloqueo del cobro de GitHub Actions. Mientras siga, el final remoto queda pendiente y se reporta así.
- Los slugs r1–r3 y sus `verificacion.txt`: no se tocan ni se copian.

## Respuesta a la crítica de Codex (4-dic)

1. Conteos: ya no se fijan cifras. Los verdes exigen 0 fallas y 0 saltadas, con el número que dé `--list-tests`.
   El rojo exige que falle al menos `FocoDelPanelFilamentTest`.
2. Los rojos llevan `--fail-on-incomplete --fail-on-skipped`.
3. **`bancos-navegador.yml` sin `--fail-on-incomplete`:** el defecto existe, pero es de todo el kit, no de #18. Va a
   la cola del kit como carril aparte (el workflow y el candado de `BancosDeNavegadorEnCiTest`), porque este carril no
   cambia código. Los comandos locales de este plan llevan los dos flags.
4. `py_compile` pasa a `compile()` con `python3 -c`, que no escribe bytecode.
5. `S` queda definido arriba, con su comprobación previa.
6. `CHANGELOG.md`: el paso 4 de la Tarea 2 comprueba la entrada literal.
7. Los rojos exigen que las rutas estén limpias antes de empezar, y restauran desde una copia temporal, no con
   `git checkout`.
8. Los escáneres corren solo si en la raíz no hay `.env` ni `auth.json`. Las demás exclusiones son las que traen
   las herramientas.

## Respuesta a la crítica (r3, Opus)

1. **La Tarea 3 ya estaba hecha y su rojo no podía fallar.** Corregido:
   - `7c4267d` figura en «Estado»;
   - la Tarea 3 de r4 solo registra evidencia;
   - el rojo restaura los tres archivos desde `bf67582` y los devuelve en el mismo comando (medido: 3 fallan, rc 1,
     árbol limpio después);
   - la referencia a `:280` desaparece.
2. **El documento estaba roto.** Este plan es un documento nuevo, con las secciones en orden y la verificación final
   como sección propia, después de todas las tareas.
3. **La Tarea 1 no tenía verificación propia.** Ahora tiene `py_compile` de su script, `BancosDeNavegadorEnCiTest` y
   la prueba «genera el banco» de su propio archivo, todo con `--fail-on-incomplete --fail-on-skipped`. La prueba de
   Chromium se excluye con `--filter` (la lista baja de 2 a 1). El motivo queda declarado: no hay `.venv-a11y` y la
   regla del 2-dic prohíbe navegador en local. También se explica por qué no tiene rojo local.
4. **El final aceptaba `skipping` en el job de bancos.** Ahora exige `select(.name == "Bancos de navegador")` en
   `pass`. El nombre sale de `bancos-navegador.yml:65` y la forma del filtro se probó contra el PR #18. También se
   comprobó que #18 toca cuatro entradas de `paths:` y que no viene de un fork.
5. **La base del rojo no estaba comprobada contra `e85293d`.** Ahora es el primer paso registrado de la Tarea 2:
   `test -z "$(git diff 3a36de6 e85293d -- …)"`, que salió rc 0.
6. **La frase sobre una función inexistente.** Se borró. La aserción del banco es `>= 2` y no depende de los motores.
7. **La base declarada se contradecía.** Ahora hay una sola base, `7c4267d`. `3a36de6` y `bf67582` solo se nombran
   como origen de los archivos de los rojos.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T01:10:04-03:00
slug: filament-foco-visible-r4
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-filament-foco/.superpowers/minimax/filament-foco-visible-r4/plan.md
sha256 del plan criticado: f1f8d658720d4ca996dccc478f8e0fedf170ac319cfa7fd4867680b249f30022
HEAD del repo: 7c4267d4fd5683e2f0057e2889d6c4b59811d76c
rc de codex_lectura: 0
----
Encontré estas objeciones:

1. `plan.md:135,148`: los conteos de Tarea 2 son incorrectos. Pest lista 26 pruebas verdes, no 25; el rojo contiene 21 pruebas: 10 fallan y 11 pasan. Corrección: ajustar los resultados esperados.

2. `plan.md:132,163`: los comandos Pest rojos omiten `--fail-on-incomplete --fail-on-skipped`. Corrección: añadir ambos flags.

3. `.github/workflows/bancos-navegador.yml:141-142`: el Pest remoto solo usa `--fail-on-skipped`; una prueba incompleta podría no hacer fallar el job. `tests/BancosDeNavegadorEnCiTest.php:112-120` tampoco lo exige. Corrección: añadir `--fail-on-incomplete` al workflow y al candado estático.

4. `plan.md:87,101,181`: `python3 -m py_compile` escribe `__pycache__`; que el archivo esté oculto por el ignore global no significa que no se haya modificado el worktree. Corrección: usar `compile()` mediante `python3 -c` sin generar bytecode, o limpiar un directorio temporal controlado.

5. `plan.md:100-103`: `$S` y `verificar.sh` no están definidos en el plan ni existen dentro del repo; `command -v verificar.sh` tampoco los resolvió en este entorno. Corrección: declarar una ruta absoluta y validarla antes de ejecutar.

6. `plan.md:18,132-148` y `CHANGELOG.md:35-36`: Tarea 2 incluye `CHANGELOG.md`, pero ninguna verificación comprueba su entrada. El constructor puede omitirla y todos los tests pasarían. Corrección: añadir una aserción literal sobre la entrada o retirar el archivo del alcance de la tarea.

7. `plan.md:132,163`: los rojos sobrescriben archivos rastreados y luego ejecutan `git checkout --`, pudiendo destruir cambios locales preexistentes. Corrección: exigir limpieza previa de esas rutas y restaurar mediante una copia temporal/trap, no con checkout destructivo.

8. `plan.md:192-193,231`: los escáneres sobre `.` pueden leer `.env`, `auth.json`, llaves o certificados, contradiciendo la prohibición explícita de leer credenciales. Corrección: usar una lista permitida de archivos rastreados no sensibles o exclusiones verificables.

La condición remota de `plan.md:202-208` sí exige `Bancos de navegador = pass` y `headRefOid = HEAD`; `.github/workflows/bancos-navegador.yml:65` confirma el nombre del job.

CRITICA: OBJECIONES
Encontré estas objeciones:

1. `plan.md:135,148`: los conteos de Tarea 2 son incorrectos. Pest lista 26 pruebas verdes, no 25; el rojo contiene 21 pruebas: 10 fallan y 11 pasan. Corrección: ajustar los resultados esperados.

2. `plan.md:132,163`: los comandos Pest rojos omiten `--fail-on-incomplete --fail-on-skipped`. Corrección: añadir ambos flags.

3. `.github/workflows/bancos-navegador.yml:141-142`: el Pest remoto solo usa `--fail-on-skipped`; una prueba incompleta podría no hacer fallar el job. `tests/BancosDeNavegadorEnCiTest.php:112-120` tampoco lo exige. Corrección: añadir `--fail-on-incomplete` al workflow y al candado estático.

4. `plan.md:87,101,181`: `python3 -m py_compile` escribe `__pycache__`; que el archivo esté oculto por el ignore global no significa que no se haya modificado el worktree. Corrección: usar `compile()` mediante `python3 -c` sin generar bytecode, o limpiar un directorio temporal controlado.

5. `plan.md:100-103`: `$S` y `verificar.sh` no están definidos en el plan ni existen dentro del repo; `command -v verificar.sh` tampoco los resolvió en este entorno. Corrección: declarar una ruta absoluta y validarla antes de ejecutar.

6. `plan.md:18,132-148` y `CHANGELOG.md:35-36`: Tarea 2 incluye `CHANGELOG.md`, pero ninguna verificación comprueba su entrada. El constructor puede omitirla y todos los tests pasarían. Corrección: añadir una aserción literal sobre la entrada o retirar el archivo del alcance de la tarea.

7. `plan.md:132,163`: los rojos sobrescriben archivos rastreados y luego ejecutan `git checkout --`, pudiendo destruir cambios locales preexistentes. Corrección: exigir limpieza previa de esas rutas y restaurar mediante una copia temporal/trap, no con checkout destructivo.

8. `plan.md:192-193,231`: los escáneres sobre `.` pueden leer `.env`, `auth.json`, llaves o certificados, contradiciendo la prohibición explícita de leer credenciales. Corrección: usar una lista permitida de archivos rastreados no sensibles o exclusiones verificables.

La condición remota de `plan.md:202-208` sí exige `Bancos de navegador = pass` y `headRefOid = HEAD`; `.github/workflows/bancos-navegador.yml:65` confirma el nombre del job.

CRITICA: OBJECIONES
```

PLAN_LISTO
