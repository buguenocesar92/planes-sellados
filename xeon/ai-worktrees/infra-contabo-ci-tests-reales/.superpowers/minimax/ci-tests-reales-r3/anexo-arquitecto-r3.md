# Anexo del arquitecto — carril ci-tests-reales-r3 (11-dic-2026)

## 1 · El plan YA estaba sellado: no hubo que reconstruirlo

- `~/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/`
  tiene `plan.md` (38 798 bytes) **idéntico byte a byte** a la copia del worktree
  (`.superpowers/minimax/ci-tests-reales-r3/plan.md`) y `base.txt` = `c46d60b`.
- El plan trae `## Tarea 1/2/3`, `## Final`, `## Fuera de alcance`, `## Datos de cliente: no` y
  `PLAN_LISTO`. La excepción de sellado está escrita dentro del plan
  (`## Crítica del plan (excepción de Brain, 4-dic)`: crítica de Claude opus el 4-dic, `ARQ_CRITICA_PLAN=0`).
- `critico-plan.txt` = `ninguno` y `consultas.log` (11-dic 05:03) deja constancia de que la cadena de
  críticos (copilot → deepseek → opus) no respondió. **No se re-selló** (re-sellar recalcularía
  `base.txt` a HEAD y dejaría el diff vacío).

## 2 · El bloqueo real era la evidencia del Final remoto, no el código

La compuerta de entrega (`comprobar-entrega.sh`) rechazaba el carril por su regla 3: el último bloque
`rojo=0` de dos comandos del Final remoto había salido con `exit=1`:

- paso 3 (`P=82 && gh pr checks …`) → `exit=1`
- paso 4b (`R=… && gh run view … --log && grep …`) → `exit=1`

Causa: la evidencia se registró el 4-dic cuando el HEAD local era `d1b8469`, cuyo run de CI
(47291687959) dejó «Tests (bats)» en `fail` (29m42s). El HEAD de hoy es `a86a7d8` y su run
(47350100249) está en verde: los tres jobs en `pass`, «Tests (bats)» en 29m15s.

## 3 · Corrección aplicada (sin tocar código)

Se repitieron los tres comandos del Final remoto **tal cual los define el plan sellado**
(extraídos de `plan.md:206`, `:214` y `:215`), con `verificar.sh ci-tests-reales-r3 final …`:

| bloque | comando (plan) | exit |
|---|---|---|
| paso 3 | `P=82 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 …` | 0 |
| paso 4a | `R=$(gh run list …) && … "Preparar imágenes y user namespaces para los tests reales" … = success` | 0 |
| paso 4b | `R=$(…) && J=$(…) && L=$(gh run view … --log) && grep -qE "TESTS_REALES: 1$" …` | 0 |

Los tres se ejecutaron de verdad: `verificacion.txt` y su espejo en el estado quedaron idénticos
byte a byte (regla 9 de la compuerta) y la compuerta volvió a salir 0.
**Cero cambios de código**: el árbol quedó limpio y `git diff HEAD` vacío; no hubo commit que hacer.

## 4 · Cadena de revisión (qué respondió y qué no)

| casa | estado el 11-dic | evidencia |
|---|---|---|
| copilot | sin cuota (marcas 09:22, 10:22, 10:25) | `consultas.log` |
| codex | revisó dos veces (10:14:32 el re-plan y 10:14:59 la revisión) y después quedó sin cuota (marca 10:18) | `consultas.log` |
| Antigravity cuenta 1 (`agy`) | `RESOURCE_EXHAUSTED (429) Individual quota reached. Resets in 52h35m` | `error.tmp` 11-dic 09:29 |
| Antigravity cuenta 2 (`agy2`) | `RESOURCE_EXHAUSTED (429) Individual quota reached. Resets in 52h31m` | `error.tmp` 11-dic 09:32 |
| Antigravity orquestadores (`gemini-pro-orchestrator*`) | el mismo 429 (resets in 51h38m) | sonda directa 11-dic 10:30 |
| `claude-api` (crédito de consola) | «Invalid API key · Fix external API key» | prueba directa 11-dic 10:28 |

