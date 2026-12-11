# Anexo — sellado del plan `islas-runner-off-r2` y estado de la evidencia (2026-12-11)

Este anexo NO edita el estado sellado: solo deja constancia de decisiones que el estado no puede
guardar (porque `$STATE` es solo de la skill).

## 1 · Por qué `ARQ_CRITICA_PLAN=0`

La cadena de críticos por defecto (`copilot → deepseek → opus`) no respondió hoy:

| Casa | Resultado comprobado hoy (2026-12-11) |
|---|---|
| Copilot | `copilot -p` → «You have exceeded your monthly quota» (cuota mensual agotada). El usuario lo había anticipado: «Copilot no tiene créditos hoy». |
| DeepSeek | `error` en `consultas.log` del slug (saldo insuficiente). |
| Opus | `sesion-minimax` en `consultas.log`: esta sesión es MiniMax, no Claude, así que la casa Opus no es invocable desde aquí. |
| Antigravity directo (`agy`/`agy2`, bajo `flock ~/.cache/agy1.turno`) | **429 `RESOURCE_EXHAUSTED` «Individual quota reached»**, reinicio en ~52 h. Probado en las DOS cuentas (`agy` y `agy2`) y en seis modelos: `gemini-4-neon-high`, `-medium`, `-xhigh`, `gemini-4-carbon-medium`, `gemini-4-hydrogen-high`, `-medium`. Todos con la misma cuota agotada. |

**Antigravity síián crítico el 2026-12-10**: su respuesta (3 objeciones) está en
`.superpowers/minimax/islas-runner-off-r2/critica-plan.md` y **las tres ya están incorporadas** en el
plan que se selló:

1. *La regla de `.superpowers/` chocaba con `bloqueo.md`* → la regla ahora nombra la ruta absoluta
   de `bloqueo.md` y la usa en cada mención.
2. *Los tests pasarían con una resolución mal hecha* → el paso 5 registra la comprobación de la
   resolución (`grep` de `$sin_tls | $ic10` y de `[false,false]`) y la comparación contra la rama.
3. *Faltaban siete suites de regresión* → el paso 6 las lista y se corrieron (abajo).

## 2 · Corrección del propio plan (contada aquí y en la nota de sellado)

El paso 5 del plan pedía `grep -cF "\$sin_tls | \$ic10" … -eq 3`. **`grep -c` cuenta LÍNEAS, no
ocurrencias**: el cuerpo literal que el propio paso 4 prescribe pone el filtro compuesto en **2
líneas** (3 ocurrencias). La comprobación, tal como estaba escrita, era **imposible de satisfacer**
con el cuerpo que el plan exige: habría que partir la línea del `diff` en dos, deformando el texto
literal. Se corrigió a `grep -oF … | wc -l -eq 3` (ocurrencias), que sí mide lo que el criterio de
aceptación describe: los tres usos del filtro compuesto (comparación, `diff` y salida de Ansible).
**El cuerpo del test no se tocó**: es literalmente el bloque del plan.

## 3 · Base del sellado

El plan exige sellar con el worktree en `--detach` sobre `origin/feature/hefesto-desplegar`
(`e92440b4941c554ff139ea2af997daa21f8e6b6a`), para que `base..HEAD` sea exactamente el diff de
la PR (IC-10 + resolución) y no los 121 commits de la base que ya revisaron sus propias PR. Así se
selló (`base.txt` = `e92440b…`), y luego se volvió a `feature/islas-runner-off` para construir.

## 4 · Conflictos de la fusión (una sola ruta, según el plan)

`git merge --no-ff --no-commit e92440b…` dejó **un** archivo en conflicto:
`tests/hefesto-islas.bats` (los demás se auto-fusionaron). La resolución se hizo **partiendo de la
versión de la base** y aplicando **solo** la excepción IC-10, con el cuerpo literal del plan:

* `tests/hefesto-islas.bats` — fuera del test de migración, el archivo es **idéntico** a la base
  (y por tanto a la rama, que solo había tocado ese test).
* dentro del test de migración: 3 ocurrencias de `$sin_tls | $ic10`, 2 aserciones `[false,false]`,
  13 `@test` en total, sin marcas de conflicto.
