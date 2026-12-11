# Reporte — deps (PR de dependabot #85, #86, #87, #88)

Rama `bugfix/claude-deps-20261128`, base `62abf94`. Todo local: 4 commits, sin push, sin PR, sin CI.

## Qué se integró

| Tarea | PR | Resultado |
|---|---|---|
| 1 — Composer | #88 | 38 paquetes subidos; `composer.lock` solo (`composer.json` no cambia) |
| 2 — npm raíz | #85 | `autoprefixer` 10.6.2 → 10.7.1 + 6 transitivos |
| 3 — npm e2e | #87, #86 | `marked` 18.2.0 → 18.3.0, `@playwright/test` 1.65.0 → 1.65.1 (+ playwright, playwright-core) |

Commits:

- `788051f` chore(deps): integra el grupo de actualizaciones menores de Composer (#88)
- `33d12fa` chore(deps): republica los assets de Filament 5.12.0 en public/
- `0d4a031` chore(deps): sube autoprefixer a 10.7.1 (#85)
- `1fa67f4` chore(deps): sube marked a 18.3.0 y @playwright/test a 1.65.1 (#87, #86)

## `composer.json` no cambia

Las únicas restricciones que tocaba el PR #88 son las de los tres paquetes que el
arquitecto dejó fuera de este carril: `bezhansalleh/filament-shield` (`~4.3.1` →
se conserva `~4.2.0`), `muni-graneros/laravel-muni-ui` (`^0.22` → se conserva
`^0.17`) y `spatie/laravel-permission` (no es requisito raíz). Todo lo demás del
PR ya usaba `^` sobre la major y no requería tocar la restricción.

Los tres quedan **congelados** en el lock y con test que lo comprueba:
filament-shield 4.2.0, laravel-muni-ui 0.17.1, laravel-permission 7.4.2.

## Desviación del comando del plan: symfony se queda en el minor 8.1

El comando de la tarea 2 del plan, tal cual, arrastraba **symfony 8.1.x → 8.2.0**
(21 componentes) por el `--with-dependencies`. Se corrigió con `--with=symfony/<componente>:8.1.*`
en los 21 componentes del bloque 8.x (los `*-contracts` 3.8.1 quedan fuera del
constraint).

Motivos:

1. El minor de Symfony es la unidad que rompe compatibilidad. El plan deja
   "saltos de versión mayor" fuera de alcance y este no viene en el PR #88 (su
   lock se quedó en 8.1.11).
2. Es la práctica del repo: los cinco commits de seguridad de symfony de
   noviembre (8d280ff, 9771128, 8435623, 62abf94) parchean **dentro** del minor
   8.1, nunca cruzando a 8.2.
3. symfony 8.2.0 se publicó el 24-nov (4 días antes) y no cierra ningún aviso:
   el lock de la base ya audita con 0 avisos, igual que el nuevo.

Resultado: symfony queda en 8.1.x con parches (console 8.1.12, finder 8.1.13,
process 8.1.12, psr-http-message-bridge 8.1.12, string 8.1.13, translation
8.1.12, yaml 8.1.13; el resto igual que la base). `laravel/framework` sí sube a
13.44.1, que es la versión que salió el mismo día que symfony 8.2.0.

Todo lo demás que arrastró `--with-dependencies` se mantiene dentro de su major
(`laravel/octane` 2.26.0, `rector/rector` 2.9.2, `spatie/db-dumper` 4.2.0,
`muni-graneros/laravel-muni-shared` 1.26.0, `laravel/prompts` 0.3.28).

## Assets de Filament

`filament:assets` con PHP 8.5 republica 23 bundles y agrega tres nuevos de la
5.12.0 (`js-field.js`, `js-component.js`, `js-widget.js`). Sin archivo de
entorno: `artisan` arranca igual y no hizo falta crear uno. Republicar de nuevo
no deja diferencias.

## Verificaciones (26 entradas en `verificacion.txt`, todas en verde)

- 3 test rojos (uno por tarea): el piso de versiones falla antes del cambio y
  pasa después. El rojo queda registrado con `exit=1`, que es lo que se busca.
- Tarea 1: `composer audit` 0 avisos · `composer validate` válido ·
  `sin-mayores.sh` 46 cambios / 0 saltos · suite Unit `7 skipped, 99 passed
  (522 assertions)`, igual a la línea base · assets idempotentes · solo archivos
  permitidos.
- Tarea 2: `sin-mayores.sh` 7 cambios / 0 saltos · `npm audit` 0 vulnerabilidades ·
  `npm run build` OK.
- Tarea 3: `sin-mayores.sh` 4 cambios / 0 saltos · `npm audit` 0 vulnerabilidades.
- Final: suite Unit verde · `composer audit` 0 avisos · `npm audit` (raíz y e2e)
  0 vulnerabilidades · `red-team-fuzzer .` 0 ALTO / 0 MEDIO ·
  `universal-pattern-detector --with-semgrep .` salida 0 · solo archivos
  permitidos.

Comprobación extra (fuera del plan, para no romper el CI): los 127 paquetes del
lock aceptan PHP 8.5.12 en su `require.php`, así que el `composer install` del
CI (PHP 8.5, sin `--ignore-platform-reqs`) resuelve.

### Notas de la evidencia

- La entrada 19 de `verificacion.txt` es una corrida con el nombre del repo mal
  escrito (`credenciales-graniales`); dio verde igual. La entrada 20 repite el
  comando con el nombre correcto del plan. Se deja la primera porque el archivo
  es un registro de corridas, no un informe.
- `universal-pattern-detector` reporta 14 MEDIO: todos son
  `semgrep js-innerhtml-variable` sobre los bundles minificados de Filament en
  `public/js/filament/**`, que son código de terceros versionado por el repo a
  propósito. Los mismos patrones existen en la base (7 ocurrencias en
  `select.js`, 1 en `color-picker.js`, 1 en `tables.js`); el rebuild solo
  renombra identificadores. No hay ALTO y el comando sale 0.

## Fuera de alcance (como manda el plan)

Push, PR, CI, cerrar los PR de dependabot, `tailwindcss` 3 → 4 (#72), y los
paquetes con salto mayor (`filament-shield` 4.3.x, `laravel-muni-ui` 0.22.x,
`spatie/laravel-permission` 8.x).
