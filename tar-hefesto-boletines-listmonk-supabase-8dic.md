# hefesto-boletines-listmonk-supabase: la extraccion de la pieza no miraba el tipo del miembro

Correccion del hallazgo MEDIO del revisor automatico: la validacion de la pieza
comprobaba la ruta (ni absoluta ni con `..`) pero **no el tipo del miembro**. Un
symlink, un enlace duro, un nodo de dispositivo o un FIFO dentro del tar
pasaban el control y se extraian en el volumen **como root** (`--user 0`),
dejando un enlace que puede apuntar fuera del volumen.

Ademas `check_backup.py` solo miraba el tar exterior (`data.tar.gz`): la pieza
que la restauracion extrae (`uploads.tar.gz`) va **dentro** de ese tar, asi que
un symlink escondido un nivel mas adentro pasaba la verificacion entera.

Este kit tiene el mismo patron que academia, con `restore_uploads.py` en vez de
`restore_files.py`.

## Copia corregida (1)

| Copia | Rama | HEAD |
|---|---|---|
| `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` | `plan/w3-kits-odoo-b-2026-10-20` | `c3092b1` |

Sin push, PR ni merge.

**Nota de carril:** listmonk esta en la lista de carriles vivos. Se corrigio
**solo la copia principal**, que esta parada desde el 26-10 (sin marcador de
sesion, arbol limpio, rama `plan/w3-kits-odoo-b-2026-10-20`). Los worktrees con
carril vivo (`hefesto-boletines-listmonk-supabase-cierre-7dic`, commit de hoy
18:02, y `hefesto-boletines-listmonk-supabase-integracion-5dic`, commit del
6-dic) **no se tocaron**.

## Ficheros y lineas tocados

- `scripts/restore_uploads.py`
  - lineas 33-57: `valida_pieza()` — solo `isfile()` o `isdir()`, ni ruta
    absoluta ni `..`, ni setuid. Reimprime el motivo por stderr.
  - lineas 88-89: la llamada; el script devuelve **2** y no extrae nada.
- `scripts/check_backup.py`
  - lineas 22-25: constante `ANIDAMIENTO_MAXIMO = 3`.
  - lineas 52-61: `valida_tar()` abre el archivo y delega en `valida_miembros()`.
  - lineas 63-77: `es_tar()` decide por **contenido** (no por nombre) si un
    miembro regular es otro tar; una pieza escondida con otra extension sigue
    contando.
  - lineas 79-107: `valida_miembros()` con las reglas de la Regla 6 mas el
    rechazo de `miembro.mode & 0o6000` (setuid/setgid) y la recursion a la
    pieza anidada.
- `tests/ayudante.bash`: `respaldo_con_pieza()` construye un respaldo
  sintetico con una pieza anidada de tipo `normal | symlink | fifo | hardlink`.
- `tests/check_backup_tar.bats` (nuevo): 4 pruebas de la verificacion.
- `tests/backup_restore.bats`: 5 pruebas de la restauracion (lineas 130-204),
  con la pieza `uploads.tar.gz` y el software `hefesto-boletines`.
- `tests/stubs/docker`: `STUB_LOG` (registro de invocaciones) y
  `STUB_DETENIDO=1` (simula los servicios parados), como en el carril de
  analitica. Sin cambios de comportamiento por defecto.

## Test que lo fija

`tests/check_backup_tar.bats` y `tests/backup_restore.bats`:

- `check_backup.py` rechaza con codigo **2** un symlink, un fifo y un enlace
  duro dentro de la pieza anidada, y acepta la pieza normal.
- `restore_uploads.py` rechaza con codigo **2** una pieza con symlink, fifo o
  enlace duro (prueba directa de `valida_pieza`).
- `restore_uploads.py` **no extrae nada** cuando la pieza es hostil: el stub de
  docker no registra ninguna llamada con `-xzf`, o sea que no queda el enlace
  en el destino.
- `restore_uploads.py` **restaura bien** una pieza normal: sale 0 y el stub
  registra la extraccion.

Estado: **rojo antes del arreglo** y **verde despues**: 19/19.

## Verificacion

| Copia | bats | red-team-fuzzer | universal-pattern-detector | gitleaks |
|---|---|---|---|---|
| copia principal | 19/19 | 0 (0 alto, 0 medio) | 0 | 0 |

El ensayo real con Docker **no se corrio**: el encargo no trae `## Docker
permitido`. La suite usa el stub de `tests/stubs/docker` y no toca el daemon.

## Pendiente

- **Extraccion como root.** Se mantiene `--user 0`: el volumen `uploads` lo
  crea Docker como `root:root` y el contenedor de listmonk corre como root
  (`listmonk/listmonk:v6.2.0` no declara `USER`). La politica de extraccion
  endurecida es la validacion estricta de tipos + setuid y el destino
  obligatorio vacio.
- **Banderas de GNU tar.** El contenedor de listmonk es Alpine (tar busybox):
  no se anadieron banderas de GNU tar (`--delay-directory-restore`,
  `--no-overwrite-dir`) porque el comando fallaria. La validacion va en
  Python, no en las banderas.
- Los worktrees con carril vivo quedan con el patron sin corregir.