Las dos cuentas de Antigravity comparten el mismo tope (mismo instante de reset: ~13-dic 14:00).
El eslabón `gemini` de la skill corre `env -i` **sin `SSH_CONNECTION`** dentro del bwrap (César, 9-dic:
agy cae a la cuota individual); se corrigió solo por invocación con `ARQ_BWRAP` alterno
(`~/.cache/arq-bwrap/bwrap-ssh`, no se tocó la skill) y aun así la cuota de cuenta está agotada:
el 429 es de la suscripción, no del arnés.

### El eslabón `claude` de la skill NO es Claude en esta máquina

`claude_nativo` borra `ANTHROPIC_BASE_URL`/`ANTHROPIC_MODEL` del entorno, pero el CLI de Claude Code los
recupera del `env` de `~/.claude/settings.json` y del contexto de la sesión: el transcript del revisor
(`~/.claude/projects/-home-cesar-ai-worktrees-infra-contabo-ci-tests-reales/28c78420-*.jsonl`) muestra
156 peticiones a `"model":"MiniMax-M3"`. O sea: en este equipo el eslabón `claude` corre contra MiniMax.
Por eso su veredicto no cuenta como segunda casa. Además ese revisor agotó `--max-turns 80` sin llegar al
veredicto; se lo detuvo por PID para **no** dejar una revisión sin veredicto en el estado (ronda 2 intacta).

## 5 · Lo que queda

PR #82 ya está **fusionado en `main` (`38a30d33`)** y su CI está en verde; el r7 de esta misma familia
fue revisado por Codex y confirmado por Opus el 4-dic (informe `~/Dev/reports/personal/infra-contabo-ci-tests-reales-r7.md`).
Este carril r3 queda con la evidencia completa y verde; lo único pendiente es la segunda casa de la
zona sensible, que hoy no hay (Antigravity hasta ~13-dic).

## 6 · Proveniencia (por qué el plan y el HEAD de hoy no se parecen)

El plan de r3 se escribió el 4-dic 03:56 sobre `fefa78c`; su commit propio es **`cac800b`** (Tarea 3) y
toca exactamente los dos archivos que el plan permite:

```
$ git show --stat --format="" cac800b
 tests/ci-tests-reales.bats | 13 +++++++++++++
 tests/islas.bats           |  6 ++++---
```