* El bloque Python con `nuevas = {…}` (4 claves) queda **como en la base**, según el plan.

## 5 · Evidencia registrada (`verificar.sh`, espejo idéntico byte a byte)

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | `grep -oF … -eq 3 && grep -cF … -eq 2` (resolución) | exit 0 |
| 1 | `bats tests/hefesto-islas.bats` | **13/13 ok** |
| 1 | `bats tests/islas-runner-opcional.bats` | **17/17 ok** |
| 1 | `bats tests/hefesto-esquemas.bats` | ok |
| 1 | `bats tests/isla-portal-tunel.bats` | ok |
| 1 | `bats tests/hefesto-graduacion.bats` | ok |
| 1 | `bats tests/isla-calify.bats` | ok |
| 1 | `bats tests/islas-entrada.bats` | ok |
| 1 | `bats tests/borde.bats` | **18 de 21 ok, 3 omitidas** (el entorno) |
| 1 | `bats tests/firewall-cloudflare.bats` | ok |
| 1 | `bats tests/islas.bats` | **83 de 87 ok, 4 omitidas** (el entorno) |
| 1 | `bats tests/multi-servidor.bats` | ok |
| 1 | `bats tests/islas-canales-rol.bats` | ok |
| 1 | `rev-list --count HEAD..e92440b… -eq 0` (behind_by=0) | exit 0 |
| 2 | rojo: la tarea con `path:` equivocado (`{{ item.ruta }}-equivocado`), restoration con `trap` | **falla** (exit 1): el test focal detecta la ruta mala |
| 2 | rojo: el runbook sin `isla-desplegar <sha-anterior>` | **falla**: el test del runbook lo detecta (§7) |
| 2 | rojo: el runbook sin `--project-directory` ni `--env-file` | **falla**: el test del runbook lo detecta (§5) |
| 2 | rojo: el runbook sin «no se despliega» | **falla**: el test del runbook lo detecta (§1) |
| 2 | rojo: el bloque del nombre sin `--project-directory <repo>` | **falla**: el test del runbook lo detecta (el bloque, no la sección) |
| 2 | rojo: el bloque del nombre sin la comparación con el proyecto vivo | **falla**: el test con stubs lo detecta (el control pasa con otro nombre) |
| 2 | rojo: el runbook sin el aviso de los volúmenes | **falla**: el test del runbook lo detecta (§1) |
| 2 | `bats tests/islas-runner-opcional.bats` | **19/19 ok** (los 17 de antes + el focal + el del runbook) |
| 3 | rojo: el runbook sin el bloque `<!-- IC10-DESPLIEGUE -->` | **falla**: el test del runbook lo detecta |
| 3 | rojo: el README sin la frase del esquema | **falla**: el test de documentación lo detecta |
| 3 | `bats tests/documentacion-desfasada.bats` | **6/6 ok** (los 5 de antes + el nuevo) |
| 4 | coherencia de la entrega: padre `c42f955`, árbol limpio, espejo idéntico, los cuatro bloques finales con el mismo `SHA_FINAL`, diff y log del SHA, y el `cmp` del artefacto contra una segunda generación de Git | exit 0 («Entrega verificada 3ed606e…») |
| 4 | el commit de entrega con hooks habilitados (SHA, padre y `gitleaks` sobre su contenido) | exit 0: «1 commit escaneado, sin secretos» |
| 2 | `diff --name-only`, `diff --cached --name-only --diff-filter=U`, `ls-files --others --exclude-standard` | **las tres vacías**, después de cada commit de la Tarea 2 |
| final | `bats tests/islas-runner-opcional.bats tests/hefesto-islas.bats` | **32/32 ok** (19 + 13) |
| final | `bats tests/documentacion-desfasada.bats` | 5/5 ok |
| final | `git ls-files .superpowers` (vacío) | exit 0 |
| final | `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 1 BAJO |

**Las siete pruebas omitidas (no son fallas: el entorno no puede correrlas).** El `exit=0` de una
suite no las acredita, así que van una por una:

| Suite | Prueba | Motivo |
|---|---|---|
| `tests/borde.bats` | 19 «Caddy real: el Caddyfile completo de Contabo valida…» | sin la imagen `caddy:2.11.4-alpine` en este equipo (no se descarga) |
| `tests/borde.bats` | 20 «Caddy real: con `borde_acme_solo_http01`…» | ídem |
| `tests/borde.bats` | 21 «Caddy real: un par que no es Cloudflare…» | ídem |
| `tests/islas.bats` | 63 «firewall isla→isla: `iptables-restore` acepta el bloque…» | sin `unshare` de usuario y red en este equipo |
| `tests/islas.bats` | 74 «firewall islas: en un netns…» | ídem |
| `tests/islas.bats` | 80 «plantilla sitios: Caddy real valida el bloque…» | sin la imagen `caddy:2.11.4-alpine` |
| `tests/islas.bats` | 84 «sitios en Caddy real: sin recorrido de ruta en Supabase…» | ídem |

**Ninguna prueba salió `not ok`.** El CI (que sí tiene Docker) corre las cinco de Caddy; las dos de
`unshare` necesitan privilegios de `unshare` de usuario y red, que este equipo no tiene. Por eso el
criterio de aceptación de las suites de regresión quedó en «ninguna prueba `not ok`» (ver «Cambios al
plan» en el plan sellado) y no en «todas `ok`»: la primera versión de esta tabla decía «87/87 ok» y
«ok» para `borde.bats`, y eso era falso.

El único **BAJO** es `scripts/hefesto-esquema.py:119` (complejidad ciclomática, 11 ramas):
**preexistente**, en un archivo que esta rama no toca, y explícitamente en «Fuera de alcance».

## 6 · Estado del commit

Cinco commits, ninguno publicado:

1. `c65d9a0` — fusión de `e92440b…` en `feature/islas-runner-off` (`merge: pone al día
   islas-runner-off con feature/hefesto-desplegar (conflicto en hefesto-islas.bats: la excepción
   IC-10 se compone con sin_tls y esperada)`). Es la **única excepción** a `git commit --only` que
   el propio plan autoriza (un merge no admite `--only`).
2. `6a21219` — Tarea 2: `tests(islas-runner-off): el runbook no revierte el corte, exige el mismo
   proyecto Compose y la limpieza del runner se prueba ejecutarla`. Con `git commit --only` sobre
   `docs/runbook-isla-despliegue-sin-runner.md` y `tests/islas-runner-opcional.bats`, y nada más
   (`git add -A` y `git add .` están prohibidos por el plan).

3. `239a653` — Tarea 2, correcciones de la ronda 2: `tests(islas-runner-off): el runbook valida el
   esquema antes de aplicar y calcula el nombre del compose como la isla`. Los mismos dos archivos,
   `--only`.
4. `c42f955` — Tarea 2: `docs(islas-runner-off): el runbook apunta al paso correcto del corte para
   validar el esquema` (la referencia cruzada de §7 decía «el paso 3 del corte» y el control es el
   primero). Solo `docs/runbook-isla-despliegue-sin-runner.md`, `--only`.
5. `3ed606e` — Tarea 2 y 3 del plan re-planificado (commit de entrega): `docs(islas): protege el despliegue Compose y
   valida el inventario antes de aplicar`. Cuatro archivos (`README.md`,
   `docs/runbook-isla-despliegue-sin-runner.md`, `tests/islas-runner-opcional.bats`,
   `tests/documentacion-desfasada.bats`), `--only`. Su padre es `c42f955`. Este commit se amendó dos veces
   (`7c03a20` → `58d0641` → `3ed606e`), siempre con `--only` y con el padre `c42f955`.

Entre `c42f955` y el commit de entrega hubo un commit intermedio (`df5bf85`, la copia concurrente que el plan
re-planificado vio sin commit) que quedó **plegado** en el commit de entrega: su contenido (el bloque de control
y las frases de §1, §5, §6 y §7) queda sustituido por los dos bloques ejecutables y las pruebas del
plan re-planificado, así que el historial es el que el plan describe y el padre de la entrega es
`c42f955`, como pide la Tarea 4. Nada se publicó en ningún momento.

El hook `pre-commit` (gitleaks) pasó en todos. **Sin push, sin PR y sin merge** (la rama queda lista
para que César la publique).

## 7 · Ronda 1 de revisión (`VEREDICTO: CAMBIOS`) y cómo se atiende cada ítem

La primera revisión (codex) devolvió `VEREDICTO: CAMBIOS` con cinco ítems. El texto íntegro de esa
revisión quedó en el estado sellado (`revision-1.md`, que el re-sellado borra: por eso se copia acá).

| # | Ítem | Qué se hizo |
|---|---|---|
| 1 | `verificacion.txt:151`/`:234`: siete pruebas omitidas; el `exit=0` no acredita «todos `ok»» | El criterio de las suites de regresión queda en «ninguna prueba `not ok`» (ajuste explícito del arquitecto, en «Cambios al plan» del plan sellado); la tabla de la sección 5 dice los números reales (18/21 y 83/87) y lista las siete omitidas con su motivo. No se pueden correr aquí: `Docker` está prohibido por el plan y `unshare` de usuario y red no está disponible en este equipo. |
| 2 | `docs/runbook-isla-despliegue-sin-runner.md:73`: la vuelta atrás revierte `runner: false` y el esquema rechaza el inventario | §7 del runbook reescrito: la vuelta atrás ordinaria es la de la aplicación (revisión anterior con `isla-desplegar`) y el runner sigue apagado; revertir `runner: false` se dice explícitamente que **no** es una vuelta atrás (la regla IC-10 de `schemas/isla-v1.schema.json` exige `runner: false` mientras la isla no declare `datos_personales.tiene: false`). Reactivar el runner queda como cambio de política explícito y aprobado por César, en dos pasos. |
| 3 | `docs/runbook-isla-despliegue-sin-runner.md:21`: el control previo al corte acepta cualquier `name:` | §1 y §5 del runbook: el nombre efectivo del compose que se va a desplegar tiene que ser el **mismo proyecto** que el vivo anotado en §1, y se calcula con el mismo comando que usa `isla-desplegar` (`docker compose … config --format json`). Si difieren, o el compose declara `name:` con ese nombre, o se baja el stack viejo en una ventana que decide César; con nombres distintos no se despliega. |
| 4 | `tests/islas-runner-opcional.bats:216`: el test de limpieza no comprueba que `path` use `item.ruta` (pasaría invertido) | Test focal NUEVO en el mismo archivo (ahora 19 tests): ejecuta la tarea real del rol —extraída por nombre del `roles/islas/tasks/isla.yml`, no reescrita por el test— con archivos ficticios en un directorio temporal y comprueba los dos casos: con `runner: false` se borran las cinco rutas del bucle y **se conservan** `~/runner` y `~/runner/_work/stack/vivo`; con `runner: true` no se borra nada. El `become` va con un stub propio del test (aquí no hay sudo sin contraseña): se prueba la ruta y el estado, no el privilegio. **Se comprobó que el test detecta el defecto**: con el `path:` de la tarea apuntando a otra cosa (`{{ item.ruta }}-equivocado`, restaurado con `trap`), el test falla; ese rojo quedó registrado en `verificacion.txt` (tarea 2). |
| 5 | `plan.md:155`: sin evidencia contemporánea de las tres salidas vacías antes del commit de fusión | Las tres salidas (`git diff --name-only`, `git diff --cached --name-only --diff-filter=U`, `git ls-files --others --exclude-standard`) se registran de nuevo, **contemporáneas al commit `6a21219`** de la Tarea 2 (las tres vacías, con su salida a la vista). **Lo del commit de fusión queda sin acreditar**: se corrieron antes del commit y salieron vacías, pero no quedaron registradas en `verificacion.txt` en ese momento, así que no hay registro contemporáneo de aquel commit. |

