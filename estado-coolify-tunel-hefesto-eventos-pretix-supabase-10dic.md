# Guard de tunel SSH: los casos al contrato vigente (canonico 3386a9b) — 10-dic

- Repo: `hefesto-eventos-pretix-supabase`
- Worktree: **`/home/cesar/ai-worktrees/tls-eventos-pretix-supabase-8dic`** · rama
  `feature/minimax-tls-destino-8dic` · commit `187656a` (local, sin push, sin PR ni merge).
  Los tres casos en rojo viven en este worktree (los que citan los informes del 8-dic y
  del 9-dic): el checkout de `~/Dev/personal/mvp/hefesto-eventos-pretix-supabase`
  (rama `coolify`) no tiene `scripts/estado-coolify.sh` ni `tests/coolify-estado.bats`.
- `scripts/estado-coolify.sh` **sin tocar**: sha256
  `46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6`, verificado antes y
  despues del commit.

## Que estaba en rojo

Tres casos de `tests/coolify-estado.bats` fijaban el contrato **anterior** del guard de
tunel: el que se fia de la subcadena "ssh" en la linea de `ss` y admite un `http://` a
cualquier loopback. El canonico 3386a9b exige mas: `COOLIFY_SSH_PID` obligatorio, la
direccion local **exacta** y `/proc/<pid>/cmdline` con un `ssh` y el `-L <host>:<puerto>`
esperado; sin prueba, salida **2** y el token **no** se manda.

## Cambios

| Fichero | Que hace |
|---|---|
| `tests/ayudante_tunel.bash` (nuevo) | Levanta un tunel SSH **real**: un `sshd` desechable sin root en un puerto libre (claves efimeras, `AllowTcpForwarding`), un destino local de prueba (`python3 -m http.server`) y un cliente `ssh` de verdad con `-L`. Todo se apaga por PID. |
| `tests/coolify-estado-tunel.bats` (nuevo) | 7 casos del contrato del tunel: 5 fail-closed + 2 legitimos. |
| `tests/coolify-estado.bats` | Los 3 casos en rojo adaptados al contrato vigente (ver abajo) y la cabecera actualizada al sha del canonico. |
| `.github/workflows/ci.yml` | Instala `openssh-server`: el caso legitimo levanta un `sshd` de verdad y sin el no se podria verificar. |

### Los tres casos en rojo, uno a uno

| Antes | Ahora |
|---|---|
| "un loopback con el tunel SSH declarado se acepta" (sin PID: el canonico lo rechaza) | "un loopback con el tunel SSH declarado **pero sin el PID del listener** se rechaza": salida 2, mensaje "PID del listener", la API no se llama. El caso legitimo pasa al fichero nuevo, con un `ssh` real. |
| "sin listener en el puerto del tunel se rechaza" (el mensaje cambio y el PID ahora es obligatorio) | Cliente `ssh` real con el `-L` esperado pero **sin listener** en la tabla de sockets: salida 2, "socket de SSH", la API no se llama. |
| "un socket que no es de un proceso SSH se rechaza" (el canonico ya no mira el nombre del proceso que dice `ss`) | "un **PID** que no es de un proceso SSH se rechaza": el PID declarado es el de la propia prueba (no es un `ssh`), asi que no hay prueba: salida 2, "socket de SSH", la API no se llama. |

## Casos (todos en verde)

| Caso | Resultado |
|---|---|
| `COOLIFY_SSH_PID` ausente, con un tunel real escuchando | salida **2**, mensaje "PID del listener", `curl` **no** llamado, token fuera |
| listener que **no** es SSH (el destino local de prueba) | salida **2**, "socket de SSH", `curl` **no** llamado |
| `COOLIFY_SSH_PID` de un PID que **no** es un `ssh` | salida **2**, "socket de SSH", `curl` **no** llamado |
| `ssh` real cuyo cmdline **no** lleva el `-L` esperado | salida **2**, "socket de SSH", `curl` **no** llamado |
| listener en **otra** direccion (comparacion exacta, no subcadena) | salida **2**, "socket de SSH", `curl` **no** llamado |
| **POSITIVO**: PID del `ssh` real + `-L` declarado + listener en la direccion | salida **0**, consulta hecha, token en el fichero de configuracion de curl (nunca en argv) |
| **POSITIVO**: lo mismo con el `-L` pegado (`-L127.0.0.1:<puerto>:...`) | salida **0** |

El token de las pruebas es **ficticio** (`token-de-prueba-000000000000`) y los casos
comprueban que no aparece ni en la salida ni en los argumentos de curl.

## Camino positivo: VERIFICADO (no queda pendiente)

El host tiene `sshd` (`/usr/sbin/sshd`) y se pudo levantar un tunel de verdad: el `sshd`
desechable del ayudante corre como el usuario de la prueba (sin root), con claves
efimeras, y el cliente `ssh` real deja el listener en la direccion local declarada. El
guard lo acepta con `COOLIFY_SSH_PID` y el `-L` que aparece en `/proc/<pid>/cmdline`, y
la consulta sale con codigo 0.

## El test nuevo detecta el contrato anterior

En una **copia desechable fuera del repo** se devolvio el script a la logica vieja
(subcadena "ssh" en la linea de `ss`, sin exigir el PID) y los tests nuevos **fallan**:
"sin el PID del listener", "un PID que no es un proceso ssh" y "un ssh cuyo cmdline no
lleva el `-L` declarado". El camino fail-closed queda detectado.

## Suite y escaneres

- `bats tests/`: **136 ok / 0 fallos** (antes 126 ok / 3 fallos).
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO (rc 0).
- `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 0 BAJO (rc 0).
- `gitleaks detect --no-git`: sin fugas (rc 0).
- `shellcheck -S warning -x` sobre los ficheros nuevos: limpio.
- Evidencia anexada (solo anadir) en `.superpowers/minimax/tls-destino-8dic/verificacion.txt`
  (`bats tests/` con salida real y codigo de salida 0).

## Notas

- La suite de este carril no usa Docker para estos casos: el tunel se levanta con el
  `sshd` de usuario y el `python3 -m http.server` del propio kit de pruebas.
- Nada de push, PR ni merge. El canonico puede volver a cambiar de sha: hay que
  reaplicar byte a byte y repetir las suites.
