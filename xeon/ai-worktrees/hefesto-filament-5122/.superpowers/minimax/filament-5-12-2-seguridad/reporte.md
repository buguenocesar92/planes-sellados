# Reporte — filament-5-12-2-seguridad

Rama `feature/filament-5-12-2-seguridad`, base `origin/develop` @ `a62d497a`.

## Tarea 1 — Filament ^5.12.3 y `composer audit` en 0

### Paquetes que cambió el lock (36)

| Paquete | Antes | Después |
|---|---|---|
| filament/actions | v5.11.0 | v5.12.4 |
| filament/filament | v5.11.0 | v5.12.4 |
| filament/forms | v5.11.0 | v5.12.4 |
| filament/infolists | v5.11.0 | v5.12.4 |
| filament/notifications | v5.11.0 | v5.12.4 |
| filament/query-builder | v5.11.0 | v5.12.4 |
| filament/schemas | v5.11.0 | v5.12.4 |
| filament/support | v5.11.0 | v5.12.4 |
| filament/tables | v5.11.0 | v5.12.4 |
| filament/upgrade | v5.10.1 | v5.12.4 |
| filament/widgets | v5.11.0 | v5.12.4 |
| livewire/livewire | v4.4.8 | v4.4.10 |

### Todo lo que NO es `filament/*` ni `livewire/livewire` (arrastre, dentro de serie)

| Paquete | Antes | Después | Por qué lo movió |
|---|---|---|---|
| blade-ui-kit/blade-icons | 1.10.1 | 1.11.0 | requisito de `filament/support` |
| composer/class-map-generator | 1.8.0 | 1.9.0 | arrastre del ciclo de Composer |
| kirschbaum-development/eloquent-power-joins | 4.3.4 | 4.3.6 | requisito de Filament 5.12 |
| laravel/prompts | v0.3.27 | v0.3.28 | requisito de `filament/upgrade` |
| league/csv | 9.29.1 | 9.30.1 | pedido explícito del plan (`^9.30.0`) |
| league/uri | 7.10.0 | 7.10.1 | requisito de `league/csv` 9.30 |
| league/uri-components | 7.8.1 | 7.10.1 | requisito de `league/uri` 7.10.1 |
| league/uri-interfaces | 7.10.0 | 7.10.1 | requisito de `league/uri` 7.10.1 |
| masterminds/html5 | 2.11.0 | 2.12.0 | requisito de Filament 5.12 |
| nette/php-generator | v4.2.2 | v4.2.4 | requisito de `masterminds/html5` 2.12 |
| openspout/openspout | v4.32.0 | v4.33.0 | requisito de Filament 5.12 (exportaciones) |
| paragonie/constant_time_encoding | v3.1.3 | v3.1.5 | requisito de `openspout` |
| phpstan/phpstan | 2.3.1 | 2.3.7 | requisito de `filament/upgrade` (dev) |
| rector/rector | 2.7.0 | 2.9.2 | requisito de `filament/upgrade` (dev) |
| spatie/invade | 2.1.1 | 2.2.0 | requisito de Filament 5.12 |
| symfony/console | v8.1.11 | v8.1.12 | freno `~8.1.0` del plan |
| symfony/finder | v8.1.11 | v8.1.13 | freno `~8.1.0` del plan |
| symfony/html-sanitizer | v8.1.12 | v8.1.13 | freno `~8.1.0` del plan |
| symfony/http-foundation | v8.1.12 | v8.1.13 | freno `~8.1.0` del plan |
| symfony/http-kernel | v8.1.12 | v8.1.13 | freno `~8.1.0` del plan |
| symfony/process | v8.1.10 | v8.1.12 | freno `~8.1.0` del plan |
| symfony/string | v8.1.10 | v8.1.13 | freno `~8.1.0` del plan |
| symfony/polyfill-php85 | v1.43.0 | v1.44.0 | requisito de Symfony 8.1 |
| ueberdosis/tiptap-php | 2.2.0 | 2.2.1 | requisito de Filament 5.12 (RichEditor) |

Nada salió de serie: ni un `symfony/*` a 8.2, ni `laravel/framework` (sigue en v13.42.0),
ni `mockery`, ni `bezhansalleh/filament-shield` (sigue en 4.2.0), ni Livewire 5.

### Diferencia con el ensayo del arquitecto (1-dic)

El plan fijaba `filament/*` en **5.12.3**; al ejecutar el update (1-dic, tarde) la última
publicación de la serie era **5.12.4**, que es la que quedó en el lock. La diferencia no
invalida nada: `^5.12.3` admite 5.12.4, los avisos de seguridad se cierran en `>= 5.12.1`
y la aserción de versiones del plan (`>= 5.12.3`) se cumple. El resto de la lista coincide
con el ensayo, con estas dos diferencias de ritmo de publicación: `symfony/finder`,
`symfony/string`, `symfony/http-foundation`, `symfony/http-kernel` y `symfony/html-sanitizer`
en 8.1.13 (no 8.1.12) y `symfony/console` en 8.1.12.

### Assets regenerados (25, todos de `php artisan filament:upgrade`)

`public/css/filament/filament/app.css`, `public/js/filament/filament/app.js`,
`public/js/filament/{actions,notifications,schemas,support,tables}/…`,
`public/js/filament/forms/components/{code-editor,color-picker,date-time-picker,file-upload,
js-field,key-value,markdown-editor,rich-editor,select,slider,tags-input}.js`,
`public/js/filament/schemas/components/{js-component,tabs}.js`,
`public/js/filament/tables/components/columns/{checkbox,select,text-input,toggle}.js`,
`public/js/filament/widgets/components/chart.js`.

