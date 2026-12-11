# Reporte de construcción

La verificación de listado prevista por la Tarea 1 se ejecutó dos veces, idéntica y en primer plano, mediante `verificar.sh`:

`~/bin/carga-segura seg-reg-e2e -- npx --prefix e2e playwright test --list tests/consola-sala-registrar-incidente.spec.ts`

Ambas corridas terminaron con código 1 antes de iniciar Playwright porque `carga-segura` no puede escribir en `/home/cesar/.local/state` dentro de este entorno (`Read-only file system`) y tampoco puede conectarse al bus de usuario. No se sustituyó silenciosamente el comando del plan. Para obtener la evidencia funcional equivalente, se ejecutó el mismo listado directamente desde `e2e`, también registrado con `verificar.sh`; no se instalaron dependencias porque `e2e/node_modules` ya estaba presente.

La verificación final `universal-pattern-detector --with-semgrep .` también se ejecutó dos veces, idéntica y mediante `verificar.sh`. Ambas terminaron con código 1 antes del análisis porque Semgrep no puede crear su archivo temporal en `/home/cesar/.semgrep` (`Read-only file system`). `red-team-fuzzer .` sí terminó correctamente, sin hallazgos.

El commit previsto se intentó dos veces con el mensaje exacto del plan. Git no pudo crear `/home/cesar/Dev/muni/seguridad-graneros/.git/worktrees/seg-registrar-incidente/index.lock` porque el repositorio común está fuera de las rutas escribibles y montado como solo lectura. El cambio permanece en el worktree sin commit; no se pudo obtener un hash en este entorno.

## Actualización de esta construcción

En una ejecución posterior, TypeScript y el listado funcional pasaron. La invocación exacta de `carga-segura` siguió bloqueada por la falta del bus de usuario y la invocación exacta de `universal-pattern-detector --with-semgrep .` siguió bloqueada porque Semgrep no puede escribir en `/home/cesar/.semgrep`; ambos fallos quedaron registrados y repetidos con `verificar.sh`. El listado directo pasó, y el escáner universal pasó con `SEMGREP_SETTINGS_FILE` y `SEMGREP_LOG_FILE` apuntando a `/tmp`, sin modificar el repositorio. El commit sí pudo completarse con el hash `4c7e5423`.
