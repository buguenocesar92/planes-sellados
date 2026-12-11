# Reporte de construcción — ci-composer-audit

## Objetivo

`composer audit --no-dev` en 0 sobre `composer.lock`, sin tocar `composer.json`, código ni workflows.
Rama `bugfix/claude-ci-composer-audit-20261128`, commit local `6ad5223` (sin push, sin PR: el plan
exige que los publique el arquitecto).

## Qué se hizo

1. Test rojo: `verificar.sh … 1 --rojo` con el conteo de `Package:` del audit — falló con 5 avisos
   (`symfony/http-kernel`, `symfony/routing`, `symfony/mailer`), como anticipaba el plan.
2. Bump acotado: `composer update symfony/http-kernel symfony/mailer symfony/routing --with-dependencies`
   → 8 paquetes actualizados, todos transitivos; después `composer install` para igualar `vendor`.
3. Commit local solo de `composer.lock` (91 inserciones, 69 borrados). `composer.json` intacto.

Paquetes y versiones antes → después:

| Paquete | Antes | Después |
| --- | --- | --- |
| egulias/email-validator | 4.0.4 | 4.0.5 |
| symfony/http-foundation | v8.1.11 | v8.1.13 |
| symfony/http-kernel | v8.1.11 | v8.1.13 |
| symfony/mailer | v8.1.10 | v8.1.12 |
| symfony/mime | v8.1.10 | v8.1.12 |
| symfony/polyfill-php85 | v1.43.0 | v1.44.0 |
| symfony/routing | v8.1.11 | v8.1.12 |
| symfony/var-dumper | v8.1.10 | v8.1.12 |

`egulias/email-validator` es dependencia directa de `symfony/mailer` y lo arrastró `--with-dependencies`,
lo que el plan admite. Sin cambios de versión en `laravel/framework` (v13.42.0), `muni-graneros/*`,
`maatwebsite/excel` ni `phpoffice/*`. Requisito de PHP de los symfony tocados: `>=8.4.1` antes y después;
el CI usa PHP 8.4.

## Desviación del plan (documentada, no bloqueante)

El plan nombra `league/csv` en el título, en el diagnóstico y en el mensaje de commit propuesto.
**`league/csv` no es dependencia de este proyecto**: `maatwebsite/excel` 4.0.6 usa
`phpoffice/phpspreadsheet` y el lock no contiene ningún paquete `league/csv`. Los cinco avisos
medidos por el arquitecto eran todos de `symfony/*`, así que no hay bump de `league/csv` que hacer.

Consecuencia: el asunto del commit es `security(deps): symfony parcheado cierra los avisos del 22 al
25-nov` en vez del texto literal del plan, y el cuerpo documenta por qué. Se prefirió un mensaje que
no afirme haber parcheado un paquete inexistente en el árbol de dependencias.

El objetivo del plan (audit en 0, solo `composer.lock`) se cumple entero, por lo que no hay bloqueo
que informar.

## Verificaciones (todas en `verificacion.txt` con su código de salida real)

| Verificación | Resultado |
| --- | --- |
| Audit `--no-dev` con 0 avisos | exit 0 |
| Audit completo (con dev) | exit 0 — sin avisos, tampoco en desarrollo |
| `composer validate --no-check-publish --no-check-all` | exit 0 |
| Solo `composer.lock` cambió contra `origin/develop` | exit 0 |
| Suite Unit vs línea base | exit 0 — 208 tests, 1303 asserts, 10 fallos (los 10 previos de develop), 0 nuevos |
| `red-team-fuzzer .` + `universal-pattern-detector --with-semgrep .` | exit 0 — 0 hallazgos |

Extras ejecutados por control, no exigidos por el plan: `composer audit --no-dev --format=plain`
(el comando exacto del CI en `ci.yml:152`) → exit 0; `composer validate --no-check-publish` completo
→ exit 0; `pint --test` → passed; `composer install --dry-run` → nada que instalar.

La suite Feature y las que piden MariaDB quedan fuera de alcance según el plan: las corre el CI.

## Pendiente para el arquitecto

Push, PR y publicación del CI. No se hizo ninguno de los tres.
