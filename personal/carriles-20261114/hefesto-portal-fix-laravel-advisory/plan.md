# fix-laravel-advisory: el CI de hefesto-portal falla en `composer audit` por un aviso nuevo de Laravel

## Diagnóstico

1. El job «Pint + Pest» falla en todo PR en el paso «Auditoría de dependencias» (`.github/workflows/ci.yml:164-165`, `composer audit --no-dev --format=plain`). El aviso es `CVE-2026-128083` / `PKSA-yxbx-3c9s-cjt9` sobre `laravel/framework` `>=13.0.0,<13.40.0`.
2. `composer.json:21` ya permite `^13.0`, así que basta con actualizar el lock. **Hecho** en el commit `d562be5` (v13.30.1 → v13.42.0). Las desviaciones están anotadas en `.superpowers/minimax/fix-laravel-advisory/desviaciones.md:3-10`.
3. Laravel 13.42 cambia el tipo de retorno de `argument()`/`option()` y PHPStan 8 daba 6 errores en cuatro comandos. **Hecho** en el commit `80774d5`.
4. **Por qué fallaron dos veces los ítems [REPETIDO]**: el código está bien; lo que falla es la evidencia en `.superpowers/minimax/fix-laravel-advisory/verificacion.txt`.
   - **Línea 15**: abre `inicio tarea=final` con la imagen prohibida (`hefesto-php-runtime:local`).
   - **Línea 6144**: esa salida de Pest se cierra como `fin tarea=2`. Una corrida de `verificar.sh` siempre escribe en `fin` la misma tarea que en `inicio`. Si no coinciden, es que hubo dos `verificar.sh` en paralelo o en segundo plano escribiendo en el mismo archivo, o que se editó el archivo a mano. En ambos casos esa entrada no vale como evidencia.
   - **Duración**: la suite tarda unos 185 s (líneas 6142 y 12066). Supera el timeout por defecto de la herramienta Bash (120 s), y por eso el constructor la mandó a segundo plano o siguió sin esperar.
   - **Lo que no existe**: ninguna corrida de PHPStan con `tarea=2`, ni de PHPStan, Pint, `red-team-fuzzer` o `universal-pattern-detector` con `tarea=final`.
   - **Tamaño**: el archivo pesa 1,4 MB por la salida en color de Pest, y el revisor no lo lee entero.
5. `--exclude-filter` sí funciona con el PHPUnit instalado (`vendor/phpunit/phpunit/src/Runner/Version.php:38`, 12.5.33). Las dos corridas dan los mismos conteos (`2356 passed`, líneas 6141 y 12065), una con `--filter` negativo y otra con `--exclude-filter`. Eso indica que en ambas se excluyó `tests/Feature/RegistryTestUpTest.php`, que llama a `git` (líneas 21-30).

## Patrones de diseño (Refactoring Guru)

**No.** Es una actualización de dependencia dentro del rango permitido más unas guardas de tipo; no hay nada que diseñar.

## Reglas para el constructor

- Trabajas solo en este worktree, rama `bugfix/claude-laravel-advisory`. Sin push, PR ni merge. No abras `.env` ni credenciales.
- **No toques código de la app ni tests**: las Tareas 1 y 2 ya están commiteadas y no se rehacen.
- **NUNCA edites `verificacion.txt` a mano.** Solo `verificar.sh` escribe en él.
- **Un comando a la vez, en primer plano.** No lances un `verificar.sh` mientras otro sigue corriendo. Nada de `&`, `nohup`, `run_in_background` ni llamadas en paralelo.
- **En cada llamada a la herramienta Bash, pon el parámetro `timeout` en `600000`** (10 min). La suite tarda unos 190 s.
- Si la herramienta devuelve el control antes de que aparezca la línea `### VERIFICAR fin` de ese comando, NO lances el siguiente. Ejecuta `sleep 60; grep -a -c '^### VERIFICAR fin' .superpowers/minimax/fix-laravel-advisory/verificacion.txt` las veces que haga falta, hasta que el conteo suba en 1.
- Solo las imágenes y contenedores `hefesto-portal-*`. PROHIBIDO `hefesto-php-runtime:local` y `scaffold-laravel-filament-pwa-app-*`.
- Atajo usado abajo: `V="bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh"`. Defínelo en la misma línea de cada comando (cada llamada a Bash es una shell nueva), o escribe la ruta completa.

