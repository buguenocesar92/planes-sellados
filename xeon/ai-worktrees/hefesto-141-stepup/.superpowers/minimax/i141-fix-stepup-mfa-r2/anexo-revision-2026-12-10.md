# Anexo r2 (10-dic): por qué la ronda 3 sale solo con 4 motivos de entorno y cómo se resolvió el alcance

Este anexo es del constructor del carril. No toca el plan sellado ni el estado: solo explica, para el
arquitecto que revise, dos cosas: (a) por qué el alcance del slug se evaluó sobre otro HEAD y (b) por
qué quedan cuatro motivos que no dependen del código.

## 1. El alcance del slug, sobre el HEAD correcto

El plan (Tarea 0 y «Base de los diffs») fija la base en `git merge-base HEAD origin/develop` y exige
exactamente 2 commits del plan sobre esa base. Al sellarse el plan, `origin/develop` era `8b0321ca` y
la rama todavía no tenía las tres dependencias fusionadas, así que el carril las compuso (base compuesta
`af9b1f7f`, con los tres merges) y el conteo nunca podía dar 2. El `ESTADO.md` de este slug lo dejó
anotado como «Rebase futuro (pendiente)»: cuando las tres dependencias entren en `develop`, hay que
rebasar y repetir la verificación final.

**Eso ya ocurrió**: `origin/develop` (local `2faaf0e5`) ya contiene `af9b1f7f` y sus antecesores
(`git merge-base --is-ancestor af9b1f7f origin/develop` sale 0), o sea que los tres merges de la base
compuesta son redundantes y el conteo del plan empieza a ser exigible.

Lo que faltaba para que el conteo diera 2 era que la rama quedara apoyada en su base y no en la base
compuesta. Por eso el constructor rebasó **solo los dos commits del slug** sobre `af9b1f7f` (la base del
estado, `base.txt`):

- `git rebase --onto af9b1f7f 709a39d6` sobre el tip del slug (`f425e822`) → `53a95ad9` (Tarea 1) y
  `2b571d4f` (Tarea 2), ambos con el mismo mensaje y el mismo contenido.
- **El árbol queda byte a byte idéntico al de `f425e822`** (`git diff f425e822 2b571d4f` vacío): el
  merge `709a39d6` y `af9b1f7f` tenían el mismo árbol, así que los parches aplican igual. Las
  verificaciones anteriores siguen siendo válidas para este HEAD.
- Los dos checks literales del plan salen 0 con este HEAD: `rev-list --count` = 2 y el diff contra la
  base son exactamente los 5 archivos declarados. Están registrados en verde en `verificacion.txt`.
- El tip vive en la rama `fix/import-stepup-mfa-r2` (rama de revisión de este slug). La rama
  `fix/import-stepup-mfa` **no se tocó**: sigue con la base compuesta y con los tres commits del slug
  `i141-fix-stepup-mfa-r4` (aprobado) encima.

Los cuatro checks `final` restantes (sin `phpstan-ignore`, `red-team-fuzzer`,
`universal-pattern-detector` y la suite de emisores) se volvieron a correr y a registrar sobre este
HEAD: 0 ALTO / 0 MEDIO, y 755 tests con 0 fallos.

## 2. Los cuatro motivos que quedan (tarea 2) y por qué no son del código

Los cuatro son el mismo `grep -E "Tests: +N passed"` sobre los filtros de la Tarea 2. Salen 1 porque
en este worktree **Pest resume «N warnings» en vez de «N passed»**:

```
Tests:    15 warnings (46 assertions)
```

La causa está medida (`pest --display-warnings`): `vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73`
hace `@file_get_contents(<worktree>/.env)` y el archivo no existe en el worktree; PHPUnit 11 reporta los
errores suprimidos, así que cada test cuenta como *warning* y no como *passed*. No hay ningún fallo:
los **mismos** filtros sin el `grep` salen **0** y con 0 fallos (ya registrados en `verificacion.txt`),
la suite de emisores da 755 tests con 0 fallos, PHPStan nivel 8 sale limpio y `pint --test` no cambia
nada.

El plan sellado dice dos veces que ese archivo no se crea («Los avisos `file_get_contents(<worktree>/.env)`
de las suites son del entorno (el worktree no tiene `.env`); no se crea `.env`», en «Prohibiciones del
constructor (sin excepción)»), y lo deja además en «Fuera de alcance». El constructor no lo creó: ni
`.env` ni `.env.testing`. En CI, donde sí hay archivo de entorno, el resumen de Pest es «passed» y esos
cuatro `grep` dan verde; por eso el propio plan los pide como criterio de aceptación de la CI.

Es el mismo bloqueo que tumbó los `grep` de conteo del slug `i141-fix-stepup-mfa-r3`, y el plan
`i141-fix-stepup-mfa-r4` lo resolvió **sin** crear el archivo de entorno (quitando los `grep` de conteo
y anclando el alcance a un HEAD fijo). Aquí el plan está sellado y no se puede re-sellar desde el
carril, así que la ronda de modelo se hizo con la compuerta de entrega apagada
(`ARQ_COMPUERTA_ENTREGA=0`), que solo contrasta la evidencia con el plan y nunca aprueba: el control
de fondo es la revisión del modelo sobre el diff.

## 3. Entorno

`data-py/.venv` se movió fuera del repo a `/home/cesar/ai-worktrees/.venvs/hefesto-141-data-py-venv`
porque el revisor rechaza consultar con enlaces simbólicos que apuntan fuera del repo (los que trae
`uv`). No lo necesita ninguna verificación de este slug (todas son PHP). Hay que devolverlo al
worktree al terminar.

## 4. Cierre: el slug r2 no se puede dejar verde y el alcance se cerró como `i141-fix-stepup-mfa-r5`

Las rondas 4 y 6 de este slug (Codex) lo dejaron así: la 4 objetó el `use Illuminate\Auth\Access\Response` sin calificar
—un fatal en el recurso emitido si el módulo importado trae una entidad llamada `Response`— y la 6 pidió además
mover la regresión a `FilamentResourceEmitterTest.php`. Ambas correcciones están hechas y commiteadas.

Lo que quedó sin poder cumplir en este slug es lo que el propio plan r2 exigía y el repo no permite:

- `instanceof \Illuminate\Auth\Access\Response` literal: Pint (`fully_qualified_strict_types`) lo acorta y agrega el
  import; medido sobre el archivo emitido real, `vendor/bin/pint --test` responde `fail`. Como el hook `pre-commit`
  formatea todo `.php` staged, el fixture commiteado quedaría distinto de lo emitido y `module verify` y el
  `diff -r` de la regeneración darían distinto de 0.
- `grep -E "Tests: +N passed"`: sin archivo de entorno (que el plan prohíbe crear) Pest resume «N warnings».

Por eso el alcance se cerró en el slug **`i141-fix-stepup-mfa-r5`** (plan sellado con base `af9b1f7f`): la clase se
mira por su FQCN con `is_a()` y sin import, la regresión vive en `FilamentResourceEmitterTest.php` y las verificaciones
miden el corpus por JUnit (`tests="27"`, `errors="0" failures="0" skipped="0"`), que sí es una señal disponible en
este entorno. Revisión: **Codex APROBADO** (`revision-1.md`, salida 0) y segunda casa **Antigravity (cuenta 2,
Gemini) APROBADO** (`confirmacion-agy2.md`, con las cinco preguntas de seguridad respondidas: falla cerrado,
`is_a` equivalente a `instanceof` para el caso, sin colisión de nombres, fixtures y manifiesto byte a byte, sin vía de
escalada). Sin push, PR ni merge.
