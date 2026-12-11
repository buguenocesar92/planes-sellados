# hefesto-academia-moodle-supabase: la extraccion de la pieza no miraba el tipo del miembro

Correccion del hallazgo MEDIO del revisor automatico: la validacion de la pieza
comprobaba la ruta (ni absoluta ni con `..`) pero **no el tipo del miembro**. Un
symlink, un enlace duro, un nodo de dispositivo o un FIFO dentro del tar
pasaban el control y se extraian en el volumen **como root** (`--user 0`),
dejando un enlace que puede apuntar fuera del volumen.

Ademas `check_backup.py` solo miraba el tar exterior (`data.tar.gz`): la pieza
que la restauracion extrae va **dentro** de ese tar, asi que un symlink
escondido un nivel mas adentro pasaba la verificacion entera.

## Copias corregidas (3)

| Copia | Rama | HEAD |
|---|---|---|
| `~/Dev/personal/mvp/hefesto-academia-moodle-supabase` | `plan/w3-kits-odoo-b-2026-10-20` | `e77e255` |
| `~/Dev/personal/mvp/hefesto-academia-moodle-supabase/.worktrees/hefesto-academia-moodle-supabase` | `feature/integracion-academia-moodle` | `5415a56` |
| `~/Dev/ai-worktrees/academia-moodle-integracion` | `bugfix/integracion-academia-moodle-catalogo-respaldo` | `ab5b061` |

Ninguna tiene push, PR ni merge. La copia principal tiene un marcador de
sesion **viejo** de `cesar@xeon-x99` (19-11, rama `fix/cve-2026-126714-php-session`,
pid 886536 ya muerto); el HEAD real esta en otra rama y no se hizo reset ni
checkout.

## Ficheros y lineas tocados

- `scripts/check_backup.py`
  - lineas 22-25: constante `ANIDAMIENTO_MAXIMO = 3`.
  - lineas 52-61: `valida_tar()` abre el archivo y delega en `valida_miembros()`.
  - lineas 63-77: `es_tar()` decide por **contenido** (no por nombre) si un
    miembro regular es otro tar; una pieza escondida con otra extension sigue
    contando.
  - lineas 79-107: `valida_miembros()` con las reglas de la Regla 6 mas el
    rechazo de `miembro.mode & 0o6000` (setuid/setgid) y la recursion a la
    pieza anidada.
- `scripts/restore_files.py`
  - lineas 33-57: `valida_pieza()` — solo `isfile()` o `isdir()`, ni ruta
    absoluta ni `..`, ni setuid. Reimprime el motivo por stderr.
  - lineas 88-89: la llamada; el script devuelve **2** y no extrae nada.
- `tests/ayudante.bash`: `respaldo_con_pieza()` construye un respaldo
  sintetico con una pieza anidada de tipo `normal | symlink | fifo | hardlink`.
- `tests/check_backup_tar.bats` (nuevo): 4 pruebas de la verificacion.
- `tests/backup_restore.bats`: 5 pruebas de la restauracion (lineas 130-204).
- `tests/stubs/docker`: `STUB_LOG` (registro de invocaciones) y
  `STUB_DETENIDO=1` (simula los servicios parados), como en el carril de
  analitica. Sin cambios de comportamiento por defecto.

## Test que lo fija

`tests/check_backup_tar.bats` y `tests/backup_restore.bats`:

- `check_backup.py` rechaza con codigo **2** un symlink, un fifo y un enlace
  duro dentro de la pieza anidada, y acepta la pieza normal.
- `restore_files.py` rechaza con codigo **2** una pieza con symlink, fifo o
  enlace duro (prueba directa de `valida_pieza`).
- `restore_files.py` **no extrae nada** cuando la pieza es hostil: el stub de
  docker no registra ninguna llamada con `-xzf`, o sea que no queda el enlace
  en el destino.
- `restore_files.py` **restaura bien** una pieza normal: sale 0 y el stub
  registra la extraccion.

Estado: **rojo antes del arreglo** (los symlink/fifo/enlace duro pasaban) y
**verde despues**: 19/19 en las tres copias.

## Verificacion

| Copia | bats | red-team-fuzzer | universal-pattern-detector | gitleaks |
|---|---|---|---|---|
| copia principal | 19/19 | 0 (0 alto, 0 medio) | 0 | 0 |
| worktree anidado | 19/19 | 0 (0 alto, 0 medio) | 0 | 0 |
| ai-worktree | 19/19 | 0 (0 alto, 0 medio) | 0 | 0 |

El ensayo real con Docker **no se corrio**: el encargo no trae `## Docker
permitido`. La suite usa el stub de `tests/stubs/docker` y no toca el daemon.

## Pendiente

- **Extraccion como root.** Se mantiene `--user 0`: el volumen lo crea Docker
  como `root:root` y el `www-data` no puede escribir en el, ademas el tar
  guarda el propietario original de cada archivo (moodle corre como
  `www-data`). La politica de extraccion endurecida es la validacion estricta
  de tipos + setuid y el destino obligatorio vacio. Queda por decidir si en el
  ensayo real se puede sacar el `www-data` del medio.
- **Banderas de GNU tar.** No se anadieron `--delay-directory-restore` ni
  `--no-overwrite-dir` a proposito: el contenedor de listmonk es Alpine (tar
  busybox) y no las soporta. La validacion va en Python, no en las banderas.
