# hefesto-atencion-chatwoot-supabase: se salta, los tres worktrees estan ocupados

**No se toco este repo ni ninguno de sus worktrees.**

## Copias y por que se saltan

| Copia | Motivo |
|---|---|
| `~/Dev/personal/mvp/hefesto-atencion-chatwoot-supabase` | ocupado: commit `8ba4ac3` de hoy 8-dic 12:56 y `.gitleaks.toml` tocado el 8-dic |
| `~/Dev/personal/mvp/hefesto-atencion-chatwoot-supabase/.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic` | ocupado: `.gitleaks.toml` tocado el 8-dic |
| `~/Dev/ai-worktrees/atencion-chatwoot-integracion` | ocupado: `.gitleaks.toml` tocado el 8-dic, rama `feature/integracion-chatwoot-5dic` |

El unico repo del mismo grupo que **si** se corrigio y puede servir de
referencia es `~/Dev/ai-worktrees/analitica-integracion` (HEAD `abfda50`),
que tiene el mismo `check_backup.py`.

## Que queda pendiente

`scripts/check_backup.py` valida el tar exterior (`data.tar.gz`) pero no la
pieza que va dentro. Un symlink, un enlace duro o un nodo especial escondidos
en la pieza pasarian la verificacion y se extraerian en el volumen como root.

El arreglo ya esta escrito y probado en los otros kits del mismo grupo:

- `scripts/check_backup.py`: `valida_tar()` delega en `valida_miembros()`, que
  aplica la Regla 6 (nada absoluto, nada con `..`, solo archivos y
  directorios, nada de setuid) y **recurse a la pieza anidada**; `es_tar()`
  decide por contenido si un miembro regular es otro tar.
- `tests/check_backup_tar.bats` (nuevo) + `respaldo_con_pieza()` en
  `tests/ayudante.bash`: el verificador rechaza con codigo 2 un symlink, un
  fifo y un enlace duro dentro de la pieza anidada.

Este kit **no** tiene pieza anidada (`piezas: ["public.dump"]`), asi que no
hay via de explotacion activa: es defensa en profundidad.

## Referencia

- `~/Dev/reports/tar-hefesto-analitica-metabase-supabase-8dic.md`

## Estado

- Nada se commiteo ni se publico en este repo ni en sus worktrees.
