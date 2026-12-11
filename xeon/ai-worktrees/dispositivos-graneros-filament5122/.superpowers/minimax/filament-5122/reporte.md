# Reporte — filament-5122 (dispositivos-graneros)

Worktree `/home/cesar/ai-worktrees/dispositivos-graneros-filament5122`, rama
`bugfix/claude-filament-5122-20261130`. BASE `03339c044b15a6e25a45a49ff73471f444ef3e60` (merge del PR #144).
Solo local: commits locales, sin push, sin PR y sin CI (los publica el arquitecto). El repo despliega a producción
al fusionar a `main`, donde hoy se sirve Filament 5.12.0.

## Qué se hizo

Filament 5.12.0 → **5.12.2** en los 11 paquetes `filament/*` (10 en `packages` + `filament/upgrade` en
`packages-dev`), y el piso de `composer.json` de `^5.10` a `^5.12.2`. Se cierran los **13 avisos de seguridad** del
28-nov que afectaban a `filament/{actions,filament,forms,notifications,schemas,support,tables}` en `>=5.0.0,<5.12.1`.
Cero avisos de cualquier paquete al cierre.

Los paquetes que el plan fija no se mueven: `bezhansalleh/filament-shield` 4.2.0, `spatie/laravel-permission` 7.4.2,
`muni-graneros/laravel-muni-ui` v0.19.0, `muni-graneros/laravel-muni-mfa` v1.26.2,
`muni-graneros/laravel-muni-shared` v1.24.0, `livewire/livewire` v4.4.10, `laravel/framework` v13.44.1 y
`league/csv` 9.30.0. Tampoco se mueve ningún `symfony/*`.

## Commits

| Commit | Qué |
|---|---|
| `3a9eeb2` | `fix(deps): sube Filament a 5.12.2 y su piso a ^5.12.2 por los avisos de seguridad del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos; content-hash del candado al día)` — `composer.json`, `composer.lock`, `CLAUDE.md` (una línea) y `tests/Unit/ComposerLockDeReleaseTest.php` (el literal del `content-hash`, dos apariciones) |
| `0c947fa` | `chore(deps): republica los assets de Filament 5.12.2 en public/` — los 8 assets publicados |

El `content-hash` que escribió Composer es `17183696afc3072b729e706452d222ce`, el mismo que calculó el arquitecto.

## Suite

```
BASE : Tests:  3 failed, 921 warnings, 3 risky, 40 skipped, 264 passed (5883 assertions)
FINAL: Tests:  3 failed, 921 warnings, 3 risky, 40 skipped, 264 passed (5883 assertions)
sin fallos nuevos frente a BASE (6 previos)
passed: BASE=264 FINAL=264
```

La suite final es **idéntica** a la de BASE: mismos números, mismas aserciones, ningún test perdido. Los 3 fallos son
**previos de BASE** y no se tocaron (el plan lo prohíbe explícitamente): `Tests\Unit\AclDeRedisDelDespliegueTest`
(2) y `Tests\Unit\VersionDeFrankenphpTest` (1). El humo dirigido de las zonas del delta (17 archivos: login, recuperación
de clave, MFA del paquete, Shield, catálogo y lectores del manifiesto) dio 0 fallos nuevos frente a BASE.

PHPStan nivel 8: `[OK] No errors` (línea base y final). Pint: `pint --dirty` no cambió ni un byte del diff.

## Auditoría de seguridad (`audit-cero.sh`)

```
avisos: 0
  filament/*: []
  symfony/* y league/csv: []
  otros: []
```

Antes del update, el mismo script sobre BASE daba `avisos: 13` con los 7 paquetes `filament/*` listados.

## Assets republicados (8)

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

Ningún archivo fuera de `public/(js|css|fonts)/filament/` cambió. `php artisan filament:upgrade` sobre HEAD no vuelve a
ensuciar el árbol (es lo que exige `ci.yml:127-131`) y `AssetsDeFilamentAlineadosTest` +
`AssetsDeFilamentEnLaImagenTest` pasan.

## Desviaciones

**1. El update se fijó al target literal del plan (v5.12.2) con `--with` explícitos.**
El primer update con el literal del plan (`update 'filament/*' --with-dependencies …`) resolvió **v5.12.3**, no v5.12.2:
upstream publicó v5.12.3 el 30-nov a las 15:48 UTC, unas horas después de que el arquitecto sellara el plan (su ensayo
en seco, con el mismo subcomando, había dado v5.12.2). El plan fija v5.12.2 como literal en sus criterios de aceptación
(`filament-todos.py`, `lock.py`, `solo-filament.py`, `installed.json` y el mensaje del commit de la Tarea 2), y todo
ello es satisfacible: se repitió el update con `--with=filament/<paquete>:5.12.2` para los 11 paquetes y se obtuvo
exactamente el target declarado. Se alcanzó el objetivo sin desviarse: v5.12.2 cierra los 13 avisos (Packagist no
marca ninguna vulnerabilidad en `>=5.12.1`) y el piso `^5.12.2` deja la puerta abierta a 5.12.3 para una actualización
deliberada.

Motivo de no subir a v5.12.3: el barrido de delta del arquitecto (16 campos de texto, 7 `Select`, login, recuperación,
perfil, acciones y `FileUpload`) es de **5.12.0 → 5.12.2**; v5.12.3 cambia la validación de la estructura del snapshot
del panel *antes* de verificar el checksum, que es justo lo que falsean `MfaDelPaqueteTest`,
`TopePorCuentaEnRecuperacionTest` y `UnaSolaPuertaDeAccesoTest`. Subir a un parche que nadie barrió habría sido el
riesgo mayor, no el menor.

**2. Nada más se desvió.** No se tocó código de aplicación, ni `symfony/*`, ni `league/csv`, ni `config.platform`, ni las
filas restantes de la tabla de versiones de `CLAUDE.md` (que siguen viejas, fuera de alcance), ni se creó o editó el
archivo de entorno.

## Pendientes para el arquitecto

- **cambio de comportamiento sin test: `->profile(isSimple: false)` pasa a exigir verificación del correo nuevo con
  5.12.1; decidirlo antes de fusionar a `main`**
- **E2E del navegador pendiente en CI**
- v5.12.3 ya está disponible y el piso `^5.12.2` la admite: si se quiere, es una tarea aparte con su propio barrido del
  delta (snapshot, claves de relación con enum y constraints de PostgreSQL, esta última no aplica: el repo usa MariaDB).

## Escáneres (diff contra BASE)

- `red-team-fuzzer --base 03339c04… .` → 0 ALTO, 0 MEDIO (12 archivos analizados).
- `universal-pattern-detector --with-semgrep --base 03339c04… .` → 0 ALTO, 11 MEDIO, 19 BAJO, **salida 0**. Todos los
  hallazgos están dentro del JavaScript compilado de Filament que el propio paquete publica (`select.js`, `tables.js`,
  `rich-editor.js`, `markdown-editor.js`, `support.js`): son de código de terceros republished, no de código propio, y
  el plan prohíbe tocar los assets publicados. Es el mismo resultado que el arquitecto midió sobre la republicación de
  5.12.0 (commit `b730012`). Semgrep avisó de 3 archivos sin analizar por timeout (`markdown-editor.js`,
  `rich-editor.js`, `support.js`); el escáner salió 0.
