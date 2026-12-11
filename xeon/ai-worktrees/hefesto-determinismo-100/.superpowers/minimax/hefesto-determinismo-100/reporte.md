# hefesto-determinismo-100 — Correcciones r8 (sobre 647919b)

- **Rama:** `feature/determinismo-100` · **Base del plan:** `7f7b9b1` · **Ronda:** correcciones r8
- **Alcance de esta ronda:** solo las 5 correcciones r8 (vinculantes). Las Tareas 0-7 y la
  verificación final de la ronda anterior están cumplidas en `55b0e0c`..`647919b` y no se tocaron.
- **Commits de esta ronda:** `c34585d`, `2293401`, `ae36be3`, `d3c1515`, `43a2097`.

## Qué se construyó

### r8.1 — La credencial de Redis sale del argv en todas las formas de URL

`estado.sh` (`_redis_separar`): el *userinfo* va hasta el **último `@`** (una contraseña puede
traer `@`) y el usuario es lo que hay antes del **primer `:`**. Si el *userinfo* no tiene `:`,
es solo contraseña. La URL que va a `redis-cli -u` nunca lleva credenciales; la contraseña viaja
solo por `REDISCLI_AUTH` y el usuario por `--user`.

| Forma | Contraseña | Usuario |
|---|---|---|
| `redis://clave@host` | `clave` | — |
| `redis://usuario:clave@host` | `clave` | `usuario` |
| `redis://usuario:cla:ve/3@host` | `cla:ve/3` | `usuario` |
| `redis://usuario:cl@ve@host` | `cl@ve` | `usuario` |

Antes, `redis://clave@host` y `redis://usuario:cl@ve@host` no entraban en el patrón: la URL
completa (con la contraseña) llegaba tal cual a `redis-cli`, y se veía en `ps`.

**Tests nuevos:** `es13` (las cuatro formas: la contraseña llega por `REDISCLI_AUTH`, no está en
el argv, la URL no trae credenciales, el usuario va en `--user`, y no sale por stdout/stderr) y
`bo6b` (las tres formas de `bo6`, con muestreo de `ps` mientras corre el lock: la contraseña no
aparece en la tabla de procesos). Los guards de `det-estado.bats` y `det-bordes.bats` que
exigían `:` antes de `@` se cambian por `^a:rediss?://.*@` (cualquier credencial en la URL).

### r8.3 — Un error de Redis cae a disco y no se toma como lock ocupado

`redis-cli` va con `-e` (sale con código distinto de 0 ante un error de Redis) y, además, se
detectan las respuestas de error que llegan como texto (`-ERR`, `-OOM`, `-READONLY`, `-NOPERM`,
`-WRONGTYPE`). Antes, un `-READONLY` (réplica de solo lectura) salía como «el lock está
ocupado»: el recurso quedaba bloqueado sin que nadie lo tuviera.

**Test nuevo:** `es14` (dos modos: el error en modo crudo, con `-` delante y salida 0, y el error
normal con salida 1; en los dos el lock se toma **en disco**, sale 0 y avisa por stderr).

### r8.2 — `locks-vencidos.sh` sin TOCTOU

El `.meta` vencido se borra solo bajo el `flock` del `.lock` (el mismo candado que toma
`estado.sh`) y con la expiración **releída dentro de la sección crítica**. Antes se leía la
expiración y se borraba sin candado: un lock que otro dueño tomaba en medio se perdía.

**Test nuevo:** `mt8` (un `awk` falso devuelve la expiración vieja y, de paso, simula que otro
dueño toma el lock en ese instante; el `.meta` tiene que sobrevivir, con el dueño nuevo).

### r8.4 — `ro5` sin pasar vacío

`ro5` comparaba el sha256 de `verificacion.txt` antes y después del paquete, pero el archivo no
existía: comparaba vacío contra vacío. Ahora el `setup` crea un `verificacion.txt` **con
contenido** (bloque completo, inicio y fin, para que `verificar.sh` no lo tome por bloque
abierto) y el test exige que el sha256 exista.