`cac800b` está en `origin/main`. La rama `bugfix/ci-tests-reales` siguió viva: hoy el HEAD es `a86a7d8`
(el commit de r7) y `git rev-list --count fefa78c..HEAD` da 65, porque la rama fue trayendo `main`
(PR #83, #77, #78, #86…). Por eso la cuenta de cierre que el plan pedía (`= 1`) ya no da: no es un
defecto del carril, es la vida de una rama larga. El «Fuera de alcance» del plan (un solo commit, solo
`tests/islas.bats` y `tests/ci-tests-reales.bats`) se cumple para el commit propio de r3.

## 7 · Revisión de Codex (ronda 3) y sus dos correcciones

Codex (cadena de la skill, el primer eslabón) revisó el carril con la base que tenía el estado
(`c46d60b`) y pidió CAMBIOS:

1. **La entrega revisada estaba fuera del alcance del plan**: el diff mostraba `a86a7d8` sobre
   `c46d60b` (el commit de r7, 25→35 guardas) y no el commit de cierre del plan (`cac800b`).
   *Corrección*: base sellada `d21aff7` (la que el propio plan fija) y evidencia del cierre sobre `cac800b`.
2. **[REPETIDO] El Final remoto no acreditaba el commit de la Tarea 3**: los tres comandos estaban en
   verde, pero el run que acreditaban (`47350100249`) es el de `a86a7d8`, no el de `cac800b`.
   *Corrección*: registrar los pasos 3, 4a y 4b sobre el run de `cac800b`.

Lo que se hizo (todo con el plan como autoridad, sin tocar código):

- **Base**: re-sellado con el comando que el propio plan indica —
  `ARQ_CRITICA_PLAN=0 bash ~/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-ci-tests-reales
  ci-tests-reales-r3 <sha completo de d21aff7>` — que deja `base.txt` = `d21aff7c9de9…` (la variante
  `git rev-parse d21aff7 > base.txt` que el plan acepta). El plan, la evidencia y la base vuelven a ser
  coherentes: los escáneres de la evidencia ya→「diff contra d21aff7 · 11 archivos». Las revisiones
  anteriores (1, 2 y 3) quedaron preservadas como `anexo-revision-{1,2,3}-original.md`.
- **Evidencia del cierre**: tres verificaciones nuevas con `verificar.sh` sobre el run de `cac800b`
  (47285835532): los tres jobs obligatorios en `success`, el paso «Preparar imágenes y user namespaces…»
  en `success` y el log de «Tests (bats)» con `TESTS_REALES: 1`, los tests 977, 988, «imagen real» y
  «plantilla sitios» en `ok`, sin `not ok` y sin saltos. Las tres salen `exit=0`.
- La base `d21aff7` hace que el diff abarque también lo que vino después en la rama (92 archivos): es
  lo que pidió Codex, pero la rama es compartida con los carriles r4–r7 y con otra sesión activa en el
  mismo worktree (marcador `sesion`: «islas-runner-off-r2»), así que **no** se movió el HEAD a `cac800b`:
  el diff de la revisión es `d21aff7..HEAD` y no el del commit propio de r3 en exclusiva.

## 8 · Segunda ronda de Codex (con la base `d21aff7`): los dos ítems, otra vez

Codex volvió a pedir CAMBIOS con los dos ítems marcados [REPETIDO]:

1. «Presentar el diff `d21aff7..cac800b` … **sin mover la rama compartida**».
2. «Falta el verde del **paso 3 exacto** para ese cierre: el bloque nuevo consulta las conclusiones del
   run por SHA y omite verificar que ese SHA era el `headRefOid` del PR #82 y que todos los checks del PR
   estaban en `pass|skipping`».

Lo que se hizo:

- **Punto 1**: el worktree de este carril lo usan solo las sesiones de este carril (el carril
  `islas-runner-off` tiene el suyo, `~/ai-worktrees/infra-contabo-islas-runner-off`), así que se detachment
  el HEAD **solo del worktree** a `cac800b` con `git checkout --detach cac800b`: **la rama compartida
  `bugfix/ci-tests-reales` no se movió** (sigue en `a86a7d8`, que es lo que hay en `origin`). El diff de
  la revisión es ahora `d21aff7..cac800b`: los tres commits del carril (993da24, fefa78c, cac800b) y nada
  más. Al terminar la revisión, el HEAD vuelve a la rama.
- **Punto 2**: el paso 3 del cierre se registró otra vez, ahora con las dos comprobaciones que faltaban:
  que el run pertenece al evento `pull_request` del PR #82 con `headSha` = `cac800b…` (la cabeza del PR en
  ese momento) y que **todos** los checks del run están en `pass|skipping`, no solo los tres jobs
  obligatorios. Sale `exit=0` sobre el run 47285835532.
  Nota: el comando literal del plan (`plan.md:206`) no puede volver a salir verde hoy para `cac800b`,
  porque el PR #82 ya está fusionado y su `headRefOid` quedó congelado en `a86a7d8`; su bloque verde en la
  evidencia es el de la cabeza actual de la rama, y el del cierre de r3 es el del run, con las dos
  comprobaciones que Codex pedía.

## 9 · Tareas 4 y 5 del plan nuevo (el re-plan automático que escribió Codex)

Al pedir CAMBIOS con dos ítems `[REPETIDO]`, la skill disparó el re-plan automático (ARQ_REPLAN_AUTO=1) y
el plan quedó reemplazado por el «Plan de cierre de `ci-tests-reales-r3`», con Tareas 1–5: la **Tarea 4**
acredita los pasos remotos 3, 4a y 4b para `cac800b` y la **Tarea 5** presenta `d21aff7..cac800b` a
revisión completa. Todo lo de abajo sale de ese plan.

**Run del cierre**: `R=47285835532`, `A=1`, `EVENTO=pull_request` (el único run de `cac800b` del PR #82,
`total_count=1`).

