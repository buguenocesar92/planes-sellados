# rrhh-graneros — base municipal al digest republicado el 21-nov

**Slug:** `base-digest-21nov` · **Rama:** `chore/claude-base-digest-20261121` · **Commit:** `e47419a`
**Base del carril:** `6087986` · **Revisión:** APROBADO (claude/opus, final, exit 0)

## Qué se hizo

Se sube la imagen base de producción al digest republicado de REF85 —misma etiqueta
`1.13.6-php8.5-2026.11`, otro digest— con el candado de referencia aprobado y el
fixture de digest mal formado alineados en el mismo commit.

| Archivo | Línea | Cambio |
|---|---|---|
| `Dockerfile` | 85 | `FROM …@sha256:ff1c091e…` → `…@sha256:c6719b5c…` |
| `tests/Unit/VersionDeFrankenPhpTest.php` | 83 | referencia aprobada → digest nuevo |
| `tests/Unit/VersionDeFrankenPhpTest.php` | 1380 | fixture «digest mal formado» → prefijo `c6719b5c` |

3 líneas, 2 archivos, un commit, sin atribución a IA, sin secretos ni cambios de
lógica. El digest se resolvió contra el registro, no se inventó:

```
Digest:    sha256:c6719b5c4c91daa99678b9a3965f2b7190a16c2d615eb52e684e536e24e2918c
```

`REF84` no aplica: este repo es PHP 8.5 (`Dockerfile:85`; `tests/Unit/MitigacionPhp2ShellTest.php:106-107`
exige `1.13.6-php8.5-`).

## Antes / después

Las dos imágenes se construyeron desde **árboles prístinos** (`git archive` del commit
base y de HEAD, con `vendor/` por hardlink porque `.dockerignore` no lo excluye a
propósito: la etapa de assets importa `vendor/muni-graneros`). El motivo: el commit
ya existía cuando se ejecutó el plan, así que el `Dockerfile` del checkout arrastra
el digest nuevo y construir «antes» desde él habría destruido la línea base.

| Medida | Antes (digest viejo) | Después (digest nuevo) | Diferencia |
|---|---|---|---|
| `frankenphp version` | `FrankenPHP v1.13.6 PHP 8.5.13 Caddy v2.11.9` | `FrankenPHP v1.13.6 PHP 8.5.13 Caddy v2.11.9` | idéntico |
| `php -v` (1.ª línea) | `PHP 8.5.13 (cli) (built: Nov 19 2026 14:32:49) (ZTS)` | `PHP 8.5.13 (cli) (built: Nov 19 2026 14:32:49) (ZTS)` | idéntico |
| `php -m` (37 extensiones) | — | — | **diff vacío** |
| Tamaño de la imagen | 843.561.004 B (804,5 MiB) | 802.524.646 B (765,3 MiB) | **−41.036.358 B (−39,1 MiB)** |
| `.Config.User` | `""` (root) | `""` (root) | idéntico |
| `.Config.WorkingDir` | `/app` | `/app` | idéntico |
| `.Config.Entrypoint` | `["/usr/local/bin/harden-octane-maxrequests.sh"]` | idem | idéntico |
| `.Config.Cmd` | `null` | `null` | idéntico |
| `.Config.Healthcheck` | `CMD-SHELL curl -fsS http://localhost:8000/up -o /dev/null \|\| exit 1` | idem | idéntico |
| CVE HIGH/CRITICAL (Trivy, imagen construida) | 0 | 0 | **nuevos = 0** |

Cadena de custodia (los logs de build dejan escrita qué base se bajó y qué imagen
salió; los `ID` coinciden con `docker images`):

| Log | Base que bajó | Imagen resultante | Etiqueta |
|---|---|---|---|
| `build-antes.log` | `sha256:ff1c091e…` (vieja) | `sha256:f39f0fd2d4e2…` | `rrhh-graneros:antes` |
| `build-despues.log` | `sha256:c6719b5c…` (nueva) | `sha256:095013ad32f4…` | `rrhh-graneros:despues` |

### Report Summary de Trivy (después)

```
┌─────────────────────────────────────────────────────────┬─────────────────┬─────────────────┬─────────┐
│                         Target                          │      Type       │ Vulnerabilities │ Secrets │
├─────────────────────────────────────────────────────────┼─────────────────┼─────────────────┼─────────┤
│ rrhh-graneros:despues (alpine 3.24.4)                   │     alpine      │        0        │    -    │
│ app/e2e/package.json                                    │    node-pkg     │        0        │    -    │
│ app/vendor/composer/installed.json                      │ composer-vendor │        0        │    -    │
│ app/vendor/rector/rector/vendor/composer/installed.json │ composer-vendor │        0        │    -    │
│ usr/local/bin/frankenphp                                │    gobinary     │        0        │    -    │
└─────────────────────────────────────────────────────────┴─────────────────┴─────────────────┴─────────┘
```

## Lo que sí cambió: la base, no la imagen final

Los cuatro CVE que corrige la republicación viven en la **imagen base**, y ahí sí
desaparecen (Trivy, HIGH/CRITICAL, sobre la base sola):

| Base | CVE HIGH/CRITICAL |
|---|---|
| `muni-php-runtime@sha256:ff1c091e…` (vieja) | 4 → `CVE-2026-86144` (libxml2, HIGH), `CVE-2026-101679`, `CVE-2026-101775`, `CVE-2026-101796` (mariadb-client / mariadb-common) |
| `muni-php-runtime@sha256:c6719b5c…` (nueva) | **0** |