### r8.5 — `di3` exige el `systemctl enable` dentro del heredoc

El detector solo miraba si había un `<<'EOF'` **antes** de la línea: un `systemctl --user enable`
**después** del EOF pasaba. Ahora la línea tiene que quedar entre el `<<'EOF'` y su `EOF` de
cierre. El test trae el caso negativo: un archivo con un `enable` dentro del heredoc y otro
después; el de después tiene que detectarse.

## Desviaciones respecto de la corrección r8 (numeración de tests)

La r8 nombraba `es11` (las tres formas) y `es12` (Redis `-READONLY`), y `mt7` (TOCTOU). Esos
nombres **ya estaban usados** por tests de las rondas anteriores (`es11`: un lock de disco
bloquea con Redis arriba; `es12`: la contraseña no va en el argv; `mt7`: un repo fuera de la
lista válida se ignora), y renombrarlos habría borrado cobertura ya aceptada. Se agregaron al
final: **`es13`** (las formas de URL), **`es14`** (el error de Redis) y **`mt8`** (el TOCTOU).
`bo6b` sí lleva el nombre que la r8 indica. La cobertura pedida está completa; solo cambia la
numeración.

## Zona sensible — requiere `confirmar` de otra casa

Esta ronda modificó `estado.sh` (`_redis_separar` y `_redis_ejecutar`), del que depende
`semaforo-lib.sh`: **zona sensible**, la confirmation tiene que darla una casa que no sea
Codex (objeción nº 12 de r7b). La Tarea 2 ya lo era.

**Nota sobre el alcance:** el «Fuera de alcance» del plan (línea 600: «en `estado.sh`, cualquier
línea distinta de la 88») contradice las correcciones r8, que exigen cambiar `estado.sh:44-50` y
`estado.sh:71-73`. Se resolvió a favor de r8 (la revisión posterior y vinculante, que nombra las
líneas exactas); el cambio se limitó a esas dos funciones.

## Verificaciones

| Bloque en `verificacion.txt` | Resultado |
|---|---|
| `tarea=7 rojo=1` × 4 (es13, bo6b, es14, mt8) | exit 0 — los tests fallaron por la razón correcta: la contraseña en el argv, el error de Redis tomado como ocupado, el lock vigente perdido |
| `tarea=7 rojo=1` × 2 (ro5, di3) | exit 0 — el test pasaba vacío / no detectaba el `enable` fuera del heredoc |
| `tarea=7` (los bats focales y `run-all.sh`) | exit 0 — suite completa en verde, **0 omitidos** |
| `tarea=final` × 7 (run-all, shellcheck, diff de archivos modificados, ruff, red-team-fuzzer, universal-pattern-detector, redis-server) | los 7 con exit 0 |

`git status --porcelain` no imprime nada. Sin push, sin merge, sin PR, sin `systemctl enable/start`,
sin timers activados.

## Notas para el cierre

- El comando 7 de la verificación final imprimió `/usr/bin/redis-server`: la ruta con Redis real
  **sí quedó probada**, no hay que avisar de «sin probar».
- La lista de archivos modificados de la verificación final (`--diff-filter=M` contra `7f7b9b1`)
  sigue siendo la de tres archivos (`SKILL.md`, `semaforo-lib.sh`, `aislar.bash`): `estado.sh`,
  `locks-vencidos.sh` y los `det-*.bats` son **nuevos** en esta rama, no modificados.
- `redis-cli` se invoca ahora con `-e`: si el Redis del host fuera una versión sin esa opción,
  `redis-cli` saldría con error y **todo** iría a disco. La opción existe desde Redis 2.x.
- En `$ARQ_GLOBAL/det/cuota/` quedan archivos `contador.lock` (uno por dominio y día). No los
  borra `cuota-rollover.sh`; queda como pendiente conocido, no como parte de esta tarea.
