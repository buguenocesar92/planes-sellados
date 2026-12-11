# deps-laravel-13-46-r2 — hefesto-cotizador: laravel/framework 13.46 y guzzle ≥ 8.6.4 (re-plan de deps-laravel-13-46)

## Datos de cliente: no

## Diagnóstico

BASE fija: `a311244` (= `origin/develop` al 2026-12-10 15:50), rama `bugfix/deps-laravel-13-46`.

- Todas las PR del repo salen rojas en `.github/workflows/ci.yml:151-152` (`composer audit --no-dev --format=plain`):
  `laravel/framework` v13.45.0 (avisos 6, afectadas `<13.46.0`) y `guzzlehttp/guzzle` 8.6.2 (aviso 1, `<8.6.4`).
  `nesbot/carbon` ya está en 3.15.2 en la BASE: no está afectado y no se toca.
- Por qué existe este re-plan: el plan sellado `deps-laravel-13-46` exigía `tools/security/check-composer-audit.sh` en 0 (T1.a).
  Su constructor quedó en `bloqueo.md`: tras el update ese script sigue en 1 **solo** por `laravel/mcp` v0.9.4
  (3 avisos: PKSA-dy2g-9q4m-kp74, PKSA-88pq-9bwm-q4nh, PKSA-5q4v-xk3h-245g). `laravel/mcp` está solo en `packages-dev`
  (lo arrastra `laravel/boost ^2.4`, `composer.json:37`, que en v2.7.0 exige `laravel/mcp ^0.7.1|^0.8.0|^0.9.0`).
  PKSA-dy2g afecta a `<1.2.1`: no hay 0.9.x que lo cierre. Medido por el arquitecto en una copia del lock:
  `composer update laravel/boost laravel/mcp -W --minimal-changes` da laravel/mcp 0.9.4 ⇒ **1.4.0** (salto 0.x→1.x),
  boost 2.7.0 ⇒ 2.11.1, roster 1.0.0 ⇒ 1.1.0 y **dos paquetes nuevos** (orchestra/sidekick, symfony/polyfill-php83).
  Eso viola la regla del encargo (sin saltos mayores ni paquetes nuevos), así que `laravel/mcp` queda **fuera de alcance**
  y T1.a se reemplaza por T1.a-r2: el script sigue en 1 **solo** por `laravel/mcp` de desarrollo. El paso del CI
  (`--no-dev`) no lo ve; `check-composer-audit.sh` no está cableado en el CI ni en `.githooks` (grep medido). La imagen de producción instala con `composer install --no-dev` (`Dockerfile:91`): `laravel/mcp` no llega a producción; riesgo aceptado solo en desarrollo hasta el slug de seguimiento `deps-laravel-mcp-1x`.
- Estado del working tree al sellar (lo dejó el constructor anterior, **sin commit**, evidencia en
  `.superpowers/minimax/deps-laravel-13-46/verificacion.txt`): `composer.json:22` = `"laravel/framework": "^13.46"` y
  `composer.lock` con exactamente 3 updates (laravel/framework v13.46.0, guzzlehttp/guzzle 8.7.0, guzzlehttp/psr7 3.6.1),
  0 installs, 0 removals. guzzle 8.7.0 se acepta (menor dentro de `^8`, transitiva, ≥ 8.6.4).
- Comprobaciones reutilizadas (no se editan): `.superpowers/minimax/deps-laravel-13-46/checks/` (`t1c-versiones.php` lee `LOCK` o `composer.lock`;
  `t1d-hefesto-intactos.php`, `t1d-control.sh`, `t1g-sin-saltos.php`, `t2a-changelog.sh`, todas contra la BASE `a311244`).
  Nueva: `.superpowers/minimax/deps-laravel-13-46-r2/checks/t1a-solo-mcp.sh`. Medido: sobre el working tree actual sale 0; sobre una copia con el lock de la BASE sale 1
  (avisos de laravel/framework y guzzle).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una subida de versión en el lock, sin código.

## Reglas para el constructor

- Paso cero: `git cat-file -e a311244^{commit}` sale 0 (si no, `git fetch origin`; si sigue, `bloqueo.md`).
- Composer siempre con `--no-interaction`. El `COMPOSER_AUTH` lo exporta el entorno del comando (indicación del coordinador);
  nunca en el texto que registra `verificar.sh`, en archivos ni impreso.
