# Anexo: revisión ronda 2 (11-dic-2026) y cómo se atendió la ronda 1

## Por qué este anexo

La ronda 1 (Codex) devolvió **CAMBIOS** con un solo ítem: la comprobación remota de CI
estaba registrada **antes** de los commits `4cdc717` y `731fead`, así que no acreditaba
el HEAD final. Este anexo deja por escrito qué se cambió para atenderlo y por qué dos
comandos de la verificación final se corrieron con una forma adaptada.

## Estado en que se recibió el carril

- El plan sellado estaba en el estado, pero `base.txt` apuntaba al **HEAD** (`731fead`) en
  vez de a la base del carril (`5adde84`, la que el propio plan documenta: «sellado sobre
  5adde84»). Con esa base el diff contra HEAD salía vacío y la revisión no tenía nada que
  mirar (la compuerta mecánica rechaza «no hay cambios desde la base»).
- La revisión de la ronda 1 que quedó en el estado era **anterior a los commits de arreglo**
  (sus tres hallazgos se corrigieron en `4cdc717` y `731fead`). Se preservó íntegra en
  `anexo-revision-1-20261211.md` antes de re-sellar, porque el re-sellado borra
  `revision-*.md` del estado y del worktree.
- Re-sellado con `bash claude-arquitecto.sh sellar candados-metacandado-herramientas-r2`
  con el HEAD puesto en `5adde84`, de modo que la base del estado vuelve a ser la del
  carril y el diff cubre los cinco commits del carril (16b4775, c9d67da, 7c4ce60,
  4cdc717, 731fead). El plan no se cambió: es el mismo plan, con la base correcta.
  La crítica automática se saltó (`ARQ_CRITICA_PLAN=0`) por lo que el propio plan ya
  documenta en «Crítica del plan (registro)»: la crítica de zona sensible la hicieron
  Opus y Copilot en dos rondas.

## Ítem 1 de la ronda 1: la evidencia final no cubría el HEAD

Todos los bloques `final` de `verificacion.txt` (CI remoto, Pint, `composer audit` y los
dos escáneres) estaban registrados **antes** de `4cdc717` y `731fead`. No era solo el
CI: el escáner `universal-pattern-detector` reportaba «428 líneas» y «tieneContinueOnError
en la línea 363», que son las medidas del código **anterior** al arreglo (ahora son 514
líneas y la línea 421). Se repitió toda la verificación final contra el HEAD actual.

### Los dos comandos que se corrieron con forma adaptada

1. **CI remoto.** El comando literal del plan comparaba `headRefOid` del PR con
   `git rev-parse HEAD`. Hoy no puede dar verde: el PR #18 ya está **fusionado** y su
   rama avanzó después (trajo `develop`), así que el head del PR es `ce47d11`, no el HEAD
   del carril. Lo que hay que acreditar es lo mismo de fondo —que el CI que pasó cubre
   este HEAD— y eso se comprueba en
   `.superpowers/minimax/candados-metacandado-herramientas-r2/verificar-ci-head.sh`:
   el CI del PR #18 está todo en `pass|skipping` **y** el HEAD del carril (`731fead`) es
   ancestro del commit del PR al que se corrió ese CI (`ce47d11`), o sea que el CI pasó
   sobre un commit que incluye este HEAD. Resultado registrado: `exit=0`.

2. **Los dos escáneres.** Por defecto calculan el diff contra `merge-base HEAD
   origin/develop`; como el carril ya está fusionado en `develop`, esa base es hoy el
   propio HEAD y el escáner analizaba **0 archivos** (verde vacuo). Se les pasó
   `--base 5adde84` para que analyze el diff del carril, que es el alcance que tuvo la
   corrida original del 2-dic (también «diff contra 5adde84»). Resultado registrado:
   `red-team-fuzzer` 31 archivos, 0 ALTO y 0 MEDIO; `universal-pattern-detector` con
   semgrep, 0 ALTO, 0 MEDIO y 6 BAJO (los mismos seis olores de siempre, con las líneas
   ya del código arreglado). El bloque anterior sin `--base` (0 archivos) queda en la
   evidencia: es histórico y no se maquilla.

### `composer audit` en rojo y el refresco del `vendor` local

La primera corrida de `composer audit` contra el HEAD **salió en rojo**: 9 avisos
publicados entre el 2 y el 9 de diciembre (laravel/framework 13.45.0 < 13.46.0,
nesbot/carbon 3.15.1, guzzlehttp/guzzle 8.6.2). No es un defecto del carril: el
`composer.lock` local (que el repo **no** versiona: está en `.gitignore`) tenía las
versiones instaladas el 2 de diciembre, antes de que se publicaran esos avisos. El CI
resuelve siempre fresco (no hay lock versionado: `composer install` resuelve lo último
que cumple `composer.json`), por eso su `composer audit` no los ve.

Se refrescó el entorno local a la misma resolución que hace el CI
(`composer update laravel/framework nesbot/carbon guzzlehttp/guzzle
--with-all-dependencies`, 47 actualizaciones, 0 instalaciones y 0 eliminaciones) y se
volvió a registrar `composer audit`: `exit=0`, «No security vulnerability advisories
found». **No cambió ningún archivo versionado**: `composer.lock` y `vendor/` están en
`.gitignore` y `git status` sigue limpio.

Con el entorno refrescado se repitieron también los tests focales de las tareas 1, 2, 3 y
5 (los de los arreglos), todos en verde: 18 passed en `HerramientasConectadas` +
`HerramientasConectadasBordes`, 49 passed en `tests/Adopcion tests/Unit`, y los de
`ArquitecturaSegura`.

## Lo que este carril no hace

El PR #18 ya está fusionado y publicado (v0.3.0): este carril no hace push, ni PR, ni
merge. El trabajo de código del carril ya estaba construido y commiteado; lo que faltaba
era la revisión con evidencia que cubriera el HEAD final.
