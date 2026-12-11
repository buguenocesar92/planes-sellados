# Anexo — ronda 2: alcance del carril y escáneres

Carril: `fapi-ci-sin-xeon-r2` · Worktree: `/home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon`
Revisión que se corrige: `revision-2.md` (Codex, 2 puntos).

## Punto 1 — «sacar ambos cambios de este carril»

La revisión 2.markó dos cambios que el plan de este carril no contempla:

- `.github/workflows/desplegar.yml:204-205` (el `environment: produccion` del job que instala)
- `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`

Los dos son **del otro carril** (`fapi-ci-sin-xeon-r3`, aprobado en su ronda 3: «el job `desplegar`
ahora declara `environment: produccion`»). El plan de r3 dice que la rama de publicación es
`bugfix/claude-ci-sin-xeon-20261210` con HEAD `610c2ae` (PR #146 → `develop`), que lleva los dos
cambios juntos: el del Xeon (`41f8bdc`) y el del `environment` (`f832cf0`).

El problema: los dos carriles comparten rama y worktree, así que el diff del carril r2 (base
sellada `48c1059` → HEAD) contenía también el trabajo de r3. Deshacerlo en la rama de
publicación habría borrado un cambio ya aprobado (y con él, la garantía de que cada instalación
en producción pase por el environment `produccion`).

**Qué se hizo en su lugar: el carril se revisa aislado, sin tocar la rama de publicación.**

- Rama nueva `bugfix/claude-ci-sin-xeon-r2-20261210`, desde la base sellada `48c1059`, con el
  cambio del Xeon y su test (`82594d3`). El contenido de `desplegar.yml` es byte a byte el
  mismo que tenía antes de que r3 lo tocara (blob `bf28762`): el job `desplegar` queda
  idéntico a la base, como pide el plan.
- La rama de publicación `bugfix/claude-ci-sin-xeon-20261210` **no se toca**: sigue en
  `610c2ae` con los dos cambios, lista para el PR #146.
- El diff de este carril ahora es exactamente el alcance del plan: los cuatro workflows de
  `.github/` y `tests/Unit/CiSinXeonTest.php`. Queda registrado en `verificacion.txt`:
  `ALCANCE_OK: el diff solo toca .github/ y tests/Unit/CiSinXeonTest.php`.

## Punto 2 — el detector universal analizaba 0 archivos

La revisión 2 vio `0 archivos analizados` en `universal-pattern-detector` y pidió repetirlo
sobre el diff actual con análisis efectivo de los archivos modificados.

Causa medida (no es un fallo del escáner):

- El escáner solo analiza `.php .ts .js .jsx .tsx .py .go .rs` (`EXTENSIONES_SOPORTADAS` en
  `/usr/local/bin/universal-pattern-detector:1586`). El diff de este carril son cuatro
  workflows YAML y un test.
- Y excluye por ruta `tests/` (`EXCLUIR_RUTAS`, línea 937): los tests no son «smells de
  diseño».
- Antes, además, la corrida usaba la base por defecto (`59f2ef1`), que ya no era la base del
  carril.

**Qué se registró** (todos con salida 0):

| Comando | Resultado |
|---|---|
| `red-team-fuzzer --base 48c1059 .` | diff contra 48c1059 · **5 archivos analizados** · 0 hallazgos |
| `HOME=... universal-pattern-detector --with-semgrep --base 48c1059 .` | diff contra 48c1059 · 0 archivos (YAML + `tests/`: por diseño del escáner) |
| `HOME=... universal-pattern-detector --with-semgrep tests/Unit/CiSinXeonTest.php` | **1 archivo analizado** · 0 hallazgos |
| `actionlint` sobre los cuatro workflows | sin salida, exit 0 (el análisis efectivo del YAML) |
| `comprobar-sin-xeon.py` + `! git grep -niE "RUNNER_CI|xeon" -- .github` | `SIN_XEON_OK`, exit 0 |

## Lo que sigue pendiente del arquitecto (no es de este carril)

- La rama de publicación `bugfix/claude-ci-sin-xeon-20261210` sigue en `610c2ae` con los dos
  cambios; el PR #146 es del arquitecto.
- El carril `fapi-ci-sin-xeon-r3` (aprobado) se revisa sobre el diff de esa rama; si se vuelve
  a revisar con este worktree en la rama nueva, su diff no mostraría el `environment`.
