## Diagnóstico

- La rama actual es `bugfix/minimax-cve-2026-10-27`; el árbol está limpio según `git status`. `origin/develop` está contenido en `HEAD` y la rama contiene 119 commits posteriores al merge.
- La Tarea 1 ya está implementada y commiteada en `9073890`: `app/firestore.rules`, `app/src/hooks/useFirestore.js` y sus pruebas. El cliente exige un puesto por escritura en `app/src/hooks/useFirestore.js:1272-1330`; la transacción lee `cupoData` una sola vez en `app/src/hooks/useFirestore.js:1344-1361`.
- El asunto requerido ya está correcto en `9073890`: `chore(ventas): lee el cupo del dia una sola vez en la transaccion`. El `HEAD` posterior también tiene asunto Conventional Commit válido: `feat(historial): exporta toda la bitácora filtrada`. No corresponde hacer `git commit --amend` sobre `HEAD`.
- La revisión anterior dejó cinco puntos en `.superpowers/minimax/revision-rama-2026-11-03/revision-3.md:1-20`. El reporte posterior documenta que fueron resueltos o justificados en `.superpowers/minimax/revision-rama-2026-11-03/reporte.md:121-156`.
- Los artefactos de revisión están correctamente excluidos por `.gitignore:35-42`, `emuladores/.dockerignore:1-7` y `app/tests/unit/artefactosLocales.test.js:16-27`. Existen artefactos ignorados bajo `.superpowers/`, pero ninguno forma parte del diff contra `origin/develop`.
- Las pruebas unitarias se ejecutan mediante `app/package.json:6-13`. `npm run test:reglas` intenta descargar `firebase-tools@15.34.0` y arrancar Firestore en el puerto 8380 (`app/firebase.test.json:5-13`).
- El verificador del bundle es seguro para ejecutarse: `app/scripts/verificarBundle.mjs:17-18` no imprime valores ni contenido y devuelve código 1 si falla (`app/scripts/verificarBundle.mjs:137-149`).
- CI documenta los comandos oficiales para reglas, build y bundle en `docs/ci-y-despliegue.md:72-94` y `docs/ci-y-despliegue.md:98-123`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una tarea de cierre, verificación y documentación de estado; no introduce una familia de objetos ni un algoritmo que justifique un patrón de diseño.

## Tarea 1: Confirmar el estado commiteado y el diff de la rama

Archivos exactos a crear/modificar:

- Ninguno.

Qué cambiar:

- No modificar código, reglas, pruebas ni configuración.
- No rehacer la Tarea 1.
- No ejecutar `git checkout`, `git switch`, `git reset`, `git stash` ni operaciones sobre otros worktrees.
- No hacer `git commit --amend`: el mensaje exigido ya pertenece a `9073890`, que está en la historia.

Test completo:

```bash
set -euo pipefail

test "$(git branch --show-current)" = "bugfix/minimax-cve-2026-10-27"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git merge-base --is-ancestor origin/develop HEAD
git merge-base --is-ancestor 9073890 HEAD
test "$(git show -s --format=%s 9073890)" = \
  "chore(ventas): lee el cupo del dia una sola vez en la transaccion"
test "$(git show -s --format=%s HEAD)" = \
  "feat(historial): exporta toda la bitácora filtrada"
test -z "$(git diff --name-only origin/develop...HEAD | \
  grep -E '(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)' || true)"
```

Comando exacto de verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 1 \
  'set -euo pipefail; test "$(git branch --show-current)" = "bugfix/minimax-cve-2026-10-27"; test -z "$(git status --porcelain=v1 --untracked-files=all)"; git merge-base --is-ancestor origin/develop HEAD; git merge-base --is-ancestor 9073890 HEAD; test "$(git show -s --format=%s 9073890)" = "chore(ventas): lee el cupo del dia una sola vez en la transaccion"; test "$(git show -s --format=%s HEAD)" = "feat(historial): exporta toda la bitácora filtrada"; test -z "$(git diff --name-only origin/develop...HEAD | grep -E '\''(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)'\'') || true"'
