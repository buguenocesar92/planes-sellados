# deps-laravel-13-46 — hefesto-cotizador: laravel/framework 13.46 y guzzle 8.6.4+ por composer audit

## Datos de cliente: no

## Diagnóstico

Medido el 2026-12-10 sobre `origin/develop` = `a311244` (BASE fija de todo el plan), rama `bugfix/deps-laravel-13-46`.

- El job «Pint + Pest» de la PR #31 (run 48607768546, job 149371367534) falla en el paso
  `.github/workflows/ci.yml:151-152` (`composer audit --no-dev --format=plain`) con
  «Found 7 security vulnerability advisories affecting 2 packages». No es un fallo de la PR #31:
  los avisos se publicaron el 7 y 9-dic y el último CI verde de develop es del 6-dic, así que toda
  PR nueva del repo queda roja hasta que develop suba estas versiones.
- Avisos (del log del job):
  - `laravel/framework` (medium ×6): GHSA-4829-mfp9-g3rr, GHSA-mgcq-m6gm-6rf9, GHSA-584h-q53v-xhgf,
    GHSA-95r9-r7qm-3h5q, GHSA-ghf7-h74p-xxrm, GHSA-fm9p-5jp3-v552. Afectadas: `>=13.0.0,<13.46.0`.
  - `guzzlehttp/guzzle` (low): GHSA-q8xj-qg45-4pvq. Afectadas: `>=8.0.0,<8.6.4`.
- Estado actual: `composer.json:22` → `"laravel/framework": "^13.45"`; `composer.lock` tiene
  `laravel/framework v13.45.0` y `guzzlehttp/guzzle 8.6.2` (guzzle es transitiva).
- Versiones publicadas hoy en Packagist: laravel/framework `v13.46.0`; guzzle `8.6.4`, `8.6.5`, `8.7.0`.
- Precedente idéntico: PR #26 (`9855286`) tocó solo `composer.json` y `composer.lock`.
- `composer.json:98-114`: tres repos `vcs` privados `Hefesto-spa/hefesto-laravel-*` con `no-api: true`.
- `tools/security/check-composer-audit.sh` (sale 0 sin avisos, 1 con avisos, 2 JSON ilegible; usa
  `composer audit --locked` e ignora a propósito los abandonados, `:3-4`).
