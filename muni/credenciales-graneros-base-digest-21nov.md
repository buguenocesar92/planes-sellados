# base-digest-21nov — informe

**Objetivo:** subir en el `Dockerfile` la base municipal `muni-php-runtime`
`1.13.6-php8.5-2026.11` al digest republicado el 21-nov
(`sha256:c6719b5c…`), que trae libxml2 y mariadb-client al día, sin cambiar
PHP, FrankenPHP ni la lógica de la app.

**Repo:** `muni-graneros/credenciales-graneros` · **Rama:** `chore/claude-base-digest-20261121`
**Base:** `6c9aea0` · **Commit:** `07533cd` — *chore(imagen): sube la base muni-php-runtime al digest del 21-nov*
**Estado:** 4/4 tareas del plan en verde · push/PR/merge los hace el arquitecto.

## Qué cambió

| Archivo | Cambio |
| --- | --- |
| `Dockerfile` | 1 línea (línea 52): el digest del `FROM` de la etapa final |

Nada más. `git log -1 --stat` contra la base: solo `Dockerfile | 2 +-`
(1 inserción, 1 borrado). `git diff --check` sin salida.

```
-FROM ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-2026.11@sha256:ff1c091ee84f4ada274d87cbd0bc2d1a89006b3cb7ead95887f91df01da29501
+FROM ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-2026.11@sha256:c6719b5c4c91daa99678b9a3965f2b7190a16c2d615eb52e684e536e24e2918c
```

La etiqueta no cambia; la variante es `php8.5` (no se usa REF84, que es 8.4).
El digest viejo **no queda en ningún archivo** del repo (verificado con
`git grep -n ff1c091e` → sin coincidencias después del cambio).

## Verificación (códigos de salida reales, en `.superpowers/minimax/base-digest-21nov/verificacion.txt`)

| Tarea | Qué se comprobó | Resultado |
| --- | --- | --- |
| 1 (línea base) | `docker build` de la imagen `antes` + 7 capturas (`antes-*.txt`) + árbol limpio | **exit 0** — build exit 0, 7 archivos, `git status --porcelain` vacío |
| 2 (rojo) | el digest nuevo **no** está en el `Dockerfile` | **exit 1** (el comando falla, como debe) — `verificar.sh --rojo` exit 0 |
| 2 (verde) | digest nuevo presente, digest viejo ausente, `git diff --check` | **exit 0** — `Dockerfile \| 2 +-`, `1 file changed` |
| 2 (extra) | las 3 aserciones del test sobre la referencia, replicadas con el PHP 8.5.13 de la imagen | **exit 0** — serie OK, variante php8.5 OK, referencia completa con digest OK, fijada por digest OK |
| 3 | imágenes `antes`/`despues`: `php -v`, `php -m`, config de imagen, CVE nuevos, CVE-2026-116587 | **exit 0** — sin diferencias; `comm -13` vacío |
| 3 (extra) | Trivy de la **base** vieja vs la nueva | **exit 0** — base vieja 4 HIGH/CRITICAL, base nueva 0 |
| final | `git diff --check HEAD~1 HEAD` + `red-team-fuzzer .` + `universal-pattern-detector --with-semgrep .` | **exit 0** — 0 ALTO, 0 MEDIO en ambos escáneres |

## Antes / después

| Medida | Antes (`ff1c091e…`) | Después (`c6719b5c…`) |
| --- | --- | --- |
| `frankenphp version` | FrankenPHP v1.13.6 PHP 8.5.13 Caddy v2.11.9 | idéntico |
| `php -v` | PHP 8.5.13 (cli) (built: Nov 19 2026 14:32:49) (ZTS) | idéntico |
| `php -m` (diff) | — | **sin diferencias** (41 extensiones: pdo_mysql, pcntl, opcache, redis, zip, gd, intl, sodium…) |
| Tamaño de la imagen | 561.572.530 B (535,6 MiB) | 520.538.210 B (496,4 MiB) — **−39,1 MiB (−7,3 %)** |
| Usuario | `""` (root) | `""` (root) — igual |
| `WORKDIR` | `/app` | `/app` — igual |
| `ENTRYPOINT` | `["/usr/local/bin/harden-octane-maxrequests.sh"]` | igual |
| `CMD` | `null` | `null` — igual |
| `HEALTHCHECK` | `curl -fsS http://localhost:8000/up` (30s/5s/20s/3) | igual |
| HIGH/CRITICAL de la **imagen de app** | 0 (`antes-cves.txt`) | 0 (`despues-cves.txt`) |
| HIGH/CRITICAL de la **base** | **4** (`base-viejo-cves.txt`) | **0** (`base-nuevo-cves.txt`) |

