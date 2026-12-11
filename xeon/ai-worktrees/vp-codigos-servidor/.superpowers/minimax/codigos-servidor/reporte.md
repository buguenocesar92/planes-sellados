# Reporte — plan `codigos-servidor`

Slug: `codigos-servidor` · Rama: `feature/claude-codigos-servidor-develop-20261206` · Worktree: `/home/cesar/ai-worktrees/vp-codigos-servidor`
Base del sello: `aec7407838bad33dcc316b5e449e02450703c0af` (PR #119) · Fusionado con `graneros/develop` (`22480c280c469b6af5caad313c205610b32fad68`)

## Qué hizo esta corrida

Retomada de un carril pausado: las Tareas 1 a 3 ya estaban commiteadas (`f5809d59`, `96cbdb96`, `f8302b88`). Esta corrida
cerró la **Tarea 4** (reglas de `codigos_autorizacion` tras la fusión) y la **Verificación final**.

## Commits de la rama

```
$ git log --oneline 22480c28..HEAD
f8302b88 fix(códigos): el panel muestra el motivo del servidor cuando rechaza la emisión (sesión revocada, sin permiso, sin nombre, solicitud inválida)
96cbdb96 fix(códigos): emitirCodigoAutorizacion rechaza la sesión revocada como el resto de callables
aec74078 fix(reglas): solo el servidor crea códigos de autorización (cierra el oráculo)
dfe78dbf feat(códigos): el panel pide el código al servidor en vez de crearlo
9d0b2812 feat(códigos): callable emitirCodigoAutorizacion con App Check y MFA
c1c3893d feat(códigos): núcleo de la emisión de códigos en el servidor — mueve la creación al servidor
```

El commit de fusión (`f5809d59 Fusiona graneros/develop (revocación de sesión y guardias) en la rama de códigos
emitidos por el servidor`) no aparece en ese listado porque `git log` lo resuelve contra el padre ya incluido; el
topología real es:

```
$ git log --oneline --graph -6
* f8302b88 fix(códigos): el panel muestra el motivo del servidor cuando rechaza la emisión ...
* 96cbdb96 fix(códigos): emitirCodigoAutorizacion rechaza la sesión revocada como el resto de callables
*   f5809d59 Fusiona graneros/develop (revocación de sesión y guardias) en la rama de códigos emitidos por el servidor
|\
| *   22480c28 Merge pull request #190 from Graneros-Municipalidad/bugfix/claude-jsdom31-20261204
```

## Diff contra develop

```
$ git diff --stat 22480c28 HEAD
... 34 files changed, 1140 insertions(+), 219 deletions(-)
```

(archivos: `app/functions/src/codigos/emitirCodigoAutorizacion.js`, `app/src/hooks/useFirestore.js`,
`app/functions/tests/unit/emitirCodigoSesionRevocada.test.js`, `app/tests/unit/codigoSesionRevocadaCliente.test.js`,
`app/firestore.rules`, `app/src/lib/permisos.js`, `app/functions/compartido/*`, los tests de reglas y de unidad que
adaptan los números de la fusión).

## Sonda del emulador (Tarea 4, paso 2)

```
$ bash .superpowers/minimax/codigos-servidor/sonda-emulador.sh; echo "sonda=$?"
emuladores: firestore=30307 auth=30308 functions=30309
i  emulators: Starting emulators: firestore
✔  firestore: Firestore Emulator was started in standard edition.
✔  firestore: Firestore Emulator UI websocket is running on 9150.
i  Running script: true
✔  Script exited successfully (code 0)
sonda=0
```

`git status --short -- app/firebase.test.json` quedó vacío: el `trap` restauró el archivo.

## Hallazgos de esta corrida

1. **El comando de la Tarea 4 no filtra: corre la suite COMPLETA de reglas.**
   El plan escribe `FILTROS="tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js"
   npm --prefix app run test:reglas`, pero `scripts/ci/relojDeMediodia.mjs` borra el `FILTROS` heredado del entorno
   (`entornoDelComando()`: `if (filtros.length > 0) env.FILTROS = ...; else delete env.FILTROS`) y solo lo vuelve a poner
   con los argumentos que llegan después de `--`. La corrida fue, entonces, la suite completa de reglas
   (~98 archivos, 33 min), no las dos suites del contrato. El texto literal del plan se respetó (el plan exige el
   mismo texto en la verificación) y el resultado cubre de más lo que la Tarea 4 pedía. Para filtrar de verdad:
   `npm --prefix app run test:reglas -- <ruta> <ruta>`.
2. **Bloque de verificación interrumpido (retirado con nota).** El carril anterior se pausó a mitad de la Tarea 4 y
   dejó en `verificacion.txt` una marca `inicio` sin su `fin`. `verificar.sh` no admite anexar sobre un bloque abierto
   (sale 65) y el constructor no puede dejar bloques abiertos: se retiró esa marca y su salida parcial —dejando una
   nota explicativa— y se repitió el MISMO comando completo, que queda registrado con su código de salida real. El
   espejo de la evidencia (`verificacion.espejo`, fuera del repo) se editó con el mismo recorte para que siga siendo
   byte a byte igual a `verificacion.txt`.

## Comandos que corrieron (con su código de salida)

Todo con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor <tarea|final> '<comando>'`;
la salida completa está en `verificacion.txt` (27 bloques, todos en verde) y su espejo byte a byte igual fuera del repo.

| Tarea | Comando | Resultado |
|---|---|---|
| 1 | `bash .superpowers/minimax/codigos-servidor/comprobar-premisas.sh` | 0 |
| 1 | `bash .superpowers/minimax/codigos-servidor/comprobar-marcadores.sh` | 0 |
| 1 | `bash .superpowers/minimax/codigos-servidor/comprobar-llamables.sh` | 0 |
| 1 | `npm --prefix app/functions run verificar-compartido` | 0 |
| 1 | `bash .superpowers/minimax/codigos-servidor/comprobar-reglas.sh` | 0 |
| 1 | `cd app/functions && npx vitest run tests/unit --exclude tests/unit/sesionGuardia.test.js` | 0 |
| 1 | `test -z "$(git status --short)"` | 0 |
| 1 | `timeout 2400 npm --prefix app run test:unit` | 0 |
| 1 | `esperar-rojo.sh app/functions tests/unit/sesionGuardia.test.js 31 …` (rojo esperado de la guardia) | 0 |
| 2 | `esperar-rojo.sh app/functions tests/unit/emitirCodigoSesionRevocada.test.js 3 …` (rojo esperado) | 0 |
| 2 | `esperar-rojo.sh app/functions tests/unit/sesionGuardia.test.js 33 …` (rojo esperado) | 0 |
| 2 | `cd app/functions && npx vitest run tests/unit/emitirCodigoSesionRevocada.test.js tests/unit/sesionGuardia.test.js tests/unit/emitirCodigoAutorizacion.test.js` | 0 |
| 2 | `test -z "$(git status --short)"` | 0 |
| 2 | `npm --prefix app/functions run test:unit` | 0 |
| 2 | `npm --prefix app/functions run verificar-compartido` | 0 |
| 3 | `esperar-rojo.sh app tests/unit/codigoSesionRevocadaCliente.test.js 5 …` (rojo esperado) | 0 |
| 3 | `cd app && npx vitest run tests/unit/codigoSesionRevocadaCliente.test.js tests/unit/hookCodigoAutorizacion.test.js tests/unit/codigoServidorCliente.test.js` | 0 |
| 3 | `test -z "$(git status --short)"` | 0 |
| 3 | `timeout 2400 npm --prefix app run test:unit` | 0 |
| 4 | `bash .superpowers/minimax/codigos-servidor/comprobar-reglas.sh` | 0 |
| 4 | `node scripts/ci/puertosLibres.mjs && FILTROS="…" timeout 2400 npm --prefix app run test:reglas` | 0 |
| final | `npm --prefix app/functions run test:unit` | 0 |
| final | `test -z "$(git status --short)"` | 0 |
| final | `timeout 2400 npm --prefix app run test:unit` | 0 |
| final | `timeout 2400 red-team-fuzzer --base 22480c280c469b6af5caad313c205610b32fad68 .` | 0 |
| final | `HOME=/home/cesar timeout 2400 universal-pattern-detector --with-semgrep --base 22480c280c469b6af5caad313c205610b32fad68 .` | 0 |

### Resultados de las suites

- Reglas de Firestore (Tarea 4): **98 archivos, 1300 tests, todos en verde** (1995 s). Incluye las dos suites del
  contrato (`codigosEmisionServidor.rules.test.js` y `codigosAlcalde.rules.test.js`) y también `firestore.rules.test.js`.
- Unitarios de `app/functions`: **39 archivos, 568 tests** (11,7 s).
- Unitarios de `app` (jsdom): **573 archivos + 1 omitido, 6286 tests + 6 omitidos** (636 s).
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, 13 BAJO (métodos
  largos preexistentes de `app/src/hooks/useFirestore.js`, ninguno de este cambio).

## Sin verificar

- `npm --prefix app run test:funciones` — integración de functions con los emuladores de auth, firestore y functions.
  NO verificado en esta tarea: requiere push/PR (fuera de alcance); pendiente antes de mergear.

(La suite completa de reglas, que el plan daba por no verificada, SÍ corrió en esta tarea: el `FILTROS` del entorno no
llega al envoltorio y la corrida fue la de todo `tests/reglas` — ver el hallazgo 1 —, en verde.)
