# deps — integración de los PR aplicables de dependabot (#38) en laravel-muni-ui

Rama `bugfix/claude-deps-20261128` desde `origin/develop` (89602e9). Solo local: sin push, PR ni CI.

## Qué pedía esta ronda

`revision-2.md` no contiene un hallazgo sobre el cambio: el revisor (Codex) no pudo leer **ni un archivo** — su
sandbox falla con `bwrap: No permissions to create a new namespace` — y devolvió `CAMBIOS` sin llegar a contrastar
plan, diff ni verificaciones. `revision-1.md` dice lo mismo. No hay, por tanto, un defecto de código que corregir.

Esta ronda **reconstruyó la evidencia desde cero** contra los criterios de aceptación del plan y comprobó, además,
todo lo que el plan daba por hecho: que el lock commiteado es el que npm genera, que `npm ci` instala lo
prometido, que el catálogo sigue al día y que el bump de axe-core no cambia el veredicto de accesibilidad.

## Qué cambió (nada nuevo respecto a la ronda 1)

Un solo PR de dependabot: **#38** (`dependabot/npm_and_yarn/develop/menores-e834385350`), reaplicado sobre la base
actual (su lock venía de un develop viejo y chocaba con el bump de seguridad ya aprobado).

| Archivo | Cambio |
|---|---|
| `package.json` | `axe-core` 4.14.0 → 4.14.1 |
| `package-lock.json` | `axe-core` 4.14.0 → 4.14.1 |
| `demo/catalogo/package.json` | `axe-core` 4.14.0 → 4.14.1, `playwright` 1.65.0 → 1.65.1 |
| `demo/catalogo/package-lock.json` | `axe-core` 4.14.1, `playwright` 1.65.1, `playwright-core` 1.65.1 |

Los cuatro archivos son **idénticos byte a byte** al contenido del PR #38: `git diff --exit-code FETCH_HEAD HEAD`
sobre los cuatro sale vacío. Sin saltos de versión mayor y sin bumps colaterales: `alpinejs` y `@alpinejs/focus`
siguen en 3.17.5 porque no hay versión más nueva publicada de ninguno de los cuatro paquetes.

## Commits

- `e5c1cac` — `chore(deps): actualiza axe-core a 4.14.1 (#38)`
- `b9529ff` — `chore(deps): actualiza axe-core a 4.14.1 y playwright a 1.65.1 en el catálogo (#38)`

Cada commit toca solo los dos archivos que su tarea permite. Mensajes en español, sin atribución a IA. Sin push.

## Verificación de esta ronda (`.superpowers/minimax/deps/verificacion.txt`, 32 bloques, todos cerrados)

| Tarea | Verificación | Resultado |
|---|---|---|
| 1 | test rojo contra la base: `axe-core >= 4.14.1` en manifiesto y lock | exit 1 (detecta el faltante) |
| 1 | test verde: el mismo sobre el estado final | exit 0 |
| 1 | `sin-mayores.sh` sobre `./package-lock.json` | 1 cambio, 0 saltos mayores |
| 1 | `npm audit --omit=dev --audit-level=high` | 0 vulnerabilidades |
| 1 | `npm install --package-lock-only` + `npm ci` | el lock no cambia (reproducible) y se instalan 4.14.1 |
| 2 | test rojo contra la base: `axe-core`/`playwright`/`playwright-core` | exit 1 |
| 2 | test verde: el mismo | exit 0 |
| 2 | `sin-mayores.sh` sobre `demo/catalogo/package-lock.json` | 3 cambios, 0 saltos mayores |
| 2 | `npm audit --omit=dev --audit-level=high` | 0 vulnerabilidades |
| 2 | `npm install --package-lock-only` + `npm ci` | el lock no cambia y se instalan 4.14.1 / 1.65.1 / 1.65.1 |
| final | `npm audit` raíz y catálogo | 0 vulnerabilidades |
| final | `git diff --exit-code FETCH_HEAD HEAD` (4 archivos) | idénticos al PR #38 |
| final | comparación paquete por paquete base / PR / final | las 7 entradas del PR quedan **iguales** |
| final | gate del CI «el catálogo está al día» | `demo/catalogo.html` se regenera idéntico |
| final | `cd demo/catalogo && npm run verificar` | axe sin violaciones serias en ambos temas; 12 interacciones sin fallas |
| final | reja de a11y con axe-core 4.14.0 vs 4.14.1 | **veredicto idéntico** (mismas 4 combinaciones fallan) |
| final | `vendor/bin/pest` | 28 skipped, 1561 passed (7597 aserciones), exit 0 |
| final | `red-team-fuzzer .` | 0 alto, 0 medio |
| final | `universal-pattern-detector --with-semgrep .` | 0 alto, 0 medio, 0 bajo |

