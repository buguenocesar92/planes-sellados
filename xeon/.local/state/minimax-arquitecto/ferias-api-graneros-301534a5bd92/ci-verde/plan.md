# Plan: el CI de GitHub (runner xeon-ci) en verde

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Commit por tarea
`git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push, sin tocar `.claude/`.
Verificación con `2>&1 | tee -a .superpowers/minimax/ci-verde/verificacion.txt`: `make test`, PHPStan en el
contenedor, bats con PATH limpio, `npm run test:js`, y además los Playwright E2E como los corre el CI
(`.github/workflows/ci.yml`, job «Playwright E2E»; reproducirlos localmente con los mismos comandos del workflow).

PROHIBIDO para ponerlo verde: borrar tests, marcarlos skip, bajar aserciones o desactivar jobs del CI. Se arregla la
causa. Si la causa es del entorno del runner (no del repo), el test se adapta para detectar ese entorno SOLO si el
mismo test ya hace eso para otros casos, y se documenta.

## Evidencia
Logs del CI (PR #1, corrida 40249463890) ya descargados, sin colores:
- `.superpowers/minimax/ci-verde/log-121337962660.txt` (Pint + Pest)
- `.superpowers/minimax/ci-verde/log-121337962718.txt` (Playwright E2E)
En local estos tests salen como «skipped» (por eso no se vieron): en el CI sí corren.

## Tarea 1 — `CarpetasDeCacheEnElBuildTest` › «cada carpeta de caché viaja en git con su .gitkeep» (5 casos)
Leer el test y el log (~1379-1400). Lo más probable: faltan `storage/**/.gitkeep` versionados (el `.gitignore` o un
commit del clon los dejó fuera). Agregar los `.gitkeep` que el test exige con `git add -f` si el `.gitignore` los
tapa, y verificar con `git ls-files storage`.

## Tarea 2 — `HookPreCommitConPhpExcluidoTest` y `HookPrePushTest`
Leer los fallos en el log y la causa real (p. ej. el test arma un repo temporal y el hook depende de algo que en el
runner no existe: identidad git, `docker`, rama por defecto, `bash` en otra ruta). Arreglar el test o el hook según
corresponda, para que pase en el runner y en local.

## Tarea 3 — Playwright: «La página no quedó en modo dark» (accesibilidad en modo oscuro)
Leer `tests/e2e` (o donde estén) y el log. Encontrar por qué el panel no queda en modo oscuro en el CI (preferencia
`colorScheme` del contexto, `localStorage` de Filament `theme`, timing) y corregir la causa.

## Tarea 4 — Revisar el resto del log
Si en los logs aparece otro fallo no listado, corregirlo igual.

PLAN_LISTO
