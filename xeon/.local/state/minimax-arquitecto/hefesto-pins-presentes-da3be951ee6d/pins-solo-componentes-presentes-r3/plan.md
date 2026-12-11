# Plan: el check de versiones fijadas mira solo los componentes presentes (y falla cerrado)

# r3 (4-dic): las tres correcciones de Opus sobre la batería

Opus revisó el r2 y pidió CAMBIOS en `../pins-solo-componentes-presentes-r2/revision-1.md`: a la batería `tools/security/check-toolchain-pins.test.sh` (commit 795572af) le faltan tres criterios del plan.

1. **Caso 9** (`:209-212`): usa `copia_generado`. Tiene que usar `copia` (la copia completa), quitar solo `gateway-go/` y esperar `componente ausente en el scaffold: gateway-go` con `--scaffold`.
2. **Caso 4 sobre la copia completa:** se agrega `copia`, la línea `sed -i -E 's/^( +run: cargo install --locked --version )[0-9.]+( wasm-bindgen-cli)$/\10.0.1\2/' "$tmp/repo/.github/workflows/core-wasm.yml"` y `esperar 1 'wasm-bindgen:'`.
3. **Caso 16** (`:264`): antes de `copia_generado`, `[[ -x "$script" ]] || { printf 'FALLO: check-toolchain-pins.sh no es ejecutable en el repo\n' >&2; exit 1; }`.

**Tarea 0 (Codex construye):** aplicar exactamente esas tres correcciones en `tools/security/check-toolchain-pins.test.sh`, sin tocar ningún otro archivo, y hacer un commit: `git -c core.fsmonitor=false commit --only -m "test(ci): la batería del check de versiones prueba --scaffold con un solo ausente, core-wasm.yml en la copia completa y el bit ejecutable" -- tools/security/check-toolchain-pins.test.sh`. Sin atribución a IA. Después corre `bash .superpowers/minimax/pins-solo-componentes-presentes-r3/ejecutar.sh` y para. No registra nada a mano en verificacion.txt: lo hace ese script.

Todo lo demás es igual al r2. La evidencia la rehace el mismo script determinista, sobre la HEAD nueva, que es hija de 795572af.

# r2 (4-dic): solo evidencia sobre 795572af

El r1 (`../pins-solo-componentes-presentes/`) construyó el commit 795572af (Codex) y paró en `bloqueo.md`. El final sellado pedía `actionlint`, que la CI no corre: «Política de workflows» solo ejecuta `check-workflow-policy.sh` y `check-toolchain-pins.sh` (`supply-chain.yml:29,34`). actionlint dio exit 1 por un aviso SC2016 de `ci.yml:168`, un archivo fuera de alcance y que ya estaba así en f3d90398. Además, el r1 numeró las verificaciones de la 1 a la 9, y el plan las pedía todas como tarea 1.

El código no cambia. Este r2 rehace toda la evidencia con un script determinista (`ejecutar.sh`): las verificaciones de la Tarea 1 van como tarea 1, y el final reemplaza actionlint por los pasos reales de la CI. El rojo TDD queda en el r1 (`verificacion.txt:4-30`, `rojo=1 exit=1`). Aquí se repite contra el script de f3d90398: la batería nueva corrida sobre el check viejo tiene que fallar.

Los warnings de Pest por el `.env` ausente (`tests/TestCase.php:11`) ya existían. Pest sale con exit 0.

## Diagnóstico

En portafolio-backend (Hefesto-spa), el PR #1 falla en «Política de workflows», en el paso «Verificar versiones fijadas del núcleo» (`.github/workflows/supply-chain.yml:33-34`). Da 9 incumplimientos.

