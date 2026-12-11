# hefesto-secretos-infisical: no se toco este repo

**No se toco este repo.**

Motivo: **checkout ocupado**. otro carril esta construyendo el kit ahora mismo (commit c8dcd54 de hoy: 'firma el manifiesto con Ed25519') y tiene el arbol con cambios sin commitear; ademas su .gitleaks.toml y sus stubs se tocan.

Copias del modulo en este repo:

- `/home/cesar/Dev/personal/mvp/hefesto-secretos-infisical/scripts/respaldo_contrato.py`

## 5. El otro defecto del mismo modulo (path traversal al extraer), pendiente

El `extraer_tar` de este repo concatena el nombre del miembro al destino sin
validarlo: un miembro `../escapado.txt` o `/tmp/absoluto.txt` saca la
escritura **fuera** del directorio de destino. El `O_EXCL|O_NOFOLLOW` que
puso el carril anterior no lo cubre (impide seguir un symlink en el
componente final, no el recorrido por `..`).

**La correccion ya esta escrita y probada**: es el `extraer_tar_seguro` del
modulo que este carril propago a los 17 kits (sha256 del bloque de helpers
`7768e130f3d5257b3291ebc19acf86959fd74db3bff4e7c17c3d704269382314`).
Copiar esas dos funciones (`validar_miembros_tar` y `extraer_tar_seguro`)
desde cualquiera de los 30 kits corregidos y dejar que las llamen en vez de
la extraccion suelta:

```python
def validar_miembros_tar(ruta_tar) -> list:
    """El tar solo puede traer ficheros regulares con nombre plano."""
    miembros = []
    with tarfile.open(ruta_tar, "r:gz") as tf:
        for miembro in tf:
            nombre = miembro.name
            if (not nombre or nombre in (".", "..") or nombre.startswith("/")
                    or chr(92) in nombre or "/" in nombre
                    or not (miembro.isfile() or miembro.isdir())):
                raise RespaldoError("Nombre de miembro no admitido en el tar: " +
                                    str(nombre), 2)
            miembros.append(nombre)
    return miembros


def extraer_tar_seguro(ruta_tar, destino, base=None) -> list:
    """Extrae del tar solo ficheros regulares, sin sobrescribir nada."""
    validar_miembros_tar(ruta_tar)
    descriptor_destino = directorio_seguro(destino, base)
    extraidos = []
    try:
        os.chmod(".", 0o700, dir_fd=descriptor_destino)
        with tarfile.open(ruta_tar, "r:gz") as tf:
            for m in tf:
                if not m.isfile():
                    continue
                origen = tf.extractfile(m)
                if origen is None:
                    raise RespaldoError("No se pudo leer el miembro " + m.name, 2)
                flags = os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_NOFOLLOW
                descriptor = os.open(m.name, flags, 0o600, dir_fd=descriptor_destino)
                with os.fdopen(descriptor, "wb") as salida, origen:
                    shutil.copyfileobj(origen, salida)
                extraidos.append(m.name)
    finally:
        os.close(descriptor_destino)
    return extraidos
```

Ademas, este repo tiene su `extraer_tar_seguro` con `mkdir(parents=True)`
para la jerarquia: ese `mkdir` tambien debe ser `directorio_seguro()` (el
mismo helper del bloque propagado), porque un padre intermedio que sea un
enlace simbolico tambien se sigue.

Y los casos de test (en `tests/backup_restore.bats`): un tar con un miembro
`../escapado.txt` -> **rechazado** y el fichero de fuera **no se crea**; uno
con `/tmp/absoluto.txt` -> **rechazado**; uno con `subdir/archivo.txt` (con
`/`) -> **rechazado**; uno con un symlink -> **rechazado**; el tar normal ->
**restaura**.

---

- Nada se commiteo ni se publico en este repo.
- La correccion queda pendiente para cuando el carril que lo tiene vivos lo
  libere: es el mismo trabajo, byte a byte, que ya esta en los 17 kits
  corregidos (ficheros y sha256 en sus informes).