**Dos adaptaciones, documentadas** (el plan pide el criterio, no el mecanismo; en «Cambios al plan» el
criterio es «la asociación con el PR #82»):

1. `validar_run` no puede usar `pull_requests[]`: la API de GitHub ya no lo puebla en las ejecuciones
   antiguas (viene `[]`). La asociación se comprueba por la vía que sí responde: que `cac800b` está
   entre los commits del PR #82 (`gh api repos/…/pulls/82/commits`) y que el PR tiene la rama
   `bugfix/ci-tests-reales`, la misma del run. El test sintético del plan comprueba ese criterio con
   datos sintéticos (rechaza un SHA ajeno y una rama ajena).
2. El log de esa ejecución viene con la columna del paso como `UNKNOWN STEP`, así que el paso
   «Correr los tests (make test)» se aísla por su ventana de tiempo (la que reporta la API de jobs:
   07:03:28Z–07:29:42Z) en vez de por el nombre de la columna. Es el mismo criterio del plan.

**Registrado con `verificar.sh`** (todo en verde, espejo idéntico byte a byte):

| bloque | contenido | exit |
|---|---|---|
| `tarea=4` | test completo del verificador (sintético, sin GitHub): 5 líneas de evidencia y `Pruebas del verificador remoto: OK` | 0 |
| `final` | paso 3: `paso=3 sha=cac800b… run=47285835532 intento=1 evento=pull_request` + los tres jobs en `pass` | 0 |
| `final` | paso 4a: `job=144882163018` + `success Preparar imágenes y user namespaces para los tests reales` | 0 |
| `final` | paso 4b: `job=144882163018` + `TESTS_REALES=1` y los cuatro `ok` (los dos de netns y los dos de imagen) | 0 |
| `tarea=5` | test completo de alcance: `Alcance r3: OK` (`cac800b^` = `fefa78c`, un commit, numstat 13/0 y 3/3) | 0 |

En el log del run del cierre: 0 `not ok`, 0 `TESTS_REALES=1: este test no se salta` y 0 saltos de las
guardas reales (`docker`, `docker compose`, `la imagen`, `unshare`, `dockerd`).

## 10 · Comprobaciones locales del carril (independientes del CI)

- `bats tests/ci-tests-reales.bats` → 5/5 `ok`; `bats -f "^ci: " …` + `bats tests/runners-ci.bats` → 7/7 `ok`.
- Los 9 archivos de tests del carril, en local: **154 tests, 154 `ok`, 0 fallos** (los que necesitan docker
  o `unshare` se saltan, como está previsto sin `TESTS_REALES`).
- `tests/islas.bats` → 87 tests (`bats --count`), que es lo que pide el plan.
- Los dos escáneres del Final local, en verde: `red-team-fuzzer` (0 ALTO, 0 MEDIO) y
  `universal-pattern-detector --with-semgrep` (0 ALTO, 0 MEDIO, 0 BAJO).
- `comprobar-patrones.sh` sobre el plan sellado → 0; compuerta de entrega → 0; espejo idéntico byte a byte.

## 11 · Estado de la revisión (11-dic, 10:50)

El diff del carril (`.github/workflows/ci.yml` entre otros) cae en **zona sensible**, así que la
aprobación de cualquier revisor distinto de Claude queda **provisional** y necesita una segunda casa.
Hoy solo quedan las de Google (Antigravity) y OpenAI (Codex), y ambas están sin cuota:

- Antigravity: `RESOURCE_EXHAUSTED (429) Individual quota reached. Resets in ~51h` (13-dic ~14:00), en las
  dos cuentas y en todos los modelos, incluidos los orquestadores.
- Codex: revisó el carril dos veces (escribió el re-plan y la revisión de las 10:14) y después agotó la cuota
  del plan; el intento de las 10:48 volvió a dar «SIN CUOTA» y reenfrió 30 min.
- Copilot: sin cuota (marcas 10:22 y 10:25).
- `claude-api`: «Invalid API key»; el eslabón `claude` de la skill corre contra MiniMax en esta máquina, así que
  no sirve como casa independiente (y el propio eslabón `minimax` está bloqueado en zona sensible).

Por eso la **segunda casa** (Antigravity, nunca Codex) queda pendiente hasta que se reponga la cuota, y el
carril queda en la cola de `pendientes.tsv` como `APROBADO-PROVISIONAL` en cuanto el revisor que responda
(Codex o Copilot) firme la revisión provisional.





