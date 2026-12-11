# hefesto-enlaces-shlink-supabase: se salta, el carril esta vivo

**No se toco este repo.**

shlink esta en la lista de carriles vivos del encargo y el repo esta ocupado:
la copia principal esta en la rama `feature/grupo-a-shlink-integracion-8dic`
con commit de **hoy 8-dic a las 18:49**, y hay un worktree vivo en
`~/Dev/ai-worktrees/tls-enlaces-shlink-supabase-8dic` (`feature/minimax-tls-destino-8dic`)
en el mismo commit.

## Que queda pendiente

`scripts/check_backup.py` valida el tar exterior (`data.tar.gz`) pero no la
pieza que va dentro. Cuando el kit tenga una pieza con archivos, un symlink, un
enlace duro o un nodo especial escondidos en ella pasarian la verificacion y
se extraerian en el volumen como root.

El arreglo ya esta escrito y probado en los otros kits del mismo grupo:

- `scripts/check_backup.py`: `valida_tar()` delega en `valida_miembros()`, que
  aplica la Regla 6 (nada absoluto, nada con `..`, solo archivos y
  directorios, nada de setuid) y **recurse a la pieza anidada**; `es_tar()`
  decide por contenido si un miembro regular es otro tar.
- `tests/check_backup_tar.bats` (nuevo) + `respaldo_con_pieza()` en
  `tests/ayudante.bash`: el verificador rechaza con codigo 2 un symlink, un
  fifo y un enlace duro dentro de la pieza anidada.

## Referencia

- `~/Dev/reports/tar-hefesto-academia-moodle-supabase-8dic.md`
- `~/Dev/reports/tar-hefesto-boletines-listmonk-supabase-8dic.md`

## Estado

- Nada se commiteo ni se publico en este repo.
- La correccion queda pendiente para cuando el carril que lo tiene vivo lo
  libere.