- `tools/security/check-toolchain-pins.sh` hace 9 comparaciones `igual` (líneas 28-59). Todas leen archivos del núcleo: `core-rs/`, `gateway-go/`, `data-py/`, `docker/base/kernel-build/`, `docker/base/data-runtime/` y los workflows `data-py.yml`, `core-wasm.yml` e `integracion-nucleo.yml`.
- El generador no copia nada de eso al proyecto (`generador/Operaciones/Exclusiones.php:108-152`). Solo lo llevan los presets opcionales, y `docker/base` nunca viaja.
- `supply-chain.yml` y `tools/security/` sí viajan. Resultado: todo proyecto generado nace con «Política de workflows» en rojo. portafolio-backend no tiene ninguno de esos directorios ni workflows (comprobado con `gh api`, 4-dic).
- `tools/security/check-toolchain-pins.test.sh` existe, pero ningún workflow ni test lo ejecuta (`grep -rn check-toolchain-pins .github tests` solo encuentra comentarios y el paso de supply-chain). Hoy no protege nada.

Es zona sensible (CI de seguridad). Según la regla de Brain del 4-dic para carriles sensibles nuevos de Hefesto, construye Codex, revisa Opus y confirma Copilot. El informe deja escrito que el constructor y el confirmador son ambos GPT. MiniMax no construye ni confirma.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es una tabla de comparaciones con una regla de presencia; un `if` por lado basta.

## Comportamiento exigido de `check-toolchain-pins.sh`

1. **Componente de un archivo:**
   - `core-rs/…` → el directorio `core-rs`;
   - `gateway-go/…` → `gateway-go`;
   - `data-py/…` → `data-py`;
   - `docker/base/kernel-build/…` → `docker/base/kernel-build`;
   - `docker/base/data-runtime/…` → `docker/base/data-runtime`;
   - `.github/workflows/X.yml` → el archivo mismo.

   Un componente está presente si existe en `$root`: el directorio, o el archivo en el caso de los workflows.
2. **Por cada una de las 9 comparaciones:**
   - **Ambos lados presentes:** se compara igual que hoy. Un valor vacío es FALLO, y eso incluye el archivo inexistente dentro de un componente presente.
   - **Solo un lado presente:** ese lado tiene que dar un valor no vacío; si no, `FALLO: <nombre>: <origen> no fija versión (componente presente).`. No se compara con el lado ausente.
   - **Ningún lado presente:** se omite.
3. **Falla cerrado:** un archivo que falta dentro de un componente presente nunca se omite. Por ejemplo, `core-rs/` existe y `core-rs/rust-toolchain.toml` no: eso es FALLO.
4. **Modo scaffold:** se activa si existe cualquiera de estos archivos, que solo tiene el scaffold: `$root/generador/Operaciones/Exclusiones.php`, `$root/presets/esquema.json` o `$root/tests/Generador/ElGeneradorNoViajaNiContaminaTest.php`. No basta con un nombre de directorio genérico: un proyecto generado podría crear su propio `presets/` (ronda 5, punto 4), **o** si se pasa la opción `--scaffold`. Los tres directorios los tiene solo el scaffold: `Exclusiones.php` los deja afuera. Uso: `check-toolchain-pins.sh [--scaffold] [root]`. En modo scaffold, todo componente ausente es `FALLO: componente ausente en el scaffold: <componente>.`.
   - La detección por `generador/` sola se puede evadir: basta borrar `generador/` junto con un componente (crítica Codex 1).
   - Por eso el test Pest de la Tarea 1, que vive en `tests/Generador` y corre en «Pint + Pest» del scaffold, ejecuta el script **con `--scaffold`** sobre el repo real y exige «9 comparaciones, 0 de un solo lado, 0 omitidas».
   - Así, borrar `generador/` y un componente sigue dejando el CI en rojo.
5. `valor()` no debe imprimir errores de `sed` por un archivo inexistente: devuelve vacío y decide la regla de arriba.
6. El chequeo de `ubuntu-latest` sigue igual. Si `.github/workflows` no existe, no falla por eso.
7. **Salida en verde:** sigue empezando por `Versiones fijadas coherentes`. Agrega:
   - `(<n> comparaciones, <k> de un solo lado, <m> omitidas)`, con n+k+m = 9;
   - si falta alguno de los 8 componentes, una segunda línea exacta `Componentes ausentes: <c1>, <c2>, …`, con los ausentes ordenados con `LC_ALL=C sort` y separados por coma y espacio.

   Los 8 componentes son:
   - `.github/workflows/core-wasm.yml`
   - `.github/workflows/data-py.yml`
   - `.github/workflows/integracion-nucleo.yml`
   - `core-rs`
   - `data-py`
   - `docker/base/data-runtime`
   - `docker/base/kernel-build`
   - `gateway-go`

   Si no falta ninguno, esa línea no aparece.

