# Reporte md-astro-preset

Rama `feature/md-astro-preset`, base `0473ce2`. Las cinco tareas del plan están hechas, en orden y con un commit
local por tarea. Sin push ni merge.

## Commits

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `21f852f` | Los cinco archivos de `presets/motor-declarativo/astro/`, `CLAUDE-motor-astro.md`, `license` en `packages/hefesto-astro-ui` (`package.json` y `package-lock.json`) y `ArchivosDelMotorEnAstroTest.php` |
| 2 | `7cb9a92` | `tools/aplicar-motor-en-astro.php` y `AplicarMotorEnAstroTest.php` |
| 3 | `89ed95e` | Operación final y `comprobarAstro()` en `presets/motor-declarativo/Preset.php`, ficha a 1.1.0, ediciones permitidas en `PresetMotorDeclarativoTest.php` y `PresetMotorDeclarativoEnAstroTest.php` |
| 4 | `01b7977` | Caso del grupo `lento` al final de `PresetMotorDeclarativoEnAstroTest.php` |
| 5 | — | Sólo verificación; no hizo falta tocar código |

## Verificaciones (salida real en `verificacion.txt`)

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | pest `ArchivosDelMotorEnAstroTest` `--rojo` | 7 fallan (exit 2) |
| 1 | pest `ArchivosDelMotorEnAstroTest` | 7 passed |
| 2 | pest `AplicarMotorEnAstroTest` `--rojo` | 8 fallan, 1 pasa (el candado de astro-react) |
| 2 | pest `AplicarMotorEnAstroTest` | 9 passed |
| 2 | PHPStan completo | `[OK] No errors` |
| 3 | pest de los dos tests del preset `--rojo` | 9 fallan, 12 pasan |
| 3 | pest preset + contratos + astro-react | 32 passed |
| 3 | PHPStan completo | `[OK] No errors` |
| 4 | pest `PresetMotorDeclarativoEnAstroTest` | 8 passed |
| final | `vendor/bin/pest tests/Generador` | 645 passed, 1 risky, 0 fallos (162 s) |
| final | PHPStan completo | `[OK] No errors` |
| final | `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | sale 0; dos avisos BAJO de «método extenso» |
| final | `pint --test` sobre los seis archivos | `{"result":"passed"}` |
| final | `git diff --stat 0473ce2 -- presets/astro-react tools/aplicar-frontend-astro-react.php generador \| wc -l` | 0 |

**El caso lento CORRIÓ, no se saltó** (31 s en la Tarea 4): `npm run motor:preparar`, `npm ci` y
`npm run validate:frontend` en verde con node, npm, cargo y wasm-bindgen reales; un solo `.wasm` en `dist/_astro`
dentro del límite; y el lock escrito a mano coincide con el que regenera npm.

## Cosas que el revisor debe saber

- **Tarea 1 y 3 tienen la verificación verde registrada dos veces.**
  - Tarea 1: la primera corrida verde dio «7 warnings» en vez de «7 passed»: el worktree no tenía `.env` y phpdotenv
    avisa en cada test. El anexo pedía copiar el `.env` de `hefesto-md-preset`, pero ese worktree tampoco lo tiene.
    Se creó con `cp .env.example .env` (ignorado por git, sin secretos) y se repitió: 7 passed.
  - Tarea 3: después del verde se fundieron en una sola frase las dos del docblock nuevo (sólo comentario); se
    repitieron pest y PHPStan para que la última marca corresponda al código commiteado.
- **El `1 risky` de la suite final no es de este cambio**: es
  `CiDelNucleoTest > cada excepción del conmutador nombra un job que existe`, que no hace aserciones.
- **Avisos BAJO del detector de patrones** (método de más de 50 líneas): `operaciones()` del preset (66 líneas, ya
  era una lista larga; este plan le sumó una operación) y `Exclusiones::delArbolBase` (139 líneas, en `generador/`,
  que este plan no tocó). No se refactorizó: el plan descarta explícitamente introducir patrones.
- **Más allá de la letra del plan, en `tools/aplicar-motor-en-astro.php`:** también comprueba, antes de escribir, que
  exista `presets/motor-declarativo/CLAUDE-motor-astro.md` y que `dependencies`, `scripts`, `packages`,
  `packages[""]`, su `dependencies` y `overrides` sean objetos JSON (si alguno falta lo crea vacío en memoria). Es lo
  que hace cumplir «todo se valida antes de escribir»; el orden de escritura es el del plan (7 a 12).
- `git commit --only` no acepta archivos sin seguimiento: los archivos nuevos de cada tarea se agregaron al índice
  por ruta exacta (`git add -- <rutas>`) justo antes; nunca `git add -A` ni `git add .`.
- El pre-commit del repo corrió en cada commit (gitleaks, Pint y PHPStan sobre los archivos tocados), en verde.

## Estado del worktree

- `git status` limpio. Sin seguimiento sólo quedan `vendor/` (copia real, no enlace) y `.env` (copia de
  `.env.example`), ambos ignorados.
- Sin enlaces simbólicos hacia fuera del repo; no existe `data-py/.venv`.
- Los directorios temporales de los tests (`/tmp/motor-en-astro-*`, `/tmp/presets-motor-astro-*`) quedaron borrados.

## Pendiente (fuera de este plan, ya documentado en la sección de CLAUDE.md)

- `.github/workflows/astro-cloudflare-pages.yml` no corre `motor:preparar` ni instala Rust: en un proyecto con los dos
  presets ese workflow falla hasta que otro carril lo cablee.
- El sitio público necesita un proxy del mismo origen antes de enviar datos reales a `/api/v1/*`.

## Ronda de corrección 1 (revisión 1: «Tarea 5 sin verificación en verde»)

Causa: las seis verificaciones de la Tarea 5 se habían registrado sólo con la etiqueta `final`, tal como las escribe
el plan, y la compuerta busca además marcas `tarea=5`. No había ninguna en `verificacion.txt`.

Corrección: se repitieron las seis, en serie y con el mismo comando literal del plan, registradas como `tarea=5`
(`verificar.sh md-astro-preset 5 '<comando>'`). Las marcas `final` anteriores siguen intactas. Sin cambios de código
y sin commit nuevo: HEAD sigue en `01b7977`.

| Comando (tarea=5) | exit | Resultado |
|---|---|---|
| `vendor/bin/pest tests/Generador` | 0 | 645 passed, 1 risky (el mismo `CiDelNucleoTest` ajeno), 164 s |
| `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` | 0 | `[OK] No errors` |
| `red-team-fuzzer .` | 0 | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 | sólo los dos avisos BAJO ya descritos |
| `vendor/bin/pint --test <seis archivos>` | 0 | `{"tool":"pint","result":"passed"}` |
| `git diff --stat 0473ce2 -- presets/astro-react tools/aplicar-frontend-astro-react.php generador \| wc -l` | 0 | `0` |

El caso lento volvió a CORRER (32,65 s), no se saltó. Criterios recomprobados: ninguna llamada a `proc_open(`,
`exec(`, `shell_exec(`, `system(`, `passthru(` ni `popen(` en los archivos del diff contra `0473ce2`; `git status`
limpio (sólo ignorados: `vendor/`, `.env`, `.superpowers/`, cachés); sin enlaces simbólicos hacia fuera del repo y
sin `data-py/.venv`.