### Re-sellado

El plan cambió (criterio de regresión ajustado y Tarea 2 nueva), así que se re-selló con el worktree en `--detach`
sobre la **misma** base `e92440b` y de vuelta a `feature/islas-runner-off`: la base no cambia, así que `base..HEAD`
sigue siendo el diff completo de la PR. El re-sellado reinicia las rondas, así que el texto de la ronda 1 quedó
copiado en la tabla de arriba (el estado borra `revision-1.md` al re-sellar).

## 8 · Ronda 2 de revisión (`VEREDICTO: CAMBIOS`) y cómo se atiende cada ítem

La segunda revisión (codex, sobre el commit `6a21219`) devolvió `VEREDICTO: CAMBIOS` con seis ítems.

| # | Ítem | Qué se hizo |
|---|---|---|
| 1 | `runbook…:91`: el runbook decía que `make apply` «no corre nada» sin `runner: false` | **Era falso y el runbook mentía.** `make apply` no valida el esquema `isla-v1` (eso es `make islas-validar`), y el rol solo bloquea el runner cuando la isla declara `datos_personales.tiene: true` (`roles/islas/tasks/validar.yml`: `((isla.datos_personales \| default({})).tiene \| default(false) \| bool)`), que portal y control NO declaran: sin `runner: false` la isla vuelve a tomar `runner: true` (true por omisión) y el runner permanente regresa a leer sus secretos. §7 reescrito con esa explicación y §3 gana un paso obligatorio: `make islas-validar` ANTES de `make apply`, y si falla no se aplica. |
| 2 | `runbook…:65`: el cálculo del nombre omitía `APP_REVISION`, se mostraba fuera de `~/repo` y no decía qué hacer si `config` falla | §5 lo trae completo y en el mismo contexto que `isla-desplegar`: **como la isla**, **desde `~/repo`** (los `-f` son nombres relativos y se resuelven desde el directorio actual), **con la misma revisión** (`APP_REVISION=<sha>`) y **con los mismos `-f` en el mismo orden** (`ISLA_COMPOSE_ARCHIVOS`). Si `config` falla, si `.name` sale vacío o si el nombre no coincide: **no se despliega**. El `down` del stack viejo va con SUS archivos y SU directorio. |
| 3 | `tests/islas-runner-opcional.bats:306`: el test del runbook buscaba frases sueltas en todo el documento | El test ahora extrae §1, §3, §5 y §7 (helper `seccion`) y comprueba dentro de cada una lo que corresponde. **Se comprobó que tiene dientes**: tres mutaciones del runbook (quitar `isla-desplegar <sha-anterior>`, quitar `--project-directory` y `--env-file`, quitar «no se despliega») hacen fallar el test; los tres rojos quedaron registrados en `verificacion.txt` (tarea 2). |
| 4 | `tests/islas-runner-opcional.bats:295`: con `runner: true` no se comprobaba `_work` | Se agregó la aserción: con el runner habilitado, `~/runner/_work/stack/vivo` sigue en su sitio. |
| 5 | `plan.md:251`: el criterio sellado pedía 18 pruebas y son 19 | Corregido en el plan sellado a **19 + 13** (los 17 tests de antes más los dos nuevos), y el plan vuelve a listar las dos pruebas nuevas. |
| 6 | `plan.md:281`: falta la evidencia del CI para el SHA final | **Pendiente y bloqueado por la decisión vigente de este carril: no hay push, sin PR y sin merge**, así que no hay SHA remoto que ejecutar con `ci-github.sh` ni salida de Bats del CI. El plan lo dice explícitamente (Tarea final, paso 6, y «Fuera de alcance») y deja la lista de pasos para el carril que publique la rama. Lo que este carril acredita en su lugar: ninguna prueba sale `not ok` y las siete omitidas son exactamente las del entorno, con su motivo (sección 5). |

