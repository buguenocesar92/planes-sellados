# rrhh-graneros — `composer audit` en 0 (28-nov)

Bump acotado de `composer.lock` para cerrar los avisos publicados entre el 22 y el 25 de noviembre. **Solo local:**
commits en la rama `bugfix/claude-ci-composer-audit-20261128`, sin push, sin PR y sin CI (los publica el arquitecto).

## Qué cambió

Un solo archivo: `composer.lock`. `composer.json` quedó intacto (mismo `content-hash`), y tampoco se movieron
`laravel/framework` (v13.42.0) ni ningún paquete `muni-graneros/*`.

| Paquete | Antes | Después |
|---|---|---|
| league/csv | 9.29.0 | 9.30.0 |
| symfony/html-sanitizer | v8.1.11 | v8.1.13 |
| symfony/http-kernel | v8.1.11 | v8.1.13 |
| symfony/mailer | v8.1.10 | v8.1.12 |
| symfony/routing | v8.1.11 | v8.1.12 |
| symfony/serializer | v8.1.11 | v8.1.13 |

Arrastrados por `--with-dependencies`: `egulias/email-validator` (4.0.4 → 4.0.5), `symfony/http-foundation`
(v8.1.11 → v8.1.13), `symfony/mime` (v8.1.10 → v8.1.12), `symfony/polyfill-php85` (v1.43.0 → v1.44.0) y
`symfony/var-dumper` (v8.1.10 → v8.1.12).

Los seis paquetes del aviso son transitivos (Laravel, Filament, exportaciones); ninguno está en `require`, y las
versiones corregidas caben en las restricciones actuales. Mismo arreglo que ya entró en dispositivos (#140).

## Verificaciones

| Verificación | Resultado |
|---|---|
| `composer audit --no-dev --locked` | 0 avisos (antes: 9 avisos en 6 paquetes) |
| `composer audit --locked` (con dev) | 0 avisos |
| `composer validate --no-check-publish --no-check-all` | `./composer.json is valid` |
| Diff vs `origin/develop` | solo `composer.lock` |
| Suite Unit (`comparar-unit.sh rrhh-graneros`) | 20 skipped, 177 passed (3420 assertions), sin fallos nuevos |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO |

Evidencia completa con códigos de salida en
`/home/cesar/ai-worktrees/rrhh-graneros-audit/.superpowers/minimax/ci-composer-audit/verificacion.txt`.

## Revisión del arquitecto

`codex` (ronda 2) dio **VEREDICTO: APROBADO**. La ronda 1 no pudo leer el repo por el aislamiento `bwrap` del
revisor —un fallo del entorno, no del trabajo— y se repitió con `CODEX_SIN_AISLAR=1`.

## Fuera de alcance (según el plan)

Push, PR y CI · `composer.json` · código de aplicación, workflows y tests · la suite Feature y las que piden
MariaDB · PHPStan (el lock no cambia código propio).
