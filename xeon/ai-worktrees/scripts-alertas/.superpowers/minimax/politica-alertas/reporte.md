# Informe de construcción — `politica-alertas`

Rama `feat/politica-alertas` (worktree `~/ai-worktrees/scripts-alertas`). Las 4 tareas del
plan quedaron implementadas, verificadas y commiteadas. Después vinieron una revisión con
CAMBIOS y una ronda de corrección, también verificada y commiteada.

## Ronda de corrección (revisión 1)

Los 5 cambios pedidos por la revisión, con su commit y su test:

| # | Qué pedía la revisión | Cómo quedó | Commit |
|---|---|---|---|
| 1 | La opción de curl estaba mal escrita (`--fsS`): el curl real no la reconoce y ningún envío habría salido | `-fsS -m 20 -o /dev/null -X POST …` | `abda129` |
| 2 | Ningún test miraba los flags de curl | El test comprueba la llamada completa y el curl simulado rechaza las opciones que no existen, como el real | `abda129` |
| 3 | `--despachar` recortaba el cuerpo y vaciaba el buffer: las entradas que no cabían se perdían en silencio | Van las entradas que caben, el mensaje cierra avisando cuántas había (`… (recortado: N entradas en total)`) y lo que no cupo queda en el buffer | `7790bcf` |
| 4 | El ejemplo de las docs mandaba un rollback como `urgente` cuando la tabla lo clasifica `AVISO` | El ejemplo usa `aviso` y las claves del ejemplo salen de la tabla | `62b38a6` |
| 5 | La sección URGENTE se contradecía: lo urgente «degrada al informe» y «no puede esperar al informe» | Dice que al pasarse el cupo se degrada con el prefijo `[degradada:urgente]` y que hay que revisar qué emisor genera ruido | `62b38a6` |

También se resolvieron los dos riesgos menores que la revisión dejó anotados (no
bloqueaban, pero quedaban en el código):

- **Dos procesos con la misma clave al tiempo podían mandar los dos.** El dedup se
  comprobaba y se registraba en locks separados. Ahora la marca y el cupo de la hora se
  apartan juntos bajo un solo lock **antes** de salir a la red: el que llega segundo ve
  la marca y sale como `duplicada`. Hay un test con dos procesos en paralelo (`CURL_SLEEP`
  ensancha la ventana) que fallaba antes del arreglo.
- **El cupo por hora se consumía aunque `curl` fallara.** Ahora un envío fallido suelta
  la marca y el cupo: la alerta puede salir otra vez y la hora no se gasta en un fallo.

Con el cambio anterior, el dedup sigue guardando el epoch del último envío exitoso
—la marca se borra si el envío falla—, pero se escribe antes de enviar. El precio de
esa elección: si el proceso muere entre la marca y el envío, la clave queda bloqueada
hasta que pase la ventana (1 h por defecto). Se prefirió eso a mandar dos veces la misma
alerta urgente.

### Evidencia de la ronda

Todo en `verificacion.txt`, con el código de salida real:

- Tarea 1: rojo (el curl simulado rechaza `--fsS` y cae toda la suite) → verde 28/28 →
  shellcheck 0.
- Tarea 2: rojo (los 2 tests nuevos fallan: el cupo quemado y la carrera del dedup) →
  verde 30/30 → shellcheck 0.
- Tarea 3: rojo (el despacho no avisa del recorte) → verde 31/31 → shellcheck 0.
- Tarea 4: rojo (el ejemplo contradice la tabla y la sección URGENTE no dice qué pasa
  al pasarse el cupo) → verde 7/7 de `alerta-docs.bats` → suite completa 38/38.
- Final: `bats tests/alerta.bats tests/alerta-docs.bats && shellcheck alerta/alerta
  bin/reporte-proyectos` → 0; `red-team-fuzzer . && universal-pattern-detector
  --with-semgrep .` → 0.

El `verificacion.txt` de esta ronda **no** se editó a mano: los rojos salen del fallo de
las aserciones nuevas (que no imprimen los valores del test) y no de un comando inexistente,
así que los secretos sintéticos nunca llegaron al archivo. El saneado de la ronda
anterior sigue en pie, con su nota en la primera línea.

## Qué se implementó

| Tarea | Archivos | Estado |
|---|---|---|
| 1. Wrapper base (niveles, validación, credencial, filtro de secretos) | `alerta/alerta`, `tests/alerta.bats` | `a81757f` |
| 2. Dedup por clave y límite de tasa por hora | `alerta/alerta`, `tests/alerta.bats` | `fc9cec2` |
| 3. Nivel informe, buffer y timer de 2 h | `alerta/alerta`, `alerta/systemd/*`, `tests/alerta.bats` | `19bc6b6` |
| 4. `docs/alertas.md` y migración de ejemplo | `docs/alertas.md`, `bin/reporte-proyectos`, `tests/alerta-docs.bats` | `3faeb31` |