- Prohibido: `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH`, Docker, `git reset --hard`, `git checkout -- composer.*`, force-push,
  editar `verificacion.txt`, tocar archivos fuera de `composer.json`, `composer.lock` y `CHANGELOG.md`, editar las
  comprobaciones de `checks/`, subir `laravel/mcp` o `laravel/boost`. Nada de push ni PR.
- Si un comando no da el código esperado: `bloqueo.md` en este slug con la salida literal y parar.

## Tarea 1 — commit de laravel/framework ^13.46 y guzzle ≥ 8.6.4

**Pasos**
1. Rojos sobre la BASE (sin tocar el working tree; se registran sin `--rojo` porque comprueban el código exacto 1):
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'f=$(mktemp); git show a311244:composer.lock >"$f"; LOCK="$f" php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php; r=$?; rm -f "$f"; test $r -eq 1'`
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'd=$(mktemp -d); mkdir -p "$d/tools/security"; git show a311244:composer.lock >"$d/composer.lock"; git show a311244:composer.json >"$d/composer.json"; cp tools/security/check-composer-audit.sh "$d/tools/security/"; o="$(env -C "$d" bash "$PWD/.superpowers/minimax/deps-laravel-13-46-r2/checks/t1a-solo-mcp.sh" 2>&1)"; r=$?; rm -rf "$d"; printf "%s\n" "$o"; test $r -eq 1 && grep -q "^laravel/framework " <<<"$o" && grep -q "^guzzlehttp/guzzle " <<<"$o"'`
   - Si un rojo no sale 0 (p. ej. red o JSON ilegible), **un** reintento registrado igual; si persiste, `bloqueo.md` y no se toca nada.
2. Registrar la decisión: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'git diff --quiet a311244 -- composer.lock; echo rc=$?'`. Si `git diff --quiet a311244 -- composer.lock` sale 0 (el working tree NO trae el update): poner `composer.json:22` en
   `"laravel/framework": "^13.46"` y correr una vez
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'composer update laravel/framework guzzlehttp/guzzle --with-all-dependencies --minimal-changes --no-install --no-scripts --no-interaction'`.
   Si sale 1 (ya trae el update), no correr composer: el lock del working tree es el que se commitea.
3. Verificaciones en verde (orden de abajo), commit, y después del commit T1.e.

**Tests de aceptación**
- T1.a-r2: `bash .superpowers/minimax/deps-laravel-13-46-r2/checks/t1a-solo-mcp.sh` sale 0 (único rojo restante del script: laravel/mcp de desarrollo).
- T1.b: `composer validate --no-check-publish --no-check-all --no-interaction` sale 0.
- T1.c: `php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php` sale 0.
- T1.d: `php .superpowers/minimax/deps-laravel-13-46/checks/t1d-hefesto-intactos.php` sale 0; T1.d-control: `bash .superpowers/minimax/deps-laravel-13-46/checks/t1d-control.sh` sale 0.
- T1.e (tras el commit): `git diff --name-only a311244..HEAD` es exactamente `composer.json composer.lock`.
- T1.f (equivalente al paso del CI): `composer audit --locked --no-dev --format=plain --no-interaction` sale 0.
- T1.g: `php .superpowers/minimax/deps-laravel-13-46/checks/t1g-sin-saltos.php` sale 0.
- T1.h (antes del commit): `php .superpowers/minimax/deps-laravel-13-46-r2/checks/t1h-exacto.php` sale 0: `composer.json` cambia solo la línea 22 (`^13.45`→`^13.46`) y el lock cambia exactamente guzzle 8.6.2→8.7.0, psr7 3.6.0→3.6.1 y laravel/framework 13.45.0→13.46.0 (medido: 0 sobre el working tree; 1 sobre la BASE). Si sale 1, `bloqueo.md`.

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'bash .superpowers/minimax/deps-laravel-13-46-r2/checks/t1a-solo-mcp.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'composer validate --no-check-publish --no-check-all --no-interaction'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1c-versiones.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1d-hefesto-intactos.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'bash .superpowers/minimax/deps-laravel-13-46/checks/t1d-control.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'composer audit --locked --no-dev --format=plain --no-interaction'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'php .superpowers/minimax/deps-laravel-13-46/checks/t1g-sin-saltos.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'php .superpowers/minimax/deps-laravel-13-46-r2/checks/t1h-exacto.php'
# commit
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 1 'test "$(git diff --name-only a311244..HEAD | sort | tr "\n" " ")" = "composer.json composer.lock "'
```

**Commit (comando completo):**
`git commit -m "fix(deps): sube laravel 13.46 y guzzle 8.7 por los avisos de seguridad del 7 y 9-dic (composer audit del CI)" --only -- composer.json composer.lock`

## Tarea 2 — CHANGELOG

**Pasos**
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 2 'bash .superpowers/minimax/deps-laravel-13-46/checks/t2a-changelog.sh; test $? -eq 1'`.
2. `CHANGELOG.md`: dentro del `### Seguridad` que ya existe bajo `## Sin publicar` (no crear otra subsección), una viñeta con
   el formato de las existentes que mencione `laravel/framework` 13.46, `guzzlehttp/guzzle` 8.7.0 y los 7 GHSA:
   GHSA-4829-mfp9-g3rr, GHSA-mgcq-m6gm-6rf9, GHSA-584h-q53v-xhgf, GHSA-95r9-r7qm-3h5q, GHSA-ghf7-h74p-xxrm,
   GHSA-fm9p-5jp3-v552, GHSA-q8xj-qg45-4pvq. **Obligatorio** añadir en la misma viñeta que `laravel/mcp` (solo desarrollo, no llega a producción) queda pendiente con sus 3 avisos (PKSA-dy2g-9q4m-kp74, PKSA-88pq-9bwm-q4nh, PKSA-5q4v-xk3h-245g).