```

Salida esperada:

```text
exit=0
```

Criterios de aceptación:

- El árbol no tiene cambios no commiteados.
- `9073890` es ancestro de `HEAD`.
- `origin/develop` es ancestro de `HEAD`.
- El asunto de `9073890` coincide exactamente.
- No se hace amend.
- El diff contra `origin/develop` no contiene informes, bloqueos ni `.superpowers/`.

## Tarea 2: Ejecutar verificaciones unitarias y de artefactos disponibles

Archivos exactos a crear/modificar:

- Ninguno.

Qué cambiar:

- No modificar `app/tests/unit/verificarBundle.test.js` aunque falle por `EPERM`.
- Ejecutar las unidades excluyendo únicamente ese archivo, porque sus dos casos usan `spawnSync(node)` en `app/tests/unit/verificarBundle.test.js:181-209`.
- Ejecutar la prueba de higiene de artefactos existente.
- Verificar el bundle existente sin imprimir valores de variables.

Tests completos:

```bash
set -euo pipefail

cd app
npx vitest run tests/unit --exclude tests/unit/verificarBundle.test.js
npx vitest run tests/unit/artefactosLocales.test.js

test -f dist/index.html
test -f dist/inscripcion/index.html
node scripts/verificarBundle.mjs dist
```

Comandos exactos de verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 2 \
  'cd app && npx vitest run tests/unit --exclude tests/unit/verificarBundle.test.js'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 3 \
  'cd app && npx vitest run tests/unit/artefactosLocales.test.js'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 4 \
  'cd app && test -f dist/index.html && test -f dist/inscripcion/index.html && node scripts/verificarBundle.mjs dist'
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
exit=0
```

Para el verificador del bundle, la salida verde debe contener únicamente líneas `OK ...`, incluida:

```text
OK ruta /api/v1/inscripciones/
OK PUBLIC_API_FERIAS_URL
OK PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY
OK PUBLIC_FIREBASE_PROJECT_ID
```

Si el bundle o las variables necesarias no están disponibles, registrar la salida y el código real como pendiente; no inventar variables ni leer secretos.

Criterios de aceptación:

- Las unidades disponibles terminan con código 0.
- `artefactosLocales.test.js` pasa.
- Existen `dist/index.html` y `dist/inscripcion/index.html`.
- El verificador no imprime valores de variables.
- `verificarBundle.test.js` no se modifica ni se declara verde si `spawnSync` devuelve `EPERM`.

## Tarea 3: Intentar las verificaciones bloqueadas y documentar el sandbox

Archivos exactos a crear/modificar:

- Crear únicamente `.superpowers/minimax/cierre-venta-2026-11-04/reporte.md`.
- No modificar archivos versionados.

Qué cambiar:

Crear el reporte con este contrato mínimo:

```markdown
# cierre-venta-2026-11-04

Rama: bugfix/minimax-cve-2026-10-27

## Verificaciones

| N | Comando | Exit | Estado |
|---|---|---:|---|
| 1 | ... | ... | ... |
| 2 | ... | ... | ... |

## Pendientes por sandbox

Registrar aquí únicamente los comandos que no pudieron ejecutarse y su salida literal segura.
No copiar valores de secretos, variables, certificados ni contenido de archivos sensibles.
```

Ejecutar el comando documentado por el repositorio para reglas:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 5 \
  'cd app && npm run test:reglas'
```

Ejecutar aparte el archivo que contiene los dos `spawnSync(node)`:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 6 \
  'cd app && npx vitest run tests/unit/verificarBundle.test.js'
```

Salida esperada en este sandbox:

- Para reglas: fallo no verde por `EAI_AGAIN` al descargar `firebase-tools@15.34.0`, o por `EPERM` al abrir el puerto del emulador.
- Para `verificarBundle.test.js`: fallo no verde por `EPERM` al ejecutar `spawnSync(node)`.
- El código de salida debe ser el código real observado.
- Copiar en `reporte.md` las líneas literales seguras de `EAI_AGAIN` o `EPERM`; no sustituirlas por “pendiente” sin evidencia.
- No modificar tests para evitar el fallo.
- No cambiar `app/firebase.test.json`, el puerto 8380 ni la configuración de CI para maquillar el resultado.

Criterios de aceptación:

- Las pruebas bloqueadas quedan marcadas como `PENDIENTE_SANDBOX`, nunca como verdes.
- El reporte contiene comando exacto, salida segura y código real.
- No se leen ni imprimen secretos.
- `reporte.md` queda ignorado por `.gitignore:38-42`.

## Tarea 4: Ejecutar los escáneres y cerrar la higiene final

Archivos exactos a crear/modificar:

- Actualizar únicamente `.superpowers/minimax/cierre-venta-2026-11-04/reporte.md`.
- No modificar archivos versionados.