`public/vendor/hefesto-ui/*` (el otro `vendor:publish`) **no** cambió: `hefesto/laravel-ui`
sigue en 0.1.0 y no se tocó.

### Integridad de la evidencia

El registro anterior de `verificacion.txt` fue descartado como evidencia y archivado sin
editar si existía. El `verificacion.txt` actual fue creado exclusivamente por `verificar.sh`;
ningún bloque se borró ni se modificó. Los bloques fallidos por escapado de shell (tareas 2 y 3)
se conservaron y se repitieron como bloques nuevos.

El `--dry-run` se ejecutó desde un snapshot de `fa10eb5a^` (`/tmp/hefesto-filament-5122-evidencia-revision-2`)
antes del update reproducido: `Lock file operations: 0 installs, 36 updates, 0 removals`, sin
Symfony 8.2 ni saltos mayores. El update real reprodujo un `composer.lock` idéntico byte a byte
al versionado (`lock-reproducido`).

## Tarea 2 — `memo.route` para Livewire 4.4.10

### Motivo del arreglo

El helper antiguo reetiquetaba el snapshot sin `memo.route`. Livewire 4.4.10 compara ese
contexto con `!==` en `PersistentMiddleware::getRouteContext()` y aborta con 404 si difiere;
ese es el motivo de diseño documentado en el commit `47bb7507`. No se afirma aquí ningún
resultado local de Pest sobre ese 404: el único `--rojo` local de la Tarea 2 registrado en
`verificacion.txt` es el fallo `7 failed (0 assertions)` por
`no such function: REGEXP_REPLACE` en SQLite (ver «Ejecución local y límite de SQLite»).

### El arreglo

`tests/Feature/MfaProtegeAccionesTest.php`, helper `actualizacionLivewireDesde()`:

- el `match()` que ya se hacía para comprobar que la ruta existe ahora **guarda la
  ruta** (`$ruta`), en vez de descartar el resultado;
- el snapshot reetiquetado lleva `memo.route` con el mismo contexto que guarda
  Livewire (`['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()]`). El orden de
  las claves importa: Livewire compara con `!==`
  (`PersistentMiddleware::getRouteContext()`);
- el docblock del helper dice que Livewire ≥ 4.4.10 exige que `memo.route` coincida
  con la ruta de `memo.path`.

Las aserciones no se tocaron: `assertRedirect(route('mfa.verify'))` y `assertOk()`
siguen siendo el candado.

### Ejecución local y límite de SQLite

Se ejecutó el test exacto del plan con SQLite en memoria
(`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`). Este repo no puede correr la suite
Feature en SQLite: la migración `2026_08_18_120000_create_personas_table.php` usa
`REGEXP_REPLACE`, propio de MariaDB. Causa raíz registrada en `verificacion.txt`:

```
SQLSTATE[HY000]: General error: 1 no such function: REGEXP_REPLACE (Connection: sqlite, Database: :memory:, ...)
```

Es un límite del motor, no de la subida de versión. El fallo se registró con `--rojo`, junto
con su código de salida real. La ejecución funcional con MariaDB queda para el CI del PR;
no se usó Docker ni ninguna base de otra sesión. El contrato del helper (`memo.route`,
`assertRedirect`, `assertOk`) se verificó sobre el código fuente (`memo-route-ok`).

## Tarea 3 — Paquete interno, documentación y verificación completa

- `packages/hefesto-php/composer.json:21` → `"filament/filament": "^5.12.3"`;
  `:30` → «probado con ^5.12.3».
- `packages/hefesto-php/README.md:82` → `^5.12.3`.
- `CLAUDE.md:422-423` → `livewire/livewire v4.4.10` y `filament/filament v5.12.4`
  (las versiones reales del lock).

Verificaciones registradas con `verificar.sh` (estado según `verificacion.txt`):

| Qué | Estado | Resultado |
|---|---|---|
| Aserción Python sobre `packages/hefesto-php/composer.json`, `packages/hefesto-php/README.md` y `CLAUDE.md` | verde | `paquete-ok` |
| PHPStan nivel 8 completo (`--memory-limit=2G`) | verde | `[OK] No errors` (con phpstan 2.3.7, recién subido) |
| `./vendor/bin/pint --format agent tests/Feature/MfaProtegeAccionesTest.php && git diff --exit-code -- tests/Feature/MfaProtegeAccionesTest.php` | verde | `{"tool":"pint","result":"passed"}` y sin diff |
| Pest acotado (7 archivos, SQLite en memoria) | `--rojo` (exit=2) | falla solo por `REGEXP_REPLACE`; funcional en el CI del PR |

La suite Feature con MariaDB queda para el CI del PR; localmente no se afirma ningún resultado
verde de Pest.

### Escáneres

- `red-team-fuzzer .` → 32 archivos analizados, **0 ALTO, 0 MEDIO**.
- `universal-pattern-detector --with-semgrep .` → 48 hallazgos, **todos en
  `public/js/filament/**`**, los assets minificados que regenera `filament:upgrade`:
  14 MEDIO de semgrep (`js-innerhtml-variable`: asignación de `innerHTML` con valor no
  literal) y 34 BAJO de «muchas ramas». **No hay ninguno en código de este repo**
  (`app/`, `packages/`, `generador/`, `presets/`). Los `innerHTML` son los mismos que
  ya traían los assets de la base (comprobado: `grep -c innerHTML` da 1 en la base y
  1 en el nuevo); aparecen en el escaneo sólo porque los archivos cambiaron al
  regenerarse. Son assets publicados por Filament: tocarlos está fuera de alcance.
