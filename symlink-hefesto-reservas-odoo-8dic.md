# hefesto-reservas-odoo: la escritura del destino ya no sigue enlaces simbolicos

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
| `/home/cesar/Dev/ai-worktrees/integ-5dic/hefesto-reservas-odoo` | `feature/integracion-hefesto` | `235d205` |

**Modulo y linea tocada.** `scripts/respaldo_contrato.py` (lineas 91-371 del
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

**Ensayo real.** El kit tiene `tests/contrato_respaldo_real.sh`: levanta PostgreSQL y Odoo efimeros, siembra una fila testigo, respalda, destruye el proyecto y restaura sobre base y filestore vacios. **No se pudo ejecutar**: el ensayo aborta con `Ya hay recursos de hefesto_reservas en esta maquina` (codigo 3) porque otro carril tiene vivo ese proyecto; no se toco nada ajeno. La suite bats (13 casos, sin Docker) quedo en verde, incluidos los dos nuevos.

**Pendiente.** El ensayo real queda pendiente de que el carril que tiene `hefesto_reservas` lo libere. La copia de `~/Dev/personal/mvp/hefesto-reservas-odoo` no es un repositorio git: el cambio quedo solo en el worktree de integracion.

---

- Commit local, sin push, sin PR, sin merge.
- `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `gitleaks detect`: los tres en 0.
- Autor de los commits: Cesar. Sin atribucion a IA.
