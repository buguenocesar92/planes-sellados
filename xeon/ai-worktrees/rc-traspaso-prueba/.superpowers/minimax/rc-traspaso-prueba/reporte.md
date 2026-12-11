# rc-traspaso-prueba: informe de construccion

## Veredicto

`VEREDICTO: APROBADO` (ronda 3, revisor headless). Las tres rondas: la 1 dio `CAMBIOS` con el bloqueante del
aislamiento de `HOME` (corregido en `33a9b90`), la 2 lo confirmo cerrado y abrio el del test que dependia del
estado global del host (corregido en `e3465d6`), y la 3 aprobo sin items bloqueantes.

Quedan dos observaciones no bloqueantes que no se tocaron y que se dejan aqui para el arquitecto:

- `.superpowers/minimax/rc-tmux/revision-1.md:27` sigue diciendo `VEREDICTO: CAMBIOS` por el unico punto que la
  tarea 3 cierra. El plan limito la tarea 3 a registrar la verificacion en `verificacion.txt`, asi que no es
  incumplimiento del plan; queda para el archivado.
- `plan.md:92-263` y `plan.md:72-74` quedaron desactualizados (ver abajo).

## Que se entrego

Plan `rc-traspaso-prueba` completo, tarea por tarea, con test antes del codigo y verificacion registrada
en `verificacion.txt` con el codigo de salida real de cada comando.