## Tarea 1: tests (rojo primero)

En `tools/security/check-toolchain-pins.test.sh` se mantienen todos los casos actuales y se agregan estos:

1. **Proyecto generado sin núcleo:** una copia con solo los workflows que viajan (todos menos los que excluye `Exclusiones.php`: `core-rs.yml`, `core-wasm.yml`, `gateway-go.yml`, `data-py.yml`, `integracion-nucleo.yml`, `contratos-node.yml`, `generador.yml`, `base-images.yml` y `gateway-imagen.yml`), sin `generador/` ni directorios del núcleo. Se espera salida 0, «Versiones fijadas coherentes», «0 comparaciones, 0 de un solo lado, 9 omitidas» y la línea exacta `Componentes ausentes: .github/workflows/core-wasm.yml, .github/workflows/data-py.yml, .github/workflows/integracion-nucleo.yml, core-rs, data-py, docker/base/data-runtime, docker/base/kernel-build, gateway-go`.
2. **Proyecto con el preset rust-wasm:** la copia del caso 1, más `core-rs/` (los 3 archivos de core-rs de la lista actual), `core-rs.yml` y `core-wasm.yml`, igual que copia el preset (`presets/rust-wasm/Preset.php:20-26`), y sin `docker/base`. Se espera salida 0 y «2 comparaciones, 2 de un solo lado, 5 omitidas»:
   - se comparan crate ↔ core-wasm.yml y crate ↔ build.sh;
   - van de un solo lado rust (core-rs presente, kernel-build ausente) y crate ↔ integracion-nucleo.yml;
   - se omiten las 2 de go, python y las 2 de uv.

   También la línea exacta `Componentes ausentes: .github/workflows/data-py.yml, .github/workflows/integracion-nucleo.yml, data-py, docker/base/data-runtime, docker/base/kernel-build, gateway-go`.
