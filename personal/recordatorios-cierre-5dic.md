# Cierre Hefesto — recordatorios (5-dic-2026)

Repo canónico: `Hefesto-spa/recordatorios` (privado en la organización `Hefesto-spa`).
Checkout principal: `~/Dev/personal/recordatorios`. La publicación se hizo desde el worktree
`~/ai-worktrees/recordatorios-fase0`, rama `feature/recordatorios-fase-0-verdad`.

## Estado inicial

- La rama `plan/recordatorios-fase-0-verdad` del checkout principal **no estaba publicada** y además
  **ya era ancestro de `origin/develop`** (`git log origin/develop..plan/…` vacío): no quedaba nada
  que publicar de ella. El checkout principal tenía además cambios sin commitear.
- **El trabajo real estaba en otro lado**: el worktree `~/ai-worktrees/recordatorios-fase0`, en la rama
  `feature/recordatorios-fase-0-verdad`, con dos commits sobre `origin/develop` (`e8d7f74`):
  - `0e9801b` `docs: el repositorio dice la verdad sobre dónde vive y qué falta`
  - `d6589fb` `chore: el entorno declara lo que el proyecto usa de verdad`
- `git stash list` vacío en ambos checkouts. `develop` era el origen y `main` estaba 9 commits atrás.

## Qué hice

1. **Identifiqué el trabajo real** (worktree, no el checkout principal) y confirmé que la rama ya tenía
   un nombre que el gate acepta (`feature/*`).
2. **Verificación local completa** antes de publicar, con la BD `sistema_test` aislada:
   - `pint --test` → `passed`
   - `phpstan analyse --memory-limit=1G` (nivel 8, sin baseline) → **No errors**
   - `composer audit --no-dev` → sin avisos
   - `pest` (Unit + Feature + Guardrails) → **816 passed, 2 skipped** (3933 aserciones)
   - `gitleaks git .` (historial completo) → sin hallazgos
   - `gitleaks dir .` marca 20 falsos positivos, **todos dentro de `vendor/`** (código de terceros:
     aws-sdk, phpstan.phar, symfony/mime). El job `secretos` de la CI no instala dependencias, así que
     en el runner esa ruta no existe: no es un bloqueante.
3. **Push por SSH** a `git@github.com:Hefesto-spa/recordatorios.git`. El primer push lo bloqueó el gate
   `strix-guard`: como la rama era nueva, el hook escanea toda la ascendencia y encontró secretos
   **preexistentes** en `.claude/skills/seguridad-web/**` y `tests/Feature/EscaladaDeRolesTest.php`.
   La causa era que faltaban las refs del remoto `hefesto` en el clon (el hook excluye
   `--not --remotes=hefesto`): con `git fetch hefesto` el rango quedó en los dos commits nuevos y el
   push pasó limpio. **No se desactivó el gate en ningún momento.**