Que la imagen construida salga con 0 CVE HIGH/CRITICAL **con las dos bases** no es
casualidad: el `Dockerfile:108` hace `apk update && apk upgrade` sobre la base, y esa
capa ya parchea libxml2 y mariadb-client con cualquiera de los dos digests. El valor
del cambio está en que la base republicada sale limpia de fábrica —la usan otros
sistemas del ecosistema— y en que la imagen de este repo pesa 39 MiB menos.

## Verificación

Todo con `verificar.sh base-digest-21nov <tarea|final> '<comando>'`; salida y código
real en `.superpowers/minimax/base-digest-21nov/verificacion.txt`.

| Tarea | Comando | Código |
|---|---|---|
| 1 | `docker buildx imagetools inspect …:1.13.6-php8.5-2026.11` (digest REF85) | 0 (`sha256:c6719b5c…`) |
| 1 | `git grep -n "ff1c091e" 6087986` (inventario) | 0 (3 líneas: `Dockerfile:85`, test `:83`, test `:1380`) |
| 1 | `docker build -t rrhh-graneros:antes .` (árbol `git archive` de la base) | 0 |
| 1 | captura de los 7 artefactos `*-antes.txt` | 0 |
| 1 | aceptación: 7 artefactos + informe Trivy válido + `PHP 8.5.13` + árbol limpio | 0 (`T1_OK`) |
| 2 | `pest tests/Unit/VersionDeFrankenPhpTest.php` (**rojo**, con el `Dockerfile` en la base) | 1 → esperado (3 failed, 32 passed) |
| 2 | `pest` de los 4 archivos del plan contra MariaDB 11 (verde) | 0 (49 passed, 40 warnings, 0 failed) |
| 2 | `git grep -n "ff1c091e"; echo "rc=$?"` | 0 (`rc=1`, sin coincidencias) |
| 2 | `git grep -c "c6719b5c…"` | 0 (`Dockerfile:1`, `tests/Unit/VersionDeFrankenPhpTest.php:1`) |
| 2 | aceptación: diff contra `6087986` = `Dockerfile` (1 línea, `:85`) + test (2 líneas) | 0 (`T2_OK`) |
| 3 | `docker build -t rrhh-graneros:despues .` (árbol `git archive` de HEAD) | 0 |
| 3 | captura de los 7 artefactos `*-despues.txt` | 0 |
| 3 | diff `php -m`, `php -v`, `frankenphp`, `inspect` | 0 (vacío) |
| 3 | `comm -13 cves-antes.txt cves-despues.txt` + ausencia de los 4 CVE | 0 |
| final | `git diff --check 6087986..HEAD` | 0 (sin salida) |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO; 2 archivos analizados) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 0 BAJO; **0 archivos analizados**) |

El test rojo falló exactamente en los tres casos que el plan anticipaba: «ninguna
referencia activa apunta a una serie de FrankenPHP…», «la imagen base del Dockerfile
de producción es una referencia aprobada» y «el candado acepta la imagen base de
producción fijada por digest». Se reprodujo revirtiendo **solo** el `Dockerfile` a la
base (`git restore --source=6087986 --worktree -- Dockerfile`, sin tocar el índice
compartido) y restaurando después; el árbol quedó limpio.

**Salvedad honesta sobre el escáner:** `universal-pattern-detector` salió con 0
hallazgos pero con **0 archivos analizados** — su heurística es de código y el diff
no trae código (una línea de `Dockerfile` y dos de datos de test). El que sí cubrió
el diff fue `red-team-fuzzer`, con 2 archivos analizados y 0 hallazgos. Ninguno de
los dos prueba ausencia de vulnerabilidades.

## Notas del entorno (no del cambio)

- **La suite Feature necesita MariaDB.** Con SQLite, los tests de
  `CandadosDelEcosistemaTest` mueren en la migración
  `2026_08_18_120000_create_personas_table.php:83` (`REGEXP_REPLACE` no existe en
  SQLite). Se usó el arnés que prescribe el plan (`/tmp/base-digest-21nov/pest-mariadb.sh`):
  MariaDB 11 efímero en el puerto 6421 de `127.0.0.1`, credenciales de prueba del CI
  (no son secretos) y `APP_KEY` generado al vuelo, sin guardarlo.
- **40 avisos de PHPUnit, no fallos** (`file_get_contents(…/.env)`: este worktree no
  tiene `.env`). Los 49 tests pasan igual.
- El worktree no trae `tools/dev/test-aislado.sh` y `make test` exige el compose
  levantado: por eso el arnés replica el job de Pest de `.github/workflows/ci.yml:42-69`.

## Fuera de alcance (por plan)

`node:24-alpine` y `composer:2`; los comentarios del `Dockerfile` (incluido el
«PHP 8.5.12» de la línea 131, desactualizado); `Dockerfile:209-252`;
`docker/docker-entrypoint.prod.sh`; `docker/*.ini`; los workflows; REF84; cualquier
cambio de lógica, dependencias o `composer.lock`.

**Push, PR y merge: no se hicieron** (fuera de alcance por plan). El commit `e47419a`
queda local en `chore/claude-base-digest-20261121`.