Sin patrón de diseño: el plan evaluó que no lo amerita (3 niveles fijos, sin punto de
extensión), y así quedó.

## Evidencia (primera ronda)

Todo en `verificacion.txt`, con el código de salida real de cada comando:

- Tarea 1: rojo (11 tests fallan, el script no existe) → verde 11/11 → shellcheck 0.
- Tarea 2: rojo (3 de los 10 nuevos fallan; los 7 guardianes pasaban trivialmente porque
  todavía no había dedup) → verde 21/21 → shellcheck 0.
- Tarea 3: rojo 7/7 → verde 28/28 → shellcheck 0.
- Tarea 4: rojo 5/5 → verde 5/5 → suite completa 33/33 → shellcheck 0.
- Final: `bats tests/alerta.bats tests/alerta-docs.bats && shellcheck alerta/alerta
  bin/reporte-proyectos` → 0; `red-team-fuzzer . && universal-pattern-detector
  --with-semgrep .` → 0 (ambos escáneres).
- `git diff --name-only origin/main...HEAD` lista solo las rutas que el plan permite.

## Decisiones que el plan dejaba abiertas

1. **El dedup de la degradación.** La degradación por cupo NO registra dedup: no hubo
   envío, y el contrato dice que el dedup guarda "el epoch del último envío exitoso".
   Así el aviso sale en cuanto la hora se libere. El nivel `informe` sí registra dedup
   al acumularse, porque "acumular es entregar" y el plan dice que ahí el dedup aplica
   igual.
2. **El dispatch se hace con el lock tomado.** Leer, mandar y vaciar el buffer van bajo
   el mismo `flock`, para que no se pierdan entradas que se acumulen mientras sale el
   mensaje. Es lo contrario del envío normal, que va sin lock (solo el estado usa lock).
3. **El cuerpo del informe se recorta** para que el mensaje entre en el límite de
   Telegram, con la cabecera `Informe (N)` siempre completa. (En la ronda de corrección
   esto cambió: el recorte avisa cuántas entradas había y lo que no cupo queda en el
   buffer.)
4. **La clave del dedup** es `sha1(nivel:clave)`, tal como dice el plan: la misma clave
   en niveles distintos no se pisa.

## Desviaciones del plan (con su motivo)

1. **Conteo de tests.** El plan espera 12/22/29/34; el archivo de tests del plan tiene
   11 `@test` en la Tarea 1, no 12. Los conteos reales son 11/21/28/33. El propio plan
   dice "contar los `@test` del archivo": los tests son los del plan, sin cambios.
2. **`bin/reporte-proyectos` tiene 3 líneas más que el vivo.** El plan exige que el diff
   contra `~/bin/reporte-proyectos` muestre solo la llamada, y también que
   `shellcheck bin/reporte-proyectos` salga 0. Son incompatibles: el script vivo tiene
   `deps_ok` calculado y nunca usado (código muerto), y shellcheck lo marca ALTO. Se
   añadió la directiva `# shellcheck disable=SC2034` con su comentario; el
   comportamiento en ejecución no cambia. El diff queda: la llamada + la directiva.
3. **`verificacion.txt` fue saneado.** El rojo de la Tarea 1 imprimió en el log los
   secretos **sintéticos** del test (el test arma credenciales falsas a propósito, para
   probar el filtro). Esos valores se taparon con `[REDACTED]` — el archivo lo dice en
   su primera línea. Los comandos, los códigos de salida y el orden de las marcas son
   los que escribió `verificar.sh`. Sin este saneamiento, `red-team-fuzzer` marca la
   evidencia con exit 1 y la compuerta de entrega rechaza la entrega.

## Fuera de alcance (no se hizo, por diseño)

No se instaló nada en vivo: sin symlink `~/.local/bin/alerta`, sin copiar el timer a
`~/.config/systemd/user`, sin reemplazar `~/bin/reporte-proyectos`. No se tocó
`avisar-telegram` ni ningún otro emisor. No se envió nada a Telegram real ni se leyó
`~/.config/ci-xeon/telegram.env`: la credencial de los tests es un archivo falso en
`$BATS_TEST_TMPDIR`.

## Riesgo que conviene tener presente

El token del bot viaja en la URL de `curl`, o sea en el `argv` del proceso: lo ve un
`ps` de otro usuario del mismo equipo. Es el mismo mecanismo de `avisar-telegram`, y el
plan lo fija así; si se quiere taparlo, la alternativa es `curl --config` con la URL en
un archivo 600, que ya está fuera de este plan.
