# stub-eval - hefesto-secretos-privatebin-supabase - 9 dic 2026 (SALTADO: carril vivo)

## Estado

**Repo saltado por el constructor**: no comiteo nada aqui de entrada. El kit
lo tiene ocupado un carril vivo que estaba tocando el mismo fichero
(`tests/stubs/docker`) con trabajo sin commitear de firma y de destino vacio:

```
 M docs/CONTRATO-RESPALDO.md
 M scripts/respaldo_contrato.py
 M tests/ayudante.bash
 M tests/backup_restore.bats
 M tests/stubs/docker
?? certs/respaldo-firma.pub
?? scripts/respaldo_firma.py
```

La regla de la tarea pide saltarlos y anotarlos. Como el `eval` ya no era
cosa mia en ese repo, no lo toque.

## Como quedo

- A las 07:06:55 el carril vivo quito el `eval` del stub (mismo patron que
  el mio: validacion del nombre de la base con
  `case "$base" in *[!A-Za-z0-9_-]*)` y resolucion por expansion indirecta
  `propia="${!var_name-}"`), y lo comiteo despues:
  **bf71af3** - `fix(pruebas): el stub de docker resuelve el nombre de la base sin eval`.
- Ese commit metio tambien `tests/stub_nombre_base.bats` (el test que deje
  copiado, 40 lineas) y 19 lineas nuevas en `tests/destino_vacio.bats`.
- `tests/stubs/docker` en HEAD: **0 `eval`**.
- Suite en verde: **30 tests ok, 0 not ok**.

## Los casos del test (`tests/stub_nombre_base.bats`, ya en HEAD)

| Caso | Entrada | Esperado | Resultado |
|---|---|---|---|
| base valida | `--dbname=postgres` con `STUB_PSQL_TABLAS_POSTGRES=7` | sale 0 e imprime `7` | verde |
| base con shell | `--dbname=a;echo pwned` | sale **64**, no imprime `pwned` | verde |
| base con shell | `--dbname=a$(id)` | sale **64**, no aparece `uid=` | verde |
| base con shell | `--dbname=A=1};>PWNED;#` | sale **64** y **no crea** `PWNED` | verde |

## Pendiente

- El trabajo de firma y de destino vacio sigue sin commitear en el repo: es
  del carril vivo, no se toco.
- Sin push, PR ni merge en ningun repo de esta tanda.

## Recuento global (9 dic 2026)

- Stubs `tests/stubs/docker` en `/home/cesar/Dev/personal/mvp/` y
  `/home/cesar/Dev/ai-worktrees/`: **79**.
- Stubs que tenian el `eval` vulnerable
  (`eval "propia=${STUB_PSQL_TABLAS_$clave-}"`): **9** (uno por kit).
  Ninguno en `ai-worktrees`.
- Stubs que quedan **sin `eval`**: **9 de 9**, y los 9 **commiteados**
  (6 por esta tanda + 3 por el carril vivo).
