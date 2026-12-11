# configsync — cierre (5-dic-2026)

```
Repo: configsync (buguenocesar92/configsync, privado, rama por defecto main)
Estado inicial: rama local `plan/configsync-w2-2026-10-20`, SIN publicarse y SIN commits:
  el trabajo real estaba en el working tree (10 archivos modificados + 3 nuevos sin trackear),
  mientras `main`, `develop` y la propia rama apuntaban al mismo commit (efbf254).
  La rama `plan/*` además la rechaza el gate local de nombres (solo feature/bugfix/hotfix/release).
  CI: la del repo no arrancaba (ver abajo), y ya fallaba antes de este trabajo.
Qué hice: publiqué el trabajo en `feature/validar-manifiesto-y-gate-ci` (5 commits), abrí el PR #5
  a `develop` y verifiqué localmente las cuatro puertas del CI. NO se pudo dejar la CI en verde:
  el job de GitHub Actions no arranca por un problema de facturación de la cuenta (no del código),
  así que el PR queda abierto y no hay merge ni release.
PR: #5 https://github.com/buguenocesar92/configsync/pull/5   Merge develop: (no hubo)   Release main: (no hubo)
CI: ROJA por entorno, no por código. Evidencia literal (anotación del check run, run 47600907276,
  job 145928670312): "The job was not started because recent account payments have failed or your
  spending limit needs to be increased. Please check the 'Billing & plans' section in your settings".
  El job termina en 1-2 s con `steps: []` y sin runner asignado; por eso no hay log.
  Comprobado que NO es este PR: (a) el run de `feature/claude-free` de las 02:07 UTC, anterior a mi
  push y con el workflow de `main` sin tocar desde el 20-oct, falla con el MISMO mensaje;
  (b) una sonda mínima (un paso, `echo hola`) falla igual; (c) `ubuntu-24.04` sí resuelve runner
  hoy en la misma cuenta (hefesto-portal, 02:23 UTC); (d) otros repos personales de la misma
  cuenta corrieron hosted runners con éxito a las 02:16, 02:23 y 02:49.
  Local, en verde: `bash tests/run.sh` -> exit 0, 432 aserciones, "Todo verde.";
  `shellcheck -S style` (producción) y `-S warning` (tests) limpios; `bash -n` limpio;
  `gitleaks detect` v8.18.4 (la misma versión que usa el CI) -> "no leaks found" sobre el
  historial y también en modo `--no-git`; el pre-push local (strix-guard) pasó en cada push.
Producción: no despliega desde GitHub (el único workflow es `ci.yml`). El "despliegue" de esta
  herramienta es `systemd/install.sh`, que se corre a mano en cada equipo para instalar el timer
  que sincroniza la configuración entre el Xeon y el ThinkPad. En esta máquina no hay unidad
  instalada (`configsync.timer` no-found) ni binario en `~/.local/bin`, así que no hay nada que
  verificar ni que desplegar: el cambio no altera el formato de los archivos que viajan.
Qué quedó a medias:
  - La CI en verde, el merge a `develop` y la release a `main` quedan pendientes, y solo por la
    facturación de Actions de la cuenta. Se desbloquea en "Billing & plans" de la cuenta
    (pago o límite de gasto) y luego se cierra el PR #5 tal cual: no hay que tocar el código.
  - El historial de la rama tiene tres commits de diagnóstico ("sonda temporal", "usar la
    etiqueta de runner vigente" y "dejar el workflow como estaba") que se cancelan entre sí:
    el diff final contra `develop` es solo el trabajo. No se reescribió porque la rama ya
    estaba publicada y no se fuerza un push.
  - El checkout principal (`~/Dev/personal/configsync`) conserva la copia original del trabajo
    sin commitear (los mismos 10 modificados y 3 nuevos). No se limpió: el contenido ya está
    publicado en la rama y en el PR, pero borrar el árbol de trabajo de otra sesión sin que
    César lo pida no corresponde. La rama local `plan/configsync-w2-2026-10-20` sigue ahí,
    sin publicar (el gate rechaza `plan/*`).
```

Estado final verificado (worktree `/home/cesar/ai-worktrees/configsync-w2`, rama
`feature/validar-manifiesto-y-gate-ci`, HEAD `460ba8d`):

- `bash tests/run.sh` -> **exit 0**, 432 aserciones, "Todo verde."
- `shellcheck -S style -x -e SC2034` (producción) -> exit 0
- `shellcheck -S warning -x tests/*.sh` -> exit 0
- `bash -n` sobre binarios y hooks -> exit 0
- `gitleaks detect` v8.18.4 -> "no leaks found" (114 commits)
- PR #5 abierto, base `develop`, head `460ba8d` (igual al remoto y al HEAD local),
  `mergeable: MERGEABLE`, `mergeStateStatus: UNSTABLE` (por el check rojo de facturación)

## Qué se publicó (5 commits sobre `origin/develop` = efbf254)

1. `feat(manifest)` — `cs_manifest_validar`: antes de expandir o transferir nada se revisa el
   formato de `manifest.conf` y `denylist.conf` (entrada repetida, ruta absoluta, ruta fuera
   del `$HOME`, excepción sin prohibición previa, excepción en el manifiesto, línea vacía). Cada
   error aborta con **código 7** nombrando archivo y línea, y no se transfiere nada. El 7 es
   distinto del 4 de la lista negra: el 4 dice que una ruta concreta no se toca, el 7 que el
   archivo de reglas está roto y por eso no se toca ninguna. Con `tests/test_manifest_validar.sh`.
2. `test` — `tests/test_restore.sh`: el ciclo completo de restore (pull → se rompe el archivo →
   restore) con `$HOME` temporal y peer simulado.
3. `ci` — puertas más estrictas: `shellcheck` de `-S error` a `-S warning` en `tests/` y a
   `-S style` en producción, `bash -n` sobre binarios y hooks, y `gitleaks` sobre el historial
   con `.gitleaks.toml` (allowlist por archivo, solo fixtures de prueba y el ejemplo público de
   AWS). El patrón `(^|/)` en vez de `^` cubre los dos modos en que gitleaks compara la ruta.
4. `fix(tests)` — aserciones que medían el ambiente y no el código:
   - `[[ -f x ]]; echo $?` → `assert_exit` con `test -f` (shellcheck SC2319; el `$?` de una
     condición no es el de un comando). Sin este arreglo el CI quedaba rojo en el nivel de
     shellcheck que el propio trabajo sube.
   - El test del lanzador OpenRouter daba por hecho que `ANTHROPIC_MODEL` no estaba definida;
     Claude Code la define en la sesión del que corre los tests, así que el test fallaba en el
     escritorio y pasaba en CI. Ahora el entorno se controla explícitamente.
   - `export VAR=$(...)` esconde el fallo del comando en el valor de salida del `export`.
5. `chore(ci)` — el workflow vuelve a quedar como estaba (la sonda y el cambio de etiqueta se
   cancelan; la causa del fallo no era la etiqueta).

## Lo que no se tocó

La lista negra, la transferencia, el snapshot y el subsistema de router de esfuerzo. El cambio
no altera el formato de lo que viaja entre los dos equipos.

## Pendiente para el siguiente intento

La CI de este repo necesita minutos de Actions en la cuenta. Con la cuenta bloqueada, el
`pre-push` local (strix-guard) sigue funcionando: escanea el rango de cada push sin consumir
minutos, y pasó en los cuatro pushes de esta rama.