| Tarea | Que se hizo | Estado |
|---|---|---|
| 1 | Version alineada a `0.3.0` en `pyproject.toml`, `src/xeon_rc/__init__.py` y `uv.lock` (regenerado con `uv lock`: solo cambio la version del paquete). Test nuevo `tests/test_version.py`. | Verde |
| 2 | `tests/test_traspaso_real.py`: el traspaso de cuenta probado de punta a punta contra dos servidores tmux propios, con `claude` falso. Sin tocar `src/`. | Verde (tras la correccion de la ronda 1) |
| 3 | Cierre formal de `rc-tmux`: la verificacion que faltaba (`tmux ls` sin sesiones `rc-test`) queda registrada y en verde. | Verde |
| final | Suite completa (369 tests), `ruff`, `shellcheck`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`. | Verde |

Commits (uno por tarea, mas las correcciones que pedio la revision):

```
bdd930e Alinea la version del paquete con lo publicado: 0.3.0
25969a6 Prueba el traspaso de cuenta contra un tmux real, en sockets propios
3660a22 Cierra formalmente rc-tmux con la verificacion que le faltaba
7135edd Deja registrada la verificacion final del plan rc-traspaso-prueba
33a9b90 Aisla el HOME del test de traspaso: el plan lo exigia y no se cumplia
3ab8bb6 Rehace la verificacion final tras aislar el HOME del test de traspaso
23c3abc Informa de construccion y desviaciones del bloque exacto del plan
e3465d6 Que el test compruebe sus propios rastros en vez del estado global del host
```

## Desviacion del bloque «contenido exacto» del plan (para que el arquitecto sincronice `plan.md`)

La revision de la ronda 1 (veredicto `VEREDICTO: CAMBIOS`, conservado en el estado global
`~/.local/state/minimax-arquitecto/rc-traspaso-prueba-5f09439ab294/rc-traspaso-prueba/`) marco **BLOQUEANTE** que
`tests/test_traspaso_real.py` no cumplia una de las «Reglas de aislamiento (obligatorias)» del propio plan
(`plan.md:85-86`): *«`HOME`, `claude_json`, `state_dir` y `reportes_dir` son de `tmp_path`»*. El bloque de codigo
que el plan mandaba copiar literal no aisla `HOME`, y la regla obligatoria y el bloque exacto se contradicen.

Resolvi la contradiccion a favor de la regla obligatoria, que es la que protege:

- **`HOME` y `TMUX_TMPDIR` son del `tmp_path`** (en la fixture `sockets`). Motivo medido, no teorico: tmux carga
  `$HOME/.tmux.conf` al arrancar el servidor, aunque sea con `-L`. Con el `HOME` real, el servidor del test tomaba
  9 opciones globales que vienen de ese `.tmux.conf` (`mouse`, `status-left`, `status-right`, `status-style`,
  `base-index`, `display-time`, `history-limit`, `renumber-windows`, `status-left-length`); con el `HOME` aislado no
  aparecen. Ademas, `pane.py:32-53` mete `HOME` en la lista blanca y lo propaga al hijo, asi que el `claude` falso
  heredaba el directorio real donde viven la cuenta de Claude y el token del bot. El `~/.tmux.conf` de este Xeon no
  trae `run-shell` ni `set-hook`: la exposicion era latente, no activa.

Ademas, tres endurecimientos de coste bajo que quita carreras (el plan los autoriza en sus notas al constructor):
`espera_menu` al valor de produccion (`5.0`, era `1.5`/`0.5`); el durmiente de la flota sin caducidad (era
`exec sleep 60`, con ~50 s de margen real); y la afirmacion en runtime de que las llamadas de la flota tampoco
salen de su socket propio (el `runner` de la flota ahora graba y verifica su `-L`).

La ronda 2 confirmo que ese bloqueante quedo cerrado y levanto un problema nuevo, ya corregido: el test
`test_servidor_por_defecto_sin_rastros` dependia del estado global del host (un `rc-test` suelto de otra sesion
paralela tumbaba la suite) y no podia ver la fuga que decia detectar (la sesion que se teclearia se llama `dev`, no
`rc-*`). Ahora un fixture `autouse` de modulo compara las sesiones del servidor por defecto antes y despues, con los
sockets ya destruidos, y se afirma que los sockets propios ya no existen (con su propio `TMUX_TMPDIR`, para que la
comprobacion no sea un falso negativo). El chequeo de residuos `rc-*` queda como deteccion previa documentada, no
como criterio de aprobacion de la suite.

**Lo que le toca al arquitecto**:

1. El bloque `plan.md:92-263` (el contenido exacto de `tests/test_traspaso_real.py`) quedo desactualizado en esos
   puntos. No lo edite porque este rol solo escribe `verificacion.txt`, `bloqueo.md` y `reporte.md` bajo
   `.superpowers/minimax/`. No hace falta replanificar: el objetivo del plan se cumple entero y la correccion va en
   el sentido que el propio plan exige.
2. `plan.md:72-74` (salida esperada del rojo de la tarea 1). El plan esperaba que fallaran `test_version_publicada`
   **y** `test_lock_coincide`, pero el bloque ordenado compara `uv.lock` contra `pyproject.toml`, y antes del cambio
   ambos eran `0.1.0`: el real fue «1 failed, 2 passed». La premisa del plan era contradictoria con su propio
   bloque y no exige cambio de codigo (la cobertura efectiva es equivalente: `lock == pyproject` y
   `pyproject == "0.3.0"` implica `lock == "0.3.0"`).

## Observaciones de la revision que no se tocaron (no bloqueantes, y el plan las fijo asi)

- **A**: el plan esperaba que en el rojo de la tarea 1 fallaran `test_version_publicada` **y** `test_lock_coincide`;
  el real fue «1 failed, 2 passed». Es el punto 2 de arriba: la premisa estaba mal en el plan, no en el codigo.
- **D**: `test_servidor_por_defecto_sin_rastros` dependia del estado global del servidor tmux por defecto. Corregido
  en la ronda 2 (fixture de modulo antes/despues); el comando de verificacion del plan
  (`tmux ls | grep -c rc-test`) se mantiene como comprobacion puntual de la maquina.
- **G**: `.superpowers/minimax/rc-tmux/revision-1.md` sigue diciendo `VEREDICTO: CAMBIOS` por el punto que la tarea 3
  cierra. El plan limito la tarea 3 a registrar la verificacion en `verificacion.txt` y no ordeno tocar ese archivo.
- **NO VERIFICADO** por el revisor (fuera de su area de lectura): el archivado de `rc-tmux` en
  `~/Dev/reports/personal/xeon-rc-orchestrator-artefactos/rc-tmux/revision-1.md`.
- Riesgo latente preexistente, fuera de este diff: `tests/test_hours.py:22`, `tests/test_bot_wiring.py:23` y
  `tests/test_pane.py:112` construyen `TmuxManager` con la fixture `settings` (`tmux_socket=None`, o sea el
  servidor por defecto) y runner real. Hoy no alcanzan a invocar tmux, pero una regresion futura crearia una sesion
  `rc-test` real en el servidor por defecto. No es de este plan (archivos intactos).
- `universal-pattern-detector` analiza «1 archivos» sobre un diff de 8 o 10: cobertura parcial del escaner, no del
  codigo.

## Fuera de alcance respetado

No se creo el tag `v0.3.0` (se crea en el release develop a main), no se cambio la cuenta real de Claude del Xeon, no
se tecleo en ninguna sesion tmux real, no se modifico `src/` salvo la cadena de version de la tarea 1, y no se
tocaron los carriles `rc-venv-python` ni `rc-cd-vigila-bot`.

## Aislamiento de la prueba

Los dos servidores tmux de la prueba viven en sockets con sufijo aleatorio, bajo `TMUX_TMPDIR` del `tmp_path` del
test, y se matan en el teardown. El servidor tmux por defecto del Xeon (con sus decenas de sesiones de trabajo
vivas) no se toca: un fixture de modulo compara sus sesiones antes y despues y falla si aparece alguna, y la prueba
afirma que los sockets propios ya no existen al terminar. La cuenta real nunca se lee.
