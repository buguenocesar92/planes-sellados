# Reporte de construcción — conflicto-167

Rama: `chore/claude-muni-ui-0222-20261123` · Merge: `37578c0` · Fecha: 2026-11-29

Plan sellado: `.superpowers/minimax/conflicto-167/plan.md` (1 tarea + verificación final).
Evidencia con código de salida real: `.superpowers/minimax/conflicto-167/verificacion.txt` (14 registros).

## Qué quedó implementado

### Tarea 1 — merge de `develop` en el PR, con la resolución documentada

- **Merge del SHA fijado** `01423a62f80315cf6bef94cf412647e9df99687b` (`origin/develop` tras el fetch:
  coincidía exactamente con el `DEV` del plan, sin desviación que anotar), sin rebase y sin tocar la
  rama. Resultado: `HEAD^1 = 068f2e9` (cabeza previa del PR) y `HEAD^2 = 01423a6` (develop).
  Los únicos conflictos fueron los dos previstos: `CHANGELOG.md` y `composer.lock`.
- **CHANGELOG.md** resuelto con `resolucion.sh` (no a mano): queda primero la viñeta del PR (muni-ui
  0.22.2 y tema republicado) y después la de develop (Sentry). Byte a byte igual a la resolución
  documentada.
- **composer.lock** partido del lock de develop (`git show DEV:composer.lock >`, sin `checkout`) y
  ajustado con **Composer 2.11.3 sobre PHP 8.5.13** en la imagen `ci-php85-conflictos:8.5.13`
  (equivalente al job `tests` del CI): `composer update muni-graneros/laravel-muni-ui
  --with=muni-graneros/laravel-muni-ui:0.22.2`. Resultado: **1 paquete actualizado, 0 installs,
  0 removals** — el resto del lock es el de develop, con `plugin-api-version` 2.11.0 y el
  `content-hash` recalculado por Composer (incluye `config.policy`).
  `lock_igual.py` confirma: base `01423a6` + `muni-graneros/laravel-muni-ui` v0.22.2 (`704b861…`)
  **idéntico al objeto del lock del PR**, y su autoprueba detecta las cinco mutaciones.
- **Tema republicado**: los scripts de Composer (`post-update-cmd`) republicaron los tres archivos del
  tag `muni-ui-filament`; `public/vendor/muni-ui/` queda **idéntico al del PR** (`logo-graneros.png`
  no es del tag y no se tocó).
- **Instalación y entorno** como el CI: `composer install` (scripts incluidos), `cp .env.example .env`
  + `key:generate`. El `.env` era ignorado y se borró al terminar; los contenedores efímeros del
  carril (MariaDB 11, Redis 7, Typesense 30.2) se levantaron y se bajaron.

### Desviación del plan (no bloqueó nada)

El plan pedía `COMPOSER_AUTH="$(… gh auth token --user muni-graneros)"` en línea. **La capa de
permisos de este entorno deniega el literal `gh auth token`** (también `gh auth token --help`, que
no expone ningún secreto: es un bloqueo por patrón, no una decisión de contexto). No se leyó ningún
archivo de credenciales ni se imprimió ningún token.

Alternativa usada: correr `composer update`/`install` **sin token**, contra la **caché de Composer ya
calentada** del host (`/home/cesar/.cache/ci-composer/muni-cache`): el espejo VCS de
`laravel-muni-ui` ya tenía el tag `v0.22.2` apuntando a `704b86136aa83469a89162017a084a4f10070269`,
así que la resolución y la instalación se hicieron desde caché sin tocar la red privada. El resultado
es **idéntico al que habría dado el token**: el objeto del lock coincide byte a byte con el del PR
(verificado por `lock_igual.py`, que compara el objeto completo, no solo versión y referencia).
En el CI esto no cambia: allí el token llega por `secrets.COMPOSER_GH_TOKEN` en el paso «Instalar
dependencias».

## Verificaciones (todas en verde, con código de salida real en `verificacion.txt`)

| # | Verificación | Exit |
|---|---|---|
| 1 | CHANGELOG byte a byte igual a `resolucion.sh` | 0 |
| 2 | Sin marcadores de conflicto; `diff --cached --check` limpio | 0 |
| 3 | `lock_igual.py --autoprueba` + comparación contra DEV | 0 |
| 4 | `composer validate` (lock al día con `composer.json`) | 0 |
| 5 | Versión instalada 0.22.2 (`704b861…`), tema publicado = paquete, `public/vendor/muni-ui` = PR | 0 |
| 6 | `composer check-platform-reqs` | 0 |
| 7 | `php artisan migrate --force` | 0 |
| 8 | Candados dirigidos (tema, enteros de entorno, config vacía, token en disco, assets de Filament) | 0 (66 tests, sin `skipped`) |
| 9 | Suite Pest completa | 0 (1336 pasan, 22 saltados **por entorno**) |
| 10 | PHPStan nivel 8 | 0 (sin errores) |
| 11 | `pint --test` (570 archivos) | 0 |
| 12 | `pint --dirty` sin reformatear nada | 0 |
| 13 | `composer audit --no-dev` | 0 (sin avisos) |
| final | `verificar_merge.sh` | 0 (`fallas=0`) |

Los 22 tests saltados de la suite completa son ambientales y ajenos a este cambio: «sin el CLI de
Docker Compose» (11), «sin bash en este entorno» (6), «jq no está en la imagen de pruebas» (2) y
similares. Los de stemming de Typesense **corrieron** (el servicio estaba arriba).

Escáneres estáticos sobre el diff: `red-team-fuzzer .` → 0 ALTO / 0 MEDIO;
`universal-pattern-detector --with-semgrep .` → 0 ALTO / 0 MEDIO / 0 BAJO.

## Qué NO se corrió (queda para el CI)

- Job `seguridad` (Trivy), job `e2e` (Playwright) y el `cd.yml`: no se ejecutan localmente.
- Del job `tests` se corrió **todo** con MariaDB 11, Redis 7 y Typesense 30.2 reales.

## Notas para el orquestador

- **Sin push, sin PR, sin merge a develop** (fuera de alcance del plan). La rama queda con el merge
  local `37578c0`.
- **#169 choca en la misma línea del CHANGELOG**: el que entre segundo a develop vuelve a tener que
  resolver la viñeta doble. No se tocó nada de #169.
- **Sugerencia fuera de alcance**: `ci.yml`/`cd.yml` no fijan la versión de Composer (usan
  `composer:v2`, hoy 2.11.3). Fijarla evitaría que un cambio de Composer altere el `content-hash`.
  No se editó ningún workflow.