## Tarea 1: subir `laravel/framework` (CUMPLIDA, no rehacer)

- **Archivo**: `composer.lock`. Commit `d562be5`.
- **Evidencia existente, válida**: `verificacion.txt:1-14` (`rojo=1 exit=1`, luego `exit=0`).
- **Criterios**: `composer audit` sale 0; el diff de la tarea es solo `composer.lock`.
- No hay que hacer nada.

## Tarea 2: guardas `is_string()` en los comandos (código CUMPLIDO; falta la evidencia, ítem 2 [REPETIDO])

- **Archivos**: `app/Console/Commands/CodigoDeRescate.php`, `EvaluarMaquetas.php`, `FeatureCommand.php` y `ProvisionEnvironment.php`, ya en el commit `80774d5`. **No se modifican.**
- **Test**: los tests Pest existentes de esos comandos (no se agrega ninguno), más PHPStan como verificación.

**Paso 2.1.** Ejecuta exactamente (timeout de la herramienta: 600000):

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-laravel-advisory 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

**Paso 2.2.** Comprueba que quedó registrado:

```bash
grep -a -n '^### VERIFICAR .*tarea=2 ' .superpowers/minimax/fix-laravel-advisory/verificacion.txt | tail -n 2
```

Salida esperada: las dos últimas líneas son, en este orden:

```
NNNN:### VERIFICAR inicio tarea=2 rojo=0 cmd=./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
MMMM:### VERIFICAR fin tarea=2 rojo=0 exit=0
```

Si sale `exit=` distinto de 0, NO sigas. Escribe `.superpowers/minimax/fix-laravel-advisory/bloqueo.md` con las líneas de error de PHPStan copiadas de `verificacion.txt` y detente.

**Criterio de aceptación**: hay un par `inicio tarea=2 … phpstan` / `fin tarea=2 … exit=0` consecutivo (sin otro marcador `### VERIFICAR` entre medio).

## Tarea 3: verificación final registrada (ítem 1 [REPETIDO])

**Archivos**: ninguno de código. Solo se agregan entradas a `verificacion.txt` (vía `verificar.sh`) y una nota a `desviaciones.md`.

**Paso 3.0. Prerrequisitos.** Ejecuta y mira la salida:

```bash
docker image inspect hefesto-portal-app:latest --format '{{.Id}}' && docker inspect hefesto-portal-app-mariadb --format '{{.State.Running}}' && command -v red-team-fuzzer universal-pattern-detector
```

Esperado: un `sha256:…`, luego `true`, luego dos rutas.

- Si falla la imagen o MariaDB no está corriendo (`true`), escribe `bloqueo.md` con la salida literal y detente.
- Si falta alguno de los dos escáneres, sigue con los demás pasos y anótalo en `desviaciones.md` («`<nombre>` no está instalado en el PATH»).

**Paso 3.1. Suite completa** (timeout 600000; tarda ~190 s). Una sola corrida, en primer plano:

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-laravel-advisory final 'TEST_AISLADO_IMAGEN=hefesto-portal-app:latest tools/dev/test-aislado.sh laravel1342 --exclude-filter=RegistryTestUpTest --compact --colors=never'
```

`--compact --colors=never` deja la salida en pocas líneas y sin códigos ANSI, para que el revisor pueda leerla. Al terminar, el paso de comprobación es:

```bash
tail -n 6 .superpowers/minimax/fix-laravel-advisory/verificacion.txt
```

Esperado:
- una línea `Tests:` con `passed` y sin `failed`;
- la última línea es `### VERIFICAR fin tarea=final rojo=0 exit=0`.

Si `exit` ≠ 0:
- Corre esos tests fallidos (`--filter='<NombreDelTest>'`) en un worktree temporal de `origin/develop` con el mismo comando.
- Si fallan también ahí, anótalos con su nombre en `desviaciones.md`.
- Si solo fallan con la subida de Laravel, escribe `bloqueo.md` y detente.

**Paso 3.2. PHPStan:**

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-laravel-advisory final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

