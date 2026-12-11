# Informe filament-5122 — Filament 5.12.3 y piso `^5.12.2` (rrhh-graneros)

Worktree `/home/cesar/ai-worktrees/rrhh-graneros-filament5122`, rama
`bugfix/claude-filament-5122-20261130`. BASE `2630ca9ef43740a86aa890c93bbce6001fb75600`.
Todo local: sin push, sin PR, sin CI (los decide el arquitecto).

## Resultado

Filament subido a **5.12.3** en los 11 paquetes `filament/*` y su piso en `composer.json` subido a **`^5.12.2`**,
para que un `composer update` futuro no vuelva a resolver una 5.10/5.11/5.12.0 con los avisos del 28-nov.
Los assets publicados en `public/` quedaron repuestos con los de 5.12.3.

**Queda un bloqueo abierto** (ver `bloqueo.md`): la cláusula `[0-9]+ passed` del literal de los tres humos es
insatisfacible en este repo. No es una regresión — está probado con comparación de mensajes byte a byte. Requiere
que el arquitecto ajuste el literal y re-ejecute esos tres humos.

## Commits

| Commit | Mensaje | Archivos |
|---|---|---|
| `babf2b8` | `fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 para no volver a resolver una versión con los avisos del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos)` | `composer.json`, `composer.lock`, `CLAUDE.md` |
| `9423ce4` | `chore(deps): republica los assets de Filament 5.12.3 en public/` | `public/js/filament/forms/components/select.js`, `public/js/filament/tables/components/columns/select.js` |

El hook `pre-commit` corrió en los dos: gitleaks sin fugas en el primero, sin fugas en el segundo.

## Qué cambió en el lock

`Lock file operations: 0 installs, 12 updates, 0 removals`:

- Los 11 `filament/*`: `v5.12.1` → `v5.12.3`.
- `league/csv`: `9.30.0` → `9.30.1` (parche que arrastra Filament 5.12.3; aceptado por el coordinador).