Qué cambiar:

Ejecutar los escáneres reales del entorno:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 7 \
  'red-team-fuzzer .'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 8 \
  'universal-pattern-detector --with-semgrep .'
```

No copiar al reporte hallazgos que contengan valores sensibles; registrar solo conteos, severidad y código de salida.

Test completo final:

```bash
set -euo pipefail

git diff --check
test -z "$(git diff --name-only origin/develop...HEAD | \
  grep -E '(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)' || true)"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
```

Comando exacto de verificación final:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 final \
  'set -euo pipefail; git diff --check; test -z "$(git diff --name-only origin/develop...HEAD | grep -E '\''(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)'\'')"; test -z "$(git status --porcelain=v1 --untracked-files=all)"'
```

Salida esperada:

```text
red-team-fuzzer: exit 0
universal-pattern-detector: exit 0
git diff --check: exit 0
git status: limpio
```

Criterios de aceptación:

- Ambos escáneres terminan con código 0; si alguno falla, queda pendiente y no se declara aprobado.
- No hay informes, bloqueos ni `.superpowers/` en el diff contra `origin/develop`.
- El árbol versionado queda limpio.
- El reporte final diferencia claramente verificaciones verdes y pendientes del sandbox.
- No se hace push, PR, merge, deploy ni modificación de Coolify/Firebase.

## Fuera de alcance

- Rehacer o modificar la Tarea 1.
- Cambiar `app/firestore.rules`, `app/src/hooks/useFirestore.js` o las pruebas existentes.
- Modificar `app/tests/unit/verificarBundle.test.js` para evitar `EPERM`.
- Cambiar puertos, configuración de Firebase, CI o dependencias para forzar resultados verdes.
- Cambiar el formulario o recuperar la venta multi-puesto atómica.
- Cambiar reglas de Firestore, backend, Cloud Functions o API.
- Leer o imprimir `.env`, tokens, contraseñas, API keys, certificados, llaves, `auth.json` o archivos SOPS.
- Tocar otros worktrees.
- Hacer commit, amend, push, abrir PR, merge o publicar.

PLAN_LISTO
## Diagnóstico

- La rama actual es `bugfix/minimax-cve-2026-10-27`; el árbol está limpio según `git status`. `origin/develop` está contenido en `HEAD` y la rama contiene 119 commits posteriores al merge.
- La Tarea 1 ya está implementada y commiteada en `9073890`: `app/firestore.rules`, `app/src/hooks/useFirestore.js` y sus pruebas. El cliente exige un puesto por escritura en `app/src/hooks/useFirestore.js:1272-1330`; la transacción lee `cupoData` una sola vez en `app/src/hooks/useFirestore.js:1344-1361`.
- El asunto requerido ya está correcto en `9073890`: `chore(ventas): lee el cupo del dia una sola vez en la transaccion`. El `HEAD` posterior también tiene asunto Conventional Commit válido: `feat(historial): exporta toda la bitácora filtrada`. No corresponde hacer `git commit --amend` sobre `HEAD`.
- La revisión anterior dejó cinco puntos en `.superpowers/minimax/revision-rama-2026-11-03/revision-3.md:1-20`. El reporte posterior documenta que fueron resueltos o justificados en `.superpowers/minimax/revision-rama-2026-11-03/reporte.md:121-156`.
- Los artefactos de revisión están correctamente excluidos por `.gitignore:35-42`, `emuladores/.dockerignore:1-7` y `app/tests/unit/artefactosLocales.test.js:16-27`. Existen artefactos ignorados bajo `.superpowers/`, pero ninguno forma parte del diff contra `origin/develop`.
- Las pruebas unitarias se ejecutan mediante `app/package.json:6-13`. `npm run test:reglas` intenta descargar `firebase-tools@15.34.0` y arrancar Firestore en el puerto 8380 (`app/firebase.test.json:5-13`).
- El verificador del bundle es seguro para ejecutarse: `app/scripts/verificarBundle.mjs:17-18` no imprime valores ni contenido y devuelve código 1 si falla (`app/scripts/verificarBundle.mjs:137-149`).
- CI documenta los comandos oficiales para reglas, build y bundle en `docs/ci-y-despliegue.md:72-94` y `docs/ci-y-despliegue.md:98-123`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una tarea de cierre, verificación y documentación de estado; no introduce una familia de objetos ni un algoritmo que justifique un patrón de diseño.

