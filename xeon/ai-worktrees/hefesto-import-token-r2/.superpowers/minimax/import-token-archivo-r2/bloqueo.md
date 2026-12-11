# Bloqueo — import-token-archivo-r2, Tarea 1 (verde)

## Qué falla
`test_un_error_en_fstat_no_escapa_ni_deja_el_descriptor[OSError]` y `[ValueError]` (literal del plan, líneas 483-495).
Son los únicos fallos: los otros 91 tests del comando «Verde» pasan.

```
tests/importer/test_importer_token_archivo.py:240: OSError: fstat fallido
tests/importer/test_importer_token_archivo.py:240: ValueError: fstat fallido
```

## Causa (test contradictorio con el runner, no con el código)
`monkeypatch.setattr(modulo_token.os, "fstat", falla)` reemplaza `os.fstat` **global** (el módulo `os` es uno solo).
El test en sí pasa (`token_esperado` devuelve `None` y no deja el descriptor), pero al cerrar la fase `call`, la
captura por fd de pytest llama a `os.fstat` antes de que monkeypatch deshaga el parche (traceback `--tb=native`):

```
_pytest/capture.py:873 item_capture -> read_global_capture
_pytest/capture.py:595 snap: if os.fstat(self.tmpfile.fileno()).st_size == 0:
tests/importer/test_importer_token_archivo.py:240 in falla: raise excepcion("fstat fallido")
```

Prueba: el mismo id con `-s` (sin captura) sale `..` (2 passed). En CI (`pytest -rA`, captura fd por defecto)
fallaría igual. No hay arreglo en `token.py` dentro del plan: la regla 3 exige llamar por el módulo `os`.

## Arreglo propuesto (lo decide el arquitecto; no lo apliqué)
Que `falla` lance solo para el descriptor del token y delegue el resto, como ya hace
`test_lo_que_no_es_archivo_regular_falla_cerrado` con `fstat_real`. Por ejemplo:

```python
    fstat_real = os.fstat

    def falla(fd: int) -> os.stat_result:
        if os.readlink(f"/proc/self/fd/{fd}") == str(ruta):
            raise excepcion("fstat fallido")
        return fstat_real(fd)
```

## Estado del worktree
- Sin commit. En la copia de trabajo, la Tarea 1 completa según el plan: `token.py` nuevo, `api.py`, `conftest.py`,
  `test_readme_importer.py`, `README.md` y el test nuevo literal.
- `verificacion.txt`: rojo de la Tarea 1 registrado (salida ≠ 0 por `ImportError`) y un intento de verde con salida 1
  (este fallo). No se corrieron el verde hostil, el lint, M1-M10 ni la Tarea final.
