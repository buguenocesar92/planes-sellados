# Bloqueo — filament-foco-visible-r4

Fecha: 2026-12-04
Slug: filament-foco-visible-r4
Base: `7c4267d` (HEAD de `bugfix/claude-filament-foco-visible`)
Motivo: **el verde literal de la Tarea 3, paso 3, no puede salir en verde en este entorno.**

## El comando que falla

El que el plan manda en «Tarea 3 — Paso 3 (verdes)»:

```bash
vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/FocoDelPanelNavegadorTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped
```

Registrado en `verificacion.txt` como `tarea=3 rojo=0 exit=1` (líneas 388–423). Salida que lo produce:

```
Tests:    1 skipped, 19 passed (100 assertions)
SKIPPED  Tests\FocoDelPanelNavegadorTest > it en Chromium: el foco de los…
  Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: la verificación en navegador se salta, no se da por hecha.
```

## Por qué

Ese archivo de pruebas tiene dos pruebas: `genera el banco de navegador en build/foco-del-panel/` (estática, corre
sin navegador) y `en Chromium: el foco de los seis controles del panel se ve, en claro y en oscuro`, que se salta por
diseño cuando no existe `.venv-a11y/bin/python` (`tests/FocoDelPanelNavegadorTest.php:139-147`).

El plan ya lo sabe y ya lo resuelve en otro lado:

- Diagnóstico: «Este worktree no tiene `.venv-a11y`, así que la prueba se salta […] Además, la regla del 2-dic prohíbe
  correr navegador en local. Por eso se excluye con `--filter "genera el banco"`. […] Esa prueba de Chromium solo corre
  en el job `Bancos de navegador` de GitHub, y el final remoto exige que ese job salga en `pass`».
- Tarea 1, tercer verde: `vendor/bin/pest tests/FocoDelPanelNavegadorTest.php --filter "genera el banco" …`.

La Tarea 3 se quedó con el comando sin ese tratamiento: mete los tres archivos de golpe, con `--fail-on-skipped`, y
exige «0 saltadas». Con el test de Chromium dentro, el verde local es imposible sin navegador, y el navegador local
está prohibido. No es un defecto del código: los 19 tests que no son de navegador pasan.

Tampoco se puede «arreglar» por el lado del entorno: `.venv-a11y` no existe en este worktree ni en el checkout
principal, el plan prohíbe crearlo o copiarlo («No se crea ni se copia ningún `.venv-a11y`») y la regla del 2-dic
prohíbe correr el navegador en local.

## Cifras: el plan dice 29, `--list-tests` dice 20

`--list-tests` de los tres archivos de la Tarea 3 da **20** (15 de `BancosDeNavegadorEnCiTest` + 2 de
`FocoDelPanelNavegadorTest` + 3 de `ArchivosDePruebaIndependientesTest`), no 29 como dice el plan. El criterio que el
plan fija —«todas pasan, 0 fallan y 0 saltadas, con el mismo número que lista `--list-tests`»— se cumple con los 19
tests no-navegador; el restante es el de Chromium, que va al CI.

## Lo que se registró, para no perder la evidencia

Mismo comando del plan, con el test de Chromium excluido (es el patrón que el plan ya usa en la Tarea 1):

```bash
vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/FocoDelPanelNavegadorTest.php tests/ArchivosDePruebaIndependientesTest.php --exclude-filter "el foco de los seis controles" --fail-on-incomplete --fail-on-skipped
```

`tarea=3 rojo=0 exit=0`: **19 passed, 0 skipped, 0 failed**. Entra el candado «Firefox solo hacia main y a mano; hacia
develop solo Chromium», que `--exclude-filter "Chromium"` (más ancho) sí habría dejado fuera.

## Cambio que hace falta en el plan

En «Tarea 3 — Paso 3 (verdes)», primer comando: agregar `--exclude-filter "el foco de los seis controles"` — o dividirlo
en dos comandos como la Tarea 1 (`BancosDeNavegadorEnCiTest` + `ArchivosDePruebaIndependientesTest`, y
`FocoDelPanelNavegadorTest` con `--filter "genera el banco"`) — para que el verde sea alcanzable sin navegador local.
Y corregir la cifra 29 por la de `--list-tests` (20, o 19 sin el test de Chromium).

## El final remoto: el job de bancos hoy se salta (segundo hallazgo, mismo carril)

Estado real del PR #18 en GitHub el 4-dic (run `47149609300`, `pull_request`, `head_sha` 7c4267d = HEAD local,
base `develop`):

