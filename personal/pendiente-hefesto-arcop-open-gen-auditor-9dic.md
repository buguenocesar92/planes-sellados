# Pendiente hefesto-arcop-open-gen-auditor — 2026-12-09

## Qué estaba a medias
La **copia versionada** del hook seguía siendo el hook propio del repo (sin el marcador del gate): el gate de
secretos sólo vivía en `.git/hooks/`, que no se versiona, así que un clone de este repo quedaba **sin gate** y,
sin pin del escaner versionado, el hook fallaba cerrado y bloqueaba todo push. El informe del propagador lo
marcaba como `SIN-MARCADOR`. Aparte, la rama traía **un commit sin push** (`47b7714`, "Sube el lock a las
versiones parcheadas de los avisos de seguridad": laravel/framework v13.45.0 y symfony 8.2.0).

## Qué completé
1. Propagador oficial aplicado (`propagar-hooks-rango.sh --aplicar --repo <repo>`), que dejó el repo en `ok`.
2. Versionados los tres ficheros del contrato: `.githooks/pre-push` (plantilla vigente `79f51c5d…`),
   `.githooks/pre-push.xeon-strix-original` (hook previo del repo, encadenado) y `.githooks/strix-guard.sha256`
   (pin `da34f9b8…`).

## Verificación
- Propagador tras el commit: `ok` — rango `nuevo`, pin `da34f9b8…`, en directorio efectivo y versionado.
- Suite: `composer test` → **100 passed, 1 skipped (498 assertions)** — el skip es el test de MariaDB/MySQL real;
  `composer stan` → **[OK] No errors** (PHPStan nivel 8); Pint → **passed**.
- **Test inestable preexistente (no lo introduce este commit):** en una de las corridas salió
  `Tests\RecepcionSinEnumeracionTest > it la lista de resultados enlaza al paso 2 por una referencia opaca`
  en rojo; no se reprodujo en 20+ corridas posteriores. Causa: la aserción
  `expect($html)->not->toContain('/privacidad/solicitudes/recibir/'.$vecino->getKey())` es una comparación **de
  subcadena**, y la referencia opaca es `bin2hex(random_bytes(16))` (`src/Recepcion/TitularesBuscados.php:56`):
  cuando el hex empieza por el número de clave del vecino (p. ej. clave `1` y hex que empieza por `1`), la
  subcadena `/privacidad/solicitudes/recibir/1` aparece **dentro** de la URL opaca y la aserción falla sola.
  Medido: **4 fallos en 30 corridas** del test aislado (~1/16). Descartado como efecto del cambio:
  `git diff 366b110^ 366b110 -- '*.php' 'src/' 'tests/'` sale **vacío** (el commit sólo toca shell de
  `.githooks/`) y ningún test del repo lee `.githooks/` ni invoca git.

## Commit
`366b110` — `feat(hooks): el pre-push versionado lleva la cadena Strix y su pin del escaner`
Rama: `feature/arcop-panel-identidad-y-entorno-verificable` (la que ya tenía). Commit local, sin push.

## Fuera de alcance
- Sin push, PR, merge ni despliegue. El commit `47b7714` (lock con CVEs parcheados) sigue **sin push**: queda a
  decisión de César publicarlo (la rama está 1 commit por delante de `origin/plan/hefesto-arcop-open-gen-auditor`).
- El test inestable de `RecepcionSinEnumeracionTest` **no se tocó**: es un defecto preexistente de la aserción y
  corregirlo es trabajo nuevo, fuera del encargo. Recomendación: usar una coincidencia de ruta completa
  (`assertDontSee` sobre la URL con delimitadores, o comparar contra la ruta exacta) en vez de `toContain`.
