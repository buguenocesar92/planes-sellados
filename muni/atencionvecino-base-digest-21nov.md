# base-digest-21nov — informe

**Objetivo:** fijar en el Dockerfile el digest republicado de la base municipal `muni-php-runtime`
1.13.6-php8.4-2026.11 (`sha256:9444ab58…`), que trae libxml2 y mariadb-client al día, sin cambiar
PHP, FrankenPHP ni la lógica de la app.

**Repo:** `muni-graneros/atencionvecino` · **Rama:** `chore/claude-base-digest-20261121`
**Commit:** `05f01a6` — *chore(docker): fijar el digest republicado de la base 8.4 (libxml2 y mariadb-client al día)*
**Estado:** 3/3 tareas del plan en verde · push/PR/merge los hace el arquitecto.

## Qué cambió

| Archivo | Cambio |
| --- | --- |
| `Dockerfile` | 1 línea cambiada (el `FROM` de la etapa final) + 4 líneas de comentario (por qué se mueve el digest) |
| `tests/Unit/BaseMunicipalCorregidaTest.php` | 1 constante (`BASE_CORREGIDA`) + 2 líneas de docblock |

Nada más. `git diff --name-only` contra el commit base: solo esos dos archivos.

## Verificación (códigos de salida reales, en `.superpowers/minimax/base-digest-21nov/verificacion.txt`)

| Tarea | Qué se comprobó | Resultado |
| --- | --- | --- |
| 1 (línea base) | build de la imagen `antes`, captura de 9 archivos, Trivy, `composer install` en el worktree | **exit 0** — `CAPTURA_OK`, `TRIVY_HIGH_CRITICAL=0`, `T1_OK`, `vendor/bin/phpunit` presente |
| 2.1 (rojo) | el test falla con la constante nueva y el `FROM` viejo | **exit≠0** — `FAILURES! Tests: 11, Assertions: 34, Failures: 1` (falla `test_la_etapa_final_parte_de_la_base_corregida`) |
| 2.4 (verde) | los 11 tests en verde + Pint + digest viejo fuera de `docs/` | **exit 0** — `OK (11 tests, 34 assertions)`, Pint `PASS`, `T2_OK` |
| 3 | imagen nueva, comparación antes/después, Trivy de base y app, alcance | **exit 0** — sin diferencias, `TOTALES antes=0 base84=0 despues=0`, `OK (11 tests, 34 assertions)`, `T3_OK` |
| final | `git diff --check` + `red-team-fuzzer` + `universal-pattern-detector --with-semgrep` | **exit 0** — 0 ALTO, 0 MEDIO en ambos escáneres |

## Antes / después

| Medida | Antes (`91d4b747…`) | Después (`9444ab58…`) |
| --- | --- | --- |
| Tamaño de la imagen | 605.382.590 B (577,3 MiB) | 564.409.739 B (538,4 MiB) — **−40,9 MB (−6,8 %)** |
| Usuario | `""` (root) | `""` (root) — igual |
| EntryPoint / WorkDir / Healthcheck / Ports | `harden-octane-maxrequests.sh` · `/app` · `curl -fsS …/up` · 80/443/8000/2019 | idénticos |
| `php -v` | PHP 8.4.28 (cli) (ZTS) | PHP 8.4.28 (cli) (ZTS) — idéntico |
| `php -m` (diff) | — | **sin diferencias** (mismas extensiones) |
| FrankenPHP / PHP / Caddy | 1.13.6 / 8.4.28 / 2.11.9 | 1.13.6 / 8.4.28 / 2.11.9 — idéntico |
| `artisan --version` | Laravel Framework 13.42.0 | Laravel Framework 13.42.0 — idéntico |
| ini de CVE-2026-126714 | `99-security-cve-2026-126714.ini` presente | presente — idéntico |
| Permisos (`storage`, `bootstrap/cache`, `public`, `/data`, `/config`) | `www-data` 775 / 755 | idénticos |
| Arranque sin base de datos (rc) | 1 (espera MariaDB y cae) | 1 — **mismo comportamiento** |
| Extensiones y binarios del workflow | `WORKFLOW_OK` | `WORKFLOW_OK` |

## Trivy (0.74.0 con checksum, sin `--ignore-unfixed`, por socket de Docker)