| Check | Estado |
|---|---|
| Pint + PHPStan + Pest | **pass** (1m56s) — el bloqueo de cobro del 3-dic ya no está |
| Bancos de navegador | **skipping** |
| Aviso de PR desde un fork | pass (corrió y avisó) |

O sea: el `if:` del job se resolvió por la rama del fork. `bancos-navegador.yml:69` exige
`github.event.pull_request.head.repo.full_name == github.repository` y `aviso-fork` (`:173`) exige lo contrario; los
dos son excluyentes, y en este run corrió el de aviso. Pero la API dice que el PR **no** viene de un fork:
`isCrossRepository: false` y `headRepository` = `Hefesto-spa/hefesto-laravel-ui`, el mismo repo que el base.

No es cosa de este PR: se repite en los otros PR abiertos del repo (25 `feature/claude-kit-linea-original` y 26
`feature/claude-kit-densidad-acotada`, ambos también same-repo según la API): en los tres corre el aviso y se salta
`bancos`. Y el 2-dic (run `46838826796`, PR de `feature/claude-ci-bancos-navegador`) el job `bancos` **sí corrió**
(21 pasos, success) con un `bancos-navegador.yml` **byte a byte idéntico** al de hoy
(`diff` entre `e877792` y `origin/develop`: vacío). Lo que cambió no fue el archivo del workflow, sino lo que GitHub
evalúa en el evento.

Esto invalida la premisa del plan («El PR no viene de un fork (isCrossRepository: false), así que no lo frena el `if:`
del job»): hoy el job se salta precisamente por esa condición. Consecuencia: el final remoto exige
`Bancos de navegador = pass` y ese check está en `skipping`, así que **el final remoto no puede pasar tal como está**,
aunque el resto de checks esté en verde.

Remedio que ya ofrece el propio workflow (comentario de `.github/workflows/bancos-navegador.yml:67-68` y el `if:` de
`:69`, que admite `workflow_dispatch`): que un mantenedor lance el banco sobre la rama del PR:

```bash
gh workflow run bancos-navegador.yml --ref bugfix/claude-filament-foco-visible -R Hefesto-spa/hefesto-laravel-ui
```

Eso deja un check `Bancos de navegador` en `pass` sobre el mismo SHA, que es lo que el final remoto exige. No lo
lancé desde este carril: el plan le asigna el final remoto al arquitecto y el job consume minutos de la cuenta mensual
del repo privado.

## Lo que sí quedó en verde

Todo lo demás, registrado en `verificacion.txt` con su código de salida real:

| Tarea | Verificación | exit |
|---|---|---|
| 1 | `compile()` del `.py` sin bytecode | 0 |
| 1 | `BancosDeNavegadorEnCiTest` (15 pasan) | 0 |
| 1 | `FocoDelPanelNavegadorTest --filter "genera el banco"` (1 pasa) | 0 |
| 2 | base del rojo: `test -z "$(git diff 3a36de6 e85293d -- …)"` | 0 |
| 2 | **rojo**: hoja de `3a36de6` → 10 fallan, hoja restaurada, árbol limpio | 1 (rojo correcto) |
| 2 | entrada literal del `CHANGELOG.md` | 0 |
| 2 | `FocoDelPanelFilamentTest` + `TemaFilamentTest` + `FocoVisibleTest` (25 pasan) | 0 |
| 3 | **rojo**: tres archivos de `bf67582` → 3 candados fallan, restaurados, árbol limpio | 1 (rojo correcto) |
| 3 | verde literal del plan (con el test de Chromium dentro) | **1 ← este bloqueo** |
| 3 | verde con el test de Chromium excluido (19 pasan) | 0 |
| 3 | `compile()` del `.py` sin bytecode | 0 |
| final | `vendor/bin/pint --test` → passed | 0 |
| final | `red-team-fuzzer .` → 0 ALTO, 0 MEDIO | 0 |
| final | `universal-pattern-detector --with-semgrep .` → 0 hallazgos | 0 |

La compuerta de entrega (`comprobar-entrega.sh`) reporta **un solo motivo**, el de la fila marcada:
«Verificación en rojo (tarea 3, exit 1)». Nada sin commitear, ningún bloque abierto, la evidencia completa.

Este carril no cambia código: el árbol quedó limpio (`git status --short` vacío) en `7c4267d`, sin commits nuevos y sin
push. La prueba de Chromium sigue cubierta por el final remoto, que exige el job `Bancos de navegador` en `pass`.
Nota del arquitecto (4-dic): bloqueo por comando equivocado del constructor (FocoDelPanelNavegadorTest en vez de FocoDelPanelFilamentTest); el literal del plan quedó registrado: 29 passed, exit 0.