## Tarea 1: Confirmar el estado commiteado y el diff de la rama

Archivos exactos a crear/modificar:

- Ninguno.

Qué cambiar:

- No modificar código, reglas, pruebas ni configuración.
- No rehacer la Tarea 1.
- No ejecutar `git checkout`, `git switch`, `git reset`, `git stash` ni operaciones sobre otros worktrees.
- No hacer `git commit --amend`: el mensaje exigido ya pertenece a `9073890`, que está en la historia.

Test completo:

```bash
set -euo pipefail

test "$(git branch --show-current)" = "bugfix/minimax-cve-2026-10-27"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git merge-base --is-ancestor origin/develop HEAD
git merge-base --is-ancestor 9073890 HEAD
test "$(git show -s --format=%s 9073890)" = \
  "chore(ventas): lee el cupo del dia una sola vez en la transaccion"
test "$(git show -s --format=%s HEAD)" = \
  "feat(historial): exporta toda la bitácora filtrada"
test -z "$(git diff --name-only origin/develop...HEAD | \
  grep -E '(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)' || true)"
```

Comando exacto de verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 1 \
  'set -euo pipefail; test "$(git branch --show-current)" = "bugfix/minimax-cve-2026-10-27"; test -z "$(git status --porcelain=v1 --untracked-files=all)"; git merge-base --is-ancestor origin/develop HEAD; git merge-base --is-ancestor 9073890 HEAD; test "$(git show -s --format=%s 9073890)" = "chore(ventas): lee el cupo del dia una sola vez en la transaccion"; test "$(git show -s --format=%s HEAD)" = "feat(historial): exporta toda la bitácora filtrada"; test -z "$(git diff --name-only origin/develop...HEAD | grep -E '\''(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)'\'') || true"'
```

Salida esperada:

```text
exit=0
```

Criterios de aceptación:

- El árbol no tiene cambios no commiteados.
- `9073890` es ancestro de `HEAD`.
- `origin/develop` es ancestro de `HEAD`.
- El asunto de `9073890` coincide exactamente.
- No se hace amend.
- El diff contra `origin/develop` no contiene informes, bloqueos ni `.superpowers/`.

## Tarea 2: Ejecutar verificaciones unitarias y de artefactos disponibles

Archivos exactos a crear/modificar:

- Ninguno.

Qué cambiar:

- No modificar `app/tests/unit/verificarBundle.test.js` aunque falle por `EPERM`.
- Ejecutar las unidades excluyendo únicamente ese archivo, porque sus dos casos usan `spawnSync(node)` en `app/tests/unit/verificarBundle.test.js:181-209`.
- Ejecutar la prueba de higiene de artefactos existente.
- Verificar el bundle existente sin imprimir valores de variables.

Tests completos:

```bash
set -euo pipefail

cd app
npx vitest run tests/unit --exclude tests/unit/verificarBundle.test.js
npx vitest run tests/unit/artefactosLocales.test.js

test -f dist/index.html
test -f dist/inscripcion/index.html
node scripts/verificarBundle.mjs dist
```

Comandos exactos de verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 2 \
  'cd app && npx vitest run tests/unit --exclude tests/unit/verificarBundle.test.js'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 3 \
  'cd app && npx vitest run tests/unit/artefactosLocales.test.js'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 4 \
  'cd app && test -f dist/index.html && test -f dist/inscripcion/index.html && node scripts/verificarBundle.mjs dist'
```

Salida esperada:

```text
Test Files ... passed
Tests ... passed
exit=0
```

Para el verificador del bundle, la salida verde debe contener únicamente líneas `OK ...`, incluida:

```text
OK ruta /api/v1/inscripciones/
OK PUBLIC_API_FERIAS_URL
OK PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY
OK PUBLIC_FIREBASE_PROJECT_ID
```

Si el bundle o las variables necesarias no están disponibles, registrar la salida y el código real como pendiente; no inventar variables ni leer secretos.

Criterios de aceptación:

- Las unidades disponibles terminan con código 0.
- `artefactosLocales.test.js` pasa.
- Existen `dist/index.html` y `dist/inscripcion/index.html`.
- El verificador no imprime valores de variables.
- `verificarBundle.test.js` no se modifica ni se declara verde si `spawnSync` devuelve `EPERM`.

## Tarea 3: Intentar las verificaciones bloqueadas y documentar el sandbox

Archivos exactos a crear/modificar:

