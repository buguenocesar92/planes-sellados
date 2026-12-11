# hefesto-wiki-bookstack-mariadb: la escritura del destino ya no sigue enlaces simbolicos

**Que se corrigio.** El modulo compartido `scripts/respaldo_contrato.py` escribia
el destino con `write_text`/`open`, que **siguen un enlace simbolico**: un
`restore-report.json` plantado como enlace mandaba el informe de restauracion
fuera del directorio previsto, y un archivo que ya existia en el destino se
pisaba en silencio.

**Como quedo.** El destino se abre con
`os.open(destino, os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_NOFOLLOW, 0o600)`:
`O_NOFOLLOW` hace fallar la escritura si el destino es un enlace (el enlace
sigue siendo un enlace y el archivo apuntado no cambia) y `O_EXCL` hace fallar
si el destino ya existe (lo que hay no se pisa). El registro de auditoria se
abre con `O_NOFOLLOW | O_APPEND` (un log append-only no puede llevar `O_EXCL`).

## Copias corregidas

| copia | rama | HEAD |
| --- | --- | --- |
| `/home/cesar/Dev/personal/mvp/hefesto-wiki-bookstack-mariadb` | `feature/integracion-bookstack` | `01922ab` |
| `/home/cesar/Dev/ai-worktrees/hefesto-wiki-bookstack-mariadb-integracion-5dic` | `feature/integracion-catalogo-5dic` | `d84887a` |

**Modulo y linea tocada.** `scripts/respaldo_contrato.py` (lineas 81-391 del
commit; los ayudantes `_destino_seguro` / `escribir_texto_seguro` /
`escribir_json_seguro` y los puntos de escritura que los usan: el inventario de
variables, el `.env` cifrado, el manifiesto, el informe de restauracion, los
volumenes cifrado y descifrado y el registro de auditoria). Archivos de prueba:
`tests/backup_restore.bats`.

**Pruebas que lo fijan** (`tests/backup_restore.bats`): la restauracion no escribe a traves de un enlace simbolico, la restauracion no pisa un archivo que ya existe en el destino

- `la restauracion no escribe a traves de un enlace simbolico`: se planta un
  enlace en el destino del informe; la restauracion tiene que fallar, el
  enlace tiene que seguir siendo un enlace y el archivo apuntado no puede
  cambiar.
- `la restauracion no pisa un archivo que ya existe en el destino`: con un
  archivo ya puesto, la restauracion tiene que fallar y el archivo tiene que
  quedar como estaba.

Las dos se comprobaron **en rojo antes del arreglo** (revirtiendo el arreglo el
`git checkout` del modulo y volviendo a correrlas: `not ok` en los dos casos)
y en verde despues.

**Ensayo real.** El worktree de integracion tiene `tests/ensayo-restauracion.sh`: se ejecuto con Docker real y **Paso en verde**: `restored_rows=1`, `usuarios antes=2 despues=2`, `archivo_testigo=testigo`, `ENSAYO OK` (codigo 0). O sea: el respaldo se hizo, el proyecto se destruyo, la restauracion volvio a levantar la base y el volumen con la fila y el archivo testigo, y el servicio quedo sano. El checkout canonico no tiene ensayo propio: su suite bats con Docker simulado (13 casos) quedo en verde, incluidos los dos nuevos.

**Pendiente.** Ninguno.

---

- Commit local, sin push, sin PR, sin merge.
- `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `gitleaks detect`: los tres en 0.
- Autor de los commits: Cesar. Sin atribucion a IA.
