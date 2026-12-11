# hefesto-analitica-metabase-supabase: la verificacion no miraba la pieza anidada del tar

Correccion del punto 3 del hallazgo MEDIO del revisor automatico: `check_backup.py`
validaba el tar exterior (`data.tar.gz`) pero **no la pieza que va dentro**. La
restauracion extrae esa pieza como root, de modo que un symlink, un enlace duro
o un nodo especial escondidos en la pieza pasaban la verificacion entera.

Este kit **no** tiene pieza anidada (`piezas: ["public.dump"]`), asi que aqui
no hay via de explotacion: el cambio es defensa en profundidad y deja el
verificador listo para cuando el kit agregue una pieza con archivos.

## Copias corregidas (3)

| Copia | Rama | HEAD |
|---|---|---|
| `~/Dev/personal/mvp/hefesto-analitica-metabase-supabase` | `plan/w3-kits-odoo-b-2026-10-20` | `e14923f` |
| `~/Dev/personal/mvp/hefesto-analitica-metabase-supabase/.worktrees/hefesto-analitica-metabase-supabase` | `feature/integracion-analitica` | `e1e4b96` |
| `~/Dev/ai-worktrees/analitica-integracion` | `bugfix/integracion-analitica-catalogo-respaldo` | `abfda50` |

Ninguna tiene push, PR ni merge.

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
- `tests/ayudante.bash`: `respaldo_con_pieza()` construye un respaldo
  sintetico con una pieza anidada de tipo `normal | symlink | fifo | hardlink`.
- `tests/check_backup_tar.bats` (nuevo): 4 pruebas de la verificacion.

No se toco `tests/stubs/docker` en estas copias: sus pruebas de `check_backup`
no llaman a Docker.

## Test que lo fija

`tests/check_backup_tar.bats`:

- `check_backup.py` acepta una pieza anidada con solo archivos y directorios.
- `check_backup.py` rechaza con codigo **2** un symlink, un fifo y un enlace
  duro dentro de la pieza anidada.

Estado: **rojo antes del arreglo** (los tres tipos pasaban la verificacion) y
**verde despues**: 16/16 en `analitica-integracion` y 14/14 en las otras dos
copias.

## Verificacion

| Copia | bats | red-team-fuzzer | universal-pattern-detector | gitleaks |
|---|---|---|---|---|
| copia principal | 14/14 | 0 (0 alto, 0 medio) | 0 | 0 |
| worktree anidado | 14/14 | 0 (0 alto, 0 medio) | 0 | 0 |
| ai-worktree | 16/16 | 0 (0 alto, 0 medio) | 0 | 0 |

El ensayo real con Docker **no se corrio**: el encargo no trae `## Docker
permitido`. La suite usa el stub de `tests/stubs/docker` y no toca el daemon.

## Pendiente

- El script de restauracion de este kit (`restore_db.py`) solo extrae el
  dump de la base, no una pieza con archivos: no hacia falta tocarlo.
- Verificar en el ensayo real que el dump de la base no se confunde con un tar
  al aplicar la deteccion por contenido (la suite lo cubre con un dump
  sintetico).
