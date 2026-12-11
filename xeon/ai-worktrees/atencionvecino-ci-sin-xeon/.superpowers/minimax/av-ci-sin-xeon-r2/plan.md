## Diagnóstico

- La rama actual está en `6ea5d92`, con una segunda fusión de `develop` fuera del plan. Sus padres son `b7eaa35` y `858c0d8`; `origin/ci/sin-xeon` apunta al mismo commit.
- La fusión adicional solo cambia `composer.lock` respecto de `b7eaa35`, en `composer.lock:1221-1237`, `1875-1885` y `3557-3567`. El commit de dependencias intermedio es `5e6a14a`.
- Las tareas funcionales originales sí están cumplidas: `.github/workflows/imagen.yml:47-48` contiene el comentario correcto y `tests/Unit/CiSinXeonTest.php:40` tiene el nombre corregido.
- El repositorio usa PHPUnit, no Pest: `composer.json:25-32`; el CI ejecuta PHPUnit en `.github/workflows/ci.yml:166-167`.
- La evidencia de CI en `.superpowers/minimax/av-ci-sin-xeon-r2/verificacion.txt:44-50` muestra que `b7eaa35` falló en `Pint + PHPUnit`; la causa fue `composer audit` en `.github/workflows/ci.yml:137-140`.
- La evidencia de los tres escáneres con base mal escrita está en `.superpowers/minimax/av-ci-sin-xeon-r2/verificacion.txt:57-65`. Falta `.superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md`.
- La base correcta es `d3cb3ab7e6c9a687607aaeae54323344a62724b4`; las ejecuciones fallidas usaron `d3cb3ab7e6c9a687607aeeae54323344a62724b4`.

## Patrones de diseño (Refactoring Guru)

**No**: solo se corrigen referencias Git y evidencia operativa; no hay lógica de dominio, creación de objetos ni variaciones que justifiquen un patrón.

## Cambios al plan

Las tareas 1 y 2 se conservan como cumplidas y no deben repetirse.

Se cambia el criterio final de CI porque es imposible satisfacer simultáneamente:

- restaurar exactamente `b7eaa35` sin el cambio de dependencias; y
- obtener CI verde, ya que `composer audit` falla en ese commit por vulnerabilidades conocidas.

No se debe ocultar el fallo desactivando la auditoría ni conservar una fusión fuera de alcance para aparentar que la punta planificada pasó. La actualización de dependencias queda fuera de esta unidad revisable.

## Tarea 1: fusionar `develop` inicialmente — CUMPLIDA

Archivos exactos incorporados por el commit `816f1ac`: `.mcp.json`, `CHANGELOG.md`, `README.md`, `composer.json`, `composer.lock`, los archivos nuevos bajo `app/Privacidad/`, `app/Console/Commands/ComprobarEvidenciaDeCedula.php`, `tests/Feature/AcreditarEdadTest.php`, `tests/Feature/Privacidad/ComprobarEvidenciaDeCedulaTest.php` y `tests/Unit/Privacidad/FormaDeDocumentoAcreditadoTest.php`.

No ejecutar otra fusión para esta tarea.

Test TDD histórico completo:

```bash
test "$(git rev-list --count fd15a3b..816f1ac)" = 1
```

Salida esperada:

```text
exit=0
```

Verificación:

```bash
set -e
test "$(git rev-parse 816f1ac^1)" = fd15a3bdcc8fd27e13269248cbb1ab8cb093f568
test "$(git rev-parse 816f1ac^2)" = d3cb3ab7e6c9a687607aaeae54323344a62724b4
git diff --quiet 816f1ac^1 816f1ac
```

Criterios de aceptación:

- `816f1ac` sigue siendo ancestro de la punta final.
- No se vuelve a fusionar `develop` como parte de esta tarea.

## Tarea 2: comentario de `imagen.yml` y nombre del test — CUMPLIDA

Archivos exactos ya modificados:

- `.github/workflows/imagen.yml:47-48`
- `tests/Unit/CiSinXeonTest.php:40`

No modificar ningún otro archivo.

Test TDD histórico completo:

```bash
grep -q "test_ningun_workflow_menciona_runner_ci_ni_el_xeon" tests/Unit/CiSinXeonTest.php
```

Antes del cambio debía fallar porque existía `menta`; después debe pasar.

Verificación:

```bash
set -e
grep -Fxq '# El job «construir» corre en un runner hospedado por GitHub (ubuntu-latest).' .github/workflows/imagen.yml
grep -Fxq '# El job «desplegar» es la excepción: corre en el runner propio del VPS municipal.' .github/workflows/imagen.yml
test "$(grep -c menta tests/Unit/CiSinXeonTest.php)" = 0
test "$(awk '/^jobs:/{print n; exit} /^#/{n++; next} {n=0}' .github/workflows/imagen.yml)" = 2
php -l tests/Unit/CiSinXeonTest.php
```

Salida esperada:

```text
No syntax errors detected in tests/Unit/CiSinXeonTest.php
```

Criterios de aceptación:

- El método se llama exactamente `test_ningun_workflow_menciona_runner_ci_ni_el_xeon`.
- El bloque de comentario previo a `jobs:` tiene exactamente dos líneas.
- El commit `b7eaa35` permanece en la historia final.

## Tarea 3: eliminar la segunda fusión y restaurar la punta planificada

Archivos exactos:

- Ningún archivo debe editarse manualmente.
- `composer.lock` debe quedar byte a byte igual a `b7eaa35` al mover la referencia Git.
- Se modifica la referencia `refs/heads/ci/sin-xeon`; no crear un commit de revert.

Test rojo, antes del cambio:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 3 --rojo 'test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc'
```

Resultado esperado del comando interno:

```text
exit=1
```

Pasos exactos:

```bash
set -euo pipefail
test -z "$(git status --porcelain --untracked-files=all)"
test "$(git rev-parse HEAD)" = 6ea5d928ff0a8128c52b2784182dd9da9609deac
test "$(git rev-parse origin/ci/sin-xeon)" = 6ea5d928ff0a8128c52b2784182dd9da9609deac
test "$(git rev-parse b7eaa35^{commit})" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
git reset --keep b7eaa352078bee11ca29ed7ecd8ce68a318532bc
git push --force-with-lease=refs/heads/ci/sin-xeon:6ea5d928ff0a8128c52b2784182dd9da9609deac origin HEAD:refs/heads/ci/sin-xeon
```

No usar `git reset --hard`, `git revert`, otra fusión ni editar `composer.lock`.

Verificación verde:

```bash
set -e
test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
test "$(git rev-parse HEAD^)" = 816f1acce2be32875829dd07bd5b9b1696116a8d
test -z "$(git log --format=%H b7eaa35..HEAD)"
git diff --quiet b7eaa35 HEAD -- composer.lock
git diff --quiet b7eaa35 HEAD
test -z "$(git status --porcelain --untracked-files=all)"
test "$(git ls-remote --heads origin ci/sin-xeon | cut -f1)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
printf 'HISTORIA_OK\nCOMPOSER_LOCK_OK\nARBOL_LIMPIO\n'
```

Salida esperada:

```text
HISTORIA_OK
COMPOSER_LOCK_OK
ARBOL_LIMPIO
```

Criterios de aceptación:

- La punta local y remota es exactamente `b7eaa352078bee11ca29ed7ecd8ce68a318532bc`.
- `composer.lock` no contiene los cambios de `5e6a14a`.
- No existen commits posteriores a `b7eaa35` en la rama.

## Tarea 4: registrar el bloqueo exacto del escáner con base inexistente

Archivo exacto a crear:

- `.superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md`

No modificar manualmente `.superpowers/minimax/av-ci-sin-xeon-r2/verificacion.txt`; ese archivo solo lo escribe `verificar.sh`.

Test rojo:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 4 --rojo 'test -f .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md'
```

Resultado esperado:

```text
exit=1
```

Crear `bloqueo.md` con exactamente estas tres líneas, sin encabezados adicionales:

```text
### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base d3cb3ab7e6c9a687607aeeae54323344a62724b4 .
red-team-fuzzer: error: la base 'd3cb3ab7e6c9a687607aeeae54323344a62724b4' no existe en /home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon
### VERIFICAR fin tarea=final rojo=0 exit=2
```

No volver a ejecutar el comando con la base mal escrita.

Verificación verde:

```bash
diff -u \
  <(printf '%s\n' \
    '### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base d3cb3ab7e6c9a687607aeeae54323344a62724b4 .' \
    "red-team-fuzzer: error: la base 'd3cb3ab7e6c9a687607aeeae54323344a62724b4' no existe en /home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon" \
    '### VERIFICAR fin tarea=final rojo=0 exit=2') \
  .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md
```

Salida esperada:

```text
exit=0
```

Criterios de aceptación:

- `bloqueo.md` existe y coincide byte a byte con las tres líneas indicadas.
- No se edita ni se recorta la evidencia generada.
- El escáner solo podrá ejecutarse posteriormente con la base correcta `d3cb3ab7e6c9a687607aaeae54323344a62724b4`.