**Tests de aceptación**
- T2.a: `bash .superpowers/minimax/deps-laravel-13-46/checks/t2a-changelog.sh` sale 0.
- T2.c: la subsección `### Seguridad` de `## Sin publicar` menciona `laravel/mcp` (comando en la verificación).
- T2.b: el número de `### Seguridad` no cambia respecto de la BASE.

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 2 'bash .superpowers/minimax/deps-laravel-13-46/checks/t2a-changelog.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 2 'test "$(grep -c "^### Seguridad" CHANGELOG.md)" = "$(git show a311244:CHANGELOG.md | grep -c "^### Seguridad")"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 2 'awk "/^## Sin publicar/{s=1} s&&/^### Seguridad/{z=1;next} z&&/^##/{exit} z" CHANGELOG.md | grep -q "laravel/mcp"'
```

**Commit (comando completo):**
`git commit -m "docs: changelog de la subida de laravel 13.46 y guzzle por avisos de seguridad" --only -- CHANGELOG.md`

## Tarea final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'test -z "$(git status --short --untracked-files=no)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'composer audit --locked --no-dev --format=plain --no-interaction'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'bash .superpowers/minimax/deps-laravel-13-46-r2/checks/t1a-solo-mcp.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'test "$(git diff --name-only a311244..HEAD | sort | tr "\n" " ")" = "CHANGELOG.md composer.json composer.lock "'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'universal-pattern-detector --with-semgrep .'
```
Si un escáner sale ≠ 0: `bloqueo.md` con la salida literal; no se edita nada para silenciarlo.
Lo agrega el coordinador después del push: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-laravel-13-46-r2 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-cotizador'`
(Pint, PHPStan nivel 8, Pest, Playwright y composer audit corren en GitHub; en local no hay `vendor/` ni `.env`).

## Fuera de alcance

- `laravel/mcp`/`laravel/boost` (solo desarrollo): subirlos exige 0.9→1.4 y dos paquetes nuevos; va en el slug de seguimiento `deps-laravel-mcp-1x`. `t1a-solo-mcp.sh` es propia de este slug (exige rc=1) y no se reutiliza.
- Código de la aplicación, workflows, otros paquetes.
- PR #31 y #16: se ponen al día con develop tras el merge, a cargo del coordinador.

## Ronda 1 de crítica (Opus): las tres objeciones aplicadas (rojo que exige los paquetes y reintento, T1.h de cambio exacto y registro de la decisión, Dockerfile:91 + slug de seguimiento + mención obligatoria en CHANGELOG).

PLAN_LISTO
