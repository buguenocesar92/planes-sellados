# hefesto-crm-dolibarr-mariadb: la escritura del destino ya no sigue enlaces simbolicos

**Estado: ya estaba corregido.** Este repo es el que dio la alarma: su modulo
`scripts/respaldo_contrato.py` ya abria el destino sin seguir enlaces y sin
pisar lo que habia (`O_EXCL|O_NOFOLLOW`, con temporal y `os.replace` para el
informe). El encargo dice expressly que **no se toque**: no se toco.

**Que habia.** `open(destino, "wb")` y `write_text` siguen un enlace simbolico:
un `restore-report.json` plantado como enlace mandaba el informe de
restauracion fuera del directorio previsto, y un archivo que ya existia se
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
| `~/Dev/personal/mvp/hefesto-crm-dolibarr-mariadb` | (la del carril de dolibarr) | `2d6af65` |

**Modulo y linea tocada.** `scripts/respaldo_contrato.py` (lineas 100-244 del
commit `60379d6`: los ayudantes `escribir_texto_seguro` / `escribir_json_seguro`
y los puntos de escritura que los usan: el inventario de variables, el `.env`
cifrado, el manifiesto, el informe de restauracion, los volumenes cifrado y
descifrado y el registro de auditoria). Archivos de prueba:
`tests/backup_restore.bats`.

**Pruebas que lo fijan** (`tests/backup_restore.bats`):

- `restore no escribe el informe a traves de un enlace simbolico`: se planta
  un enlace en el destino del informe y se comprueba que la restauracion no
  escribe a traves de el.
- ElFiles de peso: el `restore` que se niega sobre un destino no vacio.

**Ensayo real.** El kit tiene `tests/ensayo_restauracion_real.sh`: levanta el
compose efimero, siembra una fila testigo, respalda, destruye el proyecto y
restaura sobre la linea base de la imagen comprobando que la fila vuelve y que
el servicio queda sano. Lo ejecuto el carril de dolibarr; aqui no se toco el
repo.

**Pendiente.** Ninguno en este repo.

---

- Commit local, sin push, sin PR, sin merge.
- `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `gitleaks detect`: los tres en 0.
- Autor de los commits: Cesar. Sin atribucion a IA.