## CVE que desaparecieron (`comm -23`)

- **Imagen de app**: `comm -23 antes-cves.txt despues-cves.txt` → **vacío**. Ya daba 0
  HIGH/CRITICAL antes del cambio, porque el `apk update && apk upgrade` del propio
  `Dockerfile` sube libxml2 y mariadb-client aunque la base venga vieja.
- **Base** (aquí está el cambio real): `comm -23 base-viejo-cves.txt base-nuevo-cves.txt`
  → los 4 desaparecen —
  - `CVE-2026-86144` — libxml2 2.13.9-r2 → 2.13.9-r3 (HIGH: information disclosure / SSRF / DoS)
  - `CVE-2026-101679` — mariadb-client / mariadb-common 11.8.9-r0 → 11.8.10-r0 (DoS por varios protocolos)
  - `CVE-2026-101775` — mariadb-client / mariadb-common (modificación de datos no autorizada por replicación)
  - `CVE-2026-101796` — mariadb-client / mariadb-common (toma de control completa por replicación)

`CVE-2026-116587` (go-jose en el binario de FrankenPHP) **ausente** en la base nueva y
en la imagen nueva: verificado con `grep -q` sobre `despues-trivy.txt` y `base-nuevo-trivy.txt`.

## La arnés de tests no corre aquí (declarado, como permite el plan)

Este worktree **no tiene `vendor/`** y el plan prohíbe explícitamente `composer install`
("Fuera de alcance"), así que **la suite Pest no se ejecutó localmente**: la evidencia de
`tests/Unit/MitigacionPhp2ShellTest.php` es el job **`Pint + Pest`** del CI del PR, que
repite los 14 tests.

Como evidencia complementaria se replicaron **exactamente las tres aserciones** que ese
test hace sobre la referencia de la base (serie ≥ 1.13.6, variante `php8.5` y digest
fijado con 64 hexadecimales), con la **misma lógica de extracción** del test (última
instrucción `FROM` no comentada) y con el **PHP 8.5.13 de la imagen construida**: las
cuatro salen OK con el digest nuevo (`verificacion.txt`, tarea 2). El resto del archivo de
test (ini de mitigación, entrypoints, que ninguna etapa vuelva a la imagen de fábrica)
no depende del valor del digest.

## Desvíos del plan

Ninguno. Se siguió el plan al pie de la letra: `Dockerfile` línea 52 y nada más; las
comparaciones de la Tarea 3 dieron idénticas; no hizo falta tocar nada para compensar.

Salvedades de entorno, resueltas sin salir del plan:
- **Trivy** con el comando del plan (`aquasec/trivy:latest` por socket de Docker, sin
  `--ignore-unfixed`) y la base de datos de vulnerabilidades cacheada en el volumen
  `trivy-cache`.
- **Salidas de las capturas** en `/tmp/base-digest-21nov/` (fuera del repo, como pide el
  plan). Los scripts auxiliares de la corrida (`build-antes.sh`, `build-despues.sh`,
  `chequeo-base.php`) quedan ahí, no en el repo.

## Fuera de alcance (no se tocó)

Los comentarios del `Dockerfile` y toda línea distinta de la 52 · las etapas `assets`/`composer` ·
el `RUN apk add` y el `apk upgrade` · `tests/Unit/MitigacionPhp2ShellTest.php` y sus constantes
(`SERIE_DE_LA_BASE_CORREGIDA` sigue en `1.13.6`) · `.github/workflows/*` · `docker-compose*.yml` ·
`docker/*` · `README.md` · `docs/*` · `composer.json/lock` · `package*.json`. No se agregó un test
que duplique el digest (el propio test lo prohíbe). No se usó REF84. No se hizo
`composer install`/`composer update` ni se cambió ninguna dependencia. No hay push, PR ni
despliegue: los hace el arquitecto.

## Pendiente para el arquitecto

- `claude-arquitecto.sh revisar base-digest-21nov` (la evidencia ya está en `verificacion.txt`).
- Push de `chore/claude-base-digest-20261121` y PR hacia `develop`; el CI repite `Pint + Pest`.
- Aviso a César: la imagen **baja 39 MiB** y la base deja de arrastrar 4 CVE HIGH/CRITICAL.
  No hay cambio de comportamiento de la app.
