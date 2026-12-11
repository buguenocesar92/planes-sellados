# seg-ghcr-org-r3 — reporte del arquitecto
Sin código nuevo: se repiten los verdes del trabajo construido en r2 (fee937dd, 27296ce0).
- Rojo citado de seg-ghcr-org-r2/verificacion.txt (bloque tarea=1 rojo=1 exit=1, intacto).
- actionlint pasó en r2 con el comando equivalente (sin shellcheck, que se colgaba); su bloque colgado quedó en r2 sin editar.
- Desvíos del constructor documentados en seg-ghcr-org-r2/reporte.md: el paso IMAGEN va después de «Exigir CI verde» (DespliegueTrasElCiTest exige ese paso primero), y la exclusión de referencias con $ en el test de mayúsculas.

## Constructor, ronda 3 (respuesta a revision-2)
- Hallazgo 1: las referencias con `$NOMBRE` ahora se comparan completas contra `strtolower()`; solo se omiten las que llevan `${` y las URL de la API del registro (`ghcr.io/token`, `ghcr.io/v2`).
- Hallazgo 2: el test de limpieza exige las rutas activas `/$PREFIJO/$OWNER/packages/...` (listado y borrado), la selección Organization→orgs/otro→users y el `::error::`.
- Hallazgo 3: rojo registrado con `verificar.sh --rojo` sobre un worktree temporal en la base 5b9a819a (con el test nuevo): 5 fallidos, 2 pasan. Worktree retirado. Luego verdes de tareas 1, 2, final y escáneres.
- Commit: 7d526a1d.

## Nota del arquitecto (revisión 3, universal-pattern-detector)
En modo diff el detector analiza 0 archivos aunque se le pase `--base 140e53f4`: el diff tiene YAML, Markdown y tests PHP, y el detector no recorre YAML ni Markdown, ni los tests en modo diff. Por eso se anexaron corridas con `--todo` sobre los dos archivos PHP modificados (`tests/Unit/ImagenEnMinusculasTest.php` y `tests/Feature/DespliegueTrasElCiTest.php`): 1 archivo analizado en cada una, 0 hallazgos. Los workflows los cubren `red-team-fuzzer` (0 hallazgos) y actionlint (en r2).

## r4
El arquitecto repitió las verificaciones con evidencia limpia: rojo con los workflows y el compose de la base 140e53f4, y verdes sobre HEAD. Los desvíos del constructor están en seg-ghcr-org-r2/reporte.md y en seg-ghcr-org-r3/construccion-*.log.