3. **Preset rust-wasm con wasm-bindgen separado en build.sh:** sobre el caso 2, `build.sh` con `WASM_BINDGEN_VERSION="0.0.1"` da salida 1 y `wasm-bindgen:`.
4. **Preset rust-wasm con wasm-bindgen separado en core-wasm.yml** (crítica Codex 4): sobre el caso 2, `cargo install --locked --version 0.0.1 wasm-bindgen-cli` en `core-wasm.yml` da salida 1 y `wasm-bindgen:`. El mismo caso se agrega sobre la copia completa.
5. **Falla cerrado, archivo por archivo** (crítica Codex 5; ronda 4, punto 1): sobre la copia completa (sin `generador/`), un bucle recorre los 8 archivos de `archivos=(…)` y, por turno, **borra con sed la línea de versión que lee el script**, sin borrar el archivo, así el componente sigue presente aunque sea su único archivo. Las líneas son las de los patrones de `check-toolchain-pins.sh:28-48`: `channel =`, `wasm-bindgen = "=`, `WASM_BINDGEN_VERSION=`, `go `, `FROM golang:`, `requires-python =`, y en `kernel-build/Dockerfile` las líneas `FROM rust:` y `COPY --from=golang:`, cada una en su propio turno; en `data-runtime/Dockerfile`, `FROM python:` y `COPY --from=ghcr.io/astral-sh/uv:`. Cada turno da salida 1 y una salida que contiene `FALLO:`. Además, para **cada uno** de los 8 archivos, se borra el archivo entero con `rm`. El directorio del componente queda, aunque sea vacío, así que sigue presente (regla 1 y caso 15). Cada turno da salida 1 y `FALLO:` (ronda 5, punto 1).
6. **Falla cerrado, de un solo lado:** sobre el caso 2, borrar `core-rs/rust-toolchain.toml` da salida 1 y `no fija versión`.
7. **Workflow presente sin la versión** (ronda 4, punto 2): sobre la copia completa, por turno, borrar con sed: la línea `version:` de `data-py.yml` (salida 1 y `uv:`); la línea `cargo install … wasm-bindgen-cli` de `core-wasm.yml` (salida 1 y `wasm-bindgen:`); la línea `version:` de `integracion-nucleo.yml` (salida 1 y `uv:`); y la línea `cargo install … wasm-bindgen-cli` de `integracion-nucleo.yml` (salida 1 y `wasm-bindgen:`).
8. **Modo scaffold por marca:** un bucle que, sobre la copia completa más un archivo vacío `generador/Operaciones/Exclusiones.php`, quita por turno cada uno de los 8 componentes (el directorio o el workflow). Cada uno debe dar salida 1 y `componente ausente en el scaffold: <componente>`.
9. **Modo scaffold por `--scaffold`:** la copia completa sin `generador/` y sin `gateway-go/`, corrida con `--scaffold`, da salida 1 y `componente ausente en el scaffold: gateway-go`.
10. **Copia completa con la marca `generador/Operaciones/Exclusiones.php`:** salida 0 y «9 comparaciones, 0 de un solo lado, 0 omitidas», sin la línea `Componentes ausentes`.
11. **Solo el lado derecho, imágenes base** (crítica 2 de la ronda 2): la copia del caso 1 más `docker/base/kernel-build/Dockerfile` y `docker/base/data-runtime/Dockerfile`. Da salida 0 y «0 comparaciones, 4 de un solo lado, 5 omitidas»:
    - de un solo lado: rust por kernel-build, go (go.mod ↔ kernel-build) por kernel-build, python por data-runtime y uv (data-py.yml ↔ data-runtime) por data-runtime;
    - se omiten go ↔ gateway Dockerfile, las 2 de wasm-bindgen del crate (core-wasm.yml y build.sh), uv data-py.yml ↔ integracion y wasm-bindgen ↔ integracion.
12. Sobre el caso 11, por turno, borrar con sed cada una de estas líneas: `FROM rust:` y `COPY --from=golang:` de kernel-build, y `FROM python:` y `COPY --from=ghcr.io/astral-sh/uv:` de data-runtime. Cada turno da salida 1 y `no fija versión` (ronda 5, punto 2).
13. **Solo el lado derecho, workflows:** la copia del caso 1 más `core-wasm.yml` e `integracion-nucleo.yml`. Da salida 0 y «0 comparaciones, 3 de un solo lado, 6 omitidas»:
    - de un solo lado: wasm-bindgen crate ↔ core-wasm.yml, uv data-py.yml ↔ integracion y wasm-bindgen crate ↔ integracion.
14. Sobre el caso 13, por turno, borrar con sed la línea `cargo install --locked --version … wasm-bindgen-cli` de `core-wasm.yml`, y la línea `version:` y la línea `cargo install … wasm-bindgen-cli` de `integracion-nucleo.yml`. Cada turno da salida 1 y `no fija versión` (ronda 5, punto 2).
15. **Componente directorio vacío** (crítica 3 de la ronda 2): la copia del caso 1 más un `core-rs/` vacío. Da salida 1 y `no fija versión`, porque el directorio existe y el componente está presente.
16. **Invocación de producción** (crítica 5 de la ronda 2): la copia del caso 1 convertida en repo git (`git init -q`, sin commit). El script se ejecuta como lo hace `supply-chain.yml:34`, sin argumentos y por su ruta, con la copia como directorio actual: `(cd "$tmp/repo" && tools/security/check-toolchain-pins.sh)`. Da salida 0 y «9 omitidas». Para esto la copia lleva también `tools/security/` con su bit ejecutable. Antes, `test -x tools/security/check-toolchain-pins.sh` en el repo real.

