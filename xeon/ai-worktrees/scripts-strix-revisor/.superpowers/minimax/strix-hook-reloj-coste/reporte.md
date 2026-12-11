# strix-hook-reloj-coste — informe de construccion

Rama `bugfix/minimax-strix-hook-reloj-coste`, base `e107b57`. Worktree
`/home/cesar/Dev/scripts/.worktrees/strix-hook-reloj-v2`. Sin push, sin PR, sin merge.

## Que se implemento

### Tarea 1 — dos relojes y 25 turnos por defecto

`strix-guard/hooks/post-commit`:

- `TIMEOUT` (interno, el que recibe el escaner) = `STRIX_GUARD_HOOK_TIMEOUT` o **40m**.
- `MAX_TURNS` = `STRIX_GUARD_HOOK_MAX_TURNS`, o `STRIX_GUARD_MAX_TURNS`, o **25**.
- El reloj **externo** (el `timeout --kill-after=2m` que envuelve al escaner) es
  **el interno + 300s**, expresado en segundos. El externo arranca antes (antes de
  la copia aislada y del preflight): con el MISMO valor le ganaba al interno y el
  SIGTERM mataba al escaner antes de que escribiera su informe de "escaneo
  incompleto".
- `segundos_de()` acepta `<n>`, `<n>s`, `<n>m`, `<n>h` y `<n>d` (los sufijos de
  `timeout`). Un valor que no casa con `^[0-9]+[smhd]?$` **no escanea**: el hook
  anota `Strix: STRIX_GUARD_HOOK_TIMEOUT no válido (<valor>); no se escanea` en su
  log y sale 0 — el commit nunca se rompe.
- Antes de lanzar el hijo, el log lleva `Strix: reloj interno <T> (<s>s), externo
  <s+300>s, turnos <MAX_TURNS>`.
- El hijo recibe los valores como argumentos posicionales (`$1..$7`), sin
  interpolarlos en el codigo de `bash -c`.

`strix-guard/README.md`: la tabla de topes pasa a hook `diff` = 25 turnos / 40m
interno (externo +5m); la rotacion sigue en 60 / 60m y el default del script en
25 / 40m. Se explica el porque del coste (95-216 disparos/dia, 320-720M tokens/dia
a 60 turnos) y el de los dos relojes.

### Tarea 2 — el informe de un escaneo anterior no se atribuye al commit

El hijo guarda `INICIO="$(date +%s)"` antes de lanzar el escaneo y solo usa el
informe si su mtime (`stat -c %Y`) es **posterior o igual** a esa hora. Si no,
anota `Strix: el escaneo no genero informe nuevo (ver <LOG>)` en vez de reportar
los hallazgos del escaneo anterior del mismo dia como si fueran de este commit.

## Verificacion (codigos reales en `verificacion.txt`)

| Que | Comando | Rojo | Verde |
|---|---|---|---|
| Tarea 1 | `bats -f "25 turnos y 40m\|supera al interno\|no valido no escanea" strix-guard/tests/hooks-regression.bats` | exit 1 (3/3 `not ok`) | exit 0 (3/3 `ok`) |
| Tarea 2 | `bats -f "informe viejo" strix-guard/tests/hooks-regression.bats` | exit 1 (`not ok`) | exit 0 (`ok`) |
| Final | `bats strix-guard/tests/hooks-regression.bats strix-guard/tests/strix-guard.bats` | — | exit 0 (todo `ok`) |
| Final | `shellcheck -x strix-guard/hooks/post-commit` | — | exit 0 |
| Final | `bash -n strix-guard/hooks/post-commit` | — | exit 0 |
| Final | `red-team-fuzzer .` | — | exit 0 (0 ALTO, 0 MEDIO) |
| Final | `universal-pattern-detector --with-semgrep .` | — | exit 0 (0 ALTO, 0 MEDIO, 0 BAJO) |
| Final | `secreto-gate.bats`: el UNICO fallo es el preexistente | — | exit 0 |

Los cuatro tests nuevos pasan y **ningun test existente se modifico** (solo se
anadio el helper `log_hook`).

## Desviacion del plan

El plan disparaba el test del reloj dos veces sobre el **mismo** repo. El hook
serializa los escaneos por repo con `flock` (y el hijo en segundo plano hereda
el fd), asi que la segunda invocacion puede encontrar el lock tomado: una
carrera, no un fallo real. Se implemento el **mismo contrato con dos repos**
(`reloj-externo` y `reloj-externo-segundos`), como autorizo el arquitecto. Ver
`bloqueo-1-resuelto.md`.

## Fuera de alcance respetado

No se toco `strix-guard/strix-guard` (cambiar su sha256 rompe los pins
`da34f9b8...` de la flota), ni `strix-guard/systemd/*`, ni el instalador, ni el
propagador, ni los hooks de ningun repo de `~/Dev`. Sin push, sin PR, sin merge.

## Revision del arquitecto

`claude-arquitecto.sh revisar strix-hook-reloj-coste` (cadena de esta sesion:
codex -> gemini -> copilot -> minimax) devolvio **APROBADO-PROVISIONAL** (codigo
4), con `revision-1.md`: *"Los criterios de aceptacion se cumplen; el unico fallo
reportado es el preexistente y explicitamente permitido en `secreto-gate.bats`. No
detecte problemas de seguridad ni cambios funcionales fuera de alcance."*

El codigo 4 es provisional: la confirmacion la da otro arquitecto (el Claude que
revisa esta sesion). No hay nada que confirmar para publicar: el plan prohibe
push, PR y merge.

La compuerta de entrega (`comprobar-entrega.sh`) pasa con 0 motivos: cada tarea
del plan tiene su bloque verde con codigo de salida real, los dos escaneres
corrieron con 0 y no queda nada sin commitear fuera de `.superpowers`.

## Pendiente para el arquitecto

El unico test en rojo de la suite completa es **preexistente** y ajeno a este
plan: `secreto: sin rango tiene el MISMO alcance que el oraculo de gitleaks`
(gitleaks 8.30.1 ya no dispara su regla `aws-access-token` sobre la clave
sintetica del fixture; el gate, con su patron propio `AKIA[0-9A-Z]{16}`, si).
Su arreglo toca `strix-guard/strix-guard`, que este plan pone fuera de alcance.