**Paso 3.3. Pint:**

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-laravel-advisory final './vendor/bin/pint --test'
```

**Paso 3.4. red-team-fuzzer:**

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-laravel-advisory final 'red-team-fuzzer .'
```

**Paso 3.5. universal-pattern-detector:**

```bash
bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-laravel-advisory final 'universal-pattern-detector --with-semgrep .'
```

En los pasos 3.4 y 3.5, una salida 1 significa un hallazgo alto. Si el hallazgo está en `composer.lock` o en los cuatro comandos, escribe `bloqueo.md` con el hallazgo literal y detente. Si está en archivos que esta rama no toca (`git diff --name-only origin/develop...HEAD` no los lista), anótalo en `desviaciones.md` con archivo y regla.

**Paso 3.6. Nota en `desviaciones.md`.** Añade al final exactamente este bloque:

```markdown
- `verificacion.txt` líneas 15-6144: corrida inválida (imagen prohibida `hefesto-php-runtime:local`, y su marca `fin`
  quedó como `tarea=2` porque se lanzaron verificaciones en paralelo). No cuenta como evidencia. La evidencia válida de
  la Tarea 2 y de la verificación final son las entradas añadidas al final del archivo en esta ronda, corridas de una
  en una.
```

**Paso 3.7. Comprobación de cierre** (es el comando que prueba la tarea):

```bash
grep -a '^### VERIFICAR fin' .superpowers/minimax/fix-laravel-advisory/verificacion.txt | tail -n 6
```

Salida esperada (6 líneas, en este orden):

```
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR fin tarea=final rojo=0 exit=0
```

Puede ser distinto solo si un escáner faltaba (paso 3.0) o tuvo un hallazgo ajeno a la rama anotado en desviaciones. En ese caso, su línea falta o tiene `exit=1`, y `desviaciones.md` lo explica.

Comprueba también que cada `inicio` nuevo va seguido de su `fin` con la misma tarea:

```bash
grep -a '^### VERIFICAR' .superpowers/minimax/fix-laravel-advisory/verificacion.txt | tail -n 12
```

Esperado: 12 líneas que alternan `inicio X` / `fin X`, con la misma `tarea=` en cada par.

**Paso 3.8. Commit.** Solo si `desviaciones.md` está versionado: compruébalo con `git ls-files .superpowers/minimax/fix-laravel-advisory/desviaciones.md`, que debe imprimir la ruta. En ese caso:

```bash
git commit --only -m "docs(minimax): registra la verificación final de la subida de Laravel" -- .superpowers/minimax/fix-laravel-advisory/desviaciones.md
```

Si no está versionado, no hagas commit. Sin `Co-Authored-By` ni atribución a IA.

**Criterios de aceptación de la Tarea 3:**
- La salida del paso 3.7 coincide con la esperada.
- `git diff origin/develop...HEAD --name-only` lista solo `composer.lock`, los cuatro archivos de `app/Console/Commands/` y, si estaba versionado, `.superpowers/minimax/fix-laravel-advisory/desviaciones.md`.
- `git status --short` no muestra cambios en `app/`, `tests/`, `public/` ni `composer.json`.

## Cambios al plan

- **Se dividió la «Verificación final» en una Tarea 3** con pasos numerados, sin cambiar sus criterios: suite, PHPStan, Pint y los dos escáneres, todos con `exit=0`.
- **Se agregaron a la suite `--compact --colors=never`.** Son opciones de salida: no cambian qué tests corren.
- **Se agregó `--no-progress` a PHPStan.** Tampoco cambia el análisis.
- **Se fijó el nombre de la base aislada en `laravel1342`**, para no reutilizar `v6flags`.
- El criterio de la Tarea 2 (PHPStan `exit=0`) no cambia: solo se exige registrarlo como `tarea=2` en un par limpio.

## Fuera de alcance

- Cualquier cambio en `app/`, `tests/`, `composer.json`, `public/` o la configuración de CI.
- Editar o borrar líneas existentes de `verificacion.txt`.
- Subir otras dependencias o adoptar funciones nuevas de Laravel.
- El PR #20 (aislamiento): se actualizará con `develop` cuando entre este arreglo.
- Push, PR, merge y despliegue.

PLAN_LISTO
