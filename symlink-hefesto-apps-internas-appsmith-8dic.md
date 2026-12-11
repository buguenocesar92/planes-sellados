# hefesto-apps-internas-appsmith: la escritura del destino ya no sigue enlaces simbolicos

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
| `/home/cesar/Dev/personal/mvp/hefesto-apps-internas-appsmith/.worktrees/hefesto-apps-internas-appsmith-integracion-5dic` | `feature/integracion-5dic` | `089a81f` |

**Modulo y linea tocada.** `scripts/respaldo_contrato.py` (lineas 27-128 del
commit; los ayudantes `_destino_seguro` / `escribir_texto_seguro` /
`escribir_json_seguro` y los puntos de escritura que los usan: el inventario de
variables, el `.env` cifrado, el manifiesto, el informe de restauracion, los
volumenes cifrado y descifrado y el registro de auditoria). Archivos de prueba:
`tests/backup_restore.bats`.

**Pruebas que lo fijan** (`tests/backup_restore.bats`): el informe de restauracion no pisa un archivo que ya existe, el informe de restauracion no se escribe a traves de un enlace simbolico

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

**Ensayo real.** El kit no tiene ensayo: su `tests/backup_restore.bats` (6 casos) es la prueba mas fuerte, con el tar y el volumen sinteticos y sin Docker. Quedo en verde, incluidos los tres casos nuevos.

**Pendiente.** El modulo de este kit es una implementacion propia del contrato (no la variante compartida): se endurecieron todas sus escrituras (env.vars, SHA256SUMS, manifest.json, restore-report.json, restore-audit.log y el tar del respaldo) y se anadieron tres pruebas. El restore ya se negaba a escribir sobre un destino con contenido, asi que el caso del enlace se prueba sobre la escritura del modulo.

---

- Commit local, sin push, sin PR, sin merge.
- `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `gitleaks detect`: los tres en 0.
- Autor de los commits: Cesar. Sin atribucion a IA.
