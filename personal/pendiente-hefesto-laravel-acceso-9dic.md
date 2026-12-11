# Pendiente hefesto-laravel-acceso — 2026-12-09

## Qué estaba a medias
El checkout principal tenía el gate de secretos **instalado pero sin commitear**: `.githooks/pre-push`
modificado (plantilla V2 fail-closed) y `.githooks/strix-guard.sha256` sin versionar. El encargo original es el
slug `publicacion-git-hefesto-muni` (`~/Dev/scripts/.superpowers/minimax/publicacion-git-hefesto-muni/`) y el
informe `~/Dev/reports/personal/scripts-strix-gate-v2-20261104.md`: *"la copia versionada `.githooks/pre-push`
pasa a ser obligatoria para certificar un repo"*, y el pendiente de César era *"re-propagar los hooks de la
flota con el propagador, repo por repo"*. Este repo está en la allowlist del propagador.

## Qué completé
1. Propagador oficial aplicado: `strix-guard/verificacion/propagar-hooks-rango.sh --aplicar --repo <repo>`
   (de `~/Dev/scripts/.worktrees/hooks-rango-20261031`, rama `feature/strix-hooks-rango-nuevo-20261031`).
2. Versionados los tres ficheros del contrato:
   - `.githooks/pre-push` → plantilla vigente `79f51c5d…` (la misma que versionan los repos municipales);
   - `.githooks/pre-push.xeon-strix-original` → el hook previo del repo, encadenado, para que su política
     (bloquear `main`, correr la suite) siga vigente en un clone;
   - `.githooks/strix-guard.sha256` → pin sha256 del escaner en disco `da34f9b8…`.
   Los dos últimos hubo que añadirlos con `git add -f`: el instalador mete `*.xeon-strix-original` en
   `.git/info/exclude` para que `git status` no se ensucie, pero la flota los versiona igual.

## Verificación
- Propagador (modo informe, tras el commit): `ok` — rango `nuevo` y pin `da34f9b8…` tanto en el directorio que
  git ejecuta como en el versionado.
- Suite: `composer test` → **144 passed (460 assertions)**; `composer stan` → **[OK] No errors** (PHPStan nivel 8);
  `composer lint` (Pint) → **passed**. Los 3 commits sólo tocan ficheros shell de `.githooks/`, ningún PHP.

## Commit
`f900b48` — `chore(hooks): versiona el gate de secretos y su pin del escaner`
Rama: `plan/hefesto-laravel-acceso` (la que ya tenía). Commit local, sin push.

## Fuera de alcance
- Sin push, PR, merge ni despliegue.
- Marcador de sesión ajeno presente (`cesar@xeon-x99`, rama `feature/acceso-sso-exige-mfa`, pid 2906273): el
  proceso está **muerto** desde el 2026-12-01 y su trabajo estaba en otro worktree
  (`~/ai-worktrees/hefesto-laravel-acceso-sso-mfa`), no en este checkout. Se verificó antes de tocar nada.
