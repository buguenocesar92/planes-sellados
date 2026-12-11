# ferias-api-graneros — `api-carga`

**Fecha:** 2026-11-10 · **Rama:** `bugfix/claude-api-carga-20261110` · **Base:** `56e955c`
**Estado:** el plan está **completo y verificado**, con **APROBADO-PROVISIONAL** de Codex
(ronda 3, `revision-3.md`: «No encontré hallazgos. La corrección de la ronda anterior está
aplicada y el diff cumple el plan»). La confirmación la hace otro arquitecto. **Sin push, merge,
PR ni despliegue:** el plan los deja fuera de alcance y la aprobación provisional no los autoriza.

Worktree `~/Dev/muni/.worktrees/api-carga-20261110`. Plan sellado
`.superpowers/minimax/api-carga/plan.md` (2 tareas). Diff completo desde la base:
8 archivos, +637 −161, 2 commits.

## Qué se pidió

Que la API aguante la apertura de inscripciones: Octane con workers configurables (venían fijos en
2 y con dos peticiones lentas a Firestore se bloqueaba la API entera) y el catálogo público en
caché corta, con invalidación al escribir el espejo.

## Qué se hizo

| Tarea | Commit | Qué cambió |
|---|---|---|
| Octane configurable | `d795cfb` | `docker/argumentos-octane.sh` (nuevo) arma `--workers`/`--max-requests` desde `OCTANE_WORKERS`/`OCTANE_MAX_REQUESTS` (defectos 6 y 500) y **rechaza** lo que no sea un entero positivo; el entrypoint lo invoca y el compose hace llegar las variables, porque el `.env` del host no llega al shell del entrypoint. |
| Catálogo en caché | `9d9e802` | `FirestoreRest` lee el catálogo una vez (20 s fresco / 60 s máximo) y lo sirve desde `Cache::flexible`; los filtros y la paginación quedan **fuera** de la caché, para que la clave no dependa de lo que manda el cliente. Lo que se cachea es la lista ya proyectada a lo público: a Redis no llega PII. Las seis escrituras del espejo invalidan la caché en un `finally`, **después** de escribir. |

## Lo que corrigieron las revisiones

| Ronda | Hallazgo | Corrección |
|---|---|---|
| 1 (Codex) | La invalidación se quedaba solo con el valor: la marca interna de `Cache::flexible` sobrevivía y un refresco diferido pendiente podía repoblar la caché | `olvidarCatalogo()` olvida **las dos** claves (valor y marca `illuminate:cache:flexible:created:`). Hay un test que lo demuestra: con el arreglo ausente, el refresco pendiente repuebla la caché (rojo registrado). |
| 1 (Codex) | El test solo contaba lecturas de `inscripciones_publicas`: no veía que se volviera a consultar `ferias` ni los contadores | El test cuenta **cada** colección y el contador, y bloquea las peticiones no declaradas (`preventStrayRequests`). |
| 1 (Codex) | El commit usaba `perf(...)`, tipo que el protocolo del repo no admite | Rebautizado a `fix(catalogo): …`. |
| 2 (Codex) | `${VAR:-defecto}` convierte una variable **explícitamente vacía** en el defecto, en vez de rechazarla como exige el plan | El script usa `${VAR-defecto}`: vacía se rechaza, ausente toma el defecto. Los dos casos vacíos están en el dataset del test (rojo registrado). |

## Verificación (`.superpowers/minimax/api-carga/verificacion.txt`)

- Tarea 1: `tests/Unit/ArgumentosOctaneTest.php` → 17 passed (incluye los rechazos por valor inválido).
- Tarea 2: `tests/Unit/Ferias/CatalogoEnCacheTest.php` → 7 passed; `tests/Unit/Ferias` + `tests/Feature/Ferias` → 2022 passed, 15 skipped (omitidos por falta del emulador, no por el cambio).
- Final: suite completa → **3152 passed, 20 skipped**; PHPStan nivel 8 → sin errores; Pint → verde; `sh -n` de los dos scripts → limpio; `red-team-fuzzer` → 0 ALTO (4 MEDIO preexistentes, ninguno en el diff); `universal-pattern-detector --with-semgrep` → 0 ALTO, 0 MEDIO (133 BAJO preexistentes).

## Qué NO se hizo (fuera del alcance del plan)

- `config/queue.php`, `docker/supervisord.conf` y el servicio `worker` del compose: los resuelve el
  plan `api-unicidad` en otra rama (aquí no se tocaron).
- Cachear las lecturas del alta (`espejo`, `feria`, contador): deciden apertura y cupo.
- Push, PR, merge, despliegue, migraciones y Telegram: nada salió del worktree.