## Tarea 5: regresión local del objetivo sin Xeon

Archivos exactos: ninguno.

Test rojo antes de completar las tareas 3 y 4:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 5 --rojo 'test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc && test -f .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md'
```

Verificación verde:

```bash
set -e
test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar
if git grep -qniE 'RUNNER_CI|xeon' -- .github; then
  exit 1
fi
for f in .github/workflows/*.yml; do
  timeout 90 /home/cesar/.local/bin/actionlint -shellcheck= -pyflakes= -ignore 'label "municipal" is unknown' "$f"
done
test -f .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md
printf 'REGRESION_OK\n'
```

Salida esperada:

```text
menciones=0
otros=
propios=imagen.yml:desplegar (permitidos: imagen.yml:desplegar)
SIN_XEON_OK
REGRESION_OK
```

Criterios de aceptación:

- El comprobador devuelve `SIN_XEON_OK`.
- Ningún workflow contiene `RUNNER_CI` ni `xeon`.
- `actionlint` no produce errores.
- La evidencia del escáner fallido queda documentada.

## Fuera de alcance

- Obtener CI verde en `b7eaa35`: actualmente falla en `composer audit` por dependencias vulnerables. Resolverlo requiere actualizar `composer.lock`, cuyo cambio es independiente y supera esta unidad revisable.
- Desactivar, saltarse o alterar `composer audit`.
- Conservar `6ea5d92`, `858c0d8` o `5e6a14a` para maquillar la CI.
- Editar manualmente `composer.lock`.
- Modificar `.github/workflows/ci.yml`, especialmente `.github/workflows/ci.yml:36` y `.github/workflows/ci.yml:137-140`.
- Cambiar cualquier workflow de despliegue, los jobs `self-hosted`, tests de aplicación o dependencias.
- Ejecutar Docker, Composer, npm, PHPUnit local o instalaciones de dependencias.
- Leer, imprimir o modificar archivos de credenciales, `.env`, llaves, certificados o archivos sops.
- Editar manualmente `verificacion.txt`, `log.txt` o cualquier evidencia generada por las herramientas.
- Merge a `develop`, cambios en `main`, borrar ramas o worktrees.

PLAN_LISTO
## Diagnóstico

- La rama actual está en `6ea5d92`, con una segunda fusión de `develop` fuera del plan. Sus padres son `b7eaa35` y `858c0d8`; `origin/ci/sin-xeon` apunta al mismo commit.
- La fusión adicional solo cambia `composer.lock` respecto de `b7eaa35`, en `composer.lock:1221-1237`, `1875-1885` y `3557-3567`. El commit de dependencias intermedio es `5e6a14a`.
- Las tareas funcionales originales sí están cumplidas: `.github/workflows/imagen.yml:47-48` contiene el comentario correcto y `tests/Unit/CiSinXeonTest.php:40` tiene el nombre corregido.
- El repositorio usa PHPUnit, no Pest: `composer.json:25-32`; el CI ejecuta PHPUnit en `.github/workflows/ci.yml:166-167`.
- La evidencia de CI en `.superpowers/minimax/av-ci-sin-xeon-r2/verificacion.txt:44-50` muestra que `b7eaa35` falló en `Pint + PHPUnit`; la causa fue `composer audit` en `.github/workflows/ci.yml:137-140`.
- La evidencia de los tres escáneres con base mal escrita está en `.superpowers/minimax/av-ci-sin-xeon-r2/verificacion.txt:57-65`. Falta `.superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md`.
- La base correcta es `d3cb3ab7e6c9a687607aaeae54323344a62724b4`; las ejecuciones fallidas usaron `d3cb3ab7e6c9a687607aeeae54323344a62724b4`.

## Patrones de diseño (Refactoring Guru)

**No**: solo se corrigen referencias Git y evidencia operativa; no hay lógica de dominio, creación de objetos ni variaciones que justifiquen un patrón.

## Cambios al plan

Las tareas 1 y 2 se conservan como cumplidas y no deben repetirse.

Se cambia el criterio final de CI porque es imposible satisfacer simultáneamente:

- restaurar exactamente `b7eaa35` sin el cambio de dependencias; y
- obtener CI verde, ya que `composer audit` falla en ese commit por vulnerabilidades conocidas.

No se debe ocultar el fallo desactivando la auditoría ni conservar una fusión fuera de alcance para aparentar que la punta planificada pasó. La actualización de dependencias queda fuera de esta unidad revisable.

## Tarea 1: fusionar `develop` inicialmente — CUMPLIDA

Archivos exactos incorporados por el commit `816f1ac`: `.mcp.json`, `CHANGELOG.md`, `README.md`, `composer.json`, `composer.lock`, los archivos nuevos bajo `app/Privacidad/`, `app/Console/Commands/ComprobarEvidenciaDeCedula.php`, `tests/Feature/AcreditarEdadTest.php`, `tests/Feature/Privacidad/ComprobarEvidenciaDeCedulaTest.php` y `tests/Unit/Privacidad/FormaDeDocumentoAcreditadoTest.php`.

No ejecutar otra fusión para esta tarea.

Test TDD histórico completo:

```bash
test "$(git rev-list --count fd15a3b..816f1ac)" = 1
```

Salida esperada:

```text
exit=0
```

Verificación:

```bash
set -e
test "$(git rev-parse 816f1ac^1)" = fd15a3bdcc8fd27e13269248cbb1ab8cb093f568
test "$(git rev-parse 816f1ac^2)" = d3cb3ab7e6c9a687607aaeae54323344a62724b4
git diff --quiet 816f1ac^1 816f1ac
```

Criterios de aceptación:

- `816f1ac` sigue siendo ancestro de la punta final.
- No se vuelve a fusionar `develop` como parte de esta tarea.

## Tarea 2: comentario de `imagen.yml` y nombre del test — CUMPLIDA

Archivos exactos ya modificados:

- `.github/workflows/imagen.yml:47-48`
- `tests/Unit/CiSinXeonTest.php:40`

No modificar ningún otro archivo.

Test TDD histórico completo:

```bash
grep -q "test_ningun_workflow_menciona_runner_ci_ni_el_xeon" tests/Unit/CiSinXeonTest.php
```

Antes del cambio debía fallar porque existía `menta`; después debe pasar.

Verificación:

```bash
set -e
grep -Fxq '# El job «construir» corre en un runner hospedado por GitHub (ubuntu-latest).' .github/workflows/imagen.yml
grep -Fxq '# El job «desplegar» es la excepción: corre en el runner propio del VPS municipal.' .github/workflows/imagen.yml
test "$(grep -c menta tests/Unit/CiSinXeonTest.php)" = 0
test "$(awk '/^jobs:/{print n; exit} /^#/{n++; next} {n=0}' .github/workflows/imagen.yml)" = 2
php -l tests/Unit/CiSinXeonTest.php
```

Salida esperada:

```text
No syntax errors detected in tests/Unit/CiSinXeonTest.php
```

Criterios de aceptación:

- El método se llama exactamente `test_ningun_workflow_menciona_runner_ci_ni_el_xeon`.
- El bloque de comentario previo a `jobs:` tiene exactamente dos líneas.
- El commit `b7eaa35` permanece en la historia final.

## Tarea 3: eliminar la segunda fusión y restaurar la punta planificada

Archivos exactos:

- Ningún archivo debe editarse manualmente.
- `composer.lock` debe quedar byte a byte igual a `b7eaa35` al mover la referencia Git.
- Se modifica la referencia `refs/heads/ci/sin-xeon`; no crear un commit de revert.

Test rojo, antes del cambio:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 3 --rojo 'test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc'
```

Resultado esperado del comando interno:

```text
exit=1
```

Pasos exactos:

```bash
set -euo pipefail
test -z "$(git status --porcelain --untracked-files=all)"
test "$(git rev-parse HEAD)" = 6ea5d928ff0a8128c52b2784182dd9da9609deac
test "$(git rev-parse origin/ci/sin-xeon)" = 6ea5d928ff0a8128c52b2784182dd9da9609deac
test "$(git rev-parse b7eaa35^{commit})" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
git reset --keep b7eaa352078bee11ca29ed7ecd8ce68a318532bc
git push --force-with-lease=refs/heads/ci/sin-xeon:6ea5d928ff0a8128c52b2784182dd9da9609deac origin HEAD:refs/heads/ci/sin-xeon
```

No usar `git reset --hard`, `git revert`, otra fusión ni editar `composer.lock`.

Verificación verde:

```bash
set -e
test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
test "$(git rev-parse HEAD^)" = 816f1acce2be32875829dd07bd5b9b1696116a8d
test -z "$(git log --format=%H b7eaa35..HEAD)"
git diff --quiet b7eaa35 HEAD -- composer.lock
git diff --quiet b7eaa35 HEAD
test -z "$(git status --porcelain --untracked-files=all)"
test "$(git ls-remote --heads origin ci/sin-xeon | cut -f1)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
printf 'HISTORIA_OK\nCOMPOSER_LOCK_OK\nARBOL_LIMPIO\n'
```

Salida esperada:

```text
HISTORIA_OK
COMPOSER_LOCK_OK
ARBOL_LIMPIO
```

Criterios de aceptación:

- La punta local y remota es exactamente `b7eaa352078bee11ca29ed7ecd8ce68a318532bc`.
- `composer.lock` no contiene los cambios de `5e6a14a`.
- No existen commits posteriores a `b7eaa35` en la rama.

## Tarea 4: registrar el bloqueo exacto del escáner con base inexistente

Archivo exacto a crear:

- `.superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md`

No modificar manualmente `.superpowers/minimax/av-ci-sin-xeon-r2/verificacion.txt`; ese archivo solo lo escribe `verificar.sh`.

Test rojo:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 4 --rojo 'test -f .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md'
```

Resultado esperado:

```text
exit=1
```

Crear `bloqueo.md` con exactamente estas tres líneas, sin encabezados adicionales:

```text
### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base d3cb3ab7e6c9a687607aeeae54323344a62724b4 .
red-team-fuzzer: error: la base 'd3cb3ab7e6c9a687607aeeae54323344a62724b4' no existe en /home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon
### VERIFICAR fin tarea=final rojo=0 exit=2
```

No volver a ejecutar el comando con la base mal escrita.

Verificación verde:

```bash
diff -u \
  <(printf '%s\n' \
    '### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base d3cb3ab7e6c9a687607aeeae54323344a62724b4 .' \
    "red-team-fuzzer: error: la base 'd3cb3ab7e6c9a687607aeeae54323344a62724b4' no existe en /home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon" \
    '### VERIFICAR fin tarea=final rojo=0 exit=2') \
  .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md
```

Salida esperada:

```text
exit=0
```

Criterios de aceptación:

- `bloqueo.md` existe y coincide byte a byte con las tres líneas indicadas.
- No se edita ni se recorta la evidencia generada.
- El escáner solo podrá ejecutarse posteriormente con la base correcta `d3cb3ab7e6c9a687607aaeae54323344a62724b4`.

## Tarea 5: regresión local del objetivo sin Xeon

Archivos exactos: ninguno.

Test rojo antes de completar las tareas 3 y 4:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon-r2 5 --rojo 'test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc && test -f .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md'
```

Verificación verde:

```bash
set -e
test "$(git rev-parse HEAD)" = b7eaa352078bee11ca29ed7ecd8ce68a318532bc
python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar
if git grep -qniE 'RUNNER_CI|xeon' -- .github; then
  exit 1
fi
for f in .github/workflows/*.yml; do
  timeout 90 /home/cesar/.local/bin/actionlint -shellcheck= -pyflakes= -ignore 'label "municipal" is unknown' "$f"
done
test -f .superpowers/minimax/av-ci-sin-xeon-r2/bloqueo.md
printf 'REGRESION_OK\n'
```

Salida esperada:

```text
menciones=0
otros=
propios=imagen.yml:desplegar (permitidos: imagen.yml:desplegar)
SIN_XEON_OK
REGRESION_OK
```

Criterios de aceptación:

- El comprobador devuelve `SIN_XEON_OK`.
- Ningún workflow contiene `RUNNER_CI` ni `xeon`.
- `actionlint` no produce errores.
- La evidencia del escáner fallido queda documentada.

## Fuera de alcance

- Obtener CI verde en `b7eaa35`: actualmente falla en `composer audit` por dependencias vulnerables. Resolverlo requiere actualizar `composer.lock`, cuyo cambio es independiente y supera esta unidad revisable.
- Desactivar, saltarse o alterar `composer audit`.
- Conservar `6ea5d92`, `858c0d8` o `5e6a14a` para maquillar la CI.
- Editar manualmente `composer.lock`.
- Modificar `.github/workflows/ci.yml`, especialmente `.github/workflows/ci.yml:36` y `.github/workflows/ci.yml:137-140`.
- Cambiar cualquier workflow de despliegue, los jobs `self-hosted`, tests de aplicación o dependencias.
- Ejecutar Docker, Composer, npm, PHPUnit local o instalaciones de dependencias.
- Leer, imprimir o modificar archivos de credenciales, `.env`, llaves, certificados o archivos sops.
- Editar manualmente `verificacion.txt`, `log.txt` o cualquier evidencia generada por las herramientas.
- Merge a `develop`, cambios en `main`, borrar ramas o worktrees.

PLAN_LISTO