17. **Sin `.github/workflows`** (crítica 4 de la ronda 3): la copia del caso 1 sin el directorio `.github/workflows`. Salida 0 y «0 comparaciones, 0 de un solo lado, 9 omitidas».
18. **Aserciones exactas** (ronda 5, punto 3): se agrega `esperar_linea <texto>`, que exige una línea idéntica en la salida (`grep -qxF`). En verde, la primera línea de stdout tiene que empezar por `Versiones fijadas coherentes`. Las líneas `Componentes ausentes: …` de los casos 1, 2 y 10 se comprueban con `esperar_linea`, y el conteo `(<n> comparaciones, <k> de un solo lado, <m> omitidas)` con un `grep -qF` sobre esa primera línea.
19. **Sin ruido de `sed`** (crítica 3 de la ronda 3): `esperar()` falla en **todos** los casos si la salida combinada (stdout y stderr) contiene `sed:` o `No such file`.

En los casos 11 a 18, el conteo de cada uno sale de las 9 comparaciones de `check-toolchain-pins.sh:28-58`. Si el constructor obtiene otro conteo, no lo cambia: escribe bloqueo.md con la salida y PARA.

`esperar()` recibe opciones extra para el script (por ejemplo `--scaffold`) sin romper los casos actuales.

Además, `tests/Generador/CheckToolchainPinsTest.php` es un test Pest que corre en el scaffold y no viaja (`tests/Generador` está excluido). Tiene tres `it`:
- **a)** Ejecuta `bash tools/security/check-toolchain-pins.test.sh` y exige salida 0 y `CHECK_TOOLCHAIN_PINS_TEST_OK`. Así el test por fin corre en la CI («Pint + Pest»).
- **b)** Ejecuta `bash tools/security/check-toolchain-pins.sh --scaffold <base_path()>` y exige salida 0 y «9 comparaciones, 0 de un solo lado, 0 omitidas» (crítica Codex 1).
- **c)** Arma el proyecto generado con la regla real de exclusión (crítica Codex 2):
  - en un directorio temporal copia, de los archivos que hay en disco (recorrido del filesystem con `RecursiveDirectoryIterator`, ignorados incluidos, igual que `CopiarArbol.php:54-65`), los que están bajo `core-rs/`, `gateway-go/`, `data-py/`, `docker/base/` y `.github/workflows/`, **solo** los que tienen `$copia->exclusiones()->dejaAfuera($ruta)` en falso, donde `$copia = operacionesDelPreset('completo')[0]` (helper de `tests/Generador/Nucleo/ayudas.php`), y el test exige `expect($copia)->toBeInstanceOf(CopiarArbol::class)` y `$copia->origen() === base_path()` o el origen que use el preset (ronda 4, punto 3: usa las exclusiones que de verdad cablea `presets/completo/Preset.php:41`, no una lista armada aparte). Así, si `Exclusiones` deja pasar cualquier archivo de un componente, por ejemplo `core-rs/README.md`, el componente aparece en la copia (crítica 4 de la ronda 2);
  - copia también `tools/security/`;
  - corre el script sobre esa copia y exige salida 0 y «0 comparaciones, 0 de un solo lado, 9 omitidas».

  Si `Exclusiones.php` cambia y empieza a llevar parte del núcleo, el `it` c) falla y obliga a revisar el check.

Paso 0 (lo hace el arquitecto antes de lanzar al constructor, porque Codex no tiene red): `~/bin/carga-segura pins -- composer install --no-interaction --no-progress` en el worktree. `COMPOSER_AUTH` se arma desde `gh auth token -u buguenocesar92` y nunca se imprime. Ese paso no va a verificacion.txt. El constructor no corre `composer` ni `npm install`.

