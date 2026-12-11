# Informe filament-5122 — Filament 5.12.1 → 5.12.3 y piso `^5.12.2`

Worktree `/home/cesar/ai-worktrees/ferias-api-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
BASE `59f2ef131dfd742090c6318cf239f881414dbdd1`. Todo local: sin push, sin PR, sin CI (los publica el arquitecto).

## Commits (3, uno por tarea)

| Commit | Mensaje | Archivos |
|---|---|---|
| `b4e628a` | `fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 tras los avisos de seguridad del 28-nov; el test del piso lo exige (shield, permission y muni-ui quedan fijos)` | `composer.json`, `composer.lock`, `tests/Feature/PisoDeFilamentTest.php` |
| `86ead38` | `chore(deps): republica los assets de Filament 5.12.3 en public/` | `public/js/filament/forms/components/select.js`, `public/js/filament/tables/components/columns/select.js` |
| `910f187` | `docs: README y CHANGELOG con Filament 5.12.3 y su piso ^5.12.2` | `README.md`, `CHANGELOG.md` |

## Líneas `Tests:` de BASE y final

| Corrida | Resumen |
|---|---|
| BASE (`suite-base.log`, Filament 5.12.1, antes de tocar nada) | `Tests: 4190 warnings, 1 skipped, 623 passed (24759 assertions)` |
| Final (`suite-final.log`, Filament 5.12.3) | `Tests: 4190 warnings, 1 skipped, 623 passed (24759 assertions)` |

Idénticas. `comparar-completa.sh`: `sin fallos nuevos frente a BASE (0 previos)` y `passed: BASE=623 FINAL=623`.
Las 4190 warnings son las mismas antes y después (phpdotenv avisa de que falta `.env` en cada arranque de Laravel; el
worktree no tiene archivo de entorno y el plan prohíbe crearlo — ver `bloqueo.md`).

## `audit-cero.sh` (criterio de cierre)

```
avisos: 0
  filament/*: []
  symfony/* y league/csv: []
  otros: []
```

`composer audit --locked` sin un solo aviso, de ningún paquete. En BASE también era 0 (BASE ya estaba en 5.12.1).

## Assets commiteados

Solo los que cambian entre 5.12.1 y 5.12.3 (el delta de JS compilado de Filament es exactamente el `select.js` de forms
y el de tables):

- `public/js/filament/forms/components/select.js`
- `public/js/filament/tables/components/columns/select.js`

`filament:upgrade` sobre 5.12.3 no cambió ninguna otra ruta de `public/` (47 assets versionados), y el segundo
`filament:upgrade` sobre HEAD no cambia nada (idempotencia que exige `ci.yml:139`).

## Estado del lock y del piso

- `composer.json`: `"filament/filament": "^5.12.2"` (piso nuevo) y `filament/upgrade`: `"^5.10"` (sin tocar).
- `composer.lock`: los 11 `filament/*` en `v5.12.3`; `league/csv` 9.30.0 → 9.30.1 (único cambio fuera de `filament/*`,
  aceptado por el plan); `livewire/livewire` v4.4.10, `laravel/framework` v13.44.1, `bezhansalleh/filament-shield` 4.2.0,
  `spatie/laravel-permission` 7.4.2, `muni-graneros/laravel-muni-ui` v0.19.0 y `muni-graneros/laravel-muni-shared` v1.24.0
  sin mover. `series.py`: sin saltos mayores, sin bajas y symfony en su serie.
- `tests/Feature/PisoDeFilamentTest.php`: sha256 `be14dbacb9a6d30ee80ae3e580767d62ca9260eb10aab9faba23c01b9a27d9c2`,
  numstat `16  7` (idénticos a los que fija el plan).

## Verificaciones del Final (todas en verde, en `verificacion.txt`)

1. Suite completa + `comparar-completa.sh` → sin fallos nuevos frente a BASE, passed 623 = 623.
2. PHPStan nivel 8 → `[OK] No errors`.
3. `audit-cero.sh` → 0 avisos.
4. `series.py` + `solo-filament.py … v5.12.3 "league/csv"` → 12 cambios, ninguno fuera de alcance.
5. `alcance.sh` contra BASE → solo los 7 archivos permitidos, árbol limpio, `vendor/` sin enlaces duros.
6. `red-team-fuzzer --base <BASE>` → exit 0, 0 ALTO / 0 MEDIO.
7. `universal-pattern-detector --with-semgrep --base <BASE>` → exit 0, 0 ALTO (los MEDIO/BAJO que reporta son los bundles
   publicados de Filament, ruido de base).
8. sha del test commiteado → el esperado.
9. `pint --test` (repo completo) → `passed`.

## Desviaciones

Una sola, documentada en `bloqueo.md`: la verificación del **humo de snapshots** (Tarea 1) sale con exit 1 porque su último
predicado exige `[0-9]+ passed` en la línea `Tests:` del subconjunto, y en este entorno —sin `.env`, que el plan prohíbe
crear— los 24 tests de `MfaProtegeAccionesTest` y `UnaSolaPuertaDeAccesoTest` se reportan como `warnings` y el resumen sale
`Tests: 24 warnings (90 assertions)`, sin token `passed`. En BASE pasa igual (mismos 24 warnings, 0 passes), así que no es
una regresión del cambio: los dos archivos dan el mismo estado de test en BASE y en final, `comparar.sh` reporta 0 fallos
nuevos y la suite completa es idéntica. El riesgo que el humo quería cubrir (el `ValidatePanelOrigin` de 5.12.3) queda
descartado. El ajuste pendiente es de una línea en el literal del plan, no de código.

Ningún otro desvío: nada fuera de alcance se tocó, `CLAUDE.md` intacto, no se corrigió ningún test de la suite, no se
tocaron `symfony/*` más allá de lo que arrastró el propio update, y no se leyó ni se escribió ningún archivo de entorno.
