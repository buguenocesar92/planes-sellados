# Pendiente hefesto-laravel-mfa — 2026-12-09

## Qué estaba a medias
La propagación del gate había quedado **a medias con la plantilla anterior**: `.githooks/pre-push` en el working
tree era `b71bee36…` (versión vieja del rango de rama nueva) y `.githooks/strix-guard.sha256` sin versionar.
El informe del plan (`scripts-strix-gate-v2-20261104.md`) avisa de esto: *"los PRs de hooks abiertos de la flota
llevan una versión anterior de la plantilla… así que hay que re-aplicarla en todos ellos"*.
Riesgo concreto del rango viejo: `--not --remotes=<destino>` con el nombre del remoto sin validar; el destino lo
elegía quien empujaba y el escaner lo pasaba a gitleaks tal cual, de modo que un destino con `--max-count=0`
dejaba escanear 0 commits y el push pasaba **sin escanear**.

## Qué completé
1. Propagador oficial aplicado (`propagar-hooks-rango.sh --aplicar --repo <repo>`); antes de aplicar, el informe
   del propagador marcaba este repo como `RANGO-VIEJO`.
2. Versionados los tres ficheros del contrato: `.githooks/pre-push` (plantilla vigente `79f51c5d…`),
   `.githooks/pre-push.xeon-strix-original` (hook previo del repo) y `.githooks/strix-guard.sha256`
   (pin `da34f9b8…`).

## Verificación
- Propagador tras el commit: `ok` — rango `nuevo`, pin `da34f9b8…`, en directorio efectivo y versionado.
- Suite: `composer test` → **272 passed (816 assertions)**; `composer stan` → **[OK] No errors** (PHPStan nivel 8);
  Pint (`./vendor/bin/pint --test`) → **passed**.

## Commit
`472de87` — `fix(hooks): el pre-push del gate pasa a la V2 fail-closed y pinea el escaner vigente`
Rama: `plan/hefesto-laravel-mfa` (la que ya tenía). Commit local, sin push.

## Fuera de alcance
- Sin push, PR, merge ni despliegue.
- Marcador de sesión ajeno (`cesar@xeon-x99`, rama `feature/mfa-0-3-0`, pid 1940606): proceso **muerto** desde el
  2026-12-02 (la tarea del marcador era el carril dev-8c). Verificado antes de tocar nada.
