# Resumen del arreglo de extraccion insegura de archivos (Grupo A del traspaso de MVP)

## Que era el hallazgo

En `scripts/restore_files.py` (y su gemelo `restore_uploads.py`) la validacion
de la pieza comprobaba la ruta pero **no el tipo del miembro**:

```python
if nombre.is_absolute() or '..' in nombre.parts:
    ...   # solo rutas
```

Un symlink, un enlace duro, un nodo de dispositivo o un FIFO dentro del tar
pasaban el control y se extraian en el volumen **como root** (`--user 0`).
Ademas `check_backup.py` solo miraba el tar exterior: la pieza que se extrae
va **dentro** de ese tar, asi que un symlink escondido un nivel mas adentro
pasaba la verificacion entera.

## Alcance real (contado, no supuesto)

Se revisaron **94 scripts** con extraccion de tar en
`~/Dev/personal/mvp/` y `~/Dev/ai-worktrees/` (analisis AST de los bucles
`for miembro in tf`).

| Familia | Copies | Con el patron | Estado |
|---|---|---|---|
| `check_backup.py` con `valida_tar` (contrato viejo, `data.tar.gz`) | 14 | 14 (gap de recursion) | **9 corregidas, 5 saltadas** |
| `restore_files.py` / `restore_uploads.py` (extraccion de la pieza) | 4 | 4 (sin validar el tipo) | **4 corregidas** |
| `respaldo_contrato.py` (contrato nuevo, 67 copias) | 67 | **0** | ya endurecido |
| resto de scripts de restore | — | 0 | ya endurecidos |

La familia de `respaldo_contrato.py` **no** tiene el hallazgo: valida que todo
miembro sea archivo o directorio y extrae con `O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW`
en un destino nuevo (`extraer_tar_seguro`). Por eso el alcance real es un
**subconjunto** de los 31 kits / 63 copias del carril anterior.

Detector AST re-ejecutado al final: **0** bucles de miembros de tar sin
validacion de tipo en todo el arbol.

## Kits con el patron vulnerable (la extraccion) — 2 kits, 4 copias, 4 corregidas

| Kit | Copies | HEAD |
|---|---|---|
| `hefesto-academia-moodle-supabase` | 3 | `e77e255`, `5415a56`, `ab5b061` |
| `hefesto-boletines-listmonk-supabase` | 1 | `c3092b1` |

## Kits con el gap de recursion en `check_backup.py` — 8 kits, 14 copies, 9 corregidas

| Kit | Copies | HEAD |
|---|---|---|
| `hefesto-academia-moodle-supabase` | 3 | `e77e255`, `5415a56`, `ab5b061` |
| `hefesto-boletines-listmonk-supabase` | 1 | `c3092b1` |
| `hefesto-analitica-metabase-supabase` | 3 | `e14923f`, `e1e4b96`, `abfda50` |
| `hefesto-ideas-fider-supabase` | 1 | `6d3c03d` |
| `hefesto-reuniones-rallly-supabase` | 1 | `05d7cc2` |

## Repos saltados — 3 kits + 1 esqueleto, 5 copies

| Repo | Motivo |
|---|---|
| `hefesto-enlaces-shlink-supabase` | shlink esta en la lista de carriles vivos; rama `feature/grupo-a-shlink-integracion-8dic` con commit de hoy 18:49 |
| `hefesto-atencion-chatwoot-supabase` (main) | ocupado: commit de hoy 12:56 y `.gitleaks.toml` tocado el 8-dic |
| `hefesto-atencion-chatwoot-supabase/.worktrees/...-integracion-5dic` | ocupado: `.gitleaks.toml` tocado el 8-dic |
| `atencion-chatwoot-integracion` (ai-worktrees) | ocupado: `.gitleaks.toml` tocado el 8-dic |
| `atencion-ensayo` (ai-worktrees) | no es un repositorio git: no hay donde commitear |

Informe de cada saltado: `tar-hefesto-enlaces-shlink-supabase-8dic.md`,
`tar-hefesto-atencion-chatwoot-supabase-8dic.md`, `tar-atencion-ensayo-8dic.md`.

## El arreglo

1. `scripts/restore_files.py` / `restore_uploads.py`: `valida_pieza()` acepta
   **solo** `isfile()` o `isdir()`, ni ruta absoluta ni `..`, ni setuid
   (`mode & 0o6000`). Rechaza con **codigo 2** y no extrae nada.
2. `scripts/check_backup.py`: `valida_miembros()` aplica la misma regla y
   **recurse a la pieza anidada**; `es_tar()` decide por **contenido** si un
   miembro regular es otro tar (una pieza escondida con otra extension sigue
   contando). Tope de anidamiento: 3.
3. Destino: ya se exigia vacio (`find -mindepth 1 -maxdepth 1`); el conjunto de
   miembros extraidos es exactamente el validado.
4. Extraccion como root: **se mantiene** (`--user 0`). El volumen lo crea
   Docker como `root:root` y el `www-data` no puede escribir en el; ademas el
   tar guarda el propietario original. La politica de extraccion endurecida es
   la validacion estricta de tipos + setuid.
   No se anadieron banderas de GNU tar (`--delay-directory-restore`,
   `--no-overwrite-dir`): el contenedor de listmonk es Alpine (tar busybox) y
   las rechazaria.

## Verificacion

Todo con test primero (rojo antes del arreglo, verde despues):

- `tests/check_backup_tar.bats` (nuevo, 4 pruebas): el verificador acepta la
  pieza normal y rechaza con codigo 2 un symlink, un fifo y un enlace duro.
- `tests/backup_restore.bats` (+5 pruebas en academia y listmonk): la
  restauracion rechaza la pieza hostil con codigo 2 **y no extrae nada** (el
  stub de docker no registra ninguna llamada con `-xzf`, o sea que no queda el
  enlace en el destino); una pieza normal **se restaura bien** (sale 0 y el
  stub registra la extraccion).
- `tests/ayudante.bash`: `respaldo_con_pieza()` construye el respaldo
  sintetico con la pieza anidada.
- `tests/stubs/docker`: `STUB_LOG` y `STUB_DETENIDO=1`, como en el carril de
  analitica. Sin cambio de comportamiento por defecto.

| Repo | bats | red-team-fuzzer | universal-pattern-detector | gitleaks |
|---|---|---|---|---|
| hefesto-academia-moodle-supabase (x3) | 19/19 | 0 | 0 | 0 |
| hefesto-boletines-listmonk-supabase | 19/19 | 0 | 0 | 0 |
| hefesto-analitica-metabase-supabase (x3) | 16/16, 14/14, 14/14 | 0 | 0 | 0 |
| hefesto-ideas-fider-supabase | 14/14 | 0 | 0 | 0 |
| hefesto-reuniones-rallly-supabase | 14/14 | 0 | 0 | 0 |

Todos en 0. Ningun push, PR ni merge.

## Pendiente

- **Ensayo real con Docker**: no se corrio (el encargo no trae
  `## Docker permitido`). La suite usa el stub y no toca el daemon. Falta
  confirmar en el ensayo real que el dump de la base no se confunde con un tar
  al aplicar la deteccion por contenido, y si se puede sacar el `--user 0`.
- **Repos con carril vivo**: 5 copies de `check_backup.py` y sus 4 scripts de
  restauracion quedan con el patron sin corregir.