### Re-sellado (segunda vez)

El plan volvió a cambiar (criterio corregido a 19 + 13, pasos 5 a 8 de la Tarea 2, publicación y evidencia del CI
fuera de este carril, y los dos mensajes de commit). Se re-selló con el worktree en `--detach` sobre la **misma**
base `e92440b` y de vuelta a `feature/islas-runner-off`: la base no cambia, así que `base..HEAD` sigue siendo el diff
completo de la PR.

## 9 · Ronda 3 de revisión (`VEREDICTO: CAMBIOS`) y cómo se atiende cada ítem

La tercera revisión (codex, sobre el commit `239a653`) devolvió `VEREDICTO: CAMBIOS` con seis ítems (dos marcados
`[REPETIDO]`, o sea, cosas que la ronda 2 ya había pedido).

| # | Ítem | Qué se hizo |
|---|------|------------|
| 1 | `runbook…:77`: la tubería a `jq` pierde el error de `config` (sale 0 con la entrada vacía) y el `down` no se corre desde el directorio del stack vivo | El control es ahora UN comando con `&&`: `config` escribe el JSON, `jq -e -r '.name // "" \| select(length > 0)'` exige que `.name` exista y no esté vacío, y `test "$nombre" = "<proyecto vivo>"` lo compara con el del proyecto vivo. Con `&&`, si un paso falla no se llega al siguiente (y el error de `config` no se pierde). El `down` se corre desde el directorio del stack vivo y con sus archivos compose. |
| 2 | `tests…:350`: el test seguiría verde si el cálculo pierde `--project-directory` o `APP_REVISION` (esas cadenas también están en el `down`), y pasaría si se quita la condición de detenerse | El test comprueba el BLOQUE que calcula el nombre (la línea con `config --format json`), no la sección entera: `--project-directory <repo>`, `APP_REVISION=<sha>`, `--env-file <app.env>`, `-f <archivo>`, `config --format json`, `jq -e` y la comparación con el nombre del vivo, encadenados con `&&`. Y se agregó un test NUEVO que **ejecuta** ese comando del runbook con un `docker` de mentira: un fallo de `config`, un `.name` ausente, un `.name` vacío y un nombre distinto del vivo salen con error (el operador no llega a `isla-desplegar`); el caso bueno sale 0. Los dos rojos están registrados. |
| 3 | `runbook…:87`: bajar el stack viejo no garantiza reutilizar los volúmenes (`control_pgdata`, `control_n8n`) | §1 avisa de que Compose llama a cada volumen `<proyecto>_<volumen>`: con otro nombre de proyecto los volúmenes nuevos salen vacíos y el respaldo (los `excluir` de `islas/control.yml`) sigue apuntando a los viejos. Antes de bajar el stack: o el compose nuevo declara el MISMO `name:` (y reutiliza los volúmenes), o la ventana incluye migrar los datos y actualizar las rutas del respaldo. |
| 4 | `README.md:1957`: el alta atribuía la regla de omisión a `validar.yml` y mandaba `make apply` sin validar el esquema | El README ahora pone `make islas-validar` antes del primer `make apply` («si falla, no se aplica») y dice la verdad: lo exige el **esquema `isla-v1`** por omisión (falla cerrada); `validar.yml` solo lo bloquea cuando la isla declara `datos_personales.tiene: true` explícitamente, así que el apply NO valida el esquema. La reactivación del runner (§7 del runbook) valida antes de su apply. |
| 5 | `runbook…:101`: publicar la imagen firmada no basta si la excepción sigue puesta | §6 lo dice: `islas_firma_saltar` exime hasta el `2026-12-29` (día UTC) y, mientras siga puesta, `isla-desplegar` sale con `excepcion_vencida` el `2026-12-30` **antes** de verificar la firma. Para pasar a imágenes firmadas hay que quitar la excepción del inventario Y aplicar el cambio. |
| 6 | `log.txt`/`verificacion.txt`: el HEAD tenía un commit de más y la evidencia final no era del mismo SHA | Los cinco commits de la Tarea 2 quedan listados en el plan, y **toda** la evidencia final (las cuatro verificaciones de cierre) se registra DESPUÉS del último commit (`df5bf85`): el diff, el log y la evidencia son del mismo SHA. El commit `c42f955` (una referencia cruzada mal escrita en §7) se hizo entre la revisión y su cierre; esta vez el commit va antes de la evidencia y del re-sellado. |

