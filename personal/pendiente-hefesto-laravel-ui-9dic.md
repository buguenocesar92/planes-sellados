# Pendiente hefesto-laravel-ui — 2026-12-09

## Qué estaba a medias
La propagación del gate había quedado **sin commitear**: `.githooks/pre-push` en el working tree era la
plantilla vigente (`79f51c5d…`) pero sin versionar, y `.githooks/strix-guard.sha256` tampoco. El plan del slug
`publicacion-git-hefesto-muni` y el informe `scripts-strix-gate-v2-20261104.md` dicen que *"la copia versionada
`.githooks/pre-push` pasa a ser obligatoria para certificar un repo"*, y sin pin versionado un clone no
encuentra el pin: el hook falla cerrado y todo push queda bloqueado.
Además `.worktrees/` aparecía sin ignorar (este repo tiene worktrees registrados dentro del checkout) y su
`.git/info/exclude` no los excluía, como sí hacen los otros repos.

## Qué completé
1. Propagador oficial aplicado (`propagar-hooks-rango.sh --aplicar --repo <repo>`), que dejó el repo en `ok`.
2. Versionados los tres ficheros del contrato: `.githooks/pre-push` (plantilla vigente `79f51c5d…`),
   `.githooks/pre-push.xeon-strix-original` (hook previo del repo) y `.githooks/strix-guard.sha256`
   (pin `da34f9b8…`).
3. `.worktrees` añadido a `.git/info/exclude` (local, no versionado): el árbol queda limpio.

## Verificación
- Propagador tras el commit: `ok` — rango `nuevo`, pin `da34f9b8…`, en directorio efectivo y versionado.
- Suite: `composer test` → **1403 passed, 28 skipped (7134 assertions)** — los skips son de navegador
  (Chromium/Firefox) y de MariaDB/PostgreSQL reales; `composer stan` → **[OK] No errors** (PHPStan nivel 8);
  Pint → **passed**.

## Commit
`1baae65` — `chore(hooks): versiona el gate de secretos y su pin del escaner`
Rama: `plan/hefesto-laravel-ui` (la que ya tenía). Commit local, sin push.

## Fuera de alcance
- Sin push, PR, merge ni despliegue.
- Marcador de sesión ajeno (`cesar@xeon-x99`, rama `bugfix/claude-bancos-disparo`, pid 443410): proceso **muerto**
  desde el 2026-12-04. Verificado antes de tocar nada.
