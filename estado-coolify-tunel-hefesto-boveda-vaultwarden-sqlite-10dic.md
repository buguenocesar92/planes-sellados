# Guard de tunel SSH: los casos al contrato vigente (canonico 3386a9b) — 10-dic

- Repo: `hefesto-boveda-vaultwarden-sqlite`
- Worktree: `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite` · rama
  `feature/minimax-integracion-grupo-a-boveda` · commit `8c6c69c` (local, sin push, sin PR ni merge)
- `scripts/estado-coolify.sh` **sin tocar**: sha256
  `46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6`, verificado antes y
  despues del commit.

## Que estaba en rojo

Dos casos de `tests/estado_coolify*.bats` fijaban el contrato **anterior** del guard de
tunel: el que se fia de la subcadena "ssh" en la linea de `ss` y admite un `http://` a
cualquier loopback. El canonico 3386a9b exige mas: `COOLIFY_SSH_PID` obligatorio, la
direccion local **exacta** y `/proc/<pid>/cmdline` con un `ssh` y el `-L <host>:<puerto>`
esperado; sin prueba, salida **2** y el token **no** se manda.

## Cambios

| Fichero | Que hace |
|---|---|
| `tests/ayudante_tunel.bash` (nuevo) | Levanta un tunel SSH **real**: un `sshd` desechable sin root en un puerto libre (claves efimeras, `AllowTcpForwarding`), un destino local de prueba (`python3 -m http.server`) y un cliente `ssh` de verdad con `-L`. Todo se apaga por PID: no toca ningun proceso ajeno. |
| `tests/estado_coolify_tunel.bats` (nuevo) | 7 casos del contrato del tunel: 5 fail-closed + 2 legitimos. |
| `tests/estado_coolify.bats` | El caso "un http:// en loopback si se permite (tunel SSH)" pasa a "sin tunel SSH declarado se rechaza" (salida 2): el canonico ya no admite cualquier loopback. |
| `tests/estado_coolify_url.bats` | El mensaje de userinfo se comprueba por prefijo ("usuario" y "contrase"): el canonico escribe en ASCII ("contrasena") y el test ataba una grafia con tilde. |
| `.github/workflows/ci.yml` | Instala `openssh-server`: el caso legitimo levanta un `sshd` de verdad y sin el no se podria verificar. |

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

El token de las pruebas es **ficticio** (`token-ficticio-000000000000`) y los casos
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
lleva el `-L` declarado". El camino fail-closed queda detects.

## Suite y escaneres

- `bats tests/`: **111 ok / 0 fallos** (antes 102 ok / 2 fallos).
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO (rc 0).
- `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 2 BAJO (los dos
  preexistentes de `scripts/respaldo_contrato.py`; este cambio no toca ese fichero).
- `gitleaks detect --no-git`: sin fugas (rc 0).
- `shellcheck -S warning -x` sobre los ficheros nuevos: limpio.
- Evidencia anexada (solo anadir) en
  `.superpowers/minimax/integracion-grupo-a-boveda/verificacion.txt` (`bats tests/` con
  salida real y codigo de salida 0).

## Notas

- En una de las cuatro ejecuciones de la suite completa fallo el caso 48 ("el ensayo de
  respaldo y restauracion funciona sobre instancias reales", que levanta Docker). Pasa
  en solitario y en la reejecucion completa, y **corre antes** que los tests nuevos de
  este cambio (el 48 va antes que el 53), asi que no puede ser efecto de este cambio:
  es un flake de Docker preexistente.
- Nada de push, PR ni merge. El canonico puede volver a cambiar de sha: hay que
  reaplicar byte a byte y repetir las suites.