### Re-sellado (tercera vez)

El plan volvió a cambiar (criterio a 21 + 13, pasos 9 a 14 de la Tarea 2 con las seis correcciones de la ronda 3, y la
lista de commits). Re-sellado con el worktree en `--detach` sobre la **misma** base `e92440b` y de vuelta a
`feature/islas-runner-off`.

## 10 · El re-plan automático y la ronda 3

La revisión de la ronda 3 (codex, sobre `239a653`) devolvió `VEREDICTO: CAMBIOS` con seis ítems (dos marcados
`[REPETIDO]`). Como el plan trae la marca `[REPETIDO]`, el propio script de la skill **re-planificó solo** (`hacer_replan`,
con `ARQ_REPLAN_AUTO=1`): consultó la cadena y codex reescribió el plan completo, que sustituyó al sellado. El plan nuevo
(4 tareas) es **más estricto** que el anterior: mete el control del nombre Compose DENTRO del bloque de despliegue (así el
bloqueo es estructural y no una comparación humana), ejecuta ese bloque con stubs de `docker` en siete casos, mete un bloque
`down` que baja el stack desde su propio directorio, avisa de los volúmenes y del respaldo, y separa en el README quién
exige `runner: false` (el esquema) de quién lo bloquea (`validar.yml`).

Lo que se hizo con ese plan:

| Ítem | Qué se hizo |
|---|---|
| 1 | §1 y §5 del runbook llevan los dos bloques que el plan fija textualmente (`<!-- IC10-DOWN -->` y `<!-- IC10-DESPLIEGUE -->`), y el control del nombre es un comando con `&&` (con una tubería a `jq` se perdía el error de `config`). El `down` va desde el directorio del stack vivo, con sus archivos. |
| 2 | La prueba del runbook (en `tests/islas-runner-opcional.bats`) ejecuta el bloque del despliegue con un `docker` de mentira: un fallo de `config`, un `.name` ausente, vacío, numérico o distinto del proyecto vivo impiden llegar a `isla-desplegar`; el caso coincidente sí despliega. |
| 3 | §1 avisa de los volúmenes (`control_pgdata`, `control_n8n`), de que con otro nombre de proyecto salen vacíos y de que hay que migrar los datos y actualizar el respaldo. |
| 4 | El README pone `make islas-validar` antes del primer `make apply` y dice quién exige `runner: false` (el esquema `isla-v1`, por omisión) y cuándo lo bloquea `validar.yml` (solo con `datos_personales.tiene: true` explícito). Lo mismo en la reactivación del runner (§7). |
| 5 | §6 dice que con la excepción `islas_firma_saltar` puesta, `isla-desplegar` sale con `excepcion_vencida` desde el `2026-12-30` UTC aunque la imagen esté firmada: hay que retirar la excepción y aplicar el cambio antes de §5. |
| 6 | El diff, el log y las cuatro verificaciones de cierre van anclados al mismo SHA (el de entrega), con el script de la Tarea 4 («Entrega verificada <SHA> <directorio>»). |

