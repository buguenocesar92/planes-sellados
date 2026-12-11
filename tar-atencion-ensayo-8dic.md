# atencion-ensayo: se salta, no es un repositorio git

**No se toco este repo.**

`~/Dev/ai-worktrees/atencion-ensayo` tiene `scripts/check_backup.py` con el
mismo patron (valida el tar exterior, no la pieza anidada), pero **no es un
repositorio git**:

```
$ git -C ~/Dev/ai-worktrees/atencion-ensayo status
fatal: no es un repositorio git (ni ninguno de los directorios superiores): .git
```

Sin repositorio no hay rama donde commitear ni HEAD que reportar. Es un
esqueleto de trabajo de un ensayo.

## Que queda pendiente

- `scripts/check_backup.py`: `valida_tar()` delega en `valida_miembros()`, que
  aplica la Regla 6 (nada absoluto, nada con `..`, solo archivos y
  directorios, nada de setuid) y **recurse a la pieza anidada**; `es_tar()`
  decide por contenido si un miembro regular es otro tar.
- `tests/check_backup_tar.bats` (nuevo) + `respaldo_con_pieza()` en
  `tests/ayudante.bash`: el verificador rechaza con codigo 2 un symlink, un
  fifo y un enlace duro dentro de la pieza anidada.

## Referencia

- `~/Dev/reports/tar-hefesto-analitica-metabase-supabase-8dic.md`

## Estado

- Nada se commiteo ni se publico.
- Si este esqueleto llega a un repositorio, el parche se aplica desde
  `~/Dev/ai-worktrees/analitica-integracion` (HEAD `abfda50`), que tiene el
  mismo `check_backup.py` ya corregido.