- Crear únicamente `.superpowers/minimax/cierre-venta-2026-11-04/reporte.md`.
- No modificar archivos versionados.

Qué cambiar:

Crear el reporte con este contrato mínimo:

```markdown
# cierre-venta-2026-11-04

Rama: bugfix/minimax-cve-2026-10-27

## Verificaciones

| N | Comando | Exit | Estado |
|---|---|---:|---|
| 1 | ... | ... | ... |
| 2 | ... | ... | ... |

## Pendientes por sandbox

Registrar aquí únicamente los comandos que no pudieron ejecutarse y su salida literal segura.
No copiar valores de secretos, variables, certificados ni contenido de archivos sensibles.
```

Ejecutar el comando documentado por el repositorio para reglas:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 5 \
  'cd app && npm run test:reglas'
```

Ejecutar aparte el archivo que contiene los dos `spawnSync(node)`:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 6 \
  'cd app && npx vitest run tests/unit/verificarBundle.test.js'
```

Salida esperada en este sandbox:

- Para reglas: fallo no verde por `EAI_AGAIN` al descargar `firebase-tools@15.34.0`, o por `EPERM` al abrir el puerto del emulador.
- Para `verificarBundle.test.js`: fallo no verde por `EPERM` al ejecutar `spawnSync(node)`.
- El código de salida debe ser el código real observado.
- Copiar en `reporte.md` las líneas literales seguras de `EAI_AGAIN` o `EPERM`; no sustituirlas por “pendiente” sin evidencia.
- No modificar tests para evitar el fallo.
- No cambiar `app/firebase.test.json`, el puerto 8380 ni la configuración de CI para maquillar el resultado.

Criterios de aceptación:

- Las pruebas bloqueadas quedan marcadas como `PENDIENTE_SANDBOX`, nunca como verdes.
- El reporte contiene comando exacto, salida segura y código real.
- No se leen ni imprimen secretos.
- `reporte.md` queda ignorado por `.gitignore:38-42`.

## Tarea 4: Ejecutar los escáneres y cerrar la higiene final

Archivos exactos a crear/modificar:

- Actualizar únicamente `.superpowers/minimax/cierre-venta-2026-11-04/reporte.md`.
- No modificar archivos versionados.

Qué cambiar:

Ejecutar los escáneres reales del entorno:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 7 \
  'red-team-fuzzer .'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 8 \
  'universal-pattern-detector --with-semgrep .'
```

No copiar al reporte hallazgos que contengan valores sensibles; registrar solo conteos, severidad y código de salida.

Test completo final:

```bash
set -euo pipefail

git diff --check
test -z "$(git diff --name-only origin/develop...HEAD | \
  grep -E '(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)' || true)"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
```

Comando exacto de verificación final:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  cierre-venta-2026-11-04 final \
  'set -euo pipefail; git diff --check; test -z "$(git diff --name-only origin/develop...HEAD | grep -E '\''(^|/)(reporte\.md|bloqueo\.md|\.superpowers/)'\'')"; test -z "$(git status --porcelain=v1 --untracked-files=all)"'
```

Salida esperada:

```text
red-team-fuzzer: exit 0
universal-pattern-detector: exit 0
git diff --check: exit 0
git status: limpio
```

Criterios de aceptación:

- Ambos escáneres terminan con código 0; si alguno falla, queda pendiente y no se declara aprobado.
- No hay informes, bloqueos ni `.superpowers/` en el diff contra `origin/develop`.
- El árbol versionado queda limpio.
- El reporte final diferencia claramente verificaciones verdes y pendientes del sandbox.
- No se hace push, PR, merge, deploy ni modificación de Coolify/Firebase.

## Fuera de alcance

- Rehacer o modificar la Tarea 1.
- Cambiar `app/firestore.rules`, `app/src/hooks/useFirestore.js` o las pruebas existentes.
- Modificar `app/tests/unit/verificarBundle.test.js` para evitar `EPERM`.
- Cambiar puertos, configuración de Firebase, CI o dependencias para forzar resultados verdes.
- Cambiar el formulario o recuperar la venta multi-puesto atómica.
- Cambiar reglas de Firestore, backend, Cloud Functions o API.
- Leer o imprimir `.env`, tokens, contraseñas, API keys, certificados, llaves, `auth.json` o archivos SOPS.
- Tocar otros worktrees.
- Hacer commit, amend, push, abrir PR, merge o publicar.

PLAN_LISTO
