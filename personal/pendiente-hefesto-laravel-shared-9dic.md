# Pendiente hefesto-laravel-shared — 2026-12-09

## Qué estaba a medias
Dos cosas, ambas a medias:
1. **Gate de secretos a medias con la plantilla anterior**: `.githooks/pre-push` en el working tree era
   `b71bee36…` (versión vieja del rango de rama nueva) y `.githooks/strix-guard.sha256` sin versionar.
   Riesgo del rango viejo: `--not --remotes=<destino>` con el nombre del remoto sin validar; el destino lo elegía
   quien empujaba y el escaner lo pasaba a gitleaks tal cual, de modo que un destino con `--max-count=0` dejaba
   escanear 0 commits y el push pasaba **sin escanear**.
2. **`.worktrees/` sin ignorar**: el repo tenía worktrees reales registrados *dentro* del checkout
   (`.worktrees/changelog-020`), y el `.git/info/exclude` de este repo no los excluía (los otros siete sí lo
   hacen), así que el árbol aparecía sucio.

## Qué completé
1. Propagador oficial aplicado (`propagar-hooks-rango.sh --aplicar --repo <repo>`); antes de aplicar, el informe
   del propagador marcaba este repo como `RANGO-VIEJO`.
2. Versionados los tres ficheros del contrato: `.githooks/pre-push` (plantilla vigente `79f51c5d…`),
   `.githooks/pre-push.xeon-strix-original` (hook previo del repo) y `.githooks/strix-guard.sha256`
   (pin `da34f9b8…`).
3. `.worktrees` añadido a `.git/info/exclude` (**local, no versionado**), igual que en acceso, arcop-panel,
   candados, mfa, ui y el auditor: el árbol queda limpio sin versionar un artefacto de la máquina.

## Verificación
- Propagador tras el commit: `ok` — rango `nuevo`, pin `da34f9b8…`, en directorio efectivo y versionado.
- Suite: `composer test` → **617 passed, 14 skipped (1495 assertions)** — los skips son las pruebas contra
  MariaDB y PostgreSQL reales (hay scripts `test:mariadb` y `test:pgsql` para ejecutarlas con base de datos
  externa); PHPStan nivel 8 (`./vendor/bin/phpstan analyse --memory-limit=1G`; este repo no define script `stan`)
  → **[OK] No errors**; Pint → **passed**.

## Commit
`81900e3` — `fix(hooks): el pre-push del gate pasa a la V2 fail-closed y pinea el escaner vigente`
Rama: `plan/hefesto-laravel-shared` (la que ya tenía). Commit local, sin push.

## Fuera de alcance
- Sin push, PR, merge ni despliegue.
- Marcador de sesión ajeno (`cesar@xeon-x99`, rama `feature/cifrado-mayor-falla-cerrado`, pid 2951657): proceso
  **muerto** desde el 2026-12-04 (el propio marcador dice "dev-8c muerto"). Verificado antes de tocar nada.
