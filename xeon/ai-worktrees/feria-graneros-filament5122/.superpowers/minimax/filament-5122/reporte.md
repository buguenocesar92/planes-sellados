# Informe filament-5122 — Filament 5.12.1 → 5.12.3 y piso `^5.12.2`

Worktree `/home/cesar/ai-worktrees/feria-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
BASE `2ccae269127814e28741975ffbd79078a858e9df`. Todo local: sin push, sin PR, sin CI.

## Commits

| Commit | Tarea | Qué |
|---|---|---|
| `e1fefa7` | Tarea 1 | `fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 tras los avisos de seguridad del 28-nov (shield, permission y muni-ui quedan fijos)` — `composer.json`, `composer.lock`, `CLAUDE.md` |
| `d0ba973` | Tarea 2 | `chore(deps): republica los assets de Filament 5.12.3 en public/` — 2 assets de `public/js/filament/` |

## Suite

| Corrida | Línea `Tests:` |
|---|---|
| BASE (`suite-base.log`) | `Tests:    15 skipped, 928 passed (5173 assertions)` |
| FINAL (`suite-final.log`) | `Tests:    15 skipped, 928 passed (5173 assertions)` |

`comparar-completa.sh`: sin fallos nuevos frente a BASE (0 previos) y `passed: BASE=928 FINAL=928` (no se
perdieron tests). Sin reintento: no hubo fallos nuevos, ni el flakey de `RecuperacionDeContrasenaEncoladaTest`.

Humo de snapshots/MFA (5.12.3 toca `ValidatePanelOrigin`): `tests/Feature/MfaProtegeAccionesTest.php` → 7 passed,
sin fallos nuevos frente a BASE.

## `audit-cero.sh` (`composer audit --locked`)

```
avisos: 0
  filament/*: []
  symfony/* y league/csv: []
  otros: []
```

## Lock (12 operaciones, las esperadas)

`filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets}`:
`v5.12.1` → `v5.12.3`. `league/csv`: `9.30.0` → `9.30.1`. Nada más se movió: `livewire/livewire v4.4.10`,
`laravel/framework v13.44.1`, `bezhansalleh/filament-shield 4.2.0`, `spatie/laravel-permission 7.4.2`,
`muni-graneros/laravel-muni-ui v0.22.4`, `muni-graneros/laravel-muni-shared v1.26.0` siguen iguales.
Sin saltos mayores, sin bajas y symfony en su serie (`series.py`).

Piso en `composer.json:15`: `"filament/filament": "^5.10"` → `"^5.12.2"` (numstat 1/1). `filament/upgrade` en
`require-dev` sigue en `^5.0`.

## Assets commiteados (Tarea 2)

```
public/js/filament/forms/components/select.js
public/js/filament/tables/components/columns/select.js
```

`filament:upgrade` sobre 5.12.3 solo cambió esos dos: el resto de lo publicado es byte a byte igual a lo ya
versionado. El segundo `filament:upgrade` no cambia nada (idempotencia en verde) y el `cmp` contra
`vendor/filament/*/dist/` da 0 en los tres archivos.

## Verificaciones

- PHPStan nivel 8: `[OK] No errors` (Tarea 1 y Final).
- Pint (`php ./vendor/bin/pint --dirty --format agent`): `{"tool":"pint","result":"passed"}`; no cambió el diff.
- `red-team-fuzzer --base 2ccae269… .` → 0 ALTO, 0 MEDIO (5 archivos analizados).
- `universal-pattern-detector --with-semgrep --base 2ccae269… .` → 0 ALTO (10 MEDIO y 2 BAJO).
- Alcance del diff frente a BASE: 5 archivos, todos dentro de
  `composer.json|composer.lock|CLAUDE.md|public/(js|css|fonts)/filament/.*`; árbol limpio; `vendor/` sin enlaces duros.
- Compuerta de entrega (`comprobar-entrega.sh`): sin motivos.

## Desviaciones y notas

1. **Rojos y verde del piso re-registrados.** El arquitecto restauró `composer.json` y `composer.lock` a BASE
   (`git checkout`) después de la ronda 3, pero dejó en `verificacion.txt` los rojos de la Tarea 1 y el verde del
   piso. Como el piso volvió a `^5.10`, el `sed` del paso 2 se volvió a aplicar y el verde del piso se volvió a
   registrar **con el mismo literal** (imprime `^5.12.2`, exit 0). Los rojos no se repitieron: siguen siendo los del
   arquitecto y la causa de cada uno (`filament-todos.py` y el piso) tiene su verde posterior.
2. **`filament/upgrade` resuelto en 5.12.3.** La ronda anterior paró porque, sin `--with`, `filament/upgrade`
   (`require-dev ^5.0`) resolvió `v5.12.4` (publicada después de escribirse el plan). Con el `--with=filament/upgrade:5.12.3`
   de la ronda 4 el update dio las 12 operaciones esperadas, todas en `v5.12.3`.
3. **Los MEDIO/BAJO del detector de patrones están en los assets publicados de Filament**, no en código del repo:
   semgrep marca `js-innerhtml-variable` y el olor de switch en `vendor/filament/{forms,tables}/dist/…/select.js`, que
   es el mismo contenido byte a byte que quedó en `public/`. 0 ALTO (exit 0). No se tocó ningún asset: el plan exige
   que lo publicado sea idéntico al `dist/` del vendor.
4. **El rojo de contenido de la Tarea 2 se detuvo en el primer `cmp`** (`forms/components/select.js` difiere en el byte 5);
   `public/js/filament/filament/app.js` ya era idéntico entre BASE y 5.12.3.
5. **Sin Tarea 3.** El barrido del delta 5.12.2/5.12.3 (`fillForm` con arreglos, `select.js`, `ValidatePanelOrigin`) no
   dejó fallos nuevos en la suite completa ni en el humo de snapshots. No se corrigió ningún test.
6. **Fuera de alcance respetado:** no se tocaron `symfony/*`, `laravel-muni-shared`, `laravel/framework`, `livewire`,
   `shield`, `permission` ni `muni-ui`; no se tocó código de aplicación, tests, workflows ni `vite`/`npm`; no se
   creó ni editó ningún archivo de entorno de Laravel.
