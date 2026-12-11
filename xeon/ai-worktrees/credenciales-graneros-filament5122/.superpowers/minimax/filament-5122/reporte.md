# Informe — filament-5122 (Filament 5.12.3, piso `^5.12.2`)

Worktree `/home/cesar/ai-worktrees/credenciales-graneros-filament5122`, rama
`bugfix/claude-filament-5122-20261130`. BASE `a5f6c9c869d1fcc4afc961300f8dccc857c034ac`.
Todo local: sin push, sin PR, sin CI (los publica el arquitecto).

## Objetivo cumplido

Filament `v5.12.1` → `v5.12.3` en los 11 paquetes `filament/*` (10 en `packages` + `filament/upgrade` en
`packages-dev`), el piso de `composer.json` de `^5.0` → `^5.12.2`, la línea de `CLAUDE.md` actualizada y los assets
publicados de `public/` republicados contra el `vendor/` nuevo.

## Commits

| Commit | Mensaje | Rutas |
|---|---|---|
| `fcf1fea` | `fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 para no volver a resolver una versión con los avisos del 28-nov (symfony queda en 8.1; filament-shield, laravel-permission y muni-ui quedan fijos)` | `composer.json`, `composer.lock`, `CLAUDE.md` |
| `82d8723` | `chore(deps): republica los assets de Filament 5.12.3 en public/` | `public/js/filament/forms/components/select.js`, `public/js/filament/tables/components/columns/select.js` |

Árbol limpio al terminar (`git status --porcelain --untracked-files=all` vacío). Sin atribución a IA.

## Qué cambió en el lock (12 paquetes, nada más)

```
filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets}
  v5.12.1 => v5.12.3
league/csv  9.30.0 => 9.30.1
```

`league/csv` es el cambio extra admitido por el propio plan (`solo-filament.py … "league/csv"`): lo arrastra
`filament/actions` con `--with-dependencies`. **No se movió** ningún `symfony/*` (los 21 siguen en su serie 8.1, con
`symfony/http-kernel` en `v8.1.13`), ni `livewire/livewire` (`v4.4.10`), ni `laravel/framework` (`v13.44.1`), ni
`bezhansalleh/filament-shield` (`4.2.0`), ni `spatie/laravel-permission` (`7.4.2`), ni `muni-graneros/laravel-muni-ui`
(`v0.22.2`). `series.py`: «sin saltos mayores, sin bajas y symfony en su serie».

## Assets commiteados

Solo dos archivos cambiaron al republicar (`filament:upgrade` sobre el `vendor/` de 5.12.3), y los dos están dentro de
`public/(js|css|fonts)/filament/`, como exige la Tarea 2:

| Archivo | Cambio |
|---|---|
| `public/js/filament/forms/components/select.js` | 1 línea (compilado de Filament 5.12.3) |
| `public/js/filament/tables/components/columns/select.js` | 1 línea (compilado de Filament 5.12.3) |

`app.js` y el CSS no cambian entre 5.12.1 y 5.12.3 (el arquitecto ya lo había medido), así que no hay deriva. El `cmp`
de contenido del `vendor/` contra `public/` da 0 en los tres pares, y un segundo `filament:upgrade` no cambia nada
(idempotencia sobre HEAD).

## Líneas `Tests:`

| Corrida | Resultado |
|---|---|
| BASE (`suite-base.log`) | `Tests: 263 warnings, 7 skipped, 102 passed (1295 assertions)` |
| Final (`suite-final.log`) | `Tests: 263 warnings, 7 skipped, 102 passed (1295 assertions)` |

Idénticas: mismos conteos y mismas aserciones. `comparar-completa.sh`: «sin fallos nuevos frente a BASE (0 previos)» y
`passed: BASE=102 FINAL=102`.

## `audit-cero.sh` (criterio de cierre)

```
avisos: 0
  filament/*: []
  symfony/* y league/csv: []
  otros: []
```

## Escáneres (diff contra BASE)

- `red-team-fuzzer --base a5f6c9c… .` → **exit 0**, 0 ALTO, 0 MEDIO (5 archivos analizados).
- `universal-pattern-detector --with-semgrep --base a5f6c9c… .` → **exit 0**, 0 ALTO, 10 MEDIO, 2 BAJO. Los 12 avisos
  caen todos dentro de los dos `select.js` compilados de Filament (regla de semgrep `js-innerhtml-variable` sobre el
  bundle de terceros y «switch de 26 ramas» del mismo archivo minificado). No son código de este repo y no son
  corregibles aquí: se dejan como están, sin tocar el asset.

## PHPStan

Nivel 8, sin baseline: `[OK] No errors` tanto en la línea base de BASE como en la corrida final.

## Desviaciones (detalle en `bloqueo.md`)

1. **Literales de humo insatisfecibles.** Las verificaciones 7, 8, el «Humo de snapshots» de la Tarea 1 y la
   verificación 3 de la Tarea 2 salen **exit 1** tal como están escritas en el plan. Motivo medido: `suite.sh` no crea
   `.env` (por diseño del carril), el bootstrap de Laravel lee el archivo con phpdotenv y PHPUnit registra el
   `file_get_contents` suprimido como warning en **cada** test de `Feature`. En una corrida de subconjunto la línea
   `Tests:` sale `N warnings (M assertions)` **sin** la palabra `passed`, y el literal exige
   `grep -qE "[0-9]+ passed"`. En BASE pasan los mismos 263 tests como warnings y los mismos 102 como passed, así que el
   literal es insatisfeble antes y después del update: **no es una regresión**.
   Lo que se hizo: el literal original queda registrado con su `exit=1` a la vista, y junto a cada uno se registró la
   medición equivalente con el criterio corregido (`[0-9]+ (passed|warning)` + el conteo medido en BASE), que sale 0.
   Todos los humos dan por lo demás «sin fallos nuevos frente a BASE (0 previos)» y `sin-fallos-en-base.sh` sale 0.
   Corrección exacta que pide el arquitecto: cuatro literales, una línea cada uno (`bloqueo.md`).
2. **Un intento corregido salió 1 y se corrigió.** El primer criterio corregido usaba `(passed|warnings)` en plural; el
   humo de assets de la Tarea 2 tiene un solo test y resume `1 warning (1 assertions)`. Se re-registró con
   `(passed|warning)` (sin `s`), que cubre singular y plural, y salió 0. Queda registrado en `verificacion.txt`.
3. **Sin deviations de alcance.** El diff completo contra BASE son 5 archivos: `CLAUDE.md`, `composer.json`,
   `composer.lock` y los dos `select.js`. `alcance.sh` sale 0.

## Pendiente para el arquitecto (no se hizo aquí)

- **El SVG del humo de `PersonaValidacionPanelTest`** sigue sin distinguir «SVG rechazado por `acceptedFileTypes`» de
  «el arreglo entero rechazado». Es preexistente en BASE y el plan lo deja anotado para otro carril (contraprueba con
  un JPG válido). No se tocó.
- **Publicación.** Push, PR y CI quedan para el arquitecto, según el plan.

## Nota sobre `vendor/`

`vendor/` quedó en 5.12.3 instalado, sin enlaces duros (`find vendor -type f -links +1` vacío). No se versiona (está
en `.gitignore`); el `public/` versionado es el que coincide con el lock, como exige la Tarea 2.