Verificación, cada una con `bash $S/verificar.sh pins-solo-componentes-presentes-r3 1 …`:
- rojo, antes de tocar el script: `--rojo 'bash tools/security/check-toolchain-pins.test.sh'`;
- verde: `bash tools/security/check-toolchain-pins.test.sh` → exit 0;
- `~/bin/carga-segura pins -- ./vendor/bin/pest tests/Generador/CheckToolchainPinsTest.php` → exit 0, con 3 tests pasados;
- `out="$(bash tools/security/check-toolchain-pins.sh --scaffold 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | grep -qF "9 comparaciones, 0 de un solo lado, 0 omitidas"` → exit 0 (ronda 4, punto 4);
- `shellcheck tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh` → exit 0;
- formato: primero `./vendor/bin/pint --dirty --format agent`, la regla literal de `CLAUDE.md:225`. Luego, como evidencia, `./vendor/bin/pint --test` sobre todo el repo → exit 0, igual que el job «Pint + Pest» (`ci.yml:154`) (crítica 6 de la ronda 2);
- invocación de producción en el scaffold real: `test -x tools/security/check-toolchain-pins.sh && out="$(tools/security/check-toolchain-pins.sh 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | grep -qF "9 comparaciones, 0 de un solo lado, 0 omitidas"` → exit 0, sin argumentos. Entra en modo scaffold por `generador/Operaciones/Exclusiones.php` (crítica 5 de la ronda 2).

Commit: `git -c core.fsmonitor=false commit --only -m "fix(ci): el check de versiones fijadas mira solo los componentes presentes" -- tools/security/check-toolchain-pins.sh tools/security/check-toolchain-pins.test.sh tests/Generador/CheckToolchainPinsTest.php`. Sin atribución a IA.

## Verificación final

- `bash $S/verificar.sh pins-solo-componentes-presentes-r3 final 'red-team-fuzzer --base f3d90398 .'`
- `bash $S/verificar.sh pins-solo-componentes-presentes-r3 final 'universal-pattern-detector --with-semgrep --base f3d90398 .'` (ronda 4, punto 4)
- `bash $S/verificar.sh pins-solo-componentes-presentes-r3 final 'bash tools/security/check-workflow-policy.sh && tools/security/check-toolchain-pins.sh'`. Son los dos pasos de «Política de workflows» tal como los corre la CI (`supply-chain.yml:29,34`).
- `bash $S/verificar.sh pins-solo-componentes-presentes-r3 final 'test -z "$(git status --short --untracked-files=all)"'`

Precondición (crítica Codex 8): el constructor arranca con `git status --short --untracked-files=all` vacío en la rama `fix/pins-solo-componentes-presentes-r3`, con HEAD f3d90398. `.superpowers/` está en `.gitignore:54`, así que el plan no ensucia el árbol. Si no se cumple, escribe bloqueo.md y PARA. El constructor (Codex `workspace-write` o sonnet) hace el commit local; el push y el PR son del arquitecto.

## Crítica previa al sellado

agy sin sesión, 4-dic (429, vuelve hacia el 8-dic). Por la excepción de Brain, critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. Hubo 5 rondas y todas dieron «CRITICA: OBJECIONES». Los veredictos literales están en `critica-codex-20261204T054845.md`, `…T055722.md`, `…T060545.md`, `…T061225.md` y `…T062117.md`, y cada objeción quedó incorporada abajo.

## Crítica de Codex incorporada (critica-codex-20261204T054845.md, OBJECIONES)

1. Evasión de la detección por `generador/`: se agrega `--scaffold` y el `it` b).
2. Copias sintéticas: el `it` c) usa la regla real de `Exclusiones`.
3. Al preset le faltaba `core-rs.yml`: se agrega en el caso 2.
4. Faltaba la mutación de `core-wasm.yml`: se agrega como caso 4.
5. El fallo cerrado solo cubría un archivo: se agregan los casos 5 y 8 (todos los archivos y todos los componentes).
6. La lista de ausentes quedaba sin probar: formato exacto y aserción en los casos 1, 2 y 10.
7. Faltaba el vendor: paso 0, y Pint con la regla del repo más `--test` de evidencia.
8. El alcance: precondición explícita. Commit local del constructor, push y PR del arquitecto.

## Crítica de Codex, ronda 2 (critica-codex-20261204T055722.md, OBJECIONES)