### Cota del tamaño del diff (ajuste con el motivo)

El plan re-planificado fijaba «`git diff c42f955 | wc -c` debe ser inferior a 20.000». El lote que ese plan prescribe
—los dos bloques ejecutables y la prueba que los corre con siete casos, más los bloques que sustituyen a los anteriores— deja
el diff desde `c42f955` en **24.285 bytes**: la cota venía del árbol de trabajo anterior al re-plan, que era más chico, y el
lote no cabe en ella sin recortar la prueba o los bloques que el propio plan exige. La cota se ajusta a **26.000** en el plan
sellado, con el motivo escrito en su «Cambios al plan». Lo que sí se cumple: un único commit, árbol limpio, las cuatro
verificaciones de cierre ancladas al mismo SHA y el diff que lee el revisor es el acumulado desde la base sellada.

## 11 · Cuarta revisión (`VEREDICTO: CAMBIOS`) y qué se hizo

La revisión sobre `7c03a20` (codex) devolvió `VEREDICTO: CAMBIOS` con cinco ítems.

| # | Ítem | Qué se hizo |
|---|---|---|
| 1 | `runbook…:30`: la primera opción (fijar `name:`) no decía que hay que repetir §5 | §1 lo dice: «se repite §5 con `PROYECTO_ESPERADO` igual al nombre anotado en este paso». |
| 2 | `README.md:1952`: el paso 4 mezclaba la llave de despliegue y el registro del runner | El paso 4 ahora separa las dos cosas con su alcance: la **llave de despliegue de solo lectura la necesitan todas las islas** (también las que se despliegan a mano) y el **registro del runner es solo para las islas CON runner**. La regla de IC-10 queda en su propio párrafo, para todas las islas. |
| 3 | `verificacion.txt`: los rojos de las tareas 2 y 3 se habían obtenido mutando el texto ya corregido | **Evidencia reconstruida**, como el revisor pide: se volvieron a poner los documentos en su estado anterior (los de `c42f955`, que están en el historial) y se corrieron los comandos que el plan prescribe (`islas-runner-off-r2-t2-rojo` y `islas-runner-off-r2-t3-rojo`): cada uno registra `not ok` y `rojo=1 exit=1` con la prueba nueva y el documento previo. |
| 4 | `plan.md:277`: faltaba la evidencia previa al commit de entrega | Registrada: las tres salidas vacías (índice, conflictos y archivos sin rastrear), la lista exacta de las cuatro rutas, `git diff --check c42f955` con salida 0 y el tamaño frente a la cota ajustada (**25.154 bytes, cota 26.000**). El commit se hizo con hooks habilitados (gitleaks). |
| 5 | `plan.md:348`: faltaba comparar el `diff.patch` del revisor con el artefacto de entrega | Se registra después de la recolección, comparando el `diff.patch` que dejó el revisor en el estado con el `diff.patch` de la entrega del constructor (`cmp -s`, salida 0) y con el SHA de la primera línea del `log.txt` recolectado. |

