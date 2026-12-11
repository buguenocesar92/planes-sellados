# hefesto-notas-memos-supabase: la extraccion del tar no abandona el destino

Carril: cierre del path traversal al extraer (escritura arbitraria de fichero).
Arreglo tomado tal cual de `firma-respaldo-hefesto-notas-memos-supabase-8dic.md`
(seccion 5), que a su vez lo toma de `tar-mvp-resumen-8dic.md`.

## Que era el defecto

`scripts/respaldo_contrato.py`, funcion `extraer_tar_seguro`: concatenaba el
nombre del miembro al destino sin validarlo.

```python
ruta = destino / m.name
ruta.parent.mkdir(parents=True, exist_ok=True)
os.open(ruta, os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_NOFOLLOW, 0o600)
```

`O_EXCL|O_NOFOLLOW` no cubren el recorrido por `..`: solo impiden seguir un
symlink en el componente final. Y `if not m.isfile(): raise` filtra por tipo,
no por nombre.

**Comprobado en el repo (antes del arreglo)**: un tar con el miembro
`../escapado.txt` escribia `escapado.txt` **fuera** del directorio de destino
(`/tmp/tmp.XXX/escapado.txt` en vez de `/tmp/tmp.XXX/destino/escapado.txt`), y
la extraccion terminaba sin error. El test lo detecta mirando la ruta de
fuera, no solo el codigo de salida.

## El arreglo

`scripts/respaldo_contrato.py` (HEAD `5a93662`, sobre `46176c8`):

- **Nueva `validar_miembros_tar(ruta_tar)`** (lineas 434-450): recorre el tar
  ENTERO y rechaza todo miembro cuyo nombre sea vacio, `.`, `..`, absoluto,
  o contenga `/` o `\`, o que no sea fichero o directorio. Si un miembro es
  invalido, **no se escribe ninguno**: la validacion ocurre antes de abrir el
  primer byte.
- **`extraer_tar_seguro`** (lineas 453-481): llama a `validar_miembros_tar`
  ANTES de tocar el destino, abre el destino como **descriptor de directorio**
  (`os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW`) y crea cada miembro
  **relativo a ese descriptor** (`os.open(m.name, flags, 0o600,
  dir_fd=descriptor_destino)`). Con `dir_fd` la ruta no puede salirse aunque el
  nombre lo intente. Se mantiene `O_EXCL|O_NOFOLLOW` (complementario: no
  sobrescribe y no sigue un symlink del componente final).

Los miembros del tar de este kit son planos por construccion (`backup.py`
arma el tar con `arcname=nombre_pieza`), asi que el invariante no rompe el
ciclo real de respaldo y restauracion.

No se toco la firma Ed25519 ni el manifiesto: el cambio esta entero en la
extraccion.

## Test primero (rojo antes, verde despues)

Ficheros: `tests/backup_restore.bats` (+5 casos) y `tests/ayudante.bash`
(+3 ayudas: `tar_con_miembro`, `tar_con_symlink`, `extraer_con_codigo`).
El codigo probado es el de produccion (`scripts/respaldo_contrato.py` de la
copia temporal del repo), no una simulacion.

| Caso | Rojo antes | Verde despues |
|---|---|---|
| miembro `../escapado.txt` | **ROJO**: salia 0 y escribia fuera | 2 · el fichero de fuera NO existe |
| miembro con ruta absoluta | **ROJO**: salia 0 y escribia en esa ruta | 2 · el fichero de esa ruta NO existe |
| miembro `subdir/archivo.txt` (con `/`) | **ROJO**: salia 0 y creaba el subdirectorio | 2 · no se creo |
| miembro symlink | ya verde (el filtro por tipo lo rechazaba) | 2 · no se creo el enlace |
| tar normal | verde | 0 · el fichero queda dentro del destino con su contenido |

El caso de la ruta absoluta usa una ruta del temporal de la prueba
(`$BATS_TEST_TMPDIR/absoluto.txt`) en vez de `/tmp/absoluto.txt`: es la misma
semantica (ruta absoluta fuera del destino) sin dejar ficheros sueltos en
`/tmp` si el arreglo fallara.

## Verificacion

| Comprobacion | Resultado |
|---|---|
| `bats tests/` (suite completa del kit) | **94/94**, 0 `not ok` |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO (14 BAJO preexistentes) |
| `gitleaks detect` (local 8.30.1) | 0 · no leaks found |

El gitleaks local (8.30.1) **si** acepto el `.gitleaks.toml` de este repo (a
diferencia de los kits con `[allowlist]` y `[[allowlists]]` a la vez, que la
CI de 8.18.4 si acepta).

Commit local `5a93662` en la rama `plan/w3-kits-odoo-b-2026-10-20`. Sin push,
PR ni merge.

## Pendiente

- El ensayo real (`tests/ensayo-restauracion.sh`) no se corrio: el encargo no
  trae `## Docker permitido` y el daemon de Docker queda fuera.
- Del patron: en el arbol completo (`personal/mvp` + `ai-worktrees`) hay **71
  copias** de `scripts/respaldo_contrato.py`, pero **solo estas dos** tenian una
  funcion que extrae un tar (`extraer_tar_seguro` y `extraer_tar`). Las otras
  69 crean y verifican respaldos pero no extraen: no cambian. Verificado con
  `find ... -name respaldo_contrato.py -exec grep -l "def extraer_tar"`.
