# hefesto-secretos-infisical: la extraccion del payload no abandona el destino

Carril: cierre del path traversal al extraer (escritura arbitraria de fichero).
Arreglo tomado tal cual de `firma-respaldo-hefesto-secretos-infisical-8dic.md`
(seccion 5), que a su vez lo toma de `tar-mvp-resumen-8dic.md`.

## Que era el defecto

`scripts/respaldo_contrato.py`, funcion `extraer_tar`: concatenaba el nombre
del miembro al destino y solo comprobaba el recorrido con `realpath`.

```python
destino_final = destino / m.name
real_padre = os.path.realpath(destino_final.parent)
if not (real_padre == real_destino or real_padre.startswith(real_destino + os.sep)):
    raise RespaldoError("Ruta no admitida en el tar: " + m.name, 2)
```

Con eso el recorrido por `..` y la ruta absoluta ya caian (esa parte estaba
cubierta), pero el **invariante de miembros planos no existia**: un miembro con
separadores (`subdir/archivo.txt`) se aceptaba y se escribia en un
subdirectorio, y un miembro **symlink se saltaba en silencio** (`if not
m.isfile(): continue`): el tar entero pasaba la validacion y el enlace se
perdia sin avisar. Ademas la comprobacion por `realpath` es un TOCTOU: entre
la comprobacion y la escritura el padre puede cambiar.

## El arreglo

`scripts/respaldo_contrato.py` (HEAD `68eafc3`, sobre `5418277`):

- **`validar_miembros_tar`** (lineas 418-438): reescrita con el invariante
  canonico — recorre el tar ENTERO y rechaza todo miembro cuyo nombre sea
  vacio, `.`, `..`, absoluto, o contenga `/` o `\`, o que no sea fichero o
  directorio. Se **conserva** el rechazo de miembros duplicados que ya
  tenia (no lo quita el arreglo canonico, pero no se pierde una proteccion que
  ya estaba).
- **`extraer_tar`** (lineas 450-479): llama a `validar_miembros_tar` ANTES de
  tocar el destino, abre el destino como **descriptor de directorio**
  (`os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW`) y crea cada miembro
  **relativo a ese descriptor** (`os.open(m.name, flags, 0o600,
  dir_fd=descriptor_destino)`). Con `dir_fd` la ruta no puede salirse aunque el
  nombre lo intente. Se mantiene `O_EXCL|O_NOFOLLOW` (complementario).
- Se quito el import `PurePosixPath`, que solo usaba el validador anterior.

No se toco la firma Ed25519, el manifiesto ni la puerta de destino vacio
(`exigir_destino_vacio` / `contar_tablas` viven en `scripts/restore.py`): el
cambio esta entero en la extraccion.

## Test primero (rojo antes, verde despues)

Ficheros: `tests/restore.bats` (+5 casos) y `tests/fixtures/contrato.py`
(+1 subcomando `extraer` que usa el codigo de produccion).

| Caso | Rojo antes | Verde despues |
|---|---|---|
| miembro `../escapado.txt` | ya verde (lo cubria el `realpath`) | 2 · el fichero de fuera NO existe |
| miembro con ruta absoluta | ya verde (lo cubria el `realpath`) | 2 · el fichero de esa ruta NO existe |
| miembro `subdir/archivo.txt` (con `/`) | **ROJO**: salia 0 y creaba el subdirectorio | 2 · no se creo |
| miembro symlink | **ROJO**: salia 0 y el enlace se saltaba en silencio | 2 · no se creo el enlace |
| tar normal | verde | 0 · el fichero queda dentro del destino con su contenido |

El caso de la ruta absoluta usa una ruta del temporal de la prueba
(`$BATS_TEST_TMPDIR/absoluto.txt`) en vez de `/tmp/absoluto.txt`: es la misma
semantica (ruta absoluta fuera del destino) sin dejar ficheros sueltos en
`/tmp` si el arreglo fallara.

## Verificacion

| Comprobacion | Resultado |
|---|---|
| `bats tests/` (suite completa del kit) | **84/84**, 0 `not ok` |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO (4 BAJO preexistentes, ninguno en las lineas tocadas) |
| `gitleaks detect` (local 8.30.1) | 0 · no leaks found |

El gitleaks local (8.30.1) **si** acepto el `.gitleaks.toml` de este repo.

Commit local `68eafc3` en la rama `feature/minimax-infisical-kit-20261209`. Sin
push, PR ni merge.

## Pendiente

- El ensayo real (`tests/contrato_respaldo_real.sh`) no se corrio: el encargo
  no trae `## Docker permitido` y el daemon de Docker queda fuera.
- Del patron: en el arbol completo (`personal/mvp` + `ai-worktrees`) hay **71
  copias** de `scripts/respaldo_contrato.py`, pero **solo estas dos** tenian una
  funcion que extrae un tar (`extraer_tar_seguro` y `extraer_tar`). Las otras
  69 crean y verifican respaldos pero no extraen: no cambian. Verificado con
  `find ... -name respaldo_contrato.py -exec grep -l "def extraer_tar"`.
- La copia antigua de este repo en `ai-worktrees/integ-5dic/` es anterior al
  modulo (`scripts/respaldo_contrato.py` no existe ahi): no aplica.