| Imagen | HIGH/CRITICAL | Detalle |
| --- | --- | --- |
| **Base vieja** `…@sha256:91d4b747…` | **4** | CVE-2026-86144 (libxml2 2.13.9-r2), CVE-2026-101679, -101775, -101796 (mariadb-client/common 11.8.9-r0) — 7 hallazgos en os-pkgs |
| **Base nueva (REF84)** `…@sha256:9444ab58…` | **0** | os-pkgs y gobinary limpios |
| App **antes** `atencionvecino:antes-21nov` | 0 | alpine + composer-vendor + gobinary |
| App **después** `atencionvecino:despues-21nov` | 0 | ídem; **0 HIGH/CRITICAL nuevos** |

Ningún CVE objetivo (86144 / 101679 / 101775 / 101796 / 116587) queda en la base nueva ni en la app.
`gobinary` (FrankenPHP/go-jose, CVE-2026-116587) da 0 vulnerabilidades en ambas bases.

**Matiz que conviene saber:** la imagen de la app ya daba 0 HIGH/CRITICAL **antes** del cambio, porque
el `apk update && apk upgrade` del propio Dockerfile sube libxml2 y mariadb-client aunque la base
venga vieja. El cambio se ve en la **base**: 4 → 0. Es decir, el digest nuevo importa para quien
construya la base y para las imágenes que no hagan `apk upgrade` encima.

## Desvíos del plan (y por qué)

1. **Sin `COMPOSER_GH_TOKEN`** — el plan lo daba por bloqueante (`exit 3`). Comprobado: los dos
   paquetes del ecosistema (`muni-graneros/laravel-arcop-panel`, `muni-graneros/laravel-muni-shared`)
   son repos **públicos** de GitHub y no hay credential helper configurado, así que `composer install`
   funciona sin credenciales. `t1.sh` y `t3.sh` se ejecutaron **sin** secret de build; el Dockerfile
   ya lo tolera (`if [ -s /run/secrets/composer_gh_token ]`). No se leyó `.env`, `auth.json`, el
   almacén de `gh` ni se usó `gh auth token`.
2. **`git commit --only -- <rutas> -m "msg"`** (orden del plan) falla: después de `--`, git trata
   `-m` y el mensaje como *pathspec* (`ruta especificada '-m' no concordó…`). Se corrigió a
   `git commit --only -m "msg" -- <rutas>`. Sin cambio en el contenido del commit.
3. **`t3.sh`**: el `exit 3` por falta de token pasó a ser condicional, igual que en `t1.sh`.

## Fuera de alcance (no se tocó)

PHP 8.5 / REF85 · etapas `assets` y `composer` · workflows `imagen.yml` y `ci.yml` ·
`tests/Unit/ImagenDeProduccionTest.php` (valida forma, no valor) · registros fechados en `docs/**` ·
stack completo con compose y Redis (Docker aquí no crea redes) · push, PR y merge.

## Revisión del arquitecto

`claude-arquitecto.sh revisar base-digest-21nov` → **APROBADO-PROVISIONAL** (revisor `gemini`, ronda 1),
veredicto textual **APROBADO**: el plan se cumple, el ciclo TDD es el esperado (rojo `Failures: 1`,
verde `OK (11 tests)`), Trivy y los escáneres sin hallazgos, alcance y mensaje de commit correctos.
Revisión completa en `.superpowers/minimax/base-digest-21nov/revision-1.md`.

**Queda pendiente la confirmación** (`confirmar base-digest-21nov`) por límite del entorno: en la
cadena de esta sesión Codex, Copilot y Gemini-4-argon están sin cuota (enfriamiento de 22–28 min) y
MiniMax no se autoaprueba porque fue el constructor. El veredicto ya es APROBADO; lo que falta es la
firma de otro arquitecto. Sin confirmar no hay push ni merge (compuerta del hook).

## Pendiente para el arquitecto

- `confirmar base-digest-21nov` cuando un arquitecto de la cadena tenga cuota (o la sesión Claude,
  que revisa de todos modos).
- Push de `chore/claude-base-digest-20261121` y PR hacia `develop` (la evidencia local es la de este
  informe; el CI del PR repite `pruebas` e `imagen`).
- Aviso a César: la imagen **baja 41 MB**; no hay cambio de comportamiento, pero es un delta visible
  en el tamaño de la imagen publicada.