`comprobar-entrega.sh` sale 0: cada tarea del plan tiene su bloque en verde, los dos escáneres salieron con 0 y no
queda nada sin commitear.

## Lo que se comprobó por el camino (fuera del plan, pero del mismo cambio)

- **Gate del CI «El catálogo está al día»**: `php demo/catalogo/build.php` con el alpine del lock nuevo regenera
  `demo/catalogo.html` byte a byte igual (`git diff` vacío). El lock no altera el catálogo.
- **Reja de a11y**: `scripts/a11y-check.py` (el único consumidor de `axe-core` del repo) da **exactamente el mismo
  veredicto** con axe-core 4.14.0 (base) que con 4.14.1 (nuevo): fallan las mismas 4 combinaciones demo×tema. Las
  fallas son **preexistentes** (contraste 1.80:1 en `demo/catalogo.html` y 3 violaciones «serious») y el CI no
  corre ese script, así que no bloquean nada.
- **Suite Pest**: verde con el cambio — 28 skipped, 1561 passed, 0 fallos. Los 28 skipped son los que el propio
  repo salta a propósito cuando no hay `.venv-a11y` («se SALTA —no se finge—»), que es el estado real del CI.

## Hallazgos del entorno (ajenos a este cambio)

1. `npm run a11y:instalar` crea `.venv-a11y`, cuyos symlinks apuntan a `/usr/bin/python3.14`. El guard de
   `claude-arquitecto.sh` aborta la revisión con «enlace simbólico fuera del repo». Se eliminó el venv tras usarlo.
2. El `.venv-a11y` del checkout principal (`/home/cesar/Dev/muni/laravel-muni-ui`) está **roto**: se creó con
   Python 3.12 y el sistema ya solo tiene 3.14, así que `import playwright` falla. Hay que rehacerlo con
   `npm run a11y:instalar`.
3. Con `.venv-a11y` presente pero sin los navegadores de Playwright (Firefox no lo instala `a11y:instalar`, que
   solo baja Chromium), 18 pruebas de Pest fallan. **No es culpa del bump**: esas pruebas se saltan a propósito
   cuando no hay venv («se SALTA —no se finge—», así lo dice el propio test). Sin el venv la suite queda verde.
4. Las revisiones 1, 2 y 3 del arquitecto fallaron por el sandbox del revisor (`bwrap`), no por el cambio. La ronda
   4 se lanzó con `ARQUITECTO_CADENA=minimax` para esquivar el sandbox de Codex.

## Fuera de alcance respetado

Sin push, PR ni CI; sin saltos mayores; sin tocar código de aplicación, tests ni workflows; sin `git stash`; sin
cambiar de rama; `plan.md` y `revision-*.md` sin tocar (las revisiones las escribe el propio arquitecto).

## Riesgo residual

- `scripts/a11y-check.py` fija `AXE_VERSION = "4.10.2"` para la descarga de respaldo desde el CDN. Con
  `axe-core` 4.14.1 instalado la reja usa el local (el script prioriza el instalado) y la descarga queda solo como
  respaldo; la constante ya estaba desalineada antes de este cambio. No se tocó por estar fuera de alcance.
- La suite Feature y las que piden MariaDB las corre el pipeline externo: quedan pendientes de esa corrida.