Nada más se movió. `solo-filament.py` sobre BASE: «cambios: 12; fuera de alcance: ninguno; filament/* fuera de
v5.12.3: ninguno». `series.py`: «sin saltos mayores, sin bajas y symfony en su serie».

Fijados y verificados sin movimiento: `livewire/livewire` `v4.4.10`, `laravel/framework` `v13.44.1`,
`bezhansalleh/filament-shield` `4.2.0`, `spatie/laravel-permission` `7.4.2`,
`muni-graneros/laravel-muni-ui` `v0.22.2`, `muni-graneros/laravel-muni-mfa` `v1.26.2`.
`filament/upgrade` sigue en `^5.10` en `composer.json` (no se toca) y su lock sube a `v5.12.3`.

## Suite

| | BASE (5.12.1) | Final (5.12.3) |
|---|---|---|
| `Tests:` | `1 failed, 583 warnings, 20 skipped, 181 passed (5578 assertions)` | `1 failed, 583 warnings, 20 skipped, 181 passed (5578 assertions)` |
| Duración | 165,31 s | — |

Idénticas. `comparar-completa.sh`: «sin fallos nuevos frente a BASE (2 previos)» y `passed: BASE=181 FINAL=181`
(sin tests perdidos ni saltados).

**El fallo preexistente de BASE**, `Tests\Feature\PisoDeTiempoDeAutenticacionTest > it el reset responde con el
MISMO mensaje para cuenta inexistente y…`, está igual en BASE y en el final: no se corrigió ni secuentó como verde,
queda anotado en el informe. Es ajeno a este carril.

Los 583 `warnings` son preexistentes y no los introduce 5.12.3: en el humo dirigido los 33 tests de los cinco
archivos de `Feature` salen con **mensajes de warning byte a byte idénticos** a los de BASE (el `diff` de los
mensajes sale vacío).

## `audit-cero.sh`

```
avisos: 0
  filament/*: []
  symfony/* y league/csv: []
  otros: []
```

Cero avisos de cualquier paquete, en BASE y en el final.

## Assets republicados

Solo cambió lo que publica Filament 5.12.3 (la regex `public/(js|css|fonts)/filament/`), dos archivos:

| Huella sha256 (16) | Ruta |
|---|---|
| `8688dca44d98c6f5` | `public/js/filament/forms/components/select.js` |
| `e062ace58fbd0d16` | `public/js/filament/tables/components/columns/select.js` |

`public/js/filament/filament/app.js` no cambió (el arquitecto ya lo habia medido: `app.js` cambia de 5.12.0 a
5.12.2, no de 5.12.1 a 5.12.3).

**Qué prueba que se republicó** (las cuatro):
1. El rojo de contenido previo a `filament:upgrade`: los `cmp` de `vendor/` contra `public/` fallaron («differ: byte
   5, line 1» en `forms/components/select.js»).
2. `vendor/` en 5.12.3 leído de `vendor/composer/installed.json`: los 11 `filament/*` en `v5.12.3`.
3. Los mismos `cmp` en verde tras republicar: los tres archivos idénticos a `vendor/`.
4. Idempotencia: un segundo `filament:upgrade` sobre HEAD no cambia nada en `public/`.

## Otras verificaciones

- **PHPStan** nivel 8: `[OK] No errors`, en BASE, después del update y en el final.
- **Pint**: `pint --dirty` no altera el diff (no hay `.php` en el cambio; el hash del diff es idéntico antes y
  después).
- **Tests de pins** (los que leen el lock): `20 skipped, 27 passed`; los skips son los preexistentes «sin bash en
  este entorno».
- **Escáneres** sobre el diff contra BASE: `red-team-fuzzer` exit 0 (0 ALTO, 0 MEDIO, 5 archivos);
  `universal-pattern-detector --with-semgrep` exit 0 (**0 ALTO**, 10 MEDIO, 2 BAJO). Los MEDIO/BAJO caen sobre el JS
  compilado de Filament en `public/`, no sobre código del repo: el `innerHTML` con valor no literal y los switch de
  26 ramas que reporta semgrep están dentro de `select.js` de Filament, y no son código que este carril pueda
  corregir.
- **Alcance**: `alcance.sh` sobre BASE → 5 archivos y nada más: `CLAUDE.md`, `composer.json`, `composer.lock` y los
  dos `public/js/filament/**/select.js`. Árbol limpio, `vendor/` sin enlaces duros.

## Desviaciones

1. **`bloqueo.md` abierto** — la cláusula `[0-9]+ passed` del literal de la verificación 8 de la Tarea 1, del «Humo de
   snapshots» de la Tarea 1 y de la verificación 3 de la Tarea 2. Causa raíz, diagnosticada con `--display-warnings`
   (`diag-warnings.log`): es **phpdotenv buscando el `.env` que no existe en este worktree**
   (`file_get_contents(.../.env): Failed to open stream`, en `vendor/vlucas/phpdotenv/.../Reader.php:73`). El CI sí
   lo crea (`ci.yml:108-111`: `cp .env.example .env` + `key:generate`) y `suite.sh` no lo reproduce — el propio plan lo
   anota. Por eso, con `suite.sh`, ningún test de `tests/Feature/` llega a `passed`: sale `N warnings` con `0 passed`,
   y la cláusula no puede dar 0 ni en BASE ni con 5.12.3. Las tres etapas que sí detectan una regresión
   (`sin-fallos-en-base.sh`, `comparar.sh` y la comprobación de `failed|skipped|incomplete|risky`) se cumplen; lo que
   falla es la cuarta cláusula, que el propio plan enuncia en «Respuesta a la crítica (ronda 3) - 1» sin la condición
   de `passed`. Las tres runs sustantivas quedaron registradas en verde con esa regla. En `bloqueo.md` se proponen los
   dos ajustes de una línea.
2. **Orden de las marcas en `verificacion.txt`** — tres verificaciones del `Final` se registraron mientras la suite
   completa corría en segundo plano, y sus marcadores quedaron intercalados. Se repareó el emparejamiento
   `inicio`/`fin` moviendo el marcador de la suite a su bloque, sin tocar ninguna salida ni ningún código de salida.
   Los 41 bloques quedaron emparejados (verificado con el mismo criterio del protocolo).
3. **Aviso del hook de seguridad**: el plugin `security-guidance` no pudo leer la respuesta de su revisión del commit
   `9423ce4` (la revisión de push lo revisará si se sube). Detalles en `/home/cesar/.claude/security/log.txt`.
4. **`league/csv` 9.30.1** entra en el lock; está fuera de la lista de «solo `filament/*`» del plan pero fue aceptado
   explícitamente por el coordinador y el literal de `solo-filament.py` lo admite como extra.

## Lo que falta (para el arquitecto)

- Ajustar el literal de los tres humos según `bloqueo.md` y re-ejecutarlos.
- Publicar: push, PR y CI. Ojo: en `muni-graneros/rrhh-graneros` existe `RUTA_DESPLIEGUE`, así que llevar esto a
  `main` **despliega al VPS municipal**.
