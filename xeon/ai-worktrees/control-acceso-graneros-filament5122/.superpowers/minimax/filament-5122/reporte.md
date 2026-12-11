# Informe filament-5122 — Filament 5.12.0 → 5.12.3 (avisos de seguridad del 28-nov)

Worktree `/home/cesar/ai-worktrees/control-acceso-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
BASE `1df6e934edbf6c3dff28a0adf61f4c5242732079`. Solo local: sin push, sin PR, sin CI.

## Commits

| Commit | Mensaje | Alcance |
|---|---|---|
| `7bd633a` | `fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 por los avisos de seguridad del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos)` | `composer.json`, `composer.lock`, `CLAUDE.md` |
| `8463ba4` | `chore(deps): republica los assets de Filament 5.12.3 en public/` | 8 assets de `public/(js\|css)/filament/` |

## Suite

| Corrida | Línea `Tests:` |
|---|---|
| BASE (`suite-base.log`) | `Tests: 7 failed, 869 warnings, 1 risky, 16 skipped, 200 passed (3958 assertions)` — 120.02 s |
| Final (`suite-final.log`) | `Tests: 7 failed, 869 warnings, 1 risky, 16 skipped, 200 passed (3958 assertions)` — 122.08 s |

`comparar-completa.sh`: `sin fallos nuevos frente a BASE (13 previos)` y `passed: BASE=200 FINAL=200`.
Los 7 fallos son los previos de BASE (entre ellos `RedisEndurecidoTest` y `ReintentosDeRedEnCiTest`,
que dependen del entorno de red); no se corrigió ninguno.

## Avisos de seguridad

`audit-cero.sh` (prod + dev, `composer audit --locked`):

```
avisos: 0
  filament/*: []
  symfony/* y league/csv: []
  otros: []
```

Antes del update el mismo script devolvía `avisos: 13` en `filament/*`
(`actions`, `filament`, `forms`, `notifications`, `schemas`, `support`, `tables`).

## Lock

- `filament/*` (11 paquetes, `packages` + `packages-dev`): `v5.12.0` → `v5.12.3`.
- `league/csv`: `9.30.0` → `9.30.1` (único cambio fuera de `filament/*`, admitido por `solo-filament.py` con el extra `"league/csv"`; decisión del coordinador del 1-dic, arrastrado por `filament/actions ^9.27`).
- Sin cambios: `livewire/livewire` `v4.4.10`, `laravel/framework` `v13.44.1`, `bezhansalleh/filament-shield` `4.2.0`, `spatie/laravel-permission` `7.4.2`, `muni-graneros/laravel-muni-ui` `v0.22.2`, `muni-graneros/laravel-muni-mfa` `v1.26.2`, y ninguna serie de `symfony/*` (2 en 8.1, 23 en 8.2, fijadas una por una).
- `composer.json`: piso de `filament/filament` `^5.10` → `^5.12.2` (una línea, `composer.json:19`).
- `CLAUDE.md:280`: `| filament/filament | v5.12.0 |` → `| filament/filament | v5.12.3 |` (una línea).

## Assets republicados (8, commit `8463ba4`)

```
public/css/filament/filament/app.css
public/js/filament/filament/app.js
public/js/filament/forms/components/markdown-editor.js
public/js/filament/forms/components/rich-editor.js
public/js/filament/forms/components/select.js
public/js/filament/support/support.js
public/js/filament/tables/components/columns/select.js
public/js/filament/tables/tables.js
```

Ninguna ruta fuera de `public/(js|css|fonts)/filament/`. Un segundo `filament:upgrade` sobre HEAD no cambia
nada (idempotencia verificada).

## Verificaciones

Todas registradas en `verificacion.txt` con su código de salida real.

- **Paso 0** (herramientas, worktree, `vendor/` sin enlaces duros, suite de BASE, PHPStan, línea base de assets
  con `public/` limpio, mapeo `cmp` con `vendor/` de BASE, barrido de la regla `string`): en verde.
- **Tarea 1**: rojo del lock (`filament-todos.py`), causa del audit (13 avisos en `filament/*`), rojo del piso de
  `composer.json` (`^5.10` ≠ `^5.12.2`), rojo de la documentación (`DocumentacionNoMienteTest`:
  «El CLAUDE.md dice que filament/filament es v5.12.0 y composer.lock tiene v5.12.3»), y sus tres causas en verde.
  Verificaciones 1, 1b, 2, 3, 4, 5, 6, 7 (29 tests de pines del lock), 8 (documentación coherente), 9 (PHPStan) y
  10 (Pint sin cambios) en verde; 4, 5 y 6 re-registradas después del commit.
- **Tarea 2**: rojo de contenido (`cmp` entre `vendor/` 5.12.3 y `public/` de BASE), rojo del listado de `public/`
  tras `filament:upgrade`, y en verde la verificación de alcance del commit, el verde de ambos rojos, la
  idempotencia y el `alcance.sh` del diff completo.
- **Final**: suite comparada, PHPStan, `audit-cero.sh`, `series.py` + `solo-filament.py`, `alcance.sh`,
  `red-team-fuzzer` (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep` (0 ALTO, 11 MEDIO, 19 BAJO).

## Desviaciones

1. **Verificación 1 de la Tarea 2 (literal del plan).** El literal del plan
   (`grep -vE "^public/(js|css|fonts)/filament/"` dentro de `"$( … )"`) **no parsea en bash**: el `)` del regex
   cierra el `$(` y el comando muere con «EOF inesperado mientras se buscaba un `)` coincidente» (rc=2), sin llegar
   a ejecutarse. Se registró la misma aserción con el regex entre comillas simples
   (`grep -vE '^public/(js|css|fonts)/filament/'`), que es equivalente y sale 0. El alcance del diff está
   cubierto además por `alcance.sh` en el Final 5 (mismo regex como argumento), que también salió 0. El literal
   original queda registrado en `verificacion.txt` con su `exit=2` y el corregido con su `exit=0`.
2. **Rojo del piso de `composer.json`.** La lista cerrada de rojos de la ronda 2 incluye «el piso de
   `composer.json`»; el plan no traía el literal del rojo, así que se registró con el mismo valor que usa la
   verificación 4 (`r == "^5.12.2"`), que falla antes del `sed` (imprime `^5.10`) y pasa después. Su causa quedó
   registrada en verde con `grep -n "\"filament/filament\": " composer.json` (línea 19).
3. **`universal-pattern-detector`: 3 assets sin analizar.** `markdown-editor.js`, `rich-editor.js` y
   `support.js` quedaron fuera por *timeout* de semgrep (aviso del propio escáner: «este resultado no cubre todo
   el alcance»). Los 11 MEDIO son `js-innerhtml-variable` (XSS) en el JS **compilado** de Filament, idéntico
   byte a byte a `vendor/filament/*/dist/` (verificado con `cmp`); no es código de este repo. 0 ALTO en ambos
   escáneres.
4. **`league/csv` 9.30.1.** Cambio fuera de `filament/*` aceptado por decisión del coordinador (1-dic) y
   admitido por `solo-filament.py` con el extra `"league/csv"`; el plan lo fijó con `--with=league/csv:9.30.1`.
   No se sube ningún otro paquete: `livewire/livewire` sale del update y las series de `symfony/*` quedan fijadas.

E2E Playwright pendiente en CI: assets 5.12.2 sin prueba de navegador

(Los assets republicados en este carril son los de **Filament 5.12.3**; la línea anterior es la que exige el plan
y se deja literal. El navegador queda pendiente igual: no se ejecutó Playwright en este carril.)

## Fuera de alcance (no se tocó)

`CHANGELOG.md`, push/PR/CI, `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x,
`laravel-muni-ui` ≠ 0.22.2, `laravel-muni-mfa` ≠ 1.26.2, subir `laravel/framework` o `livewire`, y cualquier
`symfony/*` fuera de su serie. Tampoco se tocaron los fallos previos de la suite de BASE.
