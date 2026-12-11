# Pendiente hefesto-laravel-candados — 2026-12-09

## Qué estaba a medias
Este repo es el caso más raro de la lista: **ya tenía un pre-push V2 versionado**, pero en versión vieja —
la línea del rango con la forma anterior y, además, el `printf` del paso de refs roto (`'%s'` con un salto de
línea dentro, en vez de `'%s\n'`), de modo que el hook previo del repo recibía las refs mal formadas. Y el
**pin del escaner no estaba versionado**: un clone no encontraba el pin, el hook fallaba cerrado y todo push
quedaba bloqueado. Los dos hooks previos (el de la política de ramas de Xeon y el propio del repo) vivían
fuera de versión.

## Qué completé
1. Propagador oficial aplicado (`propagar-hooks-rango.sh --aplicar --repo <repo>`).
2. Versionados los cuatro ficheros del contrato: `.githooks/pre-push` (plantilla vigente `79f51c5d…`, con el
   `printf` corregido), `.githooks/pre-push.xeon-strix-original` (política de ramas de Xeon),
   `.githooks/pre-push.xeon-original` (hook propio del repo) y `.githooks/strix-guard.sha256` (pin `da34f9b8…`).
   Los tres últimos con `git add -f` (el instalador los excluye en `.git/info/exclude`).

## Verificación
- Propagador tras el commit: `ok` — rango `nuevo`, pin `da34f9b8…`, en directorio efectivo y versionado.
- Suite: `composer test` → **154 passed (535 assertions)**; `composer stan` → **[OK] No errors**; Pint
  (`./vendor/bin/pint --test`) → **passed**.

## Commit
`fdf918c` — `fix(hooks): el pre-push del gate pasa a la V2 fail-closed y pinea el escaner vigente`
Rama: `plan/hefesto-laravel-candados` (la que ya tenía). Commit local, sin push.

## Fuera de alcance
- Sin push, PR, merge ni despliegue.
- Marcador de sesión ajeno (`cesar@xeon-x99`, rama `feature/candados-h04-h08`, pid 3954115): proceso **muerto**
  desde el 2026-12-01, trabajo en otra rama. Verificado antes de tocar nada.