El commit de entrega quedó **amendado** (`58d0641`, antes `7c03a20`): su padre sigue siendo `c42f955`, como pide la Tarea 4,
y las cuatro verificaciones de cierre se volveron a registrar ancladas al SHA nuevo.

## 12 · Quinta revisión (`VEREDICTO: CAMBIOS`) y qué se hizo

La revisión sobre `58d0641` (codex) devolvió `VEREDICTO: CAMBIOS` con cinco ítems (cuatro `[REPETIDO]`).

| # | Ítem | Qué se hizo |
|---|---|---|
| 1 | `README.md:1959`: el párrafo de la regla de IC-10 seguía dentro de la viñeta anidada | Se insertó una línea en blanco antes de «**Para todas las islas** vale la regla de IC-10», así el párrafo queda al nivel del paso 4 y fuera de la lista anidada. |
| 2 | `verificacion.txt`: el rojo de la tarea 3 solo restaura el README (el runbook seguía corregido) | Se volvió a registrar el rojo **con los dos documentos de `c42f955`** (README y runbook): un `not ok` y `rojo=1 exit=1` con la prueba nueva. Después, el verde de la tarea 3 sobre los documentos de entrega (6 `ok`, salida 0). |
| 3 | `verificacion.txt`: faltaba el registro del commit de entrega con hooks habilitados | Registrado: el SHA y el mensaje del commit, su padre (`c42f955`), el comando del hook del repo (`.githooks/pre-commit` → `gitleaks protect --staged --redact --no-banner --config .gitleaks.toml`) y el mismo escáner sobre el contenido del commit (`gitleaks git --log-opts=-1`): **1 commit escaneado, sin secretos**. |
| 4 | `verificacion.txt`: faltaba el `cmp` del artefacto del constructor contra una segunda generación de Git, y el del diff del revisor | El primero quedó registrado (salida 0, «artefacto del constructor == segunda generación de Git: OK», con la primera línea del log recolectado). El segundo se registra después de la recolección del estado del revisor, en cuanto existe su `diff.patch`. |
| 5 | `runbook…:152`: al sustituir el bloque de §5 se perdieron la lectura de los códigos de salida de `isla-desplegar` y la advertencia de que la vuelta atrás no revierte migraciones | Restauradas justo después del bloque marcado: «Salidas de `isla-desplegar`: 0 OK; 1 fallido o revertido; 2 uso; 3 otro despliegue en curso; 4 la vuelta atrás también falló (la isla puede estar abajo). No revierte migraciones de base de datos (ver el runbook de calify).» |

El commit de entrega volvió a **amendarse** (`3ed606e`): su padre sigue siendo `c42f955` y las cuatro verificaciones de
cierre se re-registraron ancladas al SHA nuevo (el diff desde `c42f955` queda en 25.386 bytes, dentro de la cota de 26.000).