4. **PR a `develop`**: #38 — https://github.com/Hefesto-spa/recordatorios/pull/38
5. **CI del PR #38 en verde** (4 jobs) y **merge a `develop`** con `--merge`.
6. **Release a `main`**: PR `develop` → `main` (#39), CI en verde, merge con
   `AUTORIZAR_MAIN=1 gh pr merge --merge`.

## PR y merges

- PR a `develop`: **#38** — https://github.com/Hefesto-spa/recordatorios/pull/38
- Merge a `develop`: `a823c0dbaca128c2a8fdc8ac28d8fadbc42ccb1e`
- PR de release a `main`: **#39** — https://github.com/Hefesto-spa/recordatorios/pull/39
- Merge a `main`: `2029ca688c37b8c010e89065c33429493b0245c6`

## CI

- PR #38 (run `pull_request`, `d6589fb`): `Pint + Pest` **pass** (1m33s) · `Playwright E2E` **pass**
  (5m09s) · `Secretos (gitleaks)` **pass** (11s) · `Trivy (vulnerabilidades)` **pass** (25s).
- PR #39 (run `pull_request`, `a823c0d`): `Pint + Pest` **pass** (2m01s) · `Playwright E2E` **pass**
  (5m38s) · `Secretos (gitleaks)` **pass** (10s) · `Trivy (vulnerabilidades)` **pass** (26s).
- Push a `main` (run `push` `47600688670`, `2029ca6`): **completed/success** — `Trivy` success ·
  `Secretos (gitleaks)` success · `Pint + Pest` success (1m53s) · `Playwright E2E` success.

## Producción

**No despliega.** El workflow `Despliegue` del repo está **desactivado a mano**
(`gh workflow list --all` → `Despliegue  disabled_manually`), que es exactamente lo que dice el
README: la tarea 0.8 (despliegue en Coolify) está detenida y la aplicación no está desplegada ni
publicada. Merge a `main` no publica nada por sí solo.

## El test de versión del paquete compartido

La advertencia era: «el test de versión del paquete compartido falla ahí porque el repo no exige
`muni-graneros/laravel-muni-shared` en su `composer.json`».

**No hay nada que arreglar: ese test ya no existe en este repo.**

- `tests/Feature/VersionDelPaqueteCompartidoTest.php` se agregó en `d5d3bda` (el proyecto nació con
  `--shared=muni`) y **se borró en `a123a47a`**, el commit «Quita los módulos municipales y los
  paquetes compartidos sin perder garantías» (2026-10-02). Ese commit está en **todas** las ramas
  (`git branch -a --contains a123a47a` las lista todas, `develop` y `main` incluidas) y el archivo no
  aparece en ningún árbol vivo.
- La razón está escrita en el propio commit: este MVP **nace sin ningún paquete compartido** (ni
  `muni-graneros/*`, ni `kraftdo/*`), y `composer.json` lo confirma: su `require` no trae ninguno.
- La suite completa pasa: **816 verdes, 2 omitidas**, sin un solo rojo. No hay defecto real que
  arreglar y **no se tocó ningún test para dejar la CI verde**: la CI ya estaba verde.
- Queda un rastro del generador (`tools/usar-paquete-compartido.php` y `docs/PAQUETE-COMPARTIDO.md`),
  que el propio repo ya tiene anotado en `docs/PENDIENTES-PARA-CESAR.md` (línea 46) para que su dueño
  lo borre, y que el commit `d6589fb` sacó del análisis de PHPStan. **No se borró**: es una decisión
  del dueño, no de este cierre.

## Qué quedó a medias

- **El checkout principal `~/Dev/personal/recordatorios` sigue con cambios sin commitear** (no se
  tocaron, por ser trabajo de otra sesión). Comprobado uno por uno contra el merge `a823c0d`: todo lo
  que hay ahí ya está publicado y **es una copia más vieja** —`composer.json` y `phpstan.neon`
  idénticos; `composer.lock` con `blade-icons` 1.10.1 frente a 1.11.0 del merge; `.gitignore` sin
  `/public/css/filament`; y el `README.md` **afirmando todavía que el repositorio es público en
  `github.com/buguenocesar92/recordatorios`**, que es justo la frase falsa que el PR #38 corrigió.
  Los ocho archivos sin seguimiento (`docs/PENDIENTES-PARA-CESAR.md`, `docs/TRATAMIENTO-DE-DATOS.md`,
  `pint.json` y cinco pruebas) ya están en el merge.
  Para dejar el checkout limpio: `cd ~/Dev/personal/recordatorios && git checkout -- .gitignore README.md
  composer.json composer.lock phpstan.neon && rm -f docs/PENDIENTES-PARA-CESAR.md
  docs/TRATAMIENTO-DE-DATOS.md pint.json tests/Feature/DocumentoDeTratamientoTest.php
  tests/Feature/ElReadmeDiceLaVerdadTest.php tests/Feature/EntornoDescritoTest.php
  tests/Guardrails/PublicoSinRestosDeBuildTest.php tests/Guardrails/SinRestosDelGeneradorTest.php`
  (`.githooks/strix-guard.sha256` y `.worktrees/` se dejan: el primero es el pin que coincide con el
  escaner real, el segundo contiene un worktree vivo).
- La rama `plan/recordatorios-fase-0-verdad` no se borró (no se borran ramas) y `feature/recordatorios-fase-0-verdad`
  queda en el remoto, ya fusionada.
- **La aplicación no se despliega** (workflow desactivado, tarea 0.8 pendiente). Sin URL pública.
- Sigue abierto el PR #34 (`feature/healthchecks-20261127` → `develop`), que no es de este carril.