1. **El workflow no pasa `--scaffold`.** No se toca `supply-chain.yml`: viaja a cada proyecto generado y ahí `--scaffold` lo rompería, que es justo el defecto que este carril arregla.
   - **Defensa en dos capas:**
     - el modo scaffold se activa con cualquiera de 3 marcas (`generador/`, `presets/`, `tests/Generador`);
     - el `it` b) corre con `--scaffold` en «Pint + Pest».
   - **Riesgo residual, declarado:** quien borre las 3 marcas y un componente apaga el paso de supply-chain, pero «Pint + Pest» del mismo PR sigue en rojo. Borrar `tests/Generador` también borra el `it` b), así que en ese caso la guardia que queda es la revisión del diff de un borrado masivo. Eso no lo cubre un check.
2. Casos de un solo lado derecho: 11 a 14.
3. Directorio vacío: caso 15.
4. Copia por la regla real sobre todos los archivos versionados de cada componente: `it` c).
5. Invocación sin argumentos y bit ejecutable: caso 16 y la verificación de producción.
6. Pint: `--dirty --format agent` y `--test` de todo el repo.

## Crítica de Codex, ronda 3 (critica-codex-20261204T060545.md, OBJECIONES)

1. **La invocación productiva sin `--scaffold`.** Es el riesgo residual que se declaró en la ronda 2 y se mantiene: tocar `supply-chain.yml` rompería todos los proyectos generados, que es justo el defecto que se arregla.
   - La defensa automática que queda es «Pint + Pest». Es uno de los 9 jobs obligatorios del final estricto y su `it` b) corre con `--scaffold`.
   - Para apagar las dos guardias hay que borrar a la vez `generador/`, `presets/` y `tests/Generador/`, que son el generador entero. Ese PR no pasa los jobs «Proyecto generado (mariadb/postgres)», que lo usan.
2. **El `it` c) no ejecuta el generador.** Ahora recorre el filesystem, ignorados incluidos, como `CopiarArbol`. El cableado (que la primera operación del preset sea `CopiarArbol` con `Exclusiones::delArbolBase`) ya lo prueba `tests/Generador/ElGeneradorNoViajaNiContaminaTest.php` («hay una sola rama de copia…»). La generación real la prueban los jobs «Proyecto generado».
3. **Errores de `sed` sin probar:** caso 18.
4. **Sin `.github/workflows`:** caso 17.

## Crítica de Codex, ronda 4 (critica-codex-20261204T061225.md, OBJECIONES)

1. El caso 5 borraba el único archivo de un componente, que entonces desaparecía: ahora borra la línea de versión.
2. A `integracion-nucleo.yml` y `core-wasm.yml` les faltaban casos sin versión: caso 7 ampliado.
3. El `it` c) usa las exclusiones de la instancia real del preset completo.
4. Se agrega el detector en el final, y los dos comandos de conteo comprueban el texto.

## Crítica de Codex, ronda 5 (critica-codex-20261204T062117.md, OBJECIONES)

1. Borrar el archivo entero, en los 8: caso 5, con el directorio que queda.
2. Lados derechos vacíos con un solo lado presente: casos 12 y 14 ampliados.
3. Aserciones exactas: `esperar_linea` y la primera línea (caso 18).
4. Marcas de scaffold: ahora son archivos propios del scaffold, no nombres genéricos.

Se sella tras la ronda 5, con todas las objeciones incorporadas. La excepción es el riesgo residual que se declaró en las rondas 2 y 3: no se toca `supply-chain.yml`.

## Solo arquitecto

Push, PR a develop y final estricto (los 9 obligatorios en pass y solo Cosign y Provenance en skipping). Después, propagación a portafolio-backend en otro carril.

Entorno: `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. El vendor del worktree es propio: `composer install` corre bajo carga-segura y nunca se copia de otra rama.
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar. No toques `.env`, `.githooks` ni los workflows.

## Fuera de alcance

- `supply-chain.yml` y los demás workflows.
- `Exclusiones.php`.
- La propagación a portafolio-backend (otro carril).

## Datos de cliente: no

PLAN_LISTO