- `CHANGELOG.md:26`: ya existe `### Seguridad` bajo `## Sin publicar`; la viñeta de la subida anterior de
  dependencias está en `CHANGELOG.md:37` («- Seguridad: Filament 5.12.2, …»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una subida de versión de dependencias en el lock, no hay código ni diseño que cambiar.

## Reglas para el constructor

- Paso cero, antes de cualquier otra cosa: `git cat-file -e a311244^{commit}` debe salir 0 (si no, `git fetch origin` y reintentar; si sigue, `bloqueo.md`).
- Toda comparación usa la BASE fija `a311244`, nunca `origin/develop` (puede moverse durante la construcción).
- TDD: primero los rojos exactos indicados, después el cambio, después las verificaciones en verde.
  Todas con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 <N|final> [--rojo] '<cmd>'` desde la raíz del worktree.
- Un commit por tarea con el comando completo indicado (`git commit -m "…" --only -- <rutas>`). Sin atribución a IA.
- Prohibido: `--no-verify`, variables `*_OMITIR`, `SKIP_PREPUSH`, Docker, subir `CARGA_MAX`, `git reset --hard`, force-push,
  editar `verificacion.txt` a mano, tocar archivos fuera de `composer.json`, `composer.lock` y `CHANGELOG.md`. Nada de push ni PR.
- Si `composer update` falla al clonar o autenticar `Hefesto-spa/hefesto-laravel-*`, **parar** y escribir `bloqueo.md` con el
  error literal. Prohibido editar `repositories` o `config` de `composer.json`, y prohibido poner un token en la línea de
  comandos, en el entorno del comando o en archivos versionados. Composer siempre con `--no-interaction`.
- Si `check-composer-audit.sh` sigue en 1 solo por paquetes que no son `laravel/framework` ni `guzzlehttp/guzzle`, no tocarlos:
  `bloqueo.md` con el informe.
- Si `composer audit --locked --no-dev --format=plain` sale distinto de 0 y su salida no menciona avisos (solo `abandoned`),
  no tocar paquetes: `bloqueo.md` con la salida literal.
- Si T1.g falla (algún paquete cambió de versión mayor), **parar** con `bloqueo.md`.
- Si un test es contradictorio, parar y reportarlo en `bloqueo.md`.
- Si un rojo no da exactamente el código esperado (p. ej. `check-composer-audit.sh` sale 2 por red o JSON ilegible), se reintenta
  **una sola vez**, registrado igual con `verificar.sh`. Si persiste, `bloqueo.md` con la salida y no se toca ningún archivo.
- Si T1.b sale ≠ 0 **después** del `update` y el mensaje no es `The lock file is not up to date with the latest changes in composer.json`,
  `bloqueo.md` con la salida literal. Prohibido editar `composer.json` (salvo la línea 22) para pasarlo.
- Si `red-team-fuzzer` o `universal-pattern-detector` salen ≠ 0: `bloqueo.md` con la salida literal. El constructor no edita nada
  para silenciar un escáner. (Ambos analizan el diff contra la BASE; medidos sobre la BASE: 0 archivos, 0 hallazgos, salida 0.)
- Los archivos de `.superpowers/minimax/deps-laravel-13-46/checks/` no se editan.

## Comprobaciones versionadas en el slug

Para que ningún comando se rompa por comillas, las comprobaciones viven como archivos en `.superpowers/minimax/deps-laravel-13-46/checks/`
(escritos por el arquitecto antes de sellar; el constructor **no los edita**): `lib.php` (BASE `a311244`, lectura de locks),
`t1c-versiones.php`, `t1d-hefesto-intactos.php`, `t1d-control.sh`, `t1g-sin-saltos.php`, `t2a-changelog.sh`.
Medido por el arquitecto sobre la BASE sin cambios: T1.b sale **2** («The lock file is not up to date with the latest changes in composer.json»:
el `content-hash` de la BASE ya no coincide; el `composer update` del paso 4 lo recalcula, así que T1.b se espera en 0 después), T1.c sale 1, T1.d sale 0, T1.d-control sale 0 (T1.d da 1 sobre la copia
alterada), T1.g sale 0, T2.a sale 1. Todos los comandos de abajo se copian tal cual (no hay marcadores `<…>`).

## Tarea 1 — subir laravel/framework a ^13.46 y guzzle a >=8.6.4 en el lock

**Pasos**
1. Registrar el entorno y comprobar que `--minimal-changes` existe (sale ≠ 0 si no): `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'php -v && composer --version && composer update --help | grep -q -- "--minimal-changes"'`. Si sale ≠ 0, `bloqueo.md`. (Medido por el arquitecto: Composer 2.8.9, PHP 8.4.28, la opción existe.)
2. Rojos exactos, antes de tocar nada (se registran **sin** `--rojo` porque comprueban el código exacto 1):
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'bash tools/security/check-composer-audit.sh; test $? -eq 1'` (T1.a en rojo por avisos, no por red ni JSON ilegible).
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php; test $? -eq 1'` (T1.c en rojo).
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'bash .superpowers/minimax/deps-laravel-13-46/checks/t1d-control.sh'` (T1.d sabe fallar: sale 0 solo si T1.d dio exactamente 1 sobre la copia alterada).
3. `composer.json:22`: cambiar `"laravel/framework": "^13.45"` por `"laravel/framework": "^13.46"`. Nada más en ese archivo.
4. Actualizar solo el lock. Árbol de decisión **en este orden estricto**; como máximo 3 ejecuciones de `composer update`, y **cada una** se registra con `verificar.sh` (aunque falle, su salida queda como evidencia):
   - Ejecución 1 (siempre):
     `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'composer update laravel/framework guzzlehttp/guzzle --with-all-dependencies --minimal-changes --no-install --no-scripts --no-interaction'`
     y luego, si salió 0: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php'`.
   - (a) Si la ejecución falló al clonar o autenticar `Hefesto-spa/hefesto-laravel-*`, o por conflicto de restricciones con un `hefesto/*`
     (p. ej. limita `laravel/framework` por debajo de 13.46) → `bloqueo.md` con la salida literal y **parar**. Sin reintentos.
     Prohibido subir `hefesto/*` en esta tarea.
   - (b) Si falló por requisitos de plataforma (mensaje `requires ext-…` / `Your requirements could not be resolved` citando una extensión) →
     un único reintento añadiendo solo `--ignore-platform-req='ext-*'` y **conservando** `--minimal-changes`:
     `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'composer update laravel/framework guzzlehttp/guzzle --with-all-dependencies --minimal-changes --no-install --no-scripts --no-interaction --ignore-platform-req="ext-*"'`.
     Anotarlo en el cuerpo del commit. Prohibidos `--ignore-platform-reqs` y `--ignore-platform-req=php`. Si vuelve a fallar → `bloqueo.md`.
   - (c) Solo si la última ejecución salió 0 **y** T1.c salió 1 → un único reintento **sin** `--minimal-changes` (con el mismo
     `--ignore-platform-req="ext-*"` si se usó en (b)), registrado igual con `verificar.sh … 1 '<comando>'`, y anotarlo en el commit.
     Si T1.c sigue en 1 → `bloqueo.md`.
   - (d) Cualquier otro caso (otro error, o fallo en (c)) → `bloqueo.md` con la salida literal.
   - Medición del arquitecto (2026-12-10, `--dry-run` sobre la BASE): la ejecución 1 da «0 installs, 3 updates, 0 removals»
     (`guzzlehttp/guzzle 8.6.2 => 8.7.0`, `guzzlehttp/psr7 3.6.0 => 3.6.1`, `laravel/framework v13.45.0 => v13.46.0`), así que
     se espera que T1.c y T1.g queden en verde a la primera.
     **guzzle 8.7.0 se acepta a propósito** (menor dentro de `^8`, transitiva, ≥ 8.6.4): anotarlo en el cuerpo del commit
     («guzzle queda en 8.7.0, aceptado por el plan»). Si el lock trae otra versión ≥ 8.6.4 y < 9, también vale; anotarla igual.
5. Verificaciones en verde, commit y, después del commit, T1.e.

**Tests de aceptación**
- T1.a (rojo hoy: exactamente 1; verde después: 0): `bash tools/security/check-composer-audit.sh`.
- T1.b (verde): `composer validate --no-check-publish --no-check-all --no-interaction` sale 0.
- T1.c (rojo hoy: 1; verde después: 0): `php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php` (laravel ≥ 13.46.0 y guzzle ≥ 8.6.4).
- T1.d (regresión, verde): `php .superpowers/minimax/deps-laravel-13-46/checks/t1d-hefesto-intactos.php` sale 0 (los `hefesto/*` idénticos a la BASE en versión, source y dist).
- T1.d-control (debe salir 0): `bash .superpowers/minimax/deps-laravel-13-46/checks/t1d-control.sh`.
- T1.e (después del commit): `test "$(git diff --name-only a311244..HEAD | sort | tr "\n" " ")" = "composer.json composer.lock "` sale 0.
- T1.f (verde; equivalente al CI, no el comando literal: `.github/workflows/ci.yml:152` corre `composer audit --no-dev` sobre lo instalado desde el mismo lock): `composer audit --locked --no-dev --format=plain --no-interaction` sale 0.
- T1.g (regresión, verde): `php .superpowers/minimax/deps-laravel-13-46/checks/t1g-sin-saltos.php` sale 0 (mismo conjunto de paquetes que la BASE; ningún salto de versión
  mayor, ni de `mayor.menor` en paquetes `0.x`). Si falla, `bloqueo.md` con su stderr: el constructor no decide si el cambio es legítimo. Fallar en cerrado es intencional: un `bloqueo.md` por «entran: …» o «salen: …» es un resultado esperado y
  lo resuelve el arquitecto. Según la medición en seco del paso 4 no entra ni sale ningún paquete.

**Verificación** (después del cambio, en este orden)
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'bash tools/security/check-composer-audit.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'composer validate --no-check-publish --no-check-all --no-interaction'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1d-hefesto-intactos.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'bash .superpowers/minimax/deps-laravel-13-46/checks/t1d-control.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'composer audit --locked --no-dev --format=plain --no-interaction'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1g-sin-saltos.php'
# commit
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 1 'test "$(git diff --name-only a311244..HEAD | sort | tr "\n" " ")" = "composer.json composer.lock "'
```

**Commit (comando completo):**
`git commit -m "deps: laravel/framework ^13.46 y guzzle 8.6.4+ por los avisos de seguridad del 7 y 9-dic (composer audit)" --only -- composer.json composer.lock`

## Tarea 2 — CHANGELOG

**Pasos**
1. Rojo exacto antes de editar: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 2 'bash .superpowers/minimax/deps-laravel-13-46/checks/t2a-changelog.sh; test $? -eq 1'`.
2. `CHANGELOG.md`: dentro del `### Seguridad` que ya existe bajo `## Sin publicar` (`CHANGELOG.md:26`; **no** crear otra
   subsección), agregar una viñeta con el formato de `CHANGELOG.md:37-38` (puede ocupar varias líneas físicas) que mencione
   `laravel/framework` 13.46, `guzzlehttp/guzzle` con la versión exacta que quedó en el lock, y los 7 GHSA del diagnóstico.

**Tests de aceptación**
- T2.a (rojo hoy: 1; verde después: 0): `bash .superpowers/minimax/deps-laravel-13-46/checks/t2a-changelog.sh` (une la subsección `### Seguridad` de `## Sin publicar` y exige
  `13.46`, `laravel/framework`, `guzzlehttp/guzzle`, la versión de guzzle leída del lock y los **7** GHSA: GHSA-4829-mfp9-g3rr,
  GHSA-mgcq-m6gm-6rf9, GHSA-584h-q53v-xhgf, GHSA-95r9-r7qm-3h5q, GHSA-ghf7-h74p-xxrm, GHSA-fm9p-5jp3-v552 y GHSA-q8xj-qg45-4pvq). Medido sobre la BASE: sale 1.
- T2.b (regresión): `test "$(grep -c '^### Seguridad' CHANGELOG.md)" = "$(git show a311244:CHANGELOG.md | grep -c '^### Seguridad')"` sale 0.

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 2 'bash .superpowers/minimax/deps-laravel-13-46/checks/t2a-changelog.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 2 'test "$(grep -c "^### Seguridad" CHANGELOG.md)" = "$(git show a311244:CHANGELOG.md | grep -c "^### Seguridad")"'
```

**Commit (comando completo):**
`git commit -m "docs: changelog de la subida de laravel 13.46 y guzzle por avisos de seguridad" --only -- CHANGELOG.md`

## Tarea final

Desde la raíz del worktree:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'test -z "$(git status --short --untracked-files=no)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'bash tools/security/check-composer-audit.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'composer audit --locked --no-dev --format=plain --no-interaction'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'test "$(git diff --name-only a311244..HEAD | sort | tr "\n" " ")" = "CHANGELOG.md composer.json composer.lock "'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'universal-pattern-detector --with-semgrep .'
```
Lo agrega el coordinador después del push: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-cotizador'`
(Pint, PHPStan nivel 8, Pest, Playwright y composer audit corren en GitHub; en local no hay `vendor/` ni `.env`).

## Fuera de alcance

- Cualquier cambio de código de la aplicación o de workflows.
- Subir otros paquetes que no sean los arrastrados (sin salto mayor) por `--with-all-dependencies` para estos dos.
- La PR #31 (isla-ghcr): se pone al día con develop después del merge de esta PR, a cargo del coordinador.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (sellar-deps.log, -2, -3, -4, -5). La 5.ª dejó cinco objeciones; todas quedaron aplicadas o son
menores, ninguna bloquea la construcción, ninguna es de seguridad y ningún test queda imposible ni trivial:

1. Escáneres sobre el repo entero sin regla para hallazgos previos: **falso positivo en parte** — ambos analizan el diff contra la
   BASE (medido: «Alcance: diff contra a3112445c94b · 0 archivos», salida 0). Igual se añadió la regla «≠ 0 → `bloqueo.md`».
2. T1.b sin medir: medido (sale 2 por `content-hash` desactualizado en la BASE, se corrige con el `update`); regla de bloqueo añadida.
3. Rojos que salen 2 por red: añadido un único reintento registrado y luego `bloqueo.md`.
4. guzzle 8.7.0 (menor): aceptado explícitamente en el paso 4 y en el commit; es transitiva, dentro de `^8` y ≥ 8.6.4.
5. «Espejo del CI»: redacción corregida a «equivalente»; el comando no cambia.

PLAN_LISTO
